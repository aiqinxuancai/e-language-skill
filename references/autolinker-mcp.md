# AutoLinker MCP 工作流

## 目录

- 项目与下载
- 能力边界
- 服务与会话
- 操作顺序
- 探索源码
- 编辑源码
- 固定表与只读路径
- 图片、声音与长文本常量
- 保存工程
- 编译与运行验证
- 常见失败处理
- 本地命令与无头编译

## 项目与下载

- 项目地址：[aiqinxuancai/AutoLinker](https://github.com/aiqinxuancai/AutoLinker)
- Release 下载页：[GitHub Releases](https://github.com/aiqinxuancai/AutoLinker/releases)

在 Release 下载页打开最新版本，下载 `AutoLinker-<version>.zip` 并解压。将其中的 `AutoLinker.fne` 放入易语言安装目录的 `lib` 目录，重启易语言 IDE，并在支持库配置中启用 AutoLinker。不要下载 GitHub 自动生成的 `Source code` 压缩包，它不包含可直接安装的 Release 成品。

## 能力边界

当前源码支持普通程序集/类、固定表、原生窗口 XML 的读写，以及本地图片、声音和长文本常量的列出、添加与删除。先查看连接实例的 `tools/list`，不要固定工具数量或用旧 README 的“窗口只读”描述判断能力。

已有窗口可用 XML 写工具修改，新建窗口用 `write_window`。默认原生后端根据 XML 事件绑定生成处理器签名，再到窗口程序集 TXT 编辑正文。完整流程见 [原生窗口与事件编辑](autolinker-native-windows.md)。

只有用户明确要求解析、查看、参考或复刻磁盘上的其它 `.e/.ec` 文件时，才调用 `e_packager`。
它会把文件解包到当前镜像的 `unimported_code/<文件名>/`，该目录只读；用
`list_files` / `search_code` 定位，再用 `read_file` / `read_files` 读取。相对 `file_path`
按当前工程目录解析，同名参考目录只在解包成功后替换，并会在全量刷新时保留。

## 服务与会话

AutoLinker 在易语言 IDE 中启动本地 Streamable HTTP MCP 服务，外部客户端应连接固定网关
`http://127.0.0.1:19207/mcp`；`19208` 及以上是实例后端端口，不要直接连接。它操作当前 IDE
内存工程，而不是直接解析磁盘 `.e` 文件。

从终端编译磁盘上的其他 `.e` 文件，可为目标文件启动独立 IDE 实例。操作见 [AutoLinker 无头命令行编译](autolinker-headless-compile.md)。

在“工具菜单 → AutoLinker 设置 → MCP → 本地服务”设置访问权限。默认“允许变更”开放公开写入、保存、编译和外部源码解包工具。“只读”保留查询、源码读取、差异预览和临时镜像刷新，调用受限工具会返回 `mcp_read_only`。权限由当前 Windows 用户的各 IDE 实例共享，变更后重新获取 `tools/list`。内置 AI 的权限模式在对话页单独配置。[上游本地 MCP 配置](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/CONFIG.md#-外部-agent-mcp-配置)

`initialize` 返回 `autolinkerState`，包含 `access_mode`、`source_state`、`source_open` 和 `source_file_path`。直接调用 HTTP 接口时，在后续 POST 和 DELETE 请求中原样带回响应头 `Mcp-Session-Id`。调用工程工具前若状态为 `no_source_open`，先让用户打开工程。`search_web`、`fetch_url` 和 `extract_web_document` 可在没有打开工程时调用，按 `tools/list` 核对参数。

外部会话首次访问镜像或读写 TXT 前须成功调用 `refresh_workspace_mirror`。镜像由 e-packager 从 IDE 当前状态构建，包含未保存修改。常规探索可用默认 `mode=auto`，需要完整重建模块和支持库信息时传 `mode=full`。默认原生后端直接读写窗口 XML，保存和编译也可直接调用，各自以当前 IDE 工程为准。

同时运行多个 IDE 时，先调用无参数 `list_instances`，再把返回的 `instance_id` 传给
`select_instance`。选择仅对当前 MCP 会话生效，实例退出后不会自动切换到其它工程；切换实例后
先确认新实例的工程路径，再从新实例取实时哈希。访问新实例的镜像或 TXT 前须重新调用 `refresh_workspace_mirror`。

## 操作顺序

常见的 TXT 编辑流程如下。

```text
initialize
        ↓
list_instances / select_instance（多实例时）
        ↓
get_current_eide_info
        ↓
refresh_workspace_mirror
        ↓
list_files / search_code / read_files / read_code_item
        ↓
read_real_file（已有 TXT 页的写前基线）
        ↓
按需 diff_file 预览，再 edit_file / multi_edit_file / write_file
        ↓
按任务调用 compile_with_output_path 验证，用户要求保存时调用 save_project
```

单实例时可直接调用 `get_current_eide_info`。已有原生窗口的 XML 使用 `read_real_file` 返回的实时哈希。显式启用旧研究后端时，`write_window.code_files` 使用刷新后 `read_file` 返回的镜像哈希，详见 [窗口参考](autolinker-native-windows.md)。

## 探索源码

- 已知代码项名：优先 `read_code_item`。
- 未知位置：用 `search_code` 批量搜索相关标识符，再用 `read_files` 批量读取必要文件。
- 列目录：用 `list_files`，路径是镜像相对路径。
- 多文件：一次使用 `read_files`，不要串行重复 `read_file`。
- 分页：只有继续上一页时才传其返回的 `mirror_generation`、`next_offset` 或 `next_source_byte_offset`；不得猜测代次值。
- 依赖 API：搜索 `ecom/`、`elib/`、`header/`；这些区域只读。

读取范围以能正确实施任务为准，不设机械调用次数；上下文足够后立即修改。

## 编辑源码

编辑已有 TXT 或 XML 前，对同一个 `file_path` 调用 `read_real_file`。返回的 `content` 是本次可见的带行号内容，`code_hash` 代表整页。需要续读时将 `next_offset` 传回 `offset`，读到 `has_more=false`。整页覆盖前取完分页并去掉行号与制表符显示前缀。[真实页读取参数](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/skills/autolinker-usage/references/mcp-api.md#read_real_file)

- `edit_file`：单处精确替换。
- `multi_edit_file`：同一文件多个原子替换。
- `write_file`：大块修改或完整页面覆盖；`full_code` 必须基于完整真实页。
- `diff_file`：预览 TXT 页结构化差异，不写回；不要假定支持 XML。
- `restore_file_snapshot` 恢复 TXT 页快照。可恢复最近一次写入前的快照，也可传写工具返回的 `snapshot_id` 选定快照。恢复前先取得当前真实页哈希，工具会保留恢复前的页快照。
- `add_new_file`：新建普通程序集或类；新建窗口用 `write_window`。
- `write_window` 创建或替换窗口 XML。原生后端拒绝非空 `code_files`，提交事件绑定后刷新镜像并编辑生成的 TXT 正文。
- `delete_file`：删除普通程序集/类及其全部成员和子程序。先 `read_real_file`，传 `file_path` 与 `expected_base_hash`；不支持窗口绑定程序集、XML、固定表或导入模块，也不自动修复其他页引用或保存工程。成功检查 `deleted=true`、`verified=true` 和 `workspace_mirror_refreshed=true`；若已删除但刷新失败，只刷新镜像，不重复删除。

外部调用 `edit_file`、`multi_edit_file`、`write_file`、`diff_file` 时必须传 `expected_base_hash`；恢复时传 `expected_current_hash`。哈希冲突表示 IDE 内容已变化，应重新读取真实页并重新生成修改，不能绕过 CAS。

常规写入确认 `ok=true` 和 `verified=true` 后，按任务继续编译或运行验证。返回 `no_changes=true` 时，本次没有提交变化。

改动带点号的版本号等文本常量时，用 `read_real_file` 读取 `src/.常量.txt`，在 `content` 中核对目标声明的完整值和文本类型。固定表成功写入后可在同一已刷新会话直接读真实页。格式见 [声明与文本源码格式](declarations-and-text-format.md#常量与资源)。[常量回读问题记录](https://github.com/aiqinxuancai/AutoLinker/issues/26)

编辑常量页时，原样保留已有长文本的声明和 `<文本长度: N>` 占位符，改动占位符会被拒绝。普通常量可改值、增删或重排。写入后若 IDE 把某个值规范化成别的内容（例如数值 `00382`），整批修改会回滚，需要保留前导零时改用文本值。

5.5.6 起，只改普通值时按行写入，大型常量表也能很快完成。写入成功后返回 `workspace_mirror_invalidated=true`，下次访问镜像时自动从 IDE 内存重建主工程，未读完的分页须从第一页重新开始。更早版本写入常量后，`read_file` 仍返回旧内容，须先调用 `refresh_workspace_mirror`。这些版本在含大量长文本的常量表上单次写入可能耗时数分钟，客户端超时后先用 `read_real_file` 核对结果，再决定是否重试。

## 固定表与只读路径

- 可编辑固定表：`src/.数据类型.txt`、`src/.DLL声明.txt`、`src/.全局变量.txt`，以及工具明确支持的常量表。
- 当前工程 `src/*.xml` 经窗口事务写入；详细范围、哈希与事件规则见 [autolinker-native-windows.md](autolinker-native-windows.md)。
- `ecom/`、`elib/`、`header/` 是依赖公开信息，只读。
- 常量表可能含长文本。优先用 `edit_file` / `multi_edit_file` 局部修改，长文本常量的增删用下节的资源工具。
- 模块工具只在用户明确要求时调用：`list_imported_modules`、`add_module_to_project`、`remove_module_from_project`。实际导入需 `allow_blocking_import=true`；移除工程引用不用 `delete_file`。支持库搜索/添加等内置工具不一定对外公开，按当前工具清单判断。

## 图片、声音与长文本常量

长文本常量的增删从 AutoLinker 5.5.7 起提供。`tools/list` 中 `resource_type` 没有 `long_text` 时，先更新组件。

- `list_resources`：可选 `resource_type=all|picture|sound|long_text`，默认 `all`，枚举当前工程本地资源；不包含普通常量和导入模块资源。返回 `resource_id`、`value_type`（图片和声音为 `byte_set`，长文本为 `text`）、`size_bytes`、`sha256`（内容摘要）、`resource_hash`（含元数据的记录摘要）及可用于源码的 `reference=#名称`。长文本的字节数和 `sha256` 按 IDE 代码页编码计算，不能与 UTF-8 原文的摘要直接比较。
- `add_resource` 添加图片或声音：传 `resource_type=picture|sound`、`name`、现有文件的绝对 UTF-8 `file_path` 和可选 `comment`。两个资源表都存储原始字节集，支持任意二进制及空文件，单文件最多 64 MiB；不转换媒体格式，不覆盖同名资源。
- `add_resource` 添加长文本常量：传 `resource_type=long_text`、`name`、`text` 和可选 `comment`，不能同时传 `file_path`。`text` 直接写正文，换行和引号都是内容，不加常量页的外层引号。含 NUL 或 IDE 代码页无法表示的字符时拒绝写入。新常量位于常量页，默认不公开。
- `delete_resource`：先枚举，传整数 `resource_id` 和对应 `resource_hash` 作为 `expected_hash`，不能用 `sha256` 代替。可删除图片、声音和长文本常量，普通常量在常量页编辑。删除不改写源码里的 `#名称` 引用，也不删除模块导入资源。

```json
{"resource_type":"long_text","name":"帮助文案","text":"第一行\r\n第二行"}
```

名称在常量、图片和声音之间不能重复，比较时忽略 ASCII 大小写。名称不能以数字开头，ASCII 字符只允许字母、数字和下划线，备注限一行。

资源增删成功会使镜像失效，继续读源码前调用 `refresh_workspace_mirror`。工具修改 IDE 内存，不自动保存 `.e`。更换资源或修改长文本正文时没有原子替换接口，需要先删除再添加，操作前保留原内容并检查引用。失败时查看 `error`、`stage` 和 `rollback_succeeded`，未确认回滚成功就先用 `list_resources` 核对现状。

## 保存工程

AutoLinker 从 5.5.3 起提供 `save_project`。仅在用户要求保存时调用，参数为 `{}`。先确认当前实例和原工程路径，并查看 `tools/list`。该工具在本地 MCP“允许变更”下可用，直接将 IDE 内的全部改动（含用户手动编辑）保存到原有 `.e`，无需刷新镜像。首次保存新工程或另存到其他路径时，使用 IDE 的“另存为”。

保存成功时 `ok`、`saved`、`verified` 均为 `true`，并返回 `source_path` 和以字节计的 `file_size`。若遇到 `save_unverified`、`saved_file_unverified` 或 `source_changed`，先核对当前实例和磁盘文件，再决定是否重试。原文件只读时返回 `source_read_only`。[5.5.3 发布说明](https://github.com/aiqinxuancai/AutoLinker/releases/tag/5.5.3)

## 编译与运行验证

先用 `get_current_eide_info` 确认项目类型、IDE 实例、运行状态和可用编译器。编译前 IDE 应为空闲，运行或断点暂停时先按任务需要结束调试。

- 普通易语言编译可省略 `compiler` 或传 `eide`，省略 `blackmoon_mode`。`target` 为 `auto|win_exe|win_console_exe|win_dll|ecom`。EXE/DLL 默认静态编译，动态编译显式传 `static_compile=false`。模块工程的 `auto` 解析为 `ecom`，该目标省略 `static_compile` 或传 `false`。5.6.0 的工具说明仍写着模块工程的 `auto` 生成控制台测试程序，与实现不符，因此模块工程始终显式传目标：测试程序用 `win_console_exe`，发布模块用 `ecom`。
- 黑月编译：必须显式 `compiler=blackmoon`，完全省略 `static_compile`（传 `false` 也冲突），`blackmoon_mode=asm|cxx|vcxx`（默认 `vcxx`）。只接受 EXE/DLL 工程，`target` 为 `auto` 或工程实际类型；需已加载 `BlackMoon.fne` 且相应配置可用。单独传 `blackmoon_mode` 不会切换编译器；冲突时按返回的 `error` / `hint` 修正。成功还要求临时配置恢复成功。

例如普通控制台测试调用：

```json
{"compiler":"eide","target":"win_console_exe","static_compile":true,"output_path":"D:/work/build/test.exe"}
```

### IDE 与 EideCore 后端

“AutoLinker 设置 → AI 其他设置 → 常规与搜索 → 编译方式”默认使用进程内 IDE 编译。选中“EideCore 独立编译”且已安装 `<易语言主程序目录>/tools/EideCore.exe` 时，AI/MCP 的普通或静态 EXE/DLL 编译及 `target=ecom` 模块发布使用独立核心，返回 `backend=eidecore`。EideCore 发布模块时，工程发布密码和静态编译均不受支持。缺少核心、黑月编译和 `e.exe` 无头编译沿用 IDE 流程。核心已经开始执行后，版本或编译错误会直接返回。[上游编译方式配置](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/CONFIG.md)

核心分支编译当前 IDE 内存快照，包含未保存修改，要求工程已有 `.e` 路径。临时源码位于原源文件目录，保留相对依赖路径的解析基准。核心核对响应、产物格式（x86 PE 或 EC）和 SHA-256 后发布产物，失败保留旧产物。

检查 `ok`、`artifact_verified` 和后端诊断。EideCore 另用 `output_belongs_to_current_compile` 验证响应归属，`diagnostics[].code/raw_code` 保留原生数字错误码，`line_basis=native_page_text_1based` 的行号对应返回的 `source_text`。`request_validation` 错配时先检查请求归属及 `backend_result`。

IDE 后端将输出窗口、原生错误管理器和编译弹窗的诊断合并到 `diagnostics[]`，数字错误码在 `error_code`。优先使用 `location_verified=true` 的源码位置，空位置时按完整错误正文检查依赖或链接器。跨实例网关转发编译时最多等待响应 630 秒。收到 `tool_response_timeout` 或 `tool_response_unavailable` 时，结果未知，先检查所选 IDE 和产物再决定下一步。[MCP 编译协议](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/skills/autolinker-usage/references/mcp-api.md#compile_with_output_path)

### 运行验证

需要验证一段逻辑的实际行为时，在 `_启动子程序` 中调用待验证子程序并用 `标准输出` 打印结果，然后显式指定控制台 EXE 目标（必要时启用静态编译）再运行产物。易模块（`.ec`）也可包含 `_启动子程序`，验证模块逻辑时同样显式编译为控制台 EXE，而不是编译为模块——编译成模块不会执行入口。若入口没有执行，先确认工程中是否存在 `_启动窗口` 抢占了入口，详见 [language-basics.md](language-basics.md) 的「程序入口」。验证用的入口代码属于调试脚手架，完成后还原或明确告知用户。

编译成功必须以工具返回的成功状态、完整输出和产物指纹为准，不以弹窗消失或输出文件曾经存在为准。编译失败时读取第一组根因错误，定位源码和依赖后再修复。

涉及 UI、线程、网络、文件、DLL、回调或运行时状态的修改，编译通过仍不等于行为正确；按用户场景启动 IDE/产物并检查日志。

## 常见失败处理

- `workspace_refresh_required`：调用 `refresh_workspace_mirror` 后重试原读取。
- `expected_base_hash` 缺失时，已有 TXT/XML 先用 `read_real_file` 取实时哈希。新建窗口传空串，旧研究后端的 `write_window.code_files` 按窗口参考取镜像基线。
- 哈希冲突：真实页已变化，重新读取并重新应用修改。
- 精确文本未匹配：核对真实页返回内容、换行、引号和 IDE 等价改写；改用更小替换或基于完整页的写入。
- 结构校验失败：修正声明字段、参数/局部变量顺序或控制流闭合，不能关闭校验蒙混写入。
- 页面映射失败：用 `list_files`、`get_current_page_info` 和 `get_current_eide_info` 确认页面类型和路径。
- 编译长时间等待：检查语法错误、IDE 弹窗和工具超时输出，不机械重复调用。
- `ide_execution_in_progress`：当前在运行或断点暂停，结束调试后重试；`ide_execution_state_unavailable` 表示状态不能可靠定位，不强行绕过。
- 窗口事务失败：检查回滚及安全快照字段，按 [窗口参考](autolinker-native-windows.md) 恢复基线；不要用候选哈希继续写入。

## 本地命令与无头编译

AutoLinker 内置 AI 的 `exec_command` / `write_stdin` 遵循对话权限模式。支持 ConPTY 的 Windows 环境默认请求伪终端，可传 `tty=false` 使用管道。这两个工具仅向内置 AI 开放。外部 Agent 可用自己的终端编译磁盘上的其他 `.e`，见 [无头命令行编译](autolinker-headless-compile.md)。

## 维护依据

2026-12-23 对照 AutoLinker 5.6.0。工具和参数以所连接实例的 `tools/list` 为准。[5.6.0 发布说明](https://github.com/aiqinxuancai/AutoLinker/releases/tag/5.6.0) · [5.5.7 发布说明](https://github.com/aiqinxuancai/AutoLinker/releases/tag/5.5.7)
