# AutoLinker 原生窗口与事件编辑

本参考用于通过 MCP 修改 IDE 中已打开的 `.e` 工程。按 [MCP 工作流](autolinker-mcp.md) 确认实例和工程路径，等待 IDE 空闲。AutoLinker 5.5.4 默认使用 `native_binary` 后端，直接读取和修改 IDE 窗口模型。原生 XML 操作可直接调用，TXT 编辑和镜像搜索仍需先刷新镜像。

原生操作要求经过验证的易语言 5.6+ x86 ABI。`window_tools_require_idle_ide_main_thread` 表示需等待 IDE 空闲，`window_tools_require_e_project` 表示需打开有 `.e` 路径的源码工程。遇到 `unsupported_ide_restore_abi` 时使用受支持的 IDE 或设计器。离线 `.e` 的窗口 XML 编辑使用 [e-packager](e-packager.md#窗口-xml-编辑)。

## 读取和提交

1. 已有窗口先调用 `read_real_file` 读取 `src/窗口名.xml`，取全分页，去掉工具显示的行号，保留 XML 和 `code_hash`。控件及事件名称以真实 XML、`窗口.事件定义` 和当前支持库公开接口为准。
2. 新建窗口、替换整页 XML 或调整绑定用 `write_window`。已有窗口也可用 `edit_file`、`multi_edit_file`、`write_file`，共用同一原生事务；`write_file.full_code` 填完整非空 XML。
3. 已有窗口的 `expected_base_hash` 使用真实 XML 哈希；新窗口传空字符串，`file_path` 的文件名须与 XML 窗口名一致。省略 `assembly_name` 时新窗口使用默认的 `窗口程序集_窗口名`。
4. 新事件的处理器用 `所属程序集::_控件名_事件名`，由 IDE 生成签名和绑定。修改正文时，XML 提交成功后调用 `refresh_workspace_mirror`，用 `read_real_file` 获取事件程序集 TXT 及新哈希，再单独编辑。默认后端拒绝非空 `code_files`。

新建窗口并绑定按钮事件的 `write_window` 参数示例，实际调用前确认当前库的事件名和工程中的名称冲突。

```json
{
  "file_path": "src/示例窗口.xml",
  "full_xml": "<窗口 名称=\"示例窗口\" 标题=\"示例\" 宽度=\"400\" 高度=\"300\"><按钮 名称=\"确定按钮\" 标题=\"确定\" 左边=\"20\" 顶边=\"20\" 宽度=\"80\" 高度=\"30\"><按钮.事件 名称=\"被单击\" 处理器=\"窗口程序集_示例窗口::_确定按钮_被单击\"/></按钮></窗口>",
  "expected_base_hash": ""
}
```

当前支持窗口、控件、菜单、属性、层级及事件绑定。窗口整体删除、窗口改名和切换已有绑定的所属程序集不受支持。`add_new_file` 用于普通程序集或类，`restore_file_snapshot` 用于 TXT 页。

## 控件与事件规则

- 已有控件和菜单保留 `原生ID`、`扩展属性数据` 和无关节点。新节点省略 `原生ID`，扩展数据由支持库初始化。修改已公开的属性时，已有节点上省略的属性通常保留原值。`备注`、`标记`、`禁止`、`锁定`、`可视`、`停留顺序` 省略时恢复默认值，清空文本属性应显式写空串。
- 窗口直属控件从前景到背景排列，前面的控件可遮住靠后的重叠控件。底板标签排在其覆盖的文字和图块之后。列表索引从 0 开始，省略时使用 XML 顺序。选择夹的标题数必须与 `.子夹` 节点数一致。
- `窗口.事件定义` 是只读签名目录。每条绑定使用所属窗口程序集内独立的处理器，共用的业务逻辑放入普通子程序。菜单用 `菜单.事件`，工具会把镜像中的 `单击` 或 `被单击` 规范化为支持库事件 `被选择`。新处理器的实际签名见 `generated_event_handlers`。
- 删除控件时移除对应节点及子树，解绑时只移除对应 `.事件` 节点。原生事务保留原处理器正文、方法 ID 和二进制引用，改名结果见 `event_handler_changes`。

## 事务验证

`transaction_status=committed` 时检查 `ok=true`、`verified=true`、最终 `code_hash`、`source_path_preserved=true` 和 `project_saved=false`。结果中的 `verification_scope=native_model_readback` 表示结构、属性和事件绑定已经读回校验。需要验证视觉和业务行为时，编译并运行检查。成功提交对应一次 IDE 原生撤销操作，随后读取 TXT 或搜索源码前按 `workspace_mirror_invalidated` 刷新镜像。用户要求保存 `.e` 时走 [工程保存](autolinker-mcp.md#保存工程) 流程。

| `transaction_status` | 处理方式 |
| --- | --- |
| `no_changes` | 检查请求中的业务改动是否已经存在 |
| `not_committed` | 根据 `error_code`、`failure_stage` 和 `hint` 修正请求或环境 |
| `rolled_back` | 核对 `rolled_back` 和诊断，按最新真实页重建请求 |
| `recovery_required` | 先只读核对当前工程和 `safety_snapshot`，再决定如何恢复 |

网络超时或响应丢失后先读取真实工程确认事务结局。下一次写入使用当前真实页哈希。诊断中的 `candidate_code_hash` 只标识候选内容。

历史工程若显式配置 `AUTOLINKER_WINDOW_BACKEND=packager_research`，使用上游文档的回包对照流程及其镜像哈希规则。默认原生操作无需安装 e-packager 或 EideCore。 [AutoLinker 5.5.4 原生窗口说明](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/docs/native-window-editing.md) · [MCP 参数和事务结果](https://github.com/aiqinxuancai/AutoLinker/blob/5.5.4/skills/autolinker-usage/references/mcp-api.md#write_window)
