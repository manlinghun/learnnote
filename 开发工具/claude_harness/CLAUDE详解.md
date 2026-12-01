### 定位：CLAUDE.md 不是 README，而是 AI 的“行为契约”

从资深 Java 后端架构师视角看，CLAUDE.md 最容易踩的坑，是把它当成“项目文档”来写。它真正的定位是**你与 AI 编码代理之间的行为契约**——界定 Claude 在这个代码库里“应该怎么做”，而非向人类解释“这个项目是什么”。

| 维度 | README | CLAUDE.md |
|---|---|---|
| 读者 | 人类（新人、外部使用者） | AI Agent（Claude Code） |
| 目的 | 解释项目是什么、怎么用 | 约束 AI 在这个代码库里**怎么做** |
| 行文 | 宏观、解释性、包容模糊 | 微观、指令性、可立即执行/校验 |
| 内容边界 | 架构背景、设计决策、业务说明 | 构建命令、编码红线、禁止事项、AI 猜不到的隐性约定 |

一个简洁判据：**如果一条信息 Claude 通过读代码就能推断出来，就不应该写进 CLAUDE.md**。包结构、类名、现有注解风格，Claude 自己会看；它看不出来的是“为什么 `@Transactional` 只能在 service 层特定方法上开”“为什么本地必须用 `-Pdev` profile 启动”“为什么某个看起来冗余的接口不能被删除”。

Anthropic 官方给出的触发清单很务实：Claude 第二次犯同样错误、Code Review 抓到 Claude 本应知道的代码库知识、你上一次和这一次会话输入了同样的纠正、一个新队友需要同样上下文才能上手。这四条本质都是“**重复解释的消除**”——CLAUDE.md 的价值在于把重复解释前置为一次性契约。

---

### 生效机制：理解加载逻辑，才能写出“被执行”的契约

CLAUDE.md 不是配置文件，Claude 将其视为**上下文（context）而非强制配置（enforced configuration）**。这意味着它对行为有引导作用，但没有硬性拦截能力；真正要“封死”一条路径，需要用 PreToolUse Hook。理解这一点，是写出可靠 CLAUDE.md 的前提。

#### CLAUDE.md 的加载层级与优先级

Claude Code 启动时从四个作用域收集 CLAUDE.md，按“由宽到窄”的顺序加载并拼接入上下文：

| 层级 | 位置 | 共享范围 | 典型用途 |
|---|---|---|---|
| 企业策略 | `/etc/claude-code/CLAUDE.md` 等 | 组织全员 | 安全合规、公司级编码标准 |
| 用户级 | `~/.claude/CLAUDE.md` | 仅自己，跨项目 | 个人偏好（语言、回复风格） |
| 项目级 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 团队，随 Git 共享 | 架构约定、构建命令、编码规范 |
| 子目录级 | 任意子目录下的 `CLAUDE.md` | 按需加载，当 Claude 读取该目录文件时 | 为 Monorepo 或大型项目中的特定模块提供专属规则 |
| 本地覆盖 | `./CLAUDE.local.md` | 仅自己，当前项目 | 沙箱 URL、本地调试配置 |

关键行为是**沿目录树递归收集**：当 Claude 在 `backend/` 下工作时，`backend/CLAUDE.md` 与根目录 `CLAUDE.md` 会同时加载并拼接。如果两者存在**矛盾**，Claude 倾向于听取离当前工作目录更近的那一份；如果只是**不同而非矛盾**，则合并生效。对 Java 多模块项目而言，这意味着可以在根目录锁定全局约束，在 `order-service/CLAUDE.md` 中补充该服务的特定事务语义或消息队列约定，而不必把所有细节塞进一个巨型根文件。

#### 跨会话持久性：/compact 后从磁盘重新加载

上下文压缩（`/compact`）之后，CLAUDE.md 会从磁盘重新加载。这是它在所有“告诉 AI 项目知识”的手段中不可替代的原因：聊天中的临时指令会在压缩后丢失，而 CLAUDE.md 是**唯一能跨会话、跨压缩周期稳定传递项目契约的机制**。

#### 上下文预算：为什么“写得多”反而“不听话”

官方建议每个 CLAUDE.md 文件控制在 **200 行以内**，社区经验更严格——根文件建议在 **150 行以下**。原因不是硬性限制，而是注意力衰减：文件开头规则获得接近完整的注意力权重，越靠后的规则权重越低，在数百行的文件中尾部规则可能只剩约 30% 的有效影响力。一篇 482 行的 CLAUDE.md，真正被稳定执行的可能只是前几十行；真正需要的“AI 猜不到的约定”反而被信息噪声淹没。

---

### Java 后端的分层编写策略

Java/Spring 生态的约定密度高，AI 容易“合理但错误”地套用通用模式。CLAUDE.md 的编写应当围绕**打破通用默认、注入项目特有的架构约束**来展开。

#### 根目录 CLAUDE.md：只放“全局性、跨模块”的契约

一份面向 Java 后端服务的根 CLAUDE.md，可参考如下结构（以 Spring Boot 3 + Gradle 为例）：

```markdown
# Project: Customer API
Java 21 + Spring Boot 3.3 + Gradle. PostgreSQL + Spring Data JPA.

## Commands
- `./gradlew bootRun` — 启动（端口 8080）
- `./gradlew test` — 全量测试
- `./gradlew test --tests "*.CustomerServiceTest"` — 单测类
- `./gradlew check` — 测试 + spotless + checkstyle，提交前必须通过
- `docker compose up -d` — 启动本地 PostgreSQL/Redis

## Architecture
- controller/ — 仅做参数校验与响应封装，不写业务逻辑
- service/ — 接口 + Impl 命名；业务逻辑唯一归属层
- repository/ — Spring Data JPA，禁止在 service 中直接写 SQL
- dto/ — 全部使用 Java record，不用 class
- mapper/ — MapStruct，Entity↔DTO 转换不在 service 中手写

## Coding Conventions
- 构造器注入，禁止 `@Autowired` 字段注入
- 单实体查询返回 `Optional<T>`，不返回 null
- Lombok 仅用于 `@Slf4j`；新代码禁止 `@Data`/`@Getter`/`@Setter`
- `@Transactional` 只允许标注在 service 层的 public 方法上

## Rules (NEVER / ALWAYS)
- NEVER 在 controller 中直接调用 repository
- NEVER 在 `application-prod.yml` 中硬编码密钥
- ALWAYS 新增 service 方法先写对应单元测试
- ALWAYS 外部 HTTP 调用设置显式 timeout
```

核心原则是：**每一条都必须“具体到可验证”**。官方文档明确对比过——“使用 2 空格缩进”优于“正确格式化代码”，“提交前运行 `./gradlew test`”优于“测试你的改动”。Java 架构师尤其容易写出“遵循 SOLID”“保持高内聚低耦合”这类正确但不可执行的话；Claude 无法据此做出稳定行为选择，这些内容不应占用契约预算。

#### `.claude/rules/`：路径作用域，解决“根文件膨胀”

当项目是多模块 Maven/Gradle 工程时，把所有模块规则塞进根 CLAUDE.md 必然导致文件膨胀和注意力稀释。`.claude/rules/` 提供了**路径作用域（path-scoped）** 机制：规则文件通过 YAML frontmatter 中的 `paths`/`globs` 字段绑定到特定文件模式，**只在 Claude 读取匹配文件时才加载**，从而把根上下文的常驻开销降到最低。

```yaml
---
globs: "src/main/java/**/service/**/*.java"
---
# Service 层规则
- @Transactional 的 rollbackFor 必须显式声明为 Exception.class
- 禁止在 service 方法中吞掉异常；必须记录日志或向上抛出
- 跨服务调用必须经过防腐层（ACL），不在 service 中直接使用外部 DTO
```

```yaml
---
globs: "src/main/java/**/controller/**/*.java"
---
# Controller 层规则
- 只返回 ResponseEntity<ApiResponse<T>>，不直接返回 Entity
- 禁止在 controller 中捕获业务异常；由 @RestControllerAdvice 统一处理
```

官方文档同时指出，**导入（`@path/to/import`）不减少上下文成本**，因为被导入文件与导入它的 CLAUDE.md 一起加载；真正减少常驻开销的是路径作用域规则。因此，大规模 Java 项目的合理形态是：**根 CLAUDE.md 保持精简（共享契约 + 索引），按层/按模块拆分到 `.claude/rules/`**。

#### 强制层：CLAUDE.md 管“引导”，Hooks 管“封死”

这是资深后端架构师需要与团队对齐的关键分工。CLAUDE.md 提供的是**概率性引导**——Claude 会尽量遵守，但不保证 100% 执行。对于绝对不能逾越的边界（禁止修改生产配置、禁止提交密钥、禁止跳过 ArchUnit 规则），应当使用 **Hooks** 在工具调用层面做确定性拦截。例如 PreToolUse Hook 可以在 Claude 尝试写入 `application-prod.properties` 之前直接拒绝操作，即使 CLAUDE.md 中已经写了相关规则。

一个实用分层判断：**“希望 Claude 自觉做到”的进 CLAUDE.md；“无论 Claude 怎么决定都必须拦住”的进 Hook**。

---

### 团队协作：把契约当成代码资产来治理

项目级 CLAUDE.md 随 Git 提交，团队共享同一份。从架构治理角度，建议建立三条纪律：

**第一，CLAUDE.md 变更走 Code Review。** 它和代码一样会影响所有使用 Claude Code 的成员的行为。一个错误的架构约束被写进根契约，会在每一次会话中被一致地执行——包括一致地犯错。

**第二，用 `/init` 生成起点，但不信任默认输出。** `/init` 会分析代码库并生成包含构建命令和发现约定的初始 CLAUDE.md；如果文件已存在，它会建议改进而非覆盖。自动生成的版本是“Claude 能自己推断出来的东西”的集合，架构师的价值在于**往里补充它推断不出来的隐性知识**，并删除冗余。

**第三，定期审计，清理冲突和过时指令。** 两条互相矛盾的指令并存时，Claude 可能任意选择其一。`/doctor prompt-audit` 可以扫描 CLAUDE.md、rules 等指令文件中的过时引用和冲突内容，输出修改建议而不自动改动文件。在模块重构、包结构迁移之后，这是必要的清理动作。

个人偏好不要混入项目契约：`CLAUDE.local.md` 自动被 `.gitignore` 忽略，适合放本地沙箱地址、个人回复风格等只对自己生效的内容。

---

### 需要警惕的反模式

| 反模式 | 表现 | 后果 | 修正 |
|---|---|---|---|
| **信息过载 / 单体文件** | 根 CLAUDE.md 数百行，从编码风格到部署流程面面俱到 | 尾部规则注意力衰减；真正关键的约束被噪声淹没 | 根文件压到 150 行以内，按领域拆分到 `.claude/rules/` |
| **写 AI 能自行推断的内容** | 罗列现有包结构、注解风格、框架版本 | 浪费上下文预算，关键契约反而被稀释 | 只写“读代码看不出来”的信息 |
| **模糊的“愿望式”指令** | “遵循 SOLID”“保持代码整洁”“注意性能” | Claude 无法转化为稳定行为 | 改写为可验证的具体指令：“service 不直接返回 Entity”“外部调用设 timeout” |
| **用 CLAUDE.md 承载硬性安全边界** | 只在 CLAUDE.md 写“禁止改 prod 配置” | 引导性上下文不保证拦截 | 同步加 PreToolUse Hook 做确定性阻断 |
| **导入越多越“完整”** | 用 `@` 把大量文件塞进根 CLAUDE.md | 导入文件与主文件一起加载，不节省上下文，反而加重负担 | 需要按需加载的内容用路径作用域规则，而非导入 |

---

### 总结：三层各司其职

CLAUDE.md 的架构价值不在于“写了多少知识”，而在于**把团队对 AI 生成代码的行为期望，收敛成一份可版本化、可审查、可分层加载的契约**。对 Java 后端架构师而言，最有效的投入顺序是：

1. **根 CLAUDE.md**：锁定跨模块的构建命令、架构红线、全局编码约定；
2. **`.claude/rules/`**：按层/按模块注入 Java/Spring 的特定约束，控制上下文常驻开销；
3. **Hooks**：把不可逾越的安全与合规边界下沉为确定性拦截。

三层各司其职，才能让 Claude Code 在规模化 Java 工程中稳定产出“像团队自己写的”代码。