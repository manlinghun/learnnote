## Claude Code SKILL 教程：从零构建可复用的能力包

### 1. 什么是 SKILL

SKILL 是 Claude Code 的模块化能力扩展机制。一个 Skill 本质上是一个包含 `SKILL.md` 文件的文件夹，Claude 在任务需要时自动加载，或由你通过 `/skill-name` 显式调用。Skill 可以封装重复性指令、多步骤工作流、领域知识，乃至可执行脚本。

Skill 与 CLAUDE.md 的关键区别在于**加载时机**：CLAUDE.md 的内容每个会话都会进入上下文，而 Skill 的正文只在被触发时才加载，因此可以容纳较长的参考资料而不产生常驻 Token 成本。

Skill 适合的场景很明确：当你反复把同一套检查清单、操作步骤或规范粘贴进对话时，就应该把它固化成一个 Skill。

### 2. SKILL 的目录结构与存储位置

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

### 3. SKILL.md 的结构：YAML Frontmatter + Markdown Body

每个 `SKILL.md` 由两部分组成：顶部的 YAML frontmatter（`---` 包裹），和其后的 Markdown 正文。

#### 3.1 Frontmatter 必填字段与可选字段总表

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

#### 3.2 可选字段详解与实战 Demo

下面按**实际使用场景**分组解释这些字段，最后用一个完整的 Skill 把主要字段串起来。

##### 一、触发与调用控制

这类字段决定**谁可以调用 Skill、在什么条件下调用**。

`when_to_use` 是对 `description` 的补充，用于放置触发短语或示例请求。`description` 建议精炼说明“做什么 + 何时用”，而 `when_to_use` 可以容纳更多口语化的触发表达，两者在列表展示时**合计截断到 1,536 字符**，因此关键触发词应靠前。

`disable-model-invocation` 设为 `true` 时，Claude **不会自动加载**该 Skill，用户也不能通过 `/name` 之外的途径间接触发；它同时会阻止该 Skill 被预加载到子代理中。典型场景是部署、发布、批量删除等**副作用明确、时机敏感**的操作。

`user-invocable` 设为 `false` 时效果相反：Skill **从 `/` 菜单隐藏**，用户不能手动输入 `/name` 调用，但 Claude 仍可自动加载。适合“背景知识型”Skill——你希望 Claude 在相关任务中自动使用，但不希望它成为用户需要记住的命令。

`paths` 用 glob 模式**限制自动激活的文件范围**。例如只希望在修改 `src/api/**` 下的文件时才自动触发某个 API 规范 Skill，就可以设置 `paths: "src/api/**/*.ts"`。这避免了 Claude 在无关文件上加载无关 Skill。

`argument-hint` 和 `arguments` 配合使用，服务于**带参数的 Skill**。`argument-hint` 是纯展示字段，在 `/` 自动补全时提示用户应传什么参数，如 `"[issue-number]"`；`arguments` 则声明命名参数，使正文中的 `$issue`、`$pr_number` 等变量可以被替换。

##### 二、工具权限控制

`allowed-tools` 让 Claude 在该 Skill 的**当前 turn 内免权限提示**使用指定工具。它**不限制**工具的可用性——未列出的工具仍然可用，只是走正常的权限流程；它只是把常用工具“预授权”，减少交互摩擦。支持空格分隔字符串或 YAML 列表，也支持带过滤的通配写法，如 `Bash(git *)`。

`disallowed-tools` 是反向控制：Skill 激活期间**从 Claude 的工具池中移除**指定工具。适合后台循环或自主型 Skill，例如一个不需要与用户交互的后台任务可以禁用 `AskUserQuestion`，防止 Claude 停下来等待用户输入。

需要注意：声明 `allowed-tools` 或 `hooks` 的 Skill 在**首次使用前会触发用户审批**，运行时将其视为权限提升请求。

##### 三、执行环境与模型控制

`model` 覆盖执行该 Skill 时使用的模型。可接受别名（`haiku`、`sonnet`、`opus`）、完整模型 ID，或 `inherit`（默认，沿用主对话模型）。适合把轻量级查找类 Skill 固定到 `haiku`，把深度分析类 Skill 固定到 `sonnet` 或 `opus`，从而在不影响主对话的前提下控制成本与能力。

`effort` 覆盖推理努力等级，可选 `low` / `medium` / `high` / `xhigh` / `max`，具体可用等级取决于模型。缺省时继承会话当前等级。简单格式化类 Skill 可以设 `low`，复杂审查或研究类 Skill 可以设 `high`。

`context: fork` 让 Skill 在**隔离子代理**中运行，Skill 正文成为子代理的任务提示，子代理拥有独立上下文，结束后只返回结果摘要。`agent` 进一步指定子代理类型：`Explore`（只读、适合快速搜索）、`Plan`（只读、适合规划前调研）、`general-purpose`（全工具、适合复杂多步任务），或 `.claude/agents/` 下的自定义代理名。

`shell` 决定内联 `` !`command` `` 动态注入命令使用哪种 shell，默认 `bash`，Windows 环境可设为 `powershell`。

##### 四、生命周期与标准字段

`hooks` 允许为 Skill 定义**作用域限于该 Skill 生命周期**的 hooks，格式与 `.claude/settings.json` 中的 hooks 一致，支持 `command`、`http`、`prompt`、`agent` 四种类型，退出时自动清理。典型用法是在每次 `Bash` 调用前执行安全检查脚本。

`license`、`compatibility`、`metadata` 是 Agent Skills 标准字段。Claude Code **接受但不主动解析**它们；它们的主要用途是跨平台分发或供外部工具链读取。例如 `metadata` 可以用来存 `version`、`owner` 等自定义信息，Claude Code 不会对其内容做任何动作，但你的 CI 或内部工具可以从 `SKILL.md` 中读取。

##### 实战 Demo：一个带自动激活限制、工具预授权、子代理隔离和参数处理的审查 Skill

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

#### 3.3 Markdown Body

正文是 Claude 在 Skill 被触发后遵循的指令。核心原则是**简洁**：官方建议正文控制在 **500 行以内**，超过时把细节拆分到 `references/` 等支持文件中。

正文只写“能把 Claude 拉出默认行为”的信息。如果 Claude 在没有任何指令时本来就会做某件事，就不必在 Skill 里重复。

### 4. 渐进式披露：为什么装很多 Skill 也不爆 Token

Skill 的核心设计是**渐进式披露（Progressive Disclosure）**，内容分三层按需加载：

| 层级 | 内容 | 加载时机 | Token 成本 |
| :--- | :--- | :--- | :--- |
| **第一层** | frontmatter 中的 `name` + `description` | 会话启动时**始终加载** | 约 100 tokens/Skill |
| **第二层** | `SKILL.md` 正文 | Skill 被触发时 | 通常 < 5K tokens |
| **第三层** | `scripts/`、`references/`、`assets/` | 被正文引用时才读取 | 读取前不占 Token |

这意味着你可以安装几十个 Skill，平时只付出每个约 100 tokens 的元数据成本。只有当任务真正命中某个 Skill 的 `description` 时，它的正文才会进入上下文。脚本更是特殊：Claude 执行脚本时，脚本代码本身**不进入上下文**，只有输出结果消耗 Token。

### 5. 创建你的第一个 Skill：5 分钟上手

下面创建一个 `summarize-changes` Skill，用于总结未提交的 git 变更并标记风险。

#### 第 1 步：创建目录

```bash
mkdir -p ~/.claude/skills/summarize-changes
```

#### 第 2 步：编写 SKILL.md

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

#### 第 3 步：测试

在任意 git 项目中做一个小修改，然后启动 Claude Code，用两种方式测试：

- **自动触发**：问“我改了什么？”，Claude 应根据 `description` 匹配并加载 Skill；
- **手动调用**：输入 `/summarize-changes`。

### 6. 调用控制：让 Claude 自动用，还是只允许你手动用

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

### 7. 进阶：子代理执行与动态上下文

#### 7.1 在隔离子代理中运行 Skill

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

#### 7.2 动态上下文注入

`` !`command` `` 语法在正文中执行 shell 命令并内联输出。适合把实时数据（git diff、文件列表、环境信息）拉入 Skill，使指令基于真实状态而非 Claude 的猜测。

### 8. 调试与故障排查

Skill 配置后“不生效”通常不是 Skill 本身的问题，而是加载或触发环节出了偏差。按以下顺序排查。

#### 8.1 先确认 Skill 是否被加载

- 在 Claude Code 中输入 `/skills`，查看 Skill 是否出现在列表中，以及它是否带有“user-only”标记（意味着 `disable-model-invocation: true`）。
- 使用 `/context` 查看哪些 Skill 的元数据实际进入了上下文。
- 运行 `/doctor` 做安装与配置检查，或使用 `/skill-doctor` 查看 Skill 的使用情况与上下文成本。

#### 8.2 常见问题速查

| 现象 | 最可能的原因 | 处理 |
| :--- | :--- | :--- |
| Skill 不在 `/skills` 中 | 文件放错目录，或 `SKILL.md` 不在 Skill 根目录 | 确认路径为 `<location>/skills/<name>/SKILL.md`，且文件名全大写 |
| 出现在列表中但 Claude 从不自动调用 | `disable-model-invocation: true`，或 `description` 与你的表达方式不匹配 | 检查 `/skills` 标记；重写 `description`，覆盖你实际会说的触发词 |
| 修改后行为没变化 | 会话已加载旧正文 | 新建会话，或使用 `/reload-skills`（v2.1.152+）重新扫描 |
| 子代理中 Skill 不生效 | 子代理不继承主会话的 Skill 上下文 | 在子代理的 `skills` 字段中显式预加载，或通过 Skill 工具动态调用 |

#### 8.3 用 transcript 定位

当自动触发失败时，检查 transcript（AI 的执行日志）——如果 Skill 根本没有出现在加载记录中，说明问题在 `description` 匹配，而不是 Skill 正文写得不好。

### 9. 最佳实践

**从“重复”出发，不从“可能性”出发。** 只有当某套指令你已经反复粘贴过多次，或者 CLAUDE.md 中的某段内容已经膨胀成“流程”而非“事实”时，才值得抽取为 Skill。

**description 按“触发词”写，不按“功能描述”写。** Claude 匹配的是用户的语言。把你实际会说的关键词（“review”“看看这个 PR”“有没有风险”）写进 description，比抽象概括“代码质量审查”有效得多。口语化的触发短语可以放进 `when_to_use`。

**正文保持精简，细节下沉到支持文件。** 正文接近 500 行时，把详细的规范、示例、API 参考拆分到 `references/`，并在正文中用相对链接引用。Claude 只在需要时才读取这些文件。

**用脚本封装确定性操作，而不是让 Claude 每次生成代码。** 格式校验、文件处理、数据转换这类“同样的输入必然得到同样输出”的操作，写成脚本放在 `scripts/` 中。Claude 只负责调用和解读结果，脚本代码不进入上下文，既省 Token 又提高可靠性。

**任务型 Skill 加 `disable-model-invocation: true`。** 部署、发布、批量删除等操作不应由 Claude 自主决定触发。显式手动调用是更安全的边界。

**修改 Skill 后先刷新再验证。** Skill 支持热重载，但已加载的正文不会自动更新。修改后重新调用 Skill 并核对它实际读到的指令，必要时开新会话排除旧正文的影响。