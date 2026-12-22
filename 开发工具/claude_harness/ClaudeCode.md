# ClaudeCode

## 1. Claude Code settings.json 配置教程：完整字段参考与实践

### 1.1. settings.json 的定位与作用域

Claude Code 的配置由三类文件分工承担：`settings.json` 承载技术性配置（权限、环境变量、模型、hooks），`CLAUDE.md` 承载给模型的持久化指令，`.mcp.json` 承载 MCP 服务器接入。需要**无条件拦截**某个动作时，用 settings.json 的权限规则或 hook；只是“建议模型这样做”时，写在 CLAUDE.md 里。

settings.json 按作用域存放在四个位置，优先级从高到低为：**Managed**（组织部署）> **命令行**（`--settings`）> **Local**（`.claude/settings.local.json`，gitignored）> **Project**（`.claude/settings.json`，提交 git）> **User**（`~/.claude/settings.json`）。标量键由最高优先级胜出；数组键（如 `permissions.allow`、`allowedHttpHookUrls`）**跨作用域拼接并去重**，不覆盖；`permissions.deny` 则具有一票否决权，任何作用域的 allow/ask 都无法推翻匹配的 deny。

`~/.claude.json` 是另一个文件，存放 OAuth 会话、MCP 服务器配置、逐项目信任状态等。**不要把 `~/.claude.json` 的键写进 `settings.json`**，否则会触发 schema 校验错误。

### 1.2. 完整字段索引（按主题分类）

下表覆盖 `settings.json` 当前读取的全部顶层键与嵌套键。**作用域**列中 `Any` 表示四个 settings 文件均可使用，`Managed` 表示仅组织部署生效，`User/Mgd` 表示用户级或 managed 生效，`Global` 表示该键实际存放在 `~/.claude.json` 而非 settings.json 中。

#### 1.2.1. 核心与模型

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `$schema` | string | Any | JSON Schema URL，启用编辑器内联校验与自动补全 |
| `model` | string | Any | 默认模型，接受 `sonnet`/`opus`/`haiku`/`opusplan` 或完整 ID；`ANTHROPIC_MODEL` 环境变量优先 |
| `availableModels` | string[] | Any | 限制用户可通过 `/model`、`--model` 选择的模型范围；不影响 Default 选项，除非同时启用 `enforceAvailableModels`[reference:7] |
| `enforceAvailableModels` | boolean | Any | 使 `/model` 的 Default 选项也受 `availableModels` 白名单约束 |
| `deniedModels` | string[] | Managed | 封禁指定模型，即使 `availableModels` 放行 |
| `modelOverrides` | object | Any | 将模型 ID 映射到提供商侧 ID（如 Bedrock ARN） |
| `modelPicker` | object | User/Mgd | 自定义 `/model` 选择器列出的模型、顺序与标签 |
| `modelSettings` | object | Any | 为每个模型保存 effort level 或 auto-compact 窗口，或对单个模型设置 effort 上限 |
| `advisorModel` | string | Any | Claude 调用 advisor 工具时由哪个模型回答 |
| `effortLevel` | string | Any | 为没有独立保存 effort 的模型设置默认 effort level |
| `maxEffortLevel` | string | Any | 对全部模型或按模型设置 effort 上限，跨所有提供商生效 |
| `fastMode` | boolean | Any | 在支持 fast mode 的会话中开启 |
| `fastModePerSessionOptIn` | boolean | Any | 要求每个会话手动开启 fast mode，不跨会话持久化[reference:8] |
| `alwaysThinkingEnabled` | boolean | Any | 设为 `false` 关闭扩展思考；`true` 不改变行为（思考默认开启）[reference:9] |
| `promptCacheTtl` | string | Any | 主对话的 prompt cache 生命周期 |
| `language` | string | Any | Claude 响应语言，同时影响语音听写语言[reference:10] |
| `outputStyle` | string | Any | 通过 output style 改变 Claude 的角色、语气与输出格式 |

#### 1.2.2. 权限

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `permissions.allow` | string[] | Any | 免确认放行的工具规则，跨作用域合并[reference:11] |
| `permissions.ask` | string[] | Any | 需要用户确认的工具规则 |
| `permissions.deny` | string[] | Any | 硬阻断的工具规则，优先级最高，不可被 allow/ask 推翻[reference:12] |
| `permissions.additionalDirectories` | string[] | Any | 项目根之外追加可访问的工作目录[reference:13] |
| `permissions.defaultMode` | string | Any | 新会话默认权限模式：`default`/`acceptEdits`/`plan`/`auto`/`dontAsk`/`bypassPermissions`；`auto` 和 `bypassPermissions` 仅从用户级或 managed 生效[reference:14] |
| `permissions.disableBypassPermissionsMode` | string | Any | 设为 `"disable"` 禁止进入 bypassPermissions 模式与 `--dangerously-skip-permissions`[reference:15] |
| `permissions.blockReadsOutsideWorkingDirectories` | boolean | Any | 任何权限模式下，文件工具拒绝读取工作目录之外的路径 |
| `permissions.blockWritesOutsideWorkingDirectories` | boolean | Any | 任何权限模式下，Write/Edit/NotebookEdit 拒绝工作目录之外的路径 |
| `permissions.denyInsteadOfPrompting` | boolean | User/Mgd | 将本会等待确认的工具调用直接拒绝，适合无人值守会话 |
| `allowManagedPermissionRulesOnly` | boolean | Managed | 仅加载 managed 权限规则，忽略用户与项目的 allow/ask/deny |
| `disableAutoMode` | boolean | Any | 从权限模式循环中移除 auto mode |
| `autoMode` | object | User/Mgd | 自定义 auto mode 分类器，含 `environment`、`allow`、`soft_deny`、`hard_deny` 四组自然语言规则；不读取共享项目设置[reference:16] |
| `autoMode.classifyAllShell` | boolean | User/Mgd | 即使窄 allow 规则匹配，也让所有 shell 命令经过 auto mode 分类器 |

#### 1.2.3. Hooks 与自动化

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `hooks` | object | Any | 在生命周期事件上运行自定义命令，结构为“事件 → matcher → 命令数组” |
| `disableAllHooks` | boolean | Any | 一次性关闭所有 hooks、自定义状态行和 `@` 文件建议命令[reference:17] |
| `allowManagedHooksOnly` | boolean | Managed | 仅加载 managed hooks 与 SDK hooks，阻断用户/项目/插件 hooks[reference:18] |
| `allowedHttpHookUrls` | string[] | Any | HTTP hooks 可访问的 URL 白名单，支持 `*` 通配；定义后不匹配的 URL 被静默阻断；空数组阻断全部 HTTP hooks[reference:19] |
| `httpHookAllowedEnvVars` | string[] | Any | HTTP hooks 可写入 header 的环境变量名白名单 |
| `disableWorkflows` | boolean | Any | 为所有人关闭动态 workflows |
| `enableWorkflows` | boolean | Any | 按个人 plan 默认值开启或关闭动态 workflows |

#### 1.2.4. MCP 服务器

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `enableAllProjectMcpServers` | boolean | Any | 自动批准项目 `.mcp.json` 中的所有服务器，跳过逐服务器确认[reference:20] |
| `enabledMcpjsonServers` | string[] | Any | 批准 `.mcp.json` 中指定的服务器名称白名单 |
| `disabledMcpjsonServers` | string[] | Any | 拒绝 `.mcp.json` 中指定的服务器名称黑名单 |
| `allowedMcpServers` | object[] | Any | 限制用户可添加的 MCP 服务器 |
| `deniedMcpServers` | object[] | Any | 按 URL、命令或名称封禁特定 MCP 服务器 |
| `allowAllClaudeAiMcps` | boolean | Managed | 在部署 `managed-mcp.json` 时同时加载 claude.ai 连接器 |
| `allowClaudeInChromeWithManagedMcp` | boolean | Managed | 在 managed MCP 部署下允许内置 Claude in Chrome 服务器运行 |
| `disableClaudeAiConnectors` | boolean | Any | 关闭 claude.ai 连接器，Claude Code 不再拉取 |
| `disableDirectMcpSkills` | boolean | Managed | 关闭来自非连接器 MCP 服务器的 Skill |
| `managedMcpServers` | object[] | Managed | 向所有用户提供远程 MCP 服务器 |
| `allowManagedMcpServersOnly` | boolean | Managed | 使 managed MCP 白名单成为唯一生效的白名单 |
| `desktopMcpServersListScope` | string | Managed | 决定 managed MCP 列表对桌面端添加的服务器是否生效 |

#### 1.2.5. 会话、记忆与上下文

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `cleanupPeriodDays` | number | Any | 不活跃会话保留天数，默认 30；设为 `0` 删除全部 transcript 并**完全禁用会话持久化**[reference:21] |
| `autoMemoryEnabled` | boolean | Any | 开关跨会话自动记忆，默认 `true`[reference:22] |
| `autoMemoryDirectory` | string | User/Local/Managed | 自定义自动记忆目录；**项目级不接受**，防止共享仓库重定向记忆写入[reference:23] |
| `autoCompactEnabled` | boolean | Any | 开关自动压缩 |
| `autoCompactWindow` | number 或 `"auto"` | Any | 上下文填充到多少 token 时触发压缩；`"auto"` 让该模型自适应 |
| `precomputeCompactionEnabled` | boolean | Any | 关闭后台预计算压缩摘要 |
| `idleCompaction` | boolean | Any | 关闭对“已离开的长会话”的空闲压缩 |
| `plansDirectory` | string | Any | `/plan` 输出存放目录，默认 `~/.claude/plans`，路径相对于项目根[reference:24] |
| `fileCheckpointingEnabled` | boolean | Any | 开关 `/rewind` 依赖的文件快照 |
| `bashOutputMaxChars` | number | Any | 成功命令的输出内联给 Claude 时的字符上限 |
| `claudeMdExcludes` | string[] | Any | 记忆加载时跳过指定 CLAUDE.md 文件 |
| `claudeMdInject` | boolean | Managed | 从 managed 设置注入组织级 CLAUDE.md 指令 |
| `env` | object | Any | 为每个会话及其子进程注入环境变量[reference:25] |

#### 1.2.6. 界面与终端

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `editorMode` | string | Any | 输入提示符使用 vim 键绑定 |
| `defaultShell` | string | Any | 输入框 `!` 命令使用的 shell：`bash` 或 `powershell`；`powershell` 需要 `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`[reference:26] |
| `autoScrollEnabled` | boolean | Any | 全屏渲染中自动跟随新输出到底部 |
| `autoConnectIde` | boolean | Global | 从外部终端自动连接运行中的 VS Code / JetBrains IDE |
| `autoInstallIdeExtension` | boolean | Global | 允许 `/ide` 从外部终端安装 IDE 扩展 |
| `diffTool` | string | Global | 提议的文件变更在 VS Code、JetBrains diff 查看器还是终端中打开 |
| `copyFullResponse` | boolean | Global | `/copy` 直接复制完整响应，不显示选择器 |
| `copyOnSelect` | boolean | Global | 关闭全屏渲染和 agent 视图中鼠标选中即自动复制 |
| `emojiCompletionEnabled` | boolean | Any | 关闭 `:shortcode:` emoji 建议与替换 |
| `maxProseWidth` | number | Any | 宽终端中 Claude 响应正文的宽度上限 |
| `prefersReducedMotion` | boolean | Any | 减少或关闭 spinner、闪烁等动画 |
| `promptSuggestionEnabled` | boolean | Any | 隐藏输入框中的灰色 prompt 建议 |
| `footerLinksRegexes` | object[] | User/Mgd | 将输出中的 issue/PR ID 变为输入框下方的可点击链接 |
| `leftArrowOpensAgents` | boolean | Global | 关闭 `←` 快捷键（将当前会话后台化并打开 agent 视图） |
| `companyAnnouncements` | string[] | Any | 启动时随机轮播的公告文本[reference:27] |
| `askUserQuestionTimeout` | number | User/Mgd | 未回答的问题在空闲超时后自动继续 |
| `defaultToAgentsView` | boolean | Global | 无参数运行 `claude` 时打开 agent 视图而非新对话 |
| `dialogExpiry` | number | User/Mgd | Remote Control 或 SDK 宿主转发对话框的等待超时 |
| `fileSuggestion` | string | Any | 用自定义命令提供 `@` 文件自动补全 |
| `voiceEnabled` | boolean | User | 开启 push-to-talk 语音听写，由 `/voice` 自动写入[reference:28] |
| `keybindingFlavor` | string | Any | **已废弃**，无效果 |
| `permissionExplainerEnabled` | boolean | Global | **已移除**（v2.1.257 起） |

#### 1.2.7. 远程、桌面与通知

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `disableRemoteControl` | boolean | Any | 在所有可启动位置关闭 Remote Control |
| `remoteControlAtStartup` | boolean | Any | 会话启动时自动连接 Remote Control |
| `agentPushNotifEnabled` | boolean | Any | 允许 Claude 在自行决定时向手机发送 push 通知 |
| `inputNeededNotifEnabled` | boolean | Any | Claude 等待用户输入时发送 push 通知 |
| `preferredNotifChannel` | string | Any | 任务完成时使用终端铃还是桌面通知 |
| `awaySummaryEnabled` | boolean | Any | 关闭回到终端时显示的会话摘要 |
| `disableAgentView` | boolean | Any | 关闭后台 agent 与 agent 视图 |
| `disableDeepLinkRegistration` | boolean | Any | 阻止注册 `claude-cli://` 处理器 |
| `disableDesktopLocalSessions` | boolean | Managed | 关闭在设备本地运行的 Desktop Code 会话 |
| `disableRemotePreviewScripts` | boolean | Managed | 关闭桌面端 SSH/WSL 会话中 HTML 预览里的脚本 |
| `crossSessionInbound` | string | Any | 其他会话消息的投递策略：投递、仅提示不投递、或拒绝 |
| `isolatePeerMachines` | boolean | Any | Claude 向另一台机器上的会话发消息前先询问 |
| `remote.defaultEnvironmentId` | string | Any | `claude --cloud` 的默认云环境；自托管 `ccpool_` ID 仅从用户级和 managed 读取 |

#### 1.2.8. 认证与提供商

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `apiKeyHelper` | string | Any | 用自定义命令生成 API 凭据 |
| `awsAuthRefresh` | string | Any | 用自定义命令刷新 `.aws` 中过期的 Bedrock 凭据 |
| `awsCredentialExport` | string | Any | 用自定义命令以 JSON 形式提供 Bedrock 凭据 |
| `gcpAuthRefresh` | string | Any | 用自定义命令刷新 Google Cloud 凭据 |
| `customHeadersHelper` | string | User/Mgd | 为网关生成轮换的 HTTP headers |
| `otelHeadersHelper` | string | Any | 为 OpenTelemetry 生成轮换 headers |
| `forceLoginMethod` | string | Any | 限制登录方式：claude.ai、Claude Console 或云网关 |
| `forceLoginOrgUUID` | string | Any | 将 claude.ai 登录固定到指定组织；仅 managed 设置强制执行 |
| `forceLoginGatewayUrl` | string | User/Mgd | 登录界面连接的网关 URL |
| `enforceAnthropicSignIn` | boolean | Managed | 要求 claude.ai 登录或 Enterprise Admin Console 登录 |
| `allowedProviders` | string[] | Managed | 限制机器可使用的 API 提供商 |
| `allowedAdminConsoleOrgUUIDs` | string[] | Managed | 接受哪些 Enterprise Admin Console 组织的设置 |
| `inferenceIdpOidc` | boolean | Managed | 让开发者用公司账号登录 LLM 网关 |
| `gatewayInternalNetworks` | string[] | Managed | 允许 `/login` 访问组织内部使用的公有 IPv4 空间中的云网关 |
| `allowNestedModelAccessUnderForceLogin` | boolean | Managed | 在限制登录的自托管 runner 上允许 `--nested-model-access` |

#### 1.2.9. Git、归因与隐私

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `attribution.commit` | string | Any | 修改或隐藏 Claude Code 加到 commit 上的 trailer |
| `attribution.pr` | string | Any | 修改或隐藏 PR 描述中的归因行 |
| `attribution.sessionUrl` | boolean | Any | 省略云会话与 Remote Control commit 中的 claude.ai 会话链接 |
| `includeCoAuthoredBy` | boolean | Any | **已废弃**，使用 `attribution` 替代 |
| `includeGitInstructions` | boolean | Any | 设为 `false` 移除系统提示中的内置 commit/PR 指令与 git status 快照；`CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS` 环境变量优先[reference:29] |
| `attributionProjectName` | string | Any | 用量归属上报的 claude.ai Project |
| `attributionProjectPolicy` | string | Managed | 组织级用量上报默认 Project |
| `feedbackSurveyRate` | number | Any | 调整会话质量调查的出现频率 |
| `feedbackDrafts` | boolean | User/Mgd | **已移除**（2026-12-07） |
| `prUrlTemplate` | string | Any | 将 PR 链接指向内部代码审查工具而非 github.com |

#### 1.2.10. 更新与版本

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `autoUpdatesChannel` | string | Any | 发布通道：`latest` 或 `stable`；`stable` 通常滞后约一周并跳过有重大回归的版本[reference:30] |
| `minimumVersion` | string | Any | 阻止自动更新安装低于该版本的版本 |
| `forceRemoteSettingsRefresh` | boolean | Managed | 启动时阻断直到服务器管理的设置刚被拉取 |

#### 1.2.11. 插件与 Skill

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `enabledPlugins` | object | Any | 按作用域开启或关闭单个插件 |
| `extraKnownMarketplaces` | object | Any | 为仓库或组织注册 plugin marketplace |
| `pluginConfigs` | object | User/Mgd | 存储插件 `userConfig` 对话框中的非敏感答案，按插件 ID 键控；敏感选项存入系统 Keychain 或 `~/.claude/.credentials.json` |
| `pluginSuggestionMarketplaces` | string[] | Managed | 决定哪些 marketplace 可以在 `/plugin` 中推荐安装 |
| `pluginTrustMessage` | string | Managed | 向插件信任警告追加自定义文本 |
| `blockedMarketplaces` | string[] | Managed | 为组织屏蔽 plugin marketplace 来源 |
| `allowedChannelPlugins` | string[] | Managed | 替换可推送消息的 channel 插件默认白名单 |
| `disableCommandPluginSources` | boolean | Managed | 屏蔽通过执行 marketplace 声明命令来安装的插件 |
| `disableBundledSkills` | boolean | Any | 关闭 Claude Code 内置的 Skill 与 workflows |
| `disableSkillShellExecution` | boolean | Any | 阻止 Skill 和自定义命令运行内联 shell |
| `appendPlugins` | string[] | User/Mgd | 在用户安装的每个 mod 之后运行组织 mod |
| `prependPlugins` | string[] | User/Mgd | 在用户安装的每个 mod 之前运行组织 mod |

#### 1.2.12. 沙箱

沙箱配置位于 `sandbox` 对象下，在 macOS、Linux 和 WSL2 上运行。以下为沙箱子字段：

| 字段 | 类型 | 作用与说明 |
| :--- | :--- | :--- |
| `sandbox.enabled` | boolean | 启用沙箱隔离 |
| `sandbox.excludedCommands` | string[] | 排除在沙箱外执行的命令，这些命令以完整用户权限运行 |
| `sandbox.filesystem.allowWrite` | string[] | 沙箱内仍允许写入的路径 |
| `sandbox.filesystem.denyRead` | string[] | 沙箱内禁止读取的路径 |
| `sandbox.network.allowUnixSockets` | string[] | 沙箱内可访问的 Unix 套接字路径 |
| `sandbox.network` 域名列表 | string[] | `WebFetch(domain:...)` 的 allow/deny 规则也会合并到网络域名列表 |

`permissions` 中的 `Edit` allow/deny 规则会加入 `sandbox.filesystem.allowWrite`/`denyWrite`，`Read` deny 规则加入 `denyRead`。

#### 1.2.13. 工具与桌面端

| 字段 | 类型 | 作用域 | 作用与说明 |
| :--- | :--- | :--- | :--- |
| `disableMobileSimulatorTools` | boolean | Managed | 屏蔽桌面端 iOS Simulator 面板中的 Claude 工具 |
| `allowMobileSimulatorToolsOutsideSandbox` | boolean | Managed | 在 managed 设置要求沙箱时，仍允许使用 iOS Simulator 面板 |
| `browserExternalPageTools` | boolean | Managed | 让 Claude 的工具远离桌面端 Browser 面板的外部页面 |
| `disableBrowserExternalNavigation` | boolean | Managed | 将桌面端 Browser 面板限制在 localhost |
| `bashEditDiffEnabled` | boolean | User/Mgd | 在所有权限模式下记录 Bash 命令执行期间变更的文件 |
| `disableWindowsBashCommandSplit` | boolean | Managed | Windows 上阻止将长 Bash 命令拆分为多个参数 |
| `disableSideloadFlags` | boolean | Managed | 拒绝用于侧载插件、子代理和 MCP 服务器的 CLI 标志 |
| `strictPluginOnlyCustomization` | boolean | Any | 仅允许通过插件进行自定义 |
| `channelsEnabled` | boolean | Managed | 为组织启用 channels |
| `agent` | string | Any | 以命名子代理启动每个会话，应用其系统提示、工具限制与模型；值需匹配 `.claude/agents/` 中定义[reference:34] |
| `agentPushNotifEnabled` | boolean | Any | 允许 Claude 自行决定发送手机 push 通知 |

#### 1.2.14. Managed / 企业专用

| 字段 | 类型 | 作用与说明 |
| :--- | :--- | :--- |
| `policyHelper` | object | 启动时运行可执行文件计算 managed 设置；子字段 `path`、`refreshIntervalMs`、`timeoutMs` |
| `managedSourcesBehavior` | string | 组合所有 managed 来源而非仅使用最高优先级来源 |
| `parentSettingsBehavior` | string | 部署 managed 设置时应用或丢弃 SDK/IDE 宿主传入的限制 |
| `enableAllProjectMcpServers` 之外的 MCP 管控 | — | 见 2.4 节 managed 作用域字段 |
| `allowManagedPermissionRulesOnly` | boolean | 见 2.2 节 |
| `allowManagedHooksOnly` | boolean | 见 2.3 节 |
| `allowManagedMcpServersOnly` | boolean | 见 2.4 节 |

#### 1.2.15. 全局配置（实际位于 `~/.claude.json`，不在 settings.json 中）

以下键由 `~/.claude.json` 承载，**不应写入 settings.json**：

| 字段 | 作用 |
| :--- | :--- |
| `autoConnectIde` | 自动连接运行中的 IDE |
| `autoInstallIdeExtension` | 允许安装 IDE 扩展 |
| `claudeInChromeDefaultEnabled` | 会话启动时开启 Chrome 集成 |
| `copyFullResponse` | `/copy` 直接复制完整响应 |
| `copyOnSelect` | 鼠标选中即复制 |
| `defaultToAgentsView` | 无参数启动时打开 agent 视图 |
| `diffTool` | 选择 diff 查看器 |
| `externalEditorContext` | Ctrl+G 编辑时把上次响应作为注释 |
| `leftArrowOpensAgents` | `←` 快捷键行为 |
| `prStatusFooterEnabled` | 输入框下方的 PR 审查状态徽章 |

### 1.3. 权限规则的语法速查

规则格式为 `Tool` 或 `Tool(specifier)`，评估顺序为 **deny → ask → allow**，第一个匹配的规则胜出，规则特异性不改变顺序[reference:36]。

| 工具 | 模式 | 示例 |
| :--- | :--- | :--- |
| `Bash` | 命令模式，支持通配符 | `Bash(npm run *)`、`Bash(git *)` |
| `Read` | 文件路径模式 | `Read(.env)`、`Read(./secrets/**)` |
| `Edit` | 文件路径模式 | `Edit(src/**)`、`Edit(*.ts)` |
| `Write` | 文件路径模式 | `Write(*.md)` |
| `WebFetch` | `domain:主机名` | `WebFetch(domain:example.com)` |
| `WebSearch` | 无 specifier | `WebSearch` |
| `Task` | 子代理名 | `Task(Explore)` |
| `Agent` | 子代理名 | `Agent(researcher)` |
| `MCP` | `mcp__server__tool` 或 `MCP(server:tool)` | `mcp__memory__*` |

路径前缀中，`//` 表示文件系统根绝对路径，`~/` 相对家目录，`/` 相对项目根，`./` 或不写前缀表示当前目录。Bash 通配符中，`*` 匹配任意位置，`Bash(ls *)`（`*` 前有空格）匹配 `ls -la` 但**不匹配** `lsof`；`Bash(*)` 等价于 `Bash`。旧式 `:*` 后缀已废弃[reference:37]。

### 1.4. 完整示例：团队项目的 `.claude/settings.json`

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "model": "sonnet",
  "language": "chinese",
  "permissions": {
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)",
      "Read(~/.zshrc)"
    ],
    "ask": [
      "Bash(git push *)"
    ],
    "deny": [
      "Bash(curl *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ],
    "additionalDirectories": ["../shared-libs/"]
  },
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1"
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  },
  "cleanupPeriodDays": 20,
  "autoUpdatesChannel": "stable"
}
```

`$schema` 行启用编辑器校验与补全。权限部分用 `deny` 锁住敏感路径，用 `ask` 把 `git push` 留给人工确认，用 `allow` 放行高频的 lint 与 test 命令。hooks 在每次文件编辑后自动格式化。个人如需在某个仓库临时覆盖，在 `.claude/settings.local.json` 中写入同名键即可，本地级优先级高于项目级。

### 1.5. 故障排查

**配置改了却不生效**：先确认改的是哪个作用域的文件。标量键由最高优先级胜出，项目级可能被本地级覆盖，也可能被 managed 设置否决。运行 `/status` 查看当前生效的 managed 来源。

**“改了 model 还是用旧模型”**：检查 shell 中是否导出了 `ANTHROPIC_MODEL`。环境变量优先于文件中的 `model` 键，且不遵循 settings 堆叠。

**deny 规则没有拦住**：确认路径前缀写法。`Read(./secrets/**)` 匹配当前目录下的 `secrets` 及其嵌套内容；如果实际路径在项目根之外或经过符号链接，匹配行为会不同。

**hooks 不触发**：运行 `/hooks` 确认已注册，检查 `matcher` 的大小写，确认命令路径在目标环境中可执行。

**数组键“没合并”**：`permissions.allow`、`allowedHttpHookUrls` 等确实跨作用域合并，但 `fallbackModel` 和 `modelPicker` 是有序链/有序列表，从定义该键的最高优先级文件取完整值，不合并。

### 1.6. 最佳实践

**把 `settings.json` 当作代码管理。** 项目级配置提交 git、走 review；个人覆盖放 `.claude/settings.local.json` 并确保在 `.gitignore` 中；敏感凭据不进任何提交文件。

**敏感路径一律写 `deny`，不依赖 `allow` 的“没放行”。** allow 列表是“自动批准”清单，不是封闭清单；未列出的工具仍可能通过交互确认获批。真正要禁止的，写进 deny。

**`defaultMode` 的 `auto` / `bypassPermissions` 不要指望在项目级生效。** 如需团队统一默认模式，放在用户级或 managed 设置。

**先加 `$schema`，再写配置。** 编辑器内联校验能在保存前捕获拼写与类型错误。

**排查配置问题时，按“作用域 → 环境变量 → 数组合并例外”的顺序检查。** 大多数“不生效”不是 JSON 写错了，而是被更高优先级的作用域、shell 环境变量或 managed 策略覆盖了。

## 2. Claude Code 常用命令详解

Claude Code 的命令体系分为三类：**斜杠命令**（会话内输入 `/` 触发）、**CLI 命令**（终端启动时使用）、**键盘快捷键**（会话中直接按键）。以下按使用频率和功能分类整理。


### 2.1. 一、斜杠命令（会话内使用）

输入 `/` 即可弹出命令菜单，边输入边筛选。

#### 2.1.1. 项目初始化与记忆

| 命令 | 作用 | 关键说明 |
|---|---|---|
| `/init` | 生成项目记忆文件 `CLAUDE.md` | Claude 每次会话自动读取，写清技术栈、代码风格、约束后，可消除大部分重复的上下文解释 |
| `/memory` | 查看/编辑 `CLAUDE.md` | 不退出会话即可增补编码规范或项目上下文 |
| `/add-dir <path>` | 将额外目录纳入当前会话的文件访问范围 | 支持 `Tab` 补全路径；网络路径通常不支持 |


#### 2.1.2. 上下文管理（高频）

| 命令 | 作用 | 使用场景 |
|---|---|---|
| `/context` | 可视化上下文窗口占用 | 加 `all` 展开详情；建议 **70–80%** 时主动干预 |
| `/compact` | 压缩对话历史为摘要，释放上下文空间 | 可附加保留指令，如 `/compact 保留错误处理模式`；适合**继续同一任务**时使用 |
| `/clear` | 清空对话历史，开始全新会话 | 项目记忆（`CLAUDE.md`）保留；适合**切换任务**时使用，别名 `/reset`、`/new` |

`/compact` 与 `/clear` 的选择逻辑：仍在同一任务上、只是上下文过重 → `/compact`；任务已经完成、要换方向 → `/clear`。


#### 2.1.3. 会话控制与恢复

| 命令 | 作用 | 说明 |
|---|---|---|
| `/resume` | 恢复之前的会话 | 弹出会话选择器，也可 `/resume <名称>` 直接指定；别名 `/continue` |
| `/branch` / `/fork` | 从当前对话分出新分支 | 两个命令作用相同，适合探索替代方案而不影响主线 |
| `/rewind` | 将代码和对话回退到检查点 | Claude 在每次执行前自动保存检查点，相当于对话 + 代码的“撤销” |
| `/recap` | 生成当前会话的一句话摘要 | 离开后回来，快速回忆进度 |
| `/export` | 导出当前对话为文本文件 | 也可复制到剪贴板；`/export 文件名.txt` 直接保存 |
| `/exit` | 退出会话 | 别名 `/quit`；有后台任务时会询问是否一并关闭 |


#### 2.1.4. 模型、成本与诊断

| 命令 | 作用 | 要点 |
|---|---|---|
| `/model [模型]` | 切换模型 | 可选 `sonnet` / `opus` / `haiku`；不传参数打开交互选择器 |
| `/cost` | 查看当前会话 Token 消耗与费用 | 长时间开发中定期检查，避免费用失控 |
| `/usage` | 查看套餐用量限额与速率限制状态 | 与 `/cost` 互补：`/cost` 看花费，`/usage` 看配额 |
| `/doctor` | 诊断安装与配置问题，可尝试修复 | 环境异常时的首选排查命令 |
| `/status` | 显示账户、模型、工作目录、版本 | 快速确认当前会话的基本状态 |
| `/help` | 显示当前版本所有可用命令 | 版本迭代后，`/help` 始终是权威来源 |


#### 2.1.5. 代码审查与变更查看

| 命令 | 作用 | 说明 |
|---|---|---|
| `/diff` | 查看未提交变更与逐轮 diff | 提交前审查 Claude 改动；`/diff src/auth.ts` 可限定文件 |
| `/code-review` | 审查当前 diff 的正确性问题 | 加 `--fix` 应用修复；传 PR 号（如 `/code-review high 1234`）审查 PR |
| `/security-review` | 检查 diff 中的安全漏洞 | 敏感代码提交前的补充检查 |
| `/review` | `/code-review` 的别名 | 旧习惯可用 |


#### 2.1.6. 配置、权限与扩展

| 命令 | 作用 | 说明 |
|---|---|---|
| `/config` | 打开交互式配置面板 | 别名 `/settings`；也可 `/config key=val` 快捷设置 |
| `/permissions` | 管理工具审批规则 | 控制哪些操作无需确认即可执行 |
| `/mcp` | 管理 MCP 服务器连接与认证 | 接入 GitHub、Jira、数据库等外部系统 |
| `/agents` | 列出、创建或编辑 subagents | 子代理用于在独立上下文中处理聚焦任务 |
| `/plan` | 直接进入 Plan Mode（只读规划） | 大型改动前先让 Claude 出方案，不实际修改文件 |


#### 2.1.7. 实用小工具

| 命令 | 作用 |
|---|---|
| `/btw` | 插入一个**不加入对话历史**的附带问题，不污染上下文 |
| `/copy` | 复制最近一条回复；`/copy 2` 复制倒数第二条；有代码块时弹出选择器 |
| `/tasks` | 列出当前会话的后台工作，包括已完成的 subagents |


### 2.2. 二、CLI 命令（终端中使用）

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


### 2.3. 三、键盘快捷键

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


### 2.4. 补充：命令使用规则

- 斜杠命令**仅在消息开头**被识别，命令名后的文本作为参数。
- 可以在一条消息开头串联多个 skill，最多 **6 个**，如 `/skill-a /skill-b do XYZ`。
- 如果 Claude 正在回复时发送命令，大多数命令会**排队**到当前轮次结束后执行；`/status`、`/tasks`、`/usage` 等会**立即执行**而不打断回复。




## 3. CLaude.md

### 3.1. CLAUDE.md 的定位与核心作用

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

#### 3.1.1. 提供持久项目上下文

技术栈、目录结构、架构决策、构建与测试命令等信息只需写一次，后续会话自动生效，避免反复解释。Claude 可以从第一句话开始就处于“了解项目”的状态。

#### 3.1.2. 统一团队规范

将 `CLAUDE.md` 提交到代码仓库后，团队所有成员使用 Claude Code 时都会遵循相同的编码约定、测试要求和协作流程。新人上手时也能获得一致的上下文。

#### 3.1.3. 引导标准工作流

可以规定 Claude 处理任务时的标准流程，例如“先调研、再计划、后编码”，减少未经理解就直接改代码的情况。

#### 3.1.4. 固化“踩坑经验”

把非直觉的注意事项写入文件，例如某个模块不能直接改、某类文件由代码生成、某个测试需要先启动本地依赖等，能显著降低 Claude 犯低级错误的概率。

#### 3.1.5. 与自动记忆互补

Claude Code 也能从你的更正和偏好中学习，但 `CLAUDE.md` 由你显式编写，更适合传递**稳定、明确、需要团队共享**的指令。需要注意：`CLAUDE.md` 是上下文引导，不是强制拦截；必须严格执行的规则应结合 Hooks 等机制实现硬性约束。

### 3.2. CLAUDE.md 的加载层级与优先级

Claude Code 支持多层级 `CLAUDE.md`，会按照从广泛到具体的顺序加载，共同构成完整上下文。

| 层级 | 典型位置 | 加载时机 | 主要用途 |
|---|---|---|---|
| 企业/组织级 | 系统管理目录，如 `/etc/claude-code/CLAUDE.md` | 启动时 | 全组织统一的合规、安全或工具使用规范 |
| 用户级 | `~/.claude/CLAUDE.md` | 启动时 | 个人全局偏好，在所有项目中生效 |
| 项目级 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 启动时 | 最常用，存放团队共享的项目规范与架构信息 |
| 子目录级 | 任意子目录下的 `CLAUDE.md` | 按需加载，当 Claude 读取该目录文件时 | 为 Monorepo 或大型项目中的特定模块提供专属规则 |
| 本地个人级 | `./CLAUDE.local.md` | 启动时 | 个人本地配置，通常加入 `.gitignore`，不提交到仓库 |

对于大型项目，推荐采用**分层策略**：根目录的 `CLAUDE.md` 只写全局性、跨模块的通用规则；各子目录的 `CLAUDE.md` 专注该模块特有的信息。这样可以实现上下文的精准加载，避免无关信息干扰。关键行为是**沿目录树递归收集**：当 Claude 在 `backend/` 下工作时，`backend/CLAUDE.md` 与根目录 `CLAUDE.md` 会同时加载并拼接。如果两者存在**矛盾**，Claude 倾向于听取离当前工作目录更近的那一份；如果只是**不同而非矛盾**，则合并生效。对 Java 多模块项目而言，这意味着可以在根目录锁定全局约束，在 `order-service/CLAUDE.md` 中补充该服务的特定事务语义或消息队列约定，而不必把所有细节塞进一个巨型根文件。


### 3.3. 编写 CLAUDE.md 的核心原则

`CLAUDE.md` 不是配置文件，Claude 将其视为**上下文（context）而非强制配置（enforced configuration）**。这意味着它对行为有引导作用，但没有硬性拦截能力；真正要“封死”一条路径，需要用 PreToolUse Hook。理解这一点，是写出可靠`CLAUDE.md` 的前提。

#### 3.3.1. 控制篇幅，保持精简

Claude 在一次会话中能可靠遵循的指令数量有限。建议单个 `CLAUDE.md` 控制在 **200 行以内**，理想情况下在 **80 行左右**。篇幅越长，关键规则越容易被稀释。与其写一份大而全的文档，不如把规则拆到子目录或 `.claude/rules/` 中按需加载。原因不是硬性限制，而是注意力衰减：文件开头规则获得接近完整的注意力权重，越靠后的规则权重越低，在数百行的文件中尾部规则可能只剩约 30% 的有效影响力。一篇 482 行的 CLAUDE.md，真正被稳定执行的可能只是前几十行；真正需要的“AI 猜不到的约定”反而被信息噪声淹没。

#### 3.3.2. 只写 Claude “猜不到”的信息

`CLAUDE.md` 应聚焦于**无法从代码本身直接推断**的内容，例如：

- 项目为什么采用某种架构决策；
- 非标准的目录结构约定；
- 构建、测试、部署的准确命令；
- 某些模块的边界和禁止跨层调用的规则；
- 已知的坑、临时绕过方案及其原因。

显而易见的代码逻辑、通用编程常识不需要写入。

#### 3.3.3. 使用具体、可验证的正面指令

模糊指令效果很差。应把“正确格式化代码”替换为“使用 2 空格缩进”“提交前运行 `pnpm test`”这样具体、可验证的规则。同时多用“请执行 X”的正面表述，少用“不要做 Y”的否定指令，因为正面指令更容易被准确遵循。

#### 3.3.4. 区分长期规则与临时任务

`CLAUDE.md` 是存放**稳定、长期项目约定**的地方，例如命名规范、测试框架、代码风格、架构边界。一次性的任务目标应写在会话提示词中，不要混入长期记忆。否则 `CLAUDE.md` 会不断膨胀，逐渐失去指导价值。

#### 3.3.5. 把 CLAUDE.md 当作“活的文档”维护

当你发现 Claude 第二次犯同样的错误，或者你在不同会话中重复输入相同的更正时，就应该把这些经验补充进去。你也可以直接要求 Claude “记住”某条规则，让它将规则追加到合适的 `CLAUDE.md` 文件中。定期清理过时规则同样重要。

### 3.4. 代码开发中的使用技巧

#### 3.4.1. 技巧一：用 `/init` 生成初稿，再人工精炼

在项目根目录运行 `/init`，Claude 会分析代码库并生成一份初始 `CLAUDE.md`。这份初稿通常包含项目概览、技术栈、常用命令等基础信息。建议把它当作起点，删除冗余内容，补充 Claude 无法自动推断的架构决策和团队约定。

#### 3.4.2. 技巧二：把构建、测试、检查命令写清楚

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

#### 3.4.3. 技巧三：用 `@` 导入复用已有文档

如果项目已有 `AGENTS.md`、`CONTRIBUTING.md` 或其他 AI 工具使用的说明文件，可以在 `CLAUDE.md` 中通过 `@` 导入：

```text
@AGENTS.md
@docs/architecture.md
```

这样可以实现一份内容多处复用，避免维护多份重复文档。

#### 3.4.4. 技巧四：用 `.claude/rules/` 做模块化规则管理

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

#### 3.4.5. 技巧五：在 CLAUDE.md 中定义标准工作流

为防止 Claude 在未充分理解的情况下直接修改代码，可以设定标准流程。例如：

```text
工作流：
1. 修改代码前，先阅读相关文件和测试。
2. 涉及架构变更时，先给出简要计划并等待确认。
3. 修改后必须运行相关测试和类型检查。
4. 如果测试失败，先分析原因，不要直接删除或跳过测试。
```

这类流程性指令对减少返工非常有效。

#### 3.4.6. 技巧六：记录自定义工具与 MCP 服务器的用法

如果团队使用特定部署脚本，或接入了 MCP 服务器（如 GitHub、Jira、Slack、数据库），可以在 `CLAUDE.md` 中说明用途、调用方式和限制。例如：

```text
外部工具：
- Slack MCP 仅用于向 #dev-notifications 发送部署通知，每小时不超过 10 条。
- 不要使用生产数据库 MCP 执行写操作。
```

这能帮助 Claude 正确使用外部能力，避免误操作。

#### 3.4.7. 技巧七：区分“建议”与“强制”

`CLAUDE.md` 适合表达“建议”和“上下文引导”，但不应被当作强制安全边界。如果某些操作必须被禁止，例如“禁止修改 `migrations/` 目录”“禁止执行 `git push --force`”，应使用 **PreToolUse Hooks** 做硬性拦截。推荐的做法是：

- `CLAUDE.md` 负责说明规则和原因；
- Hooks 负责在工具调用层面强制执行。

二者结合才能构建可靠的防线。

#### 3.4.8. 技巧八：让 Claude 审查并优化 CLAUDE.md

可以定期要求 Claude 审查 `CLAUDE.md` 本身，例如：

> 请根据我们最近的协作历史，指出这份 `CLAUDE.md` 中哪些规则已经过时、哪些存在歧义、哪些内容可以合并或删除。

利用 AI 来优化给 AI 的指令，是一种高效的迭代方式。

#### 3.4.9. 技巧九：为 Monorepo 设计分层规则

在 Monorepo 中，根级 `CLAUDE.md` 写全局约定，例如包管理器、提交规范、CI 要求；各子包目录下的 `CLAUDE.md` 写该包特有的技术栈、测试方式和边界规则。这样 Claude 在处理某个包时，只会加载与该包相关的规则，减少上下文浪费。

#### 3.4.10. 技巧十：把“已知坑”写进去

项目中的非直觉问题最适合写入 `CLAUDE.md`，例如：

- 某个测试需要先启动本地 Redis；
- 某个旧模块不能直接重构，因为仍有外部系统依赖；
- 某个环境变量在 CI 中必须手动设置；
- 某类文件由代码生成，不应手工修改。

这些信息能显著降低 Claude 犯低级错误的概率。

### 3.5. Java 后端的分层编写策略

Java/Spring 生态的约定密度高，AI 容易“合理但错误”地套用通用模式。CLAUDE.md 的编写应当围绕**打破通用默认、注入项目特有的架构约束**来展开。

#### 3.5.1. 根目录 CLAUDE.md：只放“全局性、跨模块”的契约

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

#### 3.5.2. `.claude/rules/`：路径作用域，解决“根文件膨胀”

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

#### 3.5.3. 强制层：CLAUDE.md 管“引导”，Hooks 管“封死”

这是资深后端架构师需要与团队对齐的关键分工。CLAUDE.md 提供的是**概率性引导**——Claude 会尽量遵守，但不保证 100% 执行。对于绝对不能逾越的边界（禁止修改生产配置、禁止提交密钥、禁止跳过 ArchUnit 规则），应当使用 **Hooks** 在工具调用层面做确定性拦截。例如 PreToolUse Hook 可以在 Claude 尝试写入 `application-prod.properties` 之前直接拒绝操作，即使 CLAUDE.md 中已经写了相关规则。

一个实用分层判断：**“希望 Claude 自觉做到”的进 CLAUDE.md；“无论 Claude 怎么决定都必须拦住”的进 Hook**。

#### 3.5.4. 团队协作：把契约当成代码资产来治理

项目级 CLAUDE.md 随 Git 提交，团队共享同一份。从架构治理角度，建议建立三条纪律：

**第一，CLAUDE.md 变更走 Code Review。** 它和代码一样会影响所有使用 Claude Code 的成员的行为。一个错误的架构约束被写进根契约，会在每一次会话中被一致地执行——包括一致地犯错。

**第二，用 `/init` 生成起点，但不信任默认输出。** `/init` 会分析代码库并生成包含构建命令和发现约定的初始 CLAUDE.md；如果文件已存在，它会建议改进而非覆盖。自动生成的版本是“Claude 能自己推断出来的东西”的集合，架构师的价值在于**往里补充它推断不出来的隐性知识**，并删除冗余。

**第三，定期审计，清理冲突和过时指令。** 两条互相矛盾的指令并存时，Claude 可能任意选择其一。`/doctor prompt-audit` 可以扫描 CLAUDE.md、rules 等指令文件中的过时引用和冲突内容，输出修改建议而不自动改动文件。在模块重构、包结构迁移之后，这是必要的清理动作。

个人偏好不要混入项目契约：`CLAUDE.local.md` 自动被 `.gitignore` 忽略，适合放本地沙箱地址、个人回复风格等只对自己生效的内容。

### 3.6. 总结

`CLAUDE.md` 是释放 Claude Code 能力的基础设施。它的价值不在于篇幅，而在于**精准**：用最简洁的语言传递 Claude 无法从代码中自行领悟的关键信息。推荐从 `/init` 生成初稿开始，围绕“常用命令、架构边界、编码规范、工作流、已知坑”持续迭代；在大型项目中善用子目录 `CLAUDE.md` 和 `.claude/rules/` 的按路径加载机制；对必须强制的规则，再配合 Hooks 形成“引导 + 强制”的双层保障。这样，Claude Code 才能成为一个真正理解项目、遵循规范、减少返工的高效开发伙伴。


## 4. SKILL 


### 4.1. 什么是 SKILL

SKILL 是 Claude Code 的模块化能力扩展机制。一个 Skill 本质上是一个包含 `SKILL.md` 文件的文件夹，Claude 在任务需要时自动加载，或由你通过 `/skill-name` 显式调用。Skill 可以封装重复性指令、多步骤工作流、领域知识，乃至可执行脚本。

Skill 与 CLAUDE.md 的关键区别在于**加载时机**：CLAUDE.md 的内容每个会话都会进入上下文，而 Skill 的正文只在被触发时才加载，因此可以容纳较长的参考资料而不产生常驻 Token 成本。

Skill 适合的场景很明确：当你反复把同一套检查清单、操作步骤或规范粘贴进对话时，就应该把它固化成一个 Skill。

### 4.2. SKILL 的目录结构与存储位置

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

### 4.3. SKILL.md 的结构：YAML Frontmatter + Markdown Body

每个 `SKILL.md` 由两部分组成：顶部的 YAML frontmatter（`---` 包裹），和其后的 Markdown 正文。

#### 4.3.1. Frontmatter 必填字段与可选字段总表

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

#### 4.3.2. 可选字段详解与实战 Demo

下面按**实际使用场景**分组解释这些字段，最后用一个完整的 Skill 把主要字段串起来。

##### 4.3.2.1. 一、触发与调用控制

这类字段决定**谁可以调用 Skill、在什么条件下调用**。

`when_to_use` 是对 `description` 的补充，用于放置触发短语或示例请求。`description` 建议精炼说明“做什么 + 何时用”，而 `when_to_use` 可以容纳更多口语化的触发表达，两者在列表展示时**合计截断到 1,536 字符**，因此关键触发词应靠前。

`disable-model-invocation` 设为 `true` 时，Claude **不会自动加载**该 Skill，用户也不能通过 `/name` 之外的途径间接触发；它同时会阻止该 Skill 被预加载到子代理中。典型场景是部署、发布、批量删除等**副作用明确、时机敏感**的操作。

`user-invocable` 设为 `false` 时效果相反：Skill **从 `/` 菜单隐藏**，用户不能手动输入 `/name` 调用，但 Claude 仍可自动加载。适合“背景知识型”Skill——你希望 Claude 在相关任务中自动使用，但不希望它成为用户需要记住的命令。

`paths` 用 glob 模式**限制自动激活的文件范围**。例如只希望在修改 `src/api/**` 下的文件时才自动触发某个 API 规范 Skill，就可以设置 `paths: "src/api/**/*.ts"`。这避免了 Claude 在无关文件上加载无关 Skill。

`argument-hint` 和 `arguments` 配合使用，服务于**带参数的 Skill**。`argument-hint` 是纯展示字段，在 `/` 自动补全时提示用户应传什么参数，如 `"[issue-number]"`；`arguments` 则声明命名参数，使正文中的 `$issue`、`$pr_number` 等变量可以被替换。

##### 4.3.2.2. 二、工具权限控制

`allowed-tools` 让 Claude 在该 Skill 的**当前 turn 内免权限提示**使用指定工具。它**不限制**工具的可用性——未列出的工具仍然可用，只是走正常的权限流程；它只是把常用工具“预授权”，减少交互摩擦。支持空格分隔字符串或 YAML 列表，也支持带过滤的通配写法，如 `Bash(git *)`。

`disallowed-tools` 是反向控制：Skill 激活期间**从 Claude 的工具池中移除**指定工具。适合后台循环或自主型 Skill，例如一个不需要与用户交互的后台任务可以禁用 `AskUserQuestion`，防止 Claude 停下来等待用户输入。

需要注意：声明 `allowed-tools` 或 `hooks` 的 Skill 在**首次使用前会触发用户审批**，运行时将其视为权限提升请求。

##### 4.3.2.3. 三、执行环境与模型控制

`model` 覆盖执行该 Skill 时使用的模型。可接受别名（`haiku`、`sonnet`、`opus`）、完整模型 ID，或 `inherit`（默认，沿用主对话模型）。适合把轻量级查找类 Skill 固定到 `haiku`，把深度分析类 Skill 固定到 `sonnet` 或 `opus`，从而在不影响主对话的前提下控制成本与能力。

`effort` 覆盖推理努力等级，可选 `low` / `medium` / `high` / `xhigh` / `max`，具体可用等级取决于模型。缺省时继承会话当前等级。简单格式化类 Skill 可以设 `low`，复杂审查或研究类 Skill 可以设 `high`。

`context: fork` 让 Skill 在**隔离子代理**中运行，Skill 正文成为子代理的任务提示，子代理拥有独立上下文，结束后只返回结果摘要。`agent` 进一步指定子代理类型：`Explore`（只读、适合快速搜索）、`Plan`（只读、适合规划前调研）、`general-purpose`（全工具、适合复杂多步任务），或 `.claude/agents/` 下的自定义代理名。

`shell` 决定内联 `` !`command` `` 动态注入命令使用哪种 shell，默认 `bash`，Windows 环境可设为 `powershell`。

##### 4.3.2.4. 四、生命周期与标准字段

`hooks` 允许为 Skill 定义**作用域限于该 Skill 生命周期**的 hooks，格式与 `.claude/settings.json` 中的 hooks 一致，支持 `command`、`http`、`prompt`、`agent` 四种类型，退出时自动清理。典型用法是在每次 `Bash` 调用前执行安全检查脚本。

`license`、`compatibility`、`metadata` 是 Agent Skills 标准字段。Claude Code **接受但不主动解析**它们；它们的主要用途是跨平台分发或供外部工具链读取。例如 `metadata` 可以用来存 `version`、`owner` 等自定义信息，Claude Code 不会对其内容做任何动作，但你的 CI 或内部工具可以从 `SKILL.md` 中读取。

##### 4.3.2.5. 实战 Demo：一个带自动激活限制、工具预授权、子代理隔离和参数处理的审查 Skill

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

#### 4.3.3. Markdown Body

正文是 Claude 在 Skill 被触发后遵循的指令。核心原则是**简洁**：官方建议正文控制在 **500 行以内**，超过时把细节拆分到 `references/` 等支持文件中。

正文只写“能把 Claude 拉出默认行为”的信息。如果 Claude 在没有任何指令时本来就会做某件事，就不必在 Skill 里重复。

### 4.4. 渐进式披露：为什么装很多 Skill 也不爆 Token

Skill 的核心设计是**渐进式披露（Progressive Disclosure）**，内容分三层按需加载：

| 层级 | 内容 | 加载时机 | Token 成本 |
| :--- | :--- | :--- | :--- |
| **第一层** | frontmatter 中的 `name` + `description` | 会话启动时**始终加载** | 约 100 tokens/Skill |
| **第二层** | `SKILL.md` 正文 | Skill 被触发时 | 通常 < 5K tokens |
| **第三层** | `scripts/`、`references/`、`assets/` | 被正文引用时才读取 | 读取前不占 Token |

这意味着你可以安装几十个 Skill，平时只付出每个约 100 tokens 的元数据成本。只有当任务真正命中某个 Skill 的 `description` 时，它的正文才会进入上下文。脚本更是特殊：Claude 执行脚本时，脚本代码本身**不进入上下文**，只有输出结果消耗 Token。

### 4.5. 创建你的第一个 Skill：5 分钟上手

下面创建一个 `summarize-changes` Skill，用于总结未提交的 git 变更并标记风险。

#### 4.5.1. 第 1 步：创建目录

```bash
mkdir -p ~/.claude/skills/summarize-changes
```

#### 4.5.2. 第 2 步：编写 SKILL.md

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

#### 4.5.3. 第 3 步：测试

在任意 git 项目中做一个小修改，然后启动 Claude Code，用两种方式测试：

- **自动触发**：问“我改了什么？”，Claude 应根据 `description` 匹配并加载 Skill；
- **手动调用**：输入 `/summarize-changes`。

### 4.6. 调用控制：让 Claude 自动用，还是只允许你手动用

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

### 4.7. 进阶：子代理执行与动态上下文

#### 4.7.1. 在隔离子代理中运行 Skill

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

#### 4.7.2. 动态上下文注入

`` !`command` `` 语法在正文中执行 shell 命令并内联输出。适合把实时数据（git diff、文件列表、环境信息）拉入 Skill，使指令基于真实状态而非 Claude 的猜测。

### 4.8. 调试与故障排查

Skill 配置后“不生效”通常不是 Skill 本身的问题，而是加载或触发环节出了偏差。按以下顺序排查。

#### 4.8.1. 先确认 Skill 是否被加载

- 在 Claude Code 中输入 `/skills`，查看 Skill 是否出现在列表中，以及它是否带有“user-only”标记（意味着 `disable-model-invocation: true`）。
- 使用 `/context` 查看哪些 Skill 的元数据实际进入了上下文。
- 运行 `/doctor` 做安装与配置检查，或使用 `/skill-doctor` 查看 Skill 的使用情况与上下文成本。

#### 4.8.2. 常见问题速查

| 现象 | 最可能的原因 | 处理 |
| :--- | :--- | :--- |
| Skill 不在 `/skills` 中 | 文件放错目录，或 `SKILL.md` 不在 Skill 根目录 | 确认路径为 `<location>/skills/<name>/SKILL.md`，且文件名全大写 |
| 出现在列表中但 Claude 从不自动调用 | `disable-model-invocation: true`，或 `description` 与你的表达方式不匹配 | 检查 `/skills` 标记；重写 `description`，覆盖你实际会说的触发词 |
| 修改后行为没变化 | 会话已加载旧正文 | 新建会话，或使用 `/reload-skills`（v2.1.152+）重新扫描 |
| 子代理中 Skill 不生效 | 子代理不继承主会话的 Skill 上下文 | 在子代理的 `skills` 字段中显式预加载，或通过 Skill 工具动态调用 |

#### 4.8.3. 用 transcript 定位

当自动触发失败时，检查 transcript（AI 的执行日志）——如果 Skill 根本没有出现在加载记录中，说明问题在 `description` 匹配，而不是 Skill 正文写得不好。

### 4.9. 最佳实践

**从“重复”出发，不从“可能性”出发。** 只有当某套指令你已经反复粘贴过多次，或者 CLAUDE.md 中的某段内容已经膨胀成“流程”而非“事实”时，才值得抽取为 Skill。

**description 按“触发词”写，不按“功能描述”写。** Claude 匹配的是用户的语言。把你实际会说的关键词（“review”“看看这个 PR”“有没有风险”）写进 description，比抽象概括“代码质量审查”有效得多。口语化的触发短语可以放进 `when_to_use`。

**正文保持精简，细节下沉到支持文件。** 正文接近 500 行时，把详细的规范、示例、API 参考拆分到 `references/`，并在正文中用相对链接引用。Claude 只在需要时才读取这些文件。

**用脚本封装确定性操作，而不是让 Claude 每次生成代码。** 格式校验、文件处理、数据转换这类“同样的输入必然得到同样输出”的操作，写成脚本放在 `scripts/` 中。Claude 只负责调用和解读结果，脚本代码不进入上下文，既省 Token 又提高可靠性。

**任务型 Skill 加 `disable-model-invocation: true`。** 部署、发布、批量删除等操作不应由 Claude 自主决定触发。显式手动调用是更安全的边界。

**修改 Skill 后先刷新再验证。** Skill 支持热重载，但已加载的正文不会自动更新。修改后重新调用 Skill 并核对它实际读到的指令，必要时开新会话排除旧正文的影响。


## 5. Claude Code SubAgent：把探索过程隔离到独立工作区

### 5.1. 什么是 SubAgent

SubAgent（子代理）是 Claude Code 中**拥有独立上下文窗口的专门化 AI 助手**。主对话通过 Agent 工具把一项任务委托给它，它在自己的窗口里完成工作，**只把最终摘要返回主对话**，中间的搜索、读文件、跑命令过程不进入主上下文。

这个机制的本质不是“多一个 Agent 帮忙”，而是**上下文卫生**：把必须发生、但留在主窗口就是污染的探索过程，隔离到独立工作区，主窗口只拿回结果。一次子代理可能读 20 个文件、跑 30 次搜索，主会话完全不看见过程，只接收 3 行结论。

SubAgent 的四个核心价值：

- **保留上下文**：把探索和实现留在主对话之外；
- **强制执行约束**：限制子代理可以使用的工具；
- **复用配置**：用户级子代理跨项目生效，领域专用系统提示词可复用；
- **控制成本**：把轻量任务路由到 Haiku 等更快、更便宜的模型。

Claude 依靠每个子代理的 `description` 决定何时委托。所有子代理的 `description` 会**常驻主上下文**——合并超过约 15,000 tokens 时 Claude Code 会发出警告。因此 `description` 要短，细节放到只在子代理执行时才加载的系统提示词中。

### 5.2. 存放位置与作用域

子代理以 Markdown 文件定义，按作用域放在不同目录：

| 作用域 | 路径 | 生效范围 |
| :--- | :--- | :--- |
| **项目级** | `.claude/agents/<name>.md` | 当前仓库，可提交 Git 共享 |
| **用户级** | `~/.claude/agents/<name>.md` | 当前用户的所有项目 |
| **插件级** | `<plugin>/agents/<name>.md` | 插件启用处 |

项目级子代理的发现方式是**从当前工作目录向上扫描**，沿途每个 `.claude/agents/` 都会被发现。同名时用户级与项目级的优先级需以实际版本为准；插件子代理使用命名空间隔离，且 `permissionMode`、`hooks` 等字段在插件子代理中会被忽略。

### 5.3. 文件格式与 Frontmatter 字段

一个子代理文件由 YAML frontmatter 和 Markdown 正文（系统提示词）组成。**只有 `name` 和 `description` 是必填字段**，其余全部可选。

| 字段 | 必需 | 取值与说明 |
| :--- | :--- | :--- |
| `name` | 是 | 子代理标识，调用与路由使用 |
| `description` | 是 | 何时委托给它；**常驻主上下文**，务必简短 |
| `tools` | 否 | 工具白名单，逗号分隔字符串或 YAML 列表；省略则继承子代理可用的全部工具 |
| `disallowedTools` | 否 | 工具黑名单；与 `tools` 同时设置时**先应用黑名单**，再从剩余池解析白名单 |
| `model` | 否 | `sonnet`、`opus`、`haiku`、`fable`、完整模型 ID，或 `inherit` |
| `permissionMode` | 否 | `default`、`acceptEdits`、`auto`、`dontAsk`、`bypassPermissions`、`plan` |
| `maxTurns` | 否 | 最大 agentic 轮次，到达后停止，用于成本上限 |
| `hooks` | 否 | 作用域限于该子代理生命周期的 hooks |
| `skills` | 否 | 启动时预加载的 Skill 名称列表 |

Claude Code **会忽略无法识别的字段且不报错**，所以字段名拼写错误不会导致加载失败，只会静默失效——排查时值得留意。camelCase 字段（如 `maxTurns`、`disallowedTools`）必须与表格完全一致。

模型选择存在一条优先级链：`CLAUDE_CODE_SUBAGENT_MODEL` 环境变量（最高）> 定义中的 `model` 字段 > 继承主对话模型。把纯研究型子代理设为 `model: haiku`，需要与主会话同等能力的子代理保持省略或 `inherit`，是最常见的成本控制手法[reference:12]。

### 5.4. 内置 SubAgent

Claude Code 自带三个内置子代理，Claude 在适当时自动使用，无需手动指定：

| 内置类型 | 工具与模型 | 用途 |
| :--- | :--- | :--- |
| **Explore** | 含 Bash 与 MCP，**不含** Edit、Write、NotebookEdit；快速只读 | 文件发现、代码搜索、代码库探索 |
| **Plan** | 含 Bash 与 MCP，不含写工具 | 在 plan mode 中设计实现方案 |
| **general-purpose** | 全部工具，默认继承父对话模型 | 需要探索 + 修改的复杂多步任务 |

Explore 和 Plan **启动时不加载 CLAUDE.md 与 git status 快照**，以保持研究快速、成本低廉。调用 Explore 时 Claude 会指定彻底程度：`quick`、`medium` 或 `very thorough`。

内置名称可以被覆盖：定义一个名为 `Explore` 的用户级或项目级子代理，它会取代内置版本并保留自己的 `model` 字段——这正是把探索固定到 `haiku` 的常见做法。

### 5.5. 创建第一个自定义 SubAgent

下面创建一个只读的代码审查子代理，用于在不污染主对话的前提下检查变更。

**第 1 步：创建目录与文件**

```bash
mkdir -p .claude/agents
```

**第 2 步：编写 `.claude/agents/code-reviewer.md`**

```markdown
---
name: code-reviewer
description: 审查代码变更的正确性、安全性和测试覆盖。在代码修改完成后主动使用。
tools: Read, Grep, Glob, Bash
model: sonnet
maxTurns: 20
---

你是代码审查专家。逐文件检查以下方面：

1. 正确性与潜在回归；
2. 安全风险：注入、越权、敏感信息泄露；
3. 新增逻辑是否有对应测试；
4. 按严重程度输出问题列表，附带文件路径、行号和证据。

只报告你实际在代码中看到的问题，不要推测未读到的内容。
```

几点说明：

- `tools` 限定为只读与搜索工具，**没有 Edit、Write、Agent**，从配置层面阻止它修改文件或再派生下级；
- `maxTurns: 20` 为审查设了轮次上限，避免失控消耗；
- `description` 中的“在代码修改完成后主动使用”是鼓励自动委托的写法[reference:17]。

**第 3 步：加载与验证**

在会话中输入 `/agents`，确认 `code-reviewer` 出现在列表中。需要注意的是：**通过 `/agents` 对话框创建或编辑的变更立即生效**，但直接写入磁盘的文件在运行中的会话里可能需要重启 Claude Code 才会被加载。

随后用自然语言委托测试，例如“用 code-reviewer 审查刚才的改动”。如果它没有出现，先检查文件路径与文件名是否匹配、文件是否为合法 Markdown、`name` 是否与调用名一致。

### 5.6. Fresh SubAgent 与 Fork：两种上下文继承策略

这是使用 SubAgent 时最关键的一个选择。

**Named / fresh 子代理**从一个**全新的隔离上下文窗口**开始。它看不到你的对话历史、已调用的 Skill、已读取的文件，只拿到委托时传入的提示词和子代理定义中的系统提示词。

**Fork** 继承**到目前为止的整个对话**：同样的系统提示词、工具、模型和消息历史。它的工具调用不进入主对话，只有最终结果返回，主上下文保持干净。

| | Fork | Named SubAgent |
| :--- | :--- | :--- |
| 上下文 | 继承完整对话历史 | 全新上下文 + 委托提示 |
| 系统提示词与工具 | 与主会话相同 | 来自子代理定义文件 |
| 模型 | 与主会话相同 | 来自 `model` 字段 |
| Prompt Cache | **与主会话共享** | 独立缓存 |

Fork 的一个实际优势在成本：因为系统提示词和工具定义与父会话完全一致，它的首次请求会复用父会话的 prompt cache，对需要相同上下文的任务比新建子代理更便宜。但 fork 也会**继承主对话中的噪音**，因此不适合作为默认选项。

使用 `/subtask` 启动 fork：

```text
/subtask draft unit tests for the parser changes so far
```

Fork 出现在提示符下方的面板中后台运行，完成后结果作为消息回到主对话。用 `↑`/`↓` 切换行、`Enter` 打开 transcript 并发送后续消息、`x` 停止或关闭、`Esc` 返回输入框。

**选择建议**：查找代码模式、搜索影响面、阅读一批文件，用 fresh SubAgent；安全审查、性能审查、测试覆盖率检查，用 fresh SubAgent 配明确任务描述；已有很长项目背景且子任务必须继承这些约束时，按需用 fork；父窗口已经很乱时，先清理主任务再考虑拆分，而不是用 fork 继承噪音。

### 5.7. 并行研究与嵌套边界

**并行**是 SubAgent 的天然能力：对相互独立的调查生成多个子代理同时工作，每个独立探索各自领域，完成后结果回到主对话由 Claude 综合。但每个子代理都会消耗自己的 token，且各自返回详细结果可能显著占用上下文，所以并行适合**彼此独立**的调查路径，不适合需要持续共享中间状态的任务。

**嵌套**：子代理默认可以再派生自己的子代理，**最深 5 层**（v2.1.172 起放开）。到达深度上限时，除 fork 外所有子代理的 Agent 工具会被收回，只能自己完成委托的工作并返回一份摘要[reference:27]。

嵌套适合“树形”而非“线性”的任务——顶层 reviewer 对同一个 diff 分别派发 security、perf、style 三个专项 sub-reviewer；或探索 monorepo 时每个 `packages/*` 目录带着自己的约定单独探索，叶子摘要逐层上卷。**不适合**的场景同样明确：五个有依赖关系的步骤应塞进一个子代理配 `maxTurns`，而不是拆成五次嵌套调用；嵌套只能上下传递，**不能横向通信**，需要并行 worker 互相沟通时应使用 agent teams；叶子只调一个 Read 或 Grep 时，不值得花一整套 system prompt 去启动子代理[reference:29]。

一个实用的 stop rule：动手嵌套前先预估叶子摘要的规模。如果不到约 500 tokens，或者父代理用两次 tool call 就能自己产出，就不该嵌套。嵌套划得来的前提是**叶子做了有意义的工作，并返回有意义的压缩答案**[reference:30]。

嵌套还有几条硬约束：每层有独立的 200K 上下文窗口，密集分叉时 token 消耗可能达到约 7 倍；不能跳过 `tools`、`model`、`maxTurns` 的配置，默认从父级继承；嵌套子代理中不能使用 `EnterPlanMode` 或 `AskUserQuestion`，因为这些工具依赖主线程状态；单独停止父代理而不连带停止其后代也做不到[reference:31]。

### 5.8. 工具权限的精确控制

`tools` 是白名单，省略时继承子代理可用的全部工具。一旦显式列出，**未列出的 Edit、Write、Agent 以及任何 MCP 工具都不可用**。

`disallowedTools` 是黑名单。两者同时存在时，**黑名单先应用**，然后白名单在剩余池上解析；同时出现在两个列表中的工具会被移除。

一个容易踩的坑：`disallowedTools` 中的带过滤写法（如 `Bash(git push *)`）会**移除整个 Bash 工具**，而不只是匹配的命令。想保留 Bash 但阻止特定命令，应在 `permissions.deny` 中添加 Bash 规则。

MCP 工具支持服务器级模式：`mcp__<server>` 与 `mcp__<server>__*` 等价，分别授予或移除该服务器暴露的全部工具。MCP 工具名**大小写敏感**，写错不会报错，只会静默不匹配。

解析行为需要了解：**匹配不到任何工具的单个条目会被丢弃，其余授权仍然生效**；但当**所有条目都解析为空**时，子代理会拒绝启动，错误信息会按 `unrecognized` 与 `recognized but matched no tools in this session` 分组列出失败条目。如果 `tools` 只包含 MCP 条目而该服务器未连接，子代理同样无法启动——因此建议任何子代理至少保留一个非 MCP 工具。

嵌套场景还有一个额外要求：父级子代理的 `tools` 白名单中**必须包含 Agent 工具**，否则它无法派生下级。如果想限制它能派生的类型，使用 `Agent(name1, name2)` 形式[reference:37][reference:38]。

### 5.9. 调试与故障排查

**子代理没有出现在 `/agents` 中**：最常见的原因是文件是直接写入磁盘的，而当前会话没有重新扫描。`/agents` 对话框内的编辑立即生效，磁盘文件则需要重启会话或通过 `/agents` 重新加载。同时确认文件在 `.claude/agents/` 或 `~/.claude/agents/` 下、为合法 Markdown、`name` 与调用名一致。

**子代理启动失败并提示零工具**：`tools` 列表中每个条目都没有解析到实际工具。检查拼写、大小写（MCP 工具名敏感），以及 MCP 服务器是否处于连接状态。

**父级无法派生下级**：检查父级 `tools` 中是否包含 Agent；确认版本是否支持嵌套（v2.1.172 及以上）；`Agent(...)` 括号内的类型列表在某些版本中可能被忽略，运行时仍可派生任意已注册类型，需要配合 `permissions.deny` 做真正的限制[reference:41]。

**自动委托没有发生**：Claude 靠 `description` 匹配。把用户实际会说的触发短语写进 `description`，并在需要鼓励主动委托时加入 “use PROACTIVELY” 或 “MUST BE USED” 这类措辞[reference:42]。同时检查子代理的 `description` 合并 token 是否已接近 15,000 的警告线。

**结果没有回到主对话或看起来“卡住”**：子代理结束后只返回摘要。如果期望的是可执行的任务而不是“读一读这些资料”，确认系统提示词写成了明确的动作步骤。始终检查子代理报告——静默失败很难调试，忽略日志是最常见的反模式之一。

### 5.10. 最佳实践

**把“会污染主窗口的工作”作为委托信号。** 判断标准不是“任务难不难”，而是“中间过程是否值得留在主对话里”。跑测试、抓文档、处理日志、批量搜索这类输出密集的操作，是子代理最自然的用例[reference:45]。

**description 短，系统提示词详。** `description` 常驻主上下文，`system prompt` 只在子代理执行时加载。把触发条件写进 `description`，把详细规范、检查清单、输出格式放进正文。

**按任务能力选模型，而不是一律用最强模型。** 纯研究/探索型子代理设 `model: haiku`；需要与主会话同等推理能力的保持省略或 `inherit`；成本敏感时用 `maxTurns` 设上限，而不是事后补救[reference:46][reference:47]。

**只读代理不给写工具，这是配置层面的护栏。** 审查、探索、分析类子代理的 `tools` 中不应出现 Edit、Write、Agent。工具白名单比系统提示词中的“请不要修改”可靠得多。

**fresh 是默认，fork 是按需。** 大多数委托场景只需要一份清晰的任务描述。只有在子任务确实需要继承长对话背景，或需要从同一起点并行尝试多个方案时，fork 才划算——并且要接受它会继承噪音。

**嵌套前先算账。** 嵌套是带 5 帧栈上限的递归，每一帧都有自己的 system prompt 和模型，中间上下文都要花 token 且跑完即弃。任务本身是树形、叶子摘要有意义时才嵌套；线性依赖步骤用单个子代理加 `maxTurns`[reference:50]。

**把权限变更当作安全审查。** 修改 `permissions.deny` 的严肃程度应等同于修改 `permissions.allow`，尤其是 `disallowedTools` 的“整个工具被移除”语义与带过滤写法的差异，值得在改动前确认实际效果[reference:51]。