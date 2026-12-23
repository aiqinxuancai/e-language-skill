# AutoLinker 功能与设置

本文补充 AutoLinker 内置 AI 和 IDE 菜单功能的使用入口。涉及 MCP、无头编译或项目级配置编译时，分别阅读 [autolinker-mcp.md](autolinker-mcp.md)、[autolinker-headless-compile.md](autolinker-headless-compile.md) 和 [autolinker-project-build.md](autolinker-project-build.md)。

## 安装和兼容性

1. 从 Release 获取最新版 `AutoLinker.fne`，放入易语言安装目录的 `lib`，在支持库设置中启用并重启 IDE。
2. 兼容性按具体功能和实际 ABI 检查判断；原生窗口恢复已验证的版本见 [窗口参考](autolinker-native-windows.md)，不要用单一 IDE 版本概括全部工具。Windows 7 不在支持范围内。
3. 已安装版本优先使用“工具菜单 → AutoLinker 设置 → 关于 → 组件更新”更新相应组件。替换正在加载的 `AutoLinker.fne` 前必须退出 IDE。安装匹配版本的 `<易语言目录>/tools/EideCore.exe` 后，可按需选择独立编译后端，见 [MCP 编译说明](autolinker-mcp.md#ide-与-eidecore-后端)。

5.5.4 修复了不同 DPI 感知级别的窗口共用 WebView2 用户数据而导致的控制器创建故障，也改进了特殊卷路径下的技能、暂存目录和工作区镜像处理。遇到这些旧版本问题时，先更新组件后复测。[5.5.4 发布说明](https://github.com/aiqinxuancai/AutoLinker/releases/tag/5.5.4)

5.5.5 起，AutoLinker、e-packager 和 EideCore 的更新包以及技能仓库依次尝试 `edgeone.gh-proxy.com`、`gh-proxy.com` 和 GitHub 原地址，无需配置。失败的镜像在当前 IDE 进程内停用 10 分钟。`fetch_url` 和 `extract_web_document` 抓取 GitHub 文件时先访问原地址，网络故障或限流时才改用镜像，此时 `final_url` 是镜像地址。

AutoLinker 会按需创建运行目录，不需要预先复制配置文件：

| 用途 | 路径 |
| --- | --- |
| 持久化根目录 | `{易语言安装目录}\\AutoLinker\\` |
| AI 配置 | `{易语言安装目录}\\AutoLinker\\AIConfig.json` |
| 日志 | `{易语言安装目录}\\AutoLinker\\Log\\` |
| 全局 SKILL | `{易语言安装目录}\\AutoLinker\\Skills\\` |
| 其他功能配置 | `{易语言安装目录}\\AutoLinker\\Config\\` |
| 临时缓存/镜像 | `%TEMP%\\AutoLinker\\` |

这里的“易语言安装目录”是当前 `e.exe` 所在目录，不是工程 `.e` 所在目录。工程级规范文件为 `.e` 旁的同名 `{文件名}.AGENTS.md`；工程级技能位于 `<工程目录>\\.agents\\skills\\`。

## 内置 AI 对话

左侧“AutoLinker AI 对话”页可直接描述需求，AutoLinker 会按当前 IDE 工程上下文搜索、读取和修改代码。输入 `$skillname` 可让当前轮次强制使用指定技能。

### 图片、计划和目标

- 图片可从输入区选择、粘贴或拖放；单条消息最多 10 张，单个原始文件不超过 20 MB。发送前确认当前模型确实支持图像理解；“自动识别模型能力”是默认选项。
- 计划模式用于调查、方案比较和高影响修改审批。计划阶段只能探索、读取和设计方案，不能写源码、回滚、编译或执行本地命令；提交后必须由用户批准才实施。
- 在输入区的模式菜单选择“目标”，输入目标并按 Enter 启动。目标栏可暂停、恢复、编辑或清除。开始新目标前先清除现有目标。计划模式期间暂停目标推进和计时。[上游对话操作说明](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/skills/autolinker-usage/SKILL.md)

### 会话和变更审阅

- 输入 `@` 选择工程页面或文件，输入 `$` 选择已安装的技能。历史消息可按轮次回退或分叉为独立会话，回退时可选择同步恢复该轮前的项目快照。
- 本轮有成功的工程写入时（包括资源和长文本常量的增删），可在“本轮变更汇总”审阅同一文件合并后的差异。普通源码页可单页回滚，也可在具备轮前快照时整轮恢复。[上游会话与审阅配置](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/CONFIG.md)

代码编辑器的右键菜单可优化当前函数、添加注释、翻译函数或变量名、翻译选中文本，并按当前页类型添加代码。鼠标后退键可回到上一个修改位置。

## AI SKILL 和工程规范

通过“工具菜单 → AutoLinker 设置 → SKILL”或对话页顶部的 SKILL 入口管理技能。全局技能位于 `{易语言安装目录}\\AutoLinker\\Skills\\`，工程级技能位于 `<工程目录>\\.agents\\skills\\`；同名工程级技能优先。支持本地目录、`SKILL.md`、ZIP、skills.sh 和 GitHub URL，安装技能不会自动执行其中脚本。

本地目录或 `SKILL.md` 可选择复制安装或引用原路径；引用后原文件修改在刷新设置或下一轮对话时生效，移除引用只注销配置，不删除源目录。ZIP 只能复制安装。GitHub 安装支持公开仓库及 `tree` / `blob` 地址，不读取 GitHub Token；多技能仓库需选择具体技能。

在“提示词配置 → 项目规范 (AGENTS.md)”编辑与工程同名的规范文件，供内置 AI 使用。“系统提示词”页可新建和切换多套全局提示词，配置独立于模型端点。

## 其他设置页

统一入口是“工具菜单 → AutoLinker 设置”：

| 页面 | 用途 |
| --- | --- |
| 模型配置 | 模型端点、端点分组、接口协议、Base URL、API Key 和模型能力 |
| 提示词配置 | 项目规范、项目记忆和全局系统提示词 |
| AI 其他设置 | 在“常规与搜索”配置源码编辑、编译、联网搜索和命令白名单，也可管理只读子代理、生命周期 Hooks 与桌面通知 |
| MCP | “本地服务”管理外部 Agent 的访问权限，“AI 对话接入”管理内置 AI 使用的第三方 MCP 服务 |
| SKILL | 安装和管理全局或工程级技能 |
| AI 对话配色 | 选择或编辑内置/自定义对话配色 |
| 链接器自动切换 | 维护多套 `link.ini`，在“主菜单 → 编译”切换 |
| 模块自动切换 | 编译时使用静态 EC，调试时使用动态 EC，配对文件放在同一目录 |
| 核心库函数重写 | 为静态链接维护覆盖核心库函数的 `.lib` 规则 |
| 编译配置 | 维护项目级“按配置编译”，详见 [autolinker-project-build.md](autolinker-project-build.md) |
| 备份与恢复 | 按 AI 对话、定时快照、MCP/内部工具写入三类管理内存工程快照 |
| IDE 增强 | 调整编译日志 Hook 和调试输出路径 |
| 关于 | 查看版本、项目链接和组件更新 |

核心库重写只适用于明确的 32 位静态链接场景；自有 `.lib` 通常需要关闭 `/GL`，并接受链接器 `/FORCE` 带来的告警。不要把它和普通 MCP 编译参数混为一谈。

工具菜单还提供“打开项目目录”“打开 AutoLinker 配置目录”“打开易语言目录”。

### 对话权限、通知、记忆与 Hooks

- 在内置 AI 对话的权限菜单可选“手动”“只读”“自动允许源码修改”“命令白名单”“全自动”。源码写入和本机命令按各自规则处理。对白名单前缀的管理位于“AI 其他设置 → 常规与搜索”。外部客户端的访问权限见 [MCP 工作流](autolinker-mcp.md#服务与会话)。
- 5.6.0 起，“全自动”不再弹出任何工具审批。源码写入、保存、编译、外部 MCP 工具和本机命令都直接执行，包括删除文件、结束进程、`git reset --hard` 和强制推送。旧版本会对越界删除等操作要求确认，升级后没有这层保护。仅在信任当前任务且工程已有备份或版本管理时启用。计划模式提交的方案仍需用户批准。[5.6.0 发布说明](https://github.com/aiqinxuancai/AutoLinker/releases/tag/5.6.0)
- `format`、`diskpart`、`shutdown`、PowerShell `-EncodedCommand` 等命令在所有模式下都直接拒绝，并把原因返回给 AI。删除、结束进程等破坏性命令在“只读”下被拦截，在“手动”“自动允许源码修改”“命令白名单”下需要确认，且不能加入白名单。
- 5.6.0 新增桌面通知，仅在 IDE 不在前台时显示，默认开启。在“AI 其他设置 → 桌面通知”可关闭全部通知，或分别设置审批请求、AI 询问、会话中断和正常停止，也可预览效果。点击通知返回 IDE 处理。
- 项目跨会话记忆默认开启，读取项目旁的 `{文件名}.MEMORY.md`。在“提示词配置 → 项目记忆 (MEMORY.md)”可编辑文件，聊天中提炼的候选须在审阅卡片点击“确认写入记忆”才会落盘。
- 内置只读探索子代理 `explore_codebase` 可在隔离上下文中检索工程或分析外部模块。可单独指定端点或端点分组，并设置探索轮数。子代理工具范围限于只读检索和外部模块的临时解包。
- 生命周期 Hooks 支持 `PreToolUse`、`PostToolUse` 和 `Stop`。全局文件位于 `AutoLinker/hooks.json`，项目文件位于 `.autolinker/hooks.json` 或 `{文件名}.hooks.json`。项目级 Hook 首次发现或内容变更时，须确认信任，可在“AI 其他设置 → 生命周期 Hooks”管理。[上游记忆、子代理与 Hooks 配置](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/CONFIG.md#-项目跨会话记忆只读子代理与生命周期-hooks)

## 备份与恢复

快照包含 IDE 未保存内容，保存在源文件旁的 `{完整文件名}.BAK`（如 `项目.e.BAK`），不覆盖原工程，需工程已有磁盘路径。AI 对话备份默认开启并保留 10 份；定时和工具写入前备份默认关闭、各保留 20 份，定时默认 5 分钟。三类分别计数，保留量可设 1–1000。

定时快照会在编译、调试、恢复、工具事务或模态窗口期间延后；读取、差异预览和编译不触发工具写入前备份。备份失败记日志但不阻止原操作，不应假设每次写入必有可用快照。恢复依赖原生恢复 ABI 校验，恢复前会保留安全快照；窗口事务的自动回滚与 TXT 页 `restore_file_snapshot` 是不同机制。

## AI 服务配置边界

在“工具菜单 → AutoLinker 设置 → 模型配置”填写服务商的协议、Base URL、模型和 API Key，再执行连通性测试。配置可按端点分组。某端点遇到限流、连接故障等错误且用尽重试时，按分组顺序切换到下一端点，并沿用已执行工具的结果。跨协议切换时以历史摘要继续。[分组故障转移发布说明](https://github.com/aiqinxuancai/AutoLinker/releases/tag/5.4.10)

联网搜索平台在“AI 其他设置 → 常规与搜索”配置。`search_web` 默认使用 Keenable，也可选已启用的 Brave Search、Serper、SerpApi 或 Tavily。模型端点和搜索平台各自管理密钥。在“MCP → AI 对话接入”可配置第三方 MCP 的传输方式、工具过滤和授权，支持远程 HTTP 服务的 OAuth 登录。[上游模型与 MCP 配置](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/CONFIG.md)
