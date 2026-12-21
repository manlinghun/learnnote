# ClaudeCode

## 1. Claude Code 常用命令详解

Claude Code 的命令体系分为三类：**斜杠命令**（会话内输入 `/` 触发）、**CLI 命令**（终端启动时使用）、**键盘快捷键**（会话中直接按键）。以下按使用频率和功能分类整理。


### 1.1. 一、斜杠命令（会话内使用）

输入 `/` 即可弹出命令菜单，边输入边筛选。

#### 1.1.1. 项目初始化与记忆

| 命令 | 作用 | 关键说明 |
|---|---|---|
| `/init` | 生成项目记忆文件 `CLAUDE.md` | Claude 每次会话自动读取，写清技术栈、代码风格、约束后，可消除大部分重复的上下文解释 |
| `/memory` | 查看/编辑 `CLAUDE.md` | 不退出会话即可增补编码规范或项目上下文 |
| `/add-dir <path>` | 将额外目录纳入当前会话的文件访问范围 | 支持 `Tab` 补全路径；网络路径通常不支持 |


#### 1.1.2. 上下文管理（高频）

| 命令 | 作用 | 使用场景 |
|---|---|---|
| `/context` | 可视化上下文窗口占用 | 加 `all` 展开详情；建议 **70–80%** 时主动干预 |
| `/compact` | 压缩对话历史为摘要，释放上下文空间 | 可附加保留指令，如 `/compact 保留错误处理模式`；适合**继续同一任务**时使用 |
| `/clear` | 清空对话历史，开始全新会话 | 项目记忆（`CLAUDE.md`）保留；适合**切换任务**时使用，别名 `/reset`、`/new` |

`/compact` 与 `/clear` 的选择逻辑：仍在同一任务上、只是上下文过重 → `/compact`；任务已经完成、要换方向 → `/clear`。


#### 1.1.3. 会话控制与恢复

| 命令 | 作用 | 说明 |
|---|---|---|
| `/resume` | 恢复之前的会话 | 弹出会话选择器，也可 `/resume <名称>` 直接指定；别名 `/continue` |
| `/branch` / `/fork` | 从当前对话分出新分支 | 两个命令作用相同，适合探索替代方案而不影响主线 |
| `/rewind` | 将代码和对话回退到检查点 | Claude 在每次执行前自动保存检查点，相当于对话 + 代码的“撤销” |
| `/recap` | 生成当前会话的一句话摘要 | 离开后回来，快速回忆进度 |
| `/export` | 导出当前对话为文本文件 | 也可复制到剪贴板；`/export 文件名.txt` 直接保存 |
| `/exit` | 退出会话 | 别名 `/quit`；有后台任务时会询问是否一并关闭 |


#### 1.1.4. 模型、成本与诊断

| 命令 | 作用 | 要点 |
|---|---|---|
| `/model [模型]` | 切换模型 | 可选 `sonnet` / `opus` / `haiku`；不传参数打开交互选择器 |
| `/cost` | 查看当前会话 Token 消耗与费用 | 长时间开发中定期检查，避免费用失控 |
| `/usage` | 查看套餐用量限额与速率限制状态 | 与 `/cost` 互补：`/cost` 看花费，`/usage` 看配额 |
| `/doctor` | 诊断安装与配置问题，可尝试修复 | 环境异常时的首选排查命令 |
| `/status` | 显示账户、模型、工作目录、版本 | 快速确认当前会话的基本状态 |
| `/help` | 显示当前版本所有可用命令 | 版本迭代后，`/help` 始终是权威来源 |


#### 1.1.5. 代码审查与变更查看

| 命令 | 作用 | 说明 |
|---|---|---|
| `/diff` | 查看未提交变更与逐轮 diff | 提交前审查 Claude 改动；`/diff src/auth.ts` 可限定文件 |
| `/code-review` | 审查当前 diff 的正确性问题 | 加 `--fix` 应用修复；传 PR 号（如 `/code-review high 1234`）审查 PR |
| `/security-review` | 检查 diff 中的安全漏洞 | 敏感代码提交前的补充检查 |
| `/review` | `/code-review` 的别名 | 旧习惯可用 |


#### 1.1.6. 配置、权限与扩展

| 命令 | 作用 | 说明 |
|---|---|---|
| `/config` | 打开交互式配置面板 | 别名 `/settings`；也可 `/config key=val` 快捷设置 |
| `/permissions` | 管理工具审批规则 | 控制哪些操作无需确认即可执行 |
| `/mcp` | 管理 MCP 服务器连接与认证 | 接入 GitHub、Jira、数据库等外部系统 |
| `/agents` | 列出、创建或编辑 subagents | 子代理用于在独立上下文中处理聚焦任务 |
| `/plan` | 直接进入 Plan Mode（只读规划） | 大型改动前先让 Claude 出方案，不实际修改文件 |


#### 1.1.7. 实用小工具

| 命令 | 作用 |
|---|---|
| `/btw` | 插入一个**不加入对话历史**的附带问题，不污染上下文 |
| `/copy` | 复制最近一条回复；`/copy 2` 复制倒数第二条；有代码块时弹出选择器 |
| `/tasks` | 列出当前会话的后台工作，包括已完成的 subagents |


### 1.2. 二、CLI 命令（终端中使用）

| 命令 | 作用 | 示例 |
|---|---|---|
| `claude` | 启动交互式会话 | `claude` |
| `claude "query"` | 带初始提示词启动 | `claude "explain this project"` |
| `claude -p "query"` | 一次性查询后退出（SDK 模式） | `claude -p "explain this function"` |
| `cat file \| claude -p "query"` | 处理管道输入 | `cat logs.txt \| claude -p "explain"` |
| `claude -c` | 继续当前目录最近的会话 | `claude -c` |
| `claude -r "<session>" "query"` | 按名称或 ID 恢复会话 | `claude -r "auth-refactor" "Finish this PR"` |
| `claude update` | 更新到最新版本 | `claude update` |
| `claude auth login` | 登录 Anthropic 账户 | `--console` 用 API 计费，`--sso` 强制 SSO |
| `claude auth status` | 查看登录状态 | 默认 JSON；`--text` 输出可读格式 |

以上 CLI 命令的完整参数和更多子命令（如 `agents`、`daemon` 等）可参见官方 CLI 参考。


### 1.3. 三、键盘快捷键

| 快捷键 | 作用 |
|---|---|
| `Shift + Tab` | 循环切换权限模式：`default` → `acceptEdits` → `plan`（如启用则包含 `bypassPermissions` / `auto`） |
| `Esc` | 中断 Claude 当前回复，重新获得输入控制 |
| `Esc Esc` | 打开 rewind / 检查点菜单，回退到之前节点 |
| `Ctrl + C` | 取消当前输入；空提示下退出 |
| `Ctrl + R` | 反向模糊搜索历史提示词 |
| `Ctrl + O` | 展开为详细完整记录视图 |
| `↑` / `↓` | 浏览历史输入（按目录独立保存） |
| `@ + 路径` | 在提示词中引用文件或目录 |
| `?` | 显示当前终端 / IDE 下可用的快捷键列表（因环境略有差异） |

快捷键可能因终端和 IDE 不同而略有变化，会话内按 `?` 获取当前环境的准确清单。


### 1.4. 补充：命令使用规则

- 斜杠命令**仅在消息开头**被识别，命令名后的文本作为参数。
- 可以在一条消息开头串联多个 skill，最多 **6 个**，如 `/skill-a /skill-b do XYZ`。
- 如果 Claude 正在回复时发送命令，大多数命令会**排队**到当前轮次结束后执行；`/status`、`/tasks`、`/usage` 等会**立即执行**而不打断回复。




## 2. CLaude.md

### 2.1. CLAUDE.md 的定位与核心作用

`CLAUDE.md` 是 Claude Code 的项目级“长期记忆”文件。Claude Code 每次会话都从零开始，不会自动记住上一次对话的细节；而 `CLAUDE.md` 会在会话启动时被自动读取，作为上下文注入。它本质上是一份**写给 AI 的项目说明书**：告诉 Claude 这个项目是什么、如何组织、遵循什么规范、哪些操作有风险、完成任务时应遵循什么流程。

`CLAUDE.md` 最容易踩的坑，是把它当成“项目文档”来写。它真正的定位是**你与 AI 编码代理之间的行为契约**——界定 Claude 在这个代码库里“应该怎么做”，而非向人类解释“这个项目是什么”。

| 维度 | README | CLAUDE.md |
|---|---|---|
| 读者 | 人类（新人、外部使用者） | AI Agent（Claude Code） |
| 目的 | 解释项目是什么、怎么用 | 约束 AI 在这个代码库里**怎么做** |
| 行文 | 宏观、解释性、包容模糊 | 微观、指令性、可立即执行/校验 |
| 内容边界 | 架构背景、设计决策、业务说明 | 构建命令、编码红线、禁止事项、AI 猜不到的隐性约定 |

一个简洁判据：**如果一条信息 Claude 通过读代码就能推断出来，就不应该写进 CLAUDE.md**。包结构、类名、现有注解风格，Claude 自己会看；它看不出来的是“为什么 `@Transactional` 只能在 service 层特定方法上开”“为什么本地必须用 `-Pdev` profile 启动”“为什么某个看起来冗余的接口不能被删除”。

Anthropic 官方给出的触发清单很务实：Claude 第二次犯同样错误、Code Review 抓到 Claude 本应知道的代码库知识、你上一次和这一次会话输入了同样的纠正、一个新队友需要同样上下文才能上手。这四条本质都是“**重复解释的消除**”——CLAUDE.md 的价值在于把重复解释前置为一次性契约。

#### 2.1.1. 提供持久项目上下文

技术栈、目录结构、架构决策、构建与测试命令等信息只需写一次，后续会话自动生效，避免反复解释。Claude 可以从第一句话开始就处于“了解项目”的状态。

#### 2.1.2. 统一团队规范

将 `CLAUDE.md` 提交到代码仓库后，团队所有成员使用 Claude Code 时都会遵循相同的编码约定、测试要求和协作流程。新人上手时也能获得一致的上下文。

#### 2.1.3. 引导标准工作流

可以规定 Claude 处理任务时的标准流程，例如“先调研、再计划、后编码”，减少未经理解就直接改代码的情况。

#### 2.1.4. 固化“踩坑经验”

把非直觉的注意事项写入文件，例如某个模块不能直接改、某类文件由代码生成、某个测试需要先启动本地依赖等，能显著降低 Claude 犯低级错误的概率。

#### 2.1.5. 与自动记忆互补

Claude Code 也能从你的更正和偏好中学习，但 `CLAUDE.md` 由你显式编写，更适合传递**稳定、明确、需要团队共享**的指令。需要注意：`CLAUDE.md` 是上下文引导，不是强制拦截；必须严格执行的规则应结合 Hooks 等机制实现硬性约束。

### 2.2. CLAUDE.md 的加载层级与优先级

Claude Code 支持多层级 `CLAUDE.md`，会按照从广泛到具体的顺序加载，共同构成完整上下文。

| 层级 | 典型位置 | 加载时机 | 主要用途 |
|---|---|---|---|
| 企业/组织级 | 系统管理目录，如 `/etc/claude-code/CLAUDE.md` | 启动时 | 全组织统一的合规、安全或工具使用规范 |
| 用户级 | `~/.claude/CLAUDE.md` | 启动时 | 个人全局偏好，在所有项目中生效 |
| 项目级 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 启动时 | 最常用，存放团队共享的项目规范与架构信息 |
| 子目录级 | 任意子目录下的 `CLAUDE.md` | 按需加载，当 Claude 读取该目录文件时 | 为 Monorepo 或大型项目中的特定模块提供专属规则 |
| 本地个人级 | `./CLAUDE.local.md` | 启动时 | 个人本地配置，通常加入 `.gitignore`，不提交到仓库 |

对于大型项目，推荐采用**分层策略**：根目录的 `CLAUDE.md` 只写全局性、跨模块的通用规则；各子目录的 `CLAUDE.md` 专注该模块特有的信息。这样可以实现上下文的精准加载，避免无关信息干扰。关键行为是**沿目录树递归收集**：当 Claude 在 `backend/` 下工作时，`backend/CLAUDE.md` 与根目录 `CLAUDE.md` 会同时加载并拼接。如果两者存在**矛盾**，Claude 倾向于听取离当前工作目录更近的那一份；如果只是**不同而非矛盾**，则合并生效。对 Java 多模块项目而言，这意味着可以在根目录锁定全局约束，在 `order-service/CLAUDE.md` 中补充该服务的特定事务语义或消息队列约定，而不必把所有细节塞进一个巨型根文件。


### 2.3. 编写 CLAUDE.md 的核心原则

`CLAUDE.md` 不是配置文件，Claude 将其视为**上下文（context）而非强制配置（enforced configuration）**。这意味着它对行为有引导作用，但没有硬性拦截能力；真正要“封死”一条路径，需要用 PreToolUse Hook。理解这一点，是写出可靠`CLAUDE.md` 的前提。

#### 2.3.1. 控制篇幅，保持精简

Claude 在一次会话中能可靠遵循的指令数量有限。建议单个 `CLAUDE.md` 控制在 **200 行以内**，理想情况下在 **80 行左右**。篇幅越长，关键规则越容易被稀释。与其写一份大而全的文档，不如把规则拆到子目录或 `.claude/rules/` 中按需加载。原因不是硬性限制，而是注意力衰减：文件开头规则获得接近完整的注意力权重，越靠后的规则权重越低，在数百行的文件中尾部规则可能只剩约 30% 的有效影响力。一篇 482 行的 CLAUDE.md，真正被稳定执行的可能只是前几十行；真正需要的“AI 猜不到的约定”反而被信息噪声淹没。

#### 2.3.2. 只写 Claude “猜不到”的信息

`CLAUDE.md` 应聚焦于**无法从代码本身直接推断**的内容，例如：

- 项目为什么采用某种架构决策；
- 非标准的目录结构约定；
- 构建、测试、部署的准确命令；
- 某些模块的边界和禁止跨层调用的规则；
- 已知的坑、临时绕过方案及其原因。

显而易见的代码逻辑、通用编程常识不需要写入。

#### 2.3.3. 使用具体、可验证的正面指令

模糊指令效果很差。应把“正确格式化代码”替换为“使用 2 空格缩进”“提交前运行 `pnpm test`”这样具体、可验证的规则。同时多用“请执行 X”的正面表述，少用“不要做 Y”的否定指令，因为正面指令更容易被准确遵循。

#### 2.3.4. 区分长期规则与临时任务

`CLAUDE.md` 是存放**稳定、长期项目约定**的地方，例如命名规范、测试框架、代码风格、架构边界。一次性的任务目标应写在会话提示词中，不要混入长期记忆。否则 `CLAUDE.md` 会不断膨胀，逐渐失去指导价值。

#### 2.3.5. 把 CLAUDE.md 当作“活的文档”维护

当你发现 Claude 第二次犯同样的错误，或者你在不同会话中重复输入相同的更正时，就应该把这些经验补充进去。你也可以直接要求 Claude “记住”某条规则，让它将规则追加到合适的 `CLAUDE.md` 文件中。定期清理过时规则同样重要。

### 2.4. 代码开发中的使用技巧

#### 2.4.1. 技巧一：用 `/init` 生成初稿，再人工精炼

在项目根目录运行 `/init`，Claude 会分析代码库并生成一份初始 `CLAUDE.md`。这份初稿通常包含项目概览、技术栈、常用命令等基础信息。建议把它当作起点，删除冗余内容，补充 Claude 无法自动推断的架构决策和团队约定。

#### 2.4.2. 技巧二：把构建、测试、检查命令写清楚

这是 `CLAUDE.md` 中收益最高的内容之一。明确写出：

```text
常用命令：
- 安装依赖：pnpm install
- 开发服务：pnpm dev
- 单元测试：pnpm test
- 类型检查：pnpm typecheck
- 代码检查：pnpm lint
- 提交前必须运行：pnpm lint && pnpm typecheck && pnpm test
```

这样 Claude 在修改代码后能主动运行正确的验证命令，而不是猜测或跳过验证。

#### 2.4.3. 技巧三：用 `@` 导入复用已有文档

如果项目已有 `AGENTS.md`、`CONTRIBUTING.md` 或其他 AI 工具使用的说明文件，可以在 `CLAUDE.md` 中通过 `@` 导入：

```text
@AGENTS.md
@docs/architecture.md
```

这样可以实现一份内容多处复用，避免维护多份重复文档。

#### 2.4.4. 技巧四：用 `.claude/rules/` 做模块化规则管理

当规则较多时，可以创建 `.claude/rules/` 目录，按主题拆分为多个文件，例如：

```text
.claude/rules/
├── testing.md
├── api-design.md
├── frontend-style.md
└── database.md
```

更强大的是，可以在规则文件中使用 YAML frontmatter 的 `paths` 字段，让规则**仅在 Claude 操作匹配路径的文件时才加载**：

```markdown
---
paths:
  - "src/api/**/*.ts"
---
API 开发规则：
- 所有路由必须使用 zod 做输入校验。
- 错误响应统一使用 `ApiError` 类型。
```

这样可以显著减少无关上下文干扰。

#### 2.4.5. 技巧五：在 CLAUDE.md 中定义标准工作流

为防止 Claude 在未充分理解的情况下直接修改代码，可以设定标准流程。例如：

```text
工作流：
1. 修改代码前，先阅读相关文件和测试。
2. 涉及架构变更时，先给出简要计划并等待确认。
3. 修改后必须运行相关测试和类型检查。
4. 如果测试失败，先分析原因，不要直接删除或跳过测试。
```

这类流程性指令对减少返工非常有效。

#### 2.4.6. 技巧六：记录自定义工具与 MCP 服务器的用法

如果团队使用特定部署脚本，或接入了 MCP 服务器（如 GitHub、Jira、Slack、数据库），可以在 `CLAUDE.md` 中说明用途、调用方式和限制。例如：

```text
外部工具：
- Slack MCP 仅用于向 #dev-notifications 发送部署通知，每小时不超过 10 条。
- 不要使用生产数据库 MCP 执行写操作。
```

这能帮助 Claude 正确使用外部能力，避免误操作。

#### 2.4.7. 技巧七：区分“建议”与“强制”

`CLAUDE.md` 适合表达“建议”和“上下文引导”，但不应被当作强制安全边界。如果某些操作必须被禁止，例如“禁止修改 `migrations/` 目录”“禁止执行 `git push --force`”，应使用 **PreToolUse Hooks** 做硬性拦截。推荐的做法是：

- `CLAUDE.md` 负责说明规则和原因；
- Hooks 负责在工具调用层面强制执行。

二者结合才能构建可靠的防线。

#### 2.4.8. 技巧八：让 Claude 审查并优化 CLAUDE.md

可以定期要求 Claude 审查 `CLAUDE.md` 本身，例如：

> 请根据我们最近的协作历史，指出这份 `CLAUDE.md` 中哪些规则已经过时、哪些存在歧义、哪些内容可以合并或删除。

利用 AI 来优化给 AI 的指令，是一种高效的迭代方式。

#### 2.4.9. 技巧九：为 Monorepo 设计分层规则

在 Monorepo 中，根级 `CLAUDE.md` 写全局约定，例如包管理器、提交规范、CI 要求；各子包目录下的 `CLAUDE.md` 写该包特有的技术栈、测试方式和边界规则。这样 Claude 在处理某个包时，只会加载与该包相关的规则，减少上下文浪费。

#### 2.4.10. 技巧十：把“已知坑”写进去

项目中的非直觉问题最适合写入 `CLAUDE.md`，例如：

- 某个测试需要先启动本地 Redis；
- 某个旧模块不能直接重构，因为仍有外部系统依赖；
- 某个环境变量在 CI 中必须手动设置；
- 某类文件由代码生成，不应手工修改。

这些信息能显著降低 Claude 犯低级错误的概率。

### 2.5. Java 后端的分层编写策略

Java/Spring 生态的约定密度高，AI 容易“合理但错误”地套用通用模式。CLAUDE.md 的编写应当围绕**打破通用默认、注入项目特有的架构约束**来展开。

#### 2.5.1. 根目录 CLAUDE.md：只放“全局性、跨模块”的契约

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

#### 2.5.2. `.claude/rules/`：路径作用域，解决“根文件膨胀”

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

#### 2.5.3. 强制层：CLAUDE.md 管“引导”，Hooks 管“封死”

这是资深后端架构师需要与团队对齐的关键分工。CLAUDE.md 提供的是**概率性引导**——Claude 会尽量遵守，但不保证 100% 执行。对于绝对不能逾越的边界（禁止修改生产配置、禁止提交密钥、禁止跳过 ArchUnit 规则），应当使用 **Hooks** 在工具调用层面做确定性拦截。例如 PreToolUse Hook 可以在 Claude 尝试写入 `application-prod.properties` 之前直接拒绝操作，即使 CLAUDE.md 中已经写了相关规则。

一个实用分层判断：**“希望 Claude 自觉做到”的进 CLAUDE.md；“无论 Claude 怎么决定都必须拦住”的进 Hook**。

#### 2.5.4. 团队协作：把契约当成代码资产来治理

项目级 CLAUDE.md 随 Git 提交，团队共享同一份。从架构治理角度，建议建立三条纪律：

**第一，CLAUDE.md 变更走 Code Review。** 它和代码一样会影响所有使用 Claude Code 的成员的行为。一个错误的架构约束被写进根契约，会在每一次会话中被一致地执行——包括一致地犯错。

**第二，用 `/init` 生成起点，但不信任默认输出。** `/init` 会分析代码库并生成包含构建命令和发现约定的初始 CLAUDE.md；如果文件已存在，它会建议改进而非覆盖。自动生成的版本是“Claude 能自己推断出来的东西”的集合，架构师的价值在于**往里补充它推断不出来的隐性知识**，并删除冗余。

**第三，定期审计，清理冲突和过时指令。** 两条互相矛盾的指令并存时，Claude 可能任意选择其一。`/doctor prompt-audit` 可以扫描 CLAUDE.md、rules 等指令文件中的过时引用和冲突内容，输出修改建议而不自动改动文件。在模块重构、包结构迁移之后，这是必要的清理动作。

个人偏好不要混入项目契约：`CLAUDE.local.md` 自动被 `.gitignore` 忽略，适合放本地沙箱地址、个人回复风格等只对自己生效的内容。

### 2.6. 总结

`CLAUDE.md` 是释放 Claude Code 能力的基础设施。它的价值不在于篇幅，而在于**精准**：用最简洁的语言传递 Claude 无法从代码中自行领悟的关键信息。推荐从 `/init` 生成初稿开始，围绕“常用命令、架构边界、编码规范、工作流、已知坑”持续迭代；在大型项目中善用子目录 `CLAUDE.md` 和 `.claude/rules/` 的按路径加载机制；对必须强制的规则，再配合 Hooks 形成“引导 + 强制”的双层保障。这样，Claude Code 才能成为一个真正理解项目、遵循规范、减少返工的高效开发伙伴。


## 3. SKILL


### 3.1. 什么是 SKILL

SKILL 是 Claude Code 的模块化能力扩展机制。一个 Skill 本质上是一个包含 `SKILL.md` 文件的文件夹，Claude 在任务需要时自动加载，或由你通过 `/skill-name` 显式调用。Skill 可以封装重复性指令、多步骤工作流、领域知识，乃至可执行脚本。

Skill 与 CLAUDE.md 的关键区别在于**加载时机**：CLAUDE.md 的内容每个会话都会进入上下文，而 Skill 的正文只在被触发时才加载，因此可以容纳较长的参考资料而不产生常驻 Token 成本。

Skill 适合的场景很明确：当你反复把同一套检查清单、操作步骤或规范粘贴进对话时，就应该把它固化成一个 Skill。

### 3.2. SKILL 的目录结构与存储位置

一个典型的 Skill 目录如下：

```
my-skill/
├── SKILL.md          # 必需，核心入口
├── scripts/          # 可选，可执行脚本
├── references/       # 可选，参考文档
└── assets/           # 可选，模板与资源
```

`SKILL.md` 文件名**必须全大写**，不能写成 `skill.md` 或 `Skill.md`。

Skill 的存放位置决定了它的生效范围：

| 位置 | 路径 | 适用范围 |
| :--- | :--- | :--- |
| **个人级** | `~/.claude/skills/<name>/SKILL.md` | 当前用户的所有项目 |
| **项目级** | `.claude/skills/<name>/SKILL.md` | 当前项目，可提交 Git 供团队共享 |
| **插件级** | `<plugin>/skills/<name>/SKILL.md` | 插件启用处 |

同名 Skill 的优先级为：企业级 > 个人级 > 项目级；插件 Skill 使用 `plugin-name:skill-name` 命名空间，不会与其他层级冲突。`.claude/commands/` 下的旧文件仍然有效，自定义命令已合并到 Skill 体系中。

### 3.3. SKILL.md 的结构：YAML Frontmatter + Markdown Body

每个 `SKILL.md` 由两部分组成：顶部的 YAML frontmatter（`---` 包裹），和其后的 Markdown 正文。

#### 3.3.1. Frontmatter 必填字段与可选字段总表

**必填字段**只有两个：

| 字段 | 约束 | 作用 |
| :--- | :--- | :--- |
| `name` | 小写字母、数字、连字符，≤64 字符；不能含 `anthropic`/`claude` 保留词 | 决定 `/slash-command` 的名称 |
| `description` | ≤1024 字符，非空 | Claude 据此判断**何时自动加载** |

`description` 是整个 Skill 中最关键的字段——Claude 靠它匹配你的请求。它必须同时说明**做什么**和**什么时候用**。对比下面两种写法：

```yaml
# 效果差：Claude 无法判断触发时机
description: 代码审查工具

# 效果好：功能 + 时机都明确
description: 审查代码变更的质量、安全性和测试覆盖。当用户说“review”“检查这个 PR”“看看我的 diff”时使用。
```

除 `name` 与 `description` 外，其余字段**全部可选**。其中一部分来自跨平台的 Agent Skills 标准（如 `license`、`compatibility`、`metadata`、`allowed-tools`），另一部分则是 Claude Code 平台独有的扩展。完整字段如下：

| 字段 | 类型 | 核心用途 | 引入层 |
| :--- | :--- | :--- | :--- |
| `when_to_use` | string | 补充触发短语，拼接到 `description` 后 | Claude Code |
| `argument-hint` | string | `/` 自动补全时显示参数提示 | Claude Code |
| `arguments` | string / list | 声明命名位置参数，配合 `$name` 使用 | Claude Code |
| `disable-model-invocation` | boolean | 禁止 Claude 自动触发，仅用户手动 `/name` | Claude Code |
| `user-invocable` | boolean | 从 `/` 菜单隐藏，仅允许 Claude 自动加载 | Claude Code |
| `allowed-tools` | string / list | Skill 激活期间**免权限提示**可用的工具 | 标准 + 扩展 |
| `disallowed-tools` | string / list | Skill 激活期间**禁用**的工具 | Claude Code |
| `model` | string | 覆盖执行该 Skill 时使用的模型 | Claude Code |
| `effort` | string | 覆盖推理努力等级 | Claude Code |
| `context` | string | 设为 `fork` 时在隔离子代理中运行 | Claude Code |
| `agent` | string | 配合 `context: fork`，指定子代理类型 | Claude Code |
| `paths` | string / list | 用 glob 限制自动激活的文件范围 | Claude Code |
| `shell` | string | 内联命令使用 `bash` 或 `powershell` | Claude Code |
| `hooks` | object | Skill 生命周期内生效的 hooks | Claude Code |
| `license` | string | 许可协议（标准字段，Claude Code 不解析） | Agent Skills 标准 |
| `compatibility` | string | 环境兼容性说明（标准字段，Claude Code 不解析） | Agent Skills 标准 |
| `metadata` | object | 自由键值对，供外部工具读取 | Agent Skills 标准 |

#### 3.3.2. 可选字段详解与实战 Demo

下面按**实际使用场景**分组解释这些字段，最后用一个完整的 Skill 把主要字段串起来。

##### 3.3.2.1. 一、触发与调用控制

这类字段决定**谁可以调用 Skill、在什么条件下调用**。

`when_to_use` 是对 `description` 的补充，用于放置触发短语或示例请求。`description` 建议精炼说明“做什么 + 何时用”，而 `when_to_use` 可以容纳更多口语化的触发表达，两者在列表展示时**合计截断到 1,536 字符**，因此关键触发词应靠前。

`disable-model-invocation` 设为 `true` 时，Claude **不会自动加载**该 Skill，用户也不能通过 `/name` 之外的途径间接触发；它同时会阻止该 Skill 被预加载到子代理中。典型场景是部署、发布、批量删除等**副作用明确、时机敏感**的操作。

`user-invocable` 设为 `false` 时效果相反：Skill **从 `/` 菜单隐藏**，用户不能手动输入 `/name` 调用，但 Claude 仍可自动加载。适合“背景知识型”Skill——你希望 Claude 在相关任务中自动使用，但不希望它成为用户需要记住的命令。

`paths` 用 glob 模式**限制自动激活的文件范围**。例如只希望在修改 `src/api/**` 下的文件时才自动触发某个 API 规范 Skill，就可以设置 `paths: "src/api/**/*.ts"`。这避免了 Claude 在无关文件上加载无关 Skill。

`argument-hint` 和 `arguments` 配合使用，服务于**带参数的 Skill**。`argument-hint` 是纯展示字段，在 `/` 自动补全时提示用户应传什么参数，如 `"[issue-number]"`；`arguments` 则声明命名参数，使正文中的 `$issue`、`$pr_number` 等变量可以被替换。

##### 3.3.2.2. 二、工具权限控制

`allowed-tools` 让 Claude 在该 Skill 的**当前 turn 内免权限提示**使用指定工具。它**不限制**工具的可用性——未列出的工具仍然可用，只是走正常的权限流程；它只是把常用工具“预授权”，减少交互摩擦。支持空格分隔字符串或 YAML 列表，也支持带过滤的通配写法，如 `Bash(git *)`。

`disallowed-tools` 是反向控制：Skill 激活期间**从 Claude 的工具池中移除**指定工具。适合后台循环或自主型 Skill，例如一个不需要与用户交互的后台任务可以禁用 `AskUserQuestion`，防止 Claude 停下来等待用户输入。

需要注意：声明 `allowed-tools` 或 `hooks` 的 Skill 在**首次使用前会触发用户审批**，运行时将其视为权限提升请求。

##### 3.3.2.3. 三、执行环境与模型控制

`model` 覆盖执行该 Skill 时使用的模型。可接受别名（`haiku`、`sonnet`、`opus`）、完整模型 ID，或 `inherit`（默认，沿用主对话模型）。适合把轻量级查找类 Skill 固定到 `haiku`，把深度分析类 Skill 固定到 `sonnet` 或 `opus`，从而在不影响主对话的前提下控制成本与能力。

`effort` 覆盖推理努力等级，可选 `low` / `medium` / `high` / `xhigh` / `max`，具体可用等级取决于模型。缺省时继承会话当前等级。简单格式化类 Skill 可以设 `low`，复杂审查或研究类 Skill 可以设 `high`。

`context: fork` 让 Skill 在**隔离子代理**中运行，Skill 正文成为子代理的任务提示，子代理拥有独立上下文，结束后只返回结果摘要。`agent` 进一步指定子代理类型：`Explore`（只读、适合快速搜索）、`Plan`（只读、适合规划前调研）、`general-purpose`（全工具、适合复杂多步任务），或 `.claude/agents/` 下的自定义代理名。

`shell` 决定内联 `` !`command` `` 动态注入命令使用哪种 shell，默认 `bash`，Windows 环境可设为 `powershell`。

##### 3.3.2.4. 四、生命周期与标准字段

`hooks` 允许为 Skill 定义**作用域限于该 Skill 生命周期**的 hooks，格式与 `.claude/settings.json` 中的 hooks 一致，支持 `command`、`http`、`prompt`、`agent` 四种类型，退出时自动清理。典型用法是在每次 `Bash` 调用前执行安全检查脚本。

`license`、`compatibility`、`metadata` 是 Agent Skills 标准字段。Claude Code **接受但不主动解析**它们；它们的主要用途是跨平台分发或供外部工具链读取。例如 `metadata` 可以用来存 `version`、`owner` 等自定义信息，Claude Code 不会对其内容做任何动作，但你的 CI 或内部工具可以从 `SKILL.md` 中读取。

##### 3.3.2.5. 实战 Demo：一个带自动激活限制、工具预授权、子代理隔离和参数处理的审查 Skill

下面这个 `review-pr` Skill 同时使用了 `argument-hint`、`arguments`、`allowed-tools`、`context: fork`、`agent`、`model`、`effort` 和 `paths`，覆盖了日常最常用的一批可选字段：

```yaml
---
name: review-pr
description: 审查 GitHub PR 的代码变更，检查正确性、安全性和测试覆盖。
when_to_use: 用户说“review 这个 PR”“看看 #123”“帮我审查一下变更”时使用。
argument-hint: "[pr-number]"
arguments: "pr_number"
allowed-tools: "Bash(gh pr *) Read Grep Glob"
context: fork
agent: general-purpose
model: sonnet
effort: high
paths: "src/**/*.ts"
---

审查 PR #$pr_number 的代码变更。

## PR 上下文
!`gh pr view $pr_number --json title,body,files`

## 变更内容
!`gh pr diff $pr_number`

## 审查要求
1. 逐文件检查正确性和潜在回归；
2. 标记安全风险（注入、越权、敏感信息泄露）；
3. 确认新增逻辑是否有对应测试；
4. 按严重程度输出问题列表，附带文件路径和行号。
```

**这个 demo 中各字段的作用如下：**

- `when_to_use` 补充了“review 这个 PR”“看看 #123”等口语触发短语，降低自动触发漏判概率；
- `argument-hint: "[pr-number]"` 让用户在输入 `/review-pr` 时看到需要传 PR 编号；
- `arguments: "pr_number"` 声明命名参数，正文中的 `$pr_number` 会被用户传入的值替换；
- `allowed-tools: "Bash(gh pr *) Read Grep Glob"` 预授权 `gh pr` 系列命令和只读工具，审查过程中不会频繁弹出权限提示；
- `context: fork` + `agent: general-purpose` 让审查在隔离子代理中执行，PR diff 和大量文件读取不会污染主对话上下文；
- `model: sonnet` 和 `effort: high` 为审查任务指定了比日常对话更强的模型和更高的推理投入；
- `paths: "src/**/*.ts"` 把自动激活限制在 TypeScript 源文件相关的工作中，避免在文档或配置变更时误触发。

**一个使用注意**：`context: fork` 配合纯参考型正文时可能产生空输出——子代理需要的是**可执行的任务**，而不是“读一读这些资料”。上面的 demo 之所以适合 `fork`，正是因为正文写成了明确的审查步骤，子代理有可执行的动作。

#### 3.3.3. Markdown Body

正文是 Claude 在 Skill 被触发后遵循的指令。核心原则是**简洁**：官方建议正文控制在 **500 行以内**，超过时把细节拆分到 `references/` 等支持文件中。

正文只写“能把 Claude 拉出默认行为”的信息。如果 Claude 在没有任何指令时本来就会做某件事，就不必在 Skill 里重复。

### 3.4. 渐进式披露：为什么装很多 Skill 也不爆 Token

Skill 的核心设计是**渐进式披露（Progressive Disclosure）**，内容分三层按需加载：

| 层级 | 内容 | 加载时机 | Token 成本 |
| :--- | :--- | :--- | :--- |
| **第一层** | frontmatter 中的 `name` + `description` | 会话启动时**始终加载** | 约 100 tokens/Skill |
| **第二层** | `SKILL.md` 正文 | Skill 被触发时 | 通常 < 5K tokens |
| **第三层** | `scripts/`、`references/`、`assets/` | 被正文引用时才读取 | 读取前不占 Token |

这意味着你可以安装几十个 Skill，平时只付出每个约 100 tokens 的元数据成本。只有当任务真正命中某个 Skill 的 `description` 时，它的正文才会进入上下文。脚本更是特殊：Claude 执行脚本时，脚本代码本身**不进入上下文**，只有输出结果消耗 Token。

### 3.5. 创建你的第一个 Skill：5 分钟上手

下面创建一个 `summarize-changes` Skill，用于总结未提交的 git 变更并标记风险。

#### 3.5.1. 第 1 步：创建目录

```bash
mkdir -p ~/.claude/skills/summarize-changes
```

#### 3.5.2. 第 2 步：编写 SKILL.md

```markdown
---
description: 总结未提交的 git 变更并标记风险。当用户询问“改了什么”、需要 commit message，或要求 review diff 时使用。
---

## 当前变更

!`git diff HEAD`

## 指令

用 2—3 个要点总结上述变更，然后列出你注意到的风险，
例如缺少错误处理、硬编码值、需要更新的测试。
如果 diff 为空，说明没有未提交的变更。
```

这里的 `` !`git diff HEAD` `` 是**动态上下文注入**：Claude Code 在将 Skill 正文交给 Claude 之前，会先执行该命令并用输出替换这一行，使指令到达时已经携带了真实的 diff。

#### 3.5.3. 第 3 步：测试

在任意 git 项目中做一个小修改，然后启动 Claude Code，用两种方式测试：

- **自动触发**：问“我改了什么？”，Claude 应根据 `description` 匹配并加载 Skill；
- **手动调用**：输入 `/summarize-changes`。

### 3.6. 调用控制：让 Claude 自动用，还是只允许你手动用

默认情况下，Skill 既可被 Claude 自动触发，也可被用户通过 `/name` 调用。你可以通过 frontmatter 精确控制（字段的完整语义与更多触发控制字段见 3.2 节）：

**只允许手动调用**——适合部署、发布等不希望 Claude 自行决定的“任务型” Skill：

```yaml
---
name: deploy
description: 将应用部署到生产环境
disable-model-invocation: true
---
```

设置后，Claude 不会自动加载它，且它的 `description` 也不会进入 Claude 的上下文，只能由你显式输入 `/deploy` 触发。

**只允许 Claude 自动调用**——不需要用户手动输入命令的参考型知识：

```yaml
---
name: api-conventions
description: 本代码库的 API 设计规范。编写或修改 API 端点时使用。
---
```

Claude 会在相关任务中自行加载，不需要你记住命令名。若希望这类 Skill 完全不出现在 `/` 菜单中，可配合 `user-invocable: false`。

### 3.7. 进阶：子代理执行与动态上下文

#### 3.7.1. 在隔离子代理中运行 Skill

对于耗时长、输出量大，或会污染主对话上下文的任务，可以在 frontmatter 中加入：

```yaml
---
name: review-pr
description: 审查指定 PR 的代码变更
context: fork
agent: code-reviewer
---
```

`context: fork` 会让 Skill 在一个独立的子代理中运行，子代理拥有自己的上下文窗口，结束后只把结果摘要返回主对话，不继承主对话的历史。

如果希望子代理在启动时就预加载特定 Skill 的内容（而非等到运行时再发现），可以在子代理定义的 `skills` 字段中列出 Skill 名称，完整内容会在子代理启动时注入。

#### 3.7.2. 动态上下文注入

`` !`command` `` 语法在正文中执行 shell 命令并内联输出。适合把实时数据（git diff、文件列表、环境信息）拉入 Skill，使指令基于真实状态而非 Claude 的猜测。

### 3.8. 调试与故障排查

Skill 配置后“不生效”通常不是 Skill 本身的问题，而是加载或触发环节出了偏差。按以下顺序排查。

#### 3.8.1. 先确认 Skill 是否被加载

- 在 Claude Code 中输入 `/skills`，查看 Skill 是否出现在列表中，以及它是否带有“user-only”标记（意味着 `disable-model-invocation: true`）。
- 使用 `/context` 查看哪些 Skill 的元数据实际进入了上下文。
- 运行 `/doctor` 做安装与配置检查，或使用 `/skill-doctor` 查看 Skill 的使用情况与上下文成本。

#### 3.8.2. 常见问题速查

| 现象 | 最可能的原因 | 处理 |
| :--- | :--- | :--- |
| Skill 不在 `/skills` 中 | 文件放错目录，或 `SKILL.md` 不在 Skill 根目录 | 确认路径为 `<location>/skills/<name>/SKILL.md`，且文件名全大写 |
| 出现在列表中但 Claude 从不自动调用 | `disable-model-invocation: true`，或 `description` 与你的表达方式不匹配 | 检查 `/skills` 标记；重写 `description`，覆盖你实际会说的触发词 |
| 修改后行为没变化 | 会话已加载旧正文 | 新建会话，或使用 `/reload-skills`（v2.1.152+）重新扫描 |
| 子代理中 Skill 不生效 | 子代理不继承主会话的 Skill 上下文 | 在子代理的 `skills` 字段中显式预加载，或通过 Skill 工具动态调用 |

#### 3.8.3. 用 transcript 定位

当自动触发失败时，检查 transcript（AI 的执行日志）——如果 Skill 根本没有出现在加载记录中，说明问题在 `description` 匹配，而不是 Skill 正文写得不好。

### 3.9. 最佳实践

**从“重复”出发，不从“可能性”出发。** 只有当某套指令你已经反复粘贴过多次，或者 CLAUDE.md 中的某段内容已经膨胀成“流程”而非“事实”时，才值得抽取为 Skill。

**description 按“触发词”写，不按“功能描述”写。** Claude 匹配的是用户的语言。把你实际会说的关键词（“review”“看看这个 PR”“有没有风险”）写进 description，比抽象概括“代码质量审查”有效得多。口语化的触发短语可以放进 `when_to_use`。

**正文保持精简，细节下沉到支持文件。** 正文接近 500 行时，把详细的规范、示例、API 参考拆分到 `references/`，并在正文中用相对链接引用。Claude 只在需要时才读取这些文件。

**用脚本封装确定性操作，而不是让 Claude 每次生成代码。** 格式校验、文件处理、数据转换这类“同样的输入必然得到同样输出”的操作，写成脚本放在 `scripts/` 中。Claude 只负责调用和解读结果，脚本代码不进入上下文，既省 Token 又提高可靠性。

**任务型 Skill 加 `disable-model-invocation: true`。** 部署、发布、批量删除等操作不应由 Claude 自主决定触发。显式手动调用是更安全的边界。

**修改 Skill 后先刷新再验证。** Skill 支持热重载，但已加载的正文不会自动更新。修改后重新调用 Skill 并核对它实际读到的指令，必要时开新会话排除旧正文的影响。