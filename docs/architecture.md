# 架构与扩展

[返回主页](../README.md) · [配置与使用参考](reference.md) · [Skill 使用说明](../tools/skills/README.md)

## 总体架构

微信是当前的消息入口。Agent 在本地运行，通过模型 API 推理，并调用本地工具、飞书 API 或 MCP 服务。Web 面板用于配置和管理服务。

```mermaid
flowchart TB
    accTitle: WxAgent 总体架构
    accDescr: 微信经消息通道进入本地 Agent，Agent 调用模型、工具与记忆；Web 面板提供配置和服务管理。
    wechat["微信"] <--> channel["微信通道<br/>channel/"]
    subgraph local["本地运行环境"]
        channel <--> main["消息分发<br/>main.py"]
        main <--> agent["Agent 运行时<br/>LangGraph / legacy"]
        agent <--> model["模型适配与路由<br/>llm/"]
        agent <--> tools["工具、Skill 与检索<br/>tools/"]
        agent <--> memory["记忆与检索<br/>memory/"]
        tools <--> resources["文件 / Python / 系统"]
        web["管理面板<br/>web/"] -.-> main
    end
    model <--> api["模型 API"]
    tools <--> services["飞书 API / MCP"]
```

图中实线表示主要调用或数据关系，虚线表示管理关系。安全检查由相关工具及执行流程处理，日志由 `observability/` 记录；具体策略见 [config.yaml](../config.yaml) 的 `security` 配置。

### 运行后端

`AGENT_BACKEND` 在启动时选择后端，两种后端分别运行：

| 后端 | 消息处理路径 | 说明 |
| --- | --- | --- |
| `langgraph`（默认） | `main.py` → `Dispatcher` → 状态图 → 节点 | 管理消息分类、工具循环、确认等待与恢复 |
| `legacy` | `main.py` → `agent_loop` | 使用循环处理模型请求和工具调用 |

相关实现：[启动与后端选择](../main.py)、[Dispatcher](../core/dispatcher.py)、[状态图构建](../core/graph.py)、[legacy 循环](../core/agent_loop.py)。

## LangGraph 状态流转

以下节点和连线对应 `build_agent_graph()` 中的注册与路由定义。

```mermaid
flowchart TD
    accTitle: LangGraph 消息处理状态流转
    accDescr: 消息从 classify 分流，react 完成任务或进入确认等待；元命令和取消分支结束当前调用。
    start(["消息进入"]) --> classify["classify"]
    classify -->|"新任务"| react["react"]
    classify -->|"元命令"| handle_meta["handle_meta"]
    classify -->|"中断"| handle_interrupt["handle_interrupt"]
    classify -->|"确认回复"| handle_confirm["handle_confirm"]
    classify -->|"取消确认"| finish(["END"])
    handle_meta --> finish
    handle_interrupt --> react
    react -->|"respond：结束当前调用"| finish
    react -->|"need_confirm"| wait_user["wait_user：暂停点"]
    wait_user -->|"后续回复由 Dispatcher 恢复"| handle_confirm
    handle_confirm --> react
```

- `classify`：区分任务、元命令、中断和确认回复。
- `react`：在节点内部完成模型推理与工具调用循环，默认最多 10 轮，可通过 `MAX_TOOL_ROUNDS` 调整。
- `respond`：路由结果，直接指向 `END`，不对应独立节点。回复由 Dispatcher 通过回调或分段发送。
- `wait_user`：状态图在进入此节点前暂停；Dispatcher 收到后续回复后更新检查点并恢复执行。`react` 中的确认请求计数上限为 3 次。
- 检查点：构建逻辑优先尝试 SQLite；缺少对应扩展时使用内存检查点。持久化依赖与配置见 [配置参考](reference.md#检查点与会话)。

## 消息与工具调用

以下时序展示默认后端中一次正常的文本任务。为便于阅读，将 `channel/` 和 `main.py` 合并为接收层，将 Dispatcher 与状态图合并为 Agent 运行时。需要确认的工具调用走上面的暂停与恢复路径。

```mermaid
sequenceDiagram
    accTitle: 微信消息触发本地工具调用
    accDescr: 消息经过接收与调度进入 Agent，Agent 循环请求模型和执行工具，最后将结果返回微信。
    actor User as 微信用户
    participant Channel as 接收与分发
    participant Agent as Agent 运行时
    participant Model as 模型 API
    participant Tools as ToolRegistry
    User->>Channel: 发送文本消息
    Channel->>Channel: 接收、去重与合并
    Channel->>Agent: 按用户分发消息
    Agent->>Agent: 会话处理与 Skill 匹配
    loop 模型推理与工具调用
        Agent->>Model: 消息、上下文与工具定义
        Model-->>Agent: 回复或工具调用请求
        opt 需要执行工具
            Agent->>Tools: 执行工具
            Tools-->>Agent: 返回执行结果
        end
    end
    Agent-->>Channel: 回复内容（回调或最终结果）
    Channel->>Channel: 分段发送文本
    Channel-->>User: 显示回复
```

`send_file` 等工具也可以通过通道上传图片或文件；模型文本回复与媒体发送是不同路径。

## 项目结构

```text
WxAgent/
├── main.py              # 启动、微信消息循环与后端选择
├── config.py            # 环境变量、配置加载与工作区初始化
├── config.yaml          # 模型路由、工具、安全策略等配置
├── channel/             # 微信登录、消息收发与媒体上传
├── core/                # Dispatcher、状态图与 Agent 执行循环
│   └── nodes/           # 消息分类与 ReAct 节点
├── llm/                 # 模型适配、路由、降级与文本分段
├── tools/               # 工具注册、检索与执行
│   ├── builtin/         # 文件、系统、媒体、飞书等内置工具
│   └── skills/          # Skill 说明与本地创建的 Skill 文件
├── memory/              # 短期记忆、向量存储与检索
├── security/            # 路径、命令、审查与审计相关机制
├── network/             # 集中式 HTTP 客户端
├── parsers/             # 文档与媒体解析
├── mcp_client/          # MCP 连接、传输与工具加载
├── tasks/               # 异步任务与定时调度
├── observability/       # 日志与运行统计
├── web/                 # FastAPI 后端与 React 管理面板
└── docs/                # 使用参考、架构说明与图片
```

## 扩展工具与 Skill

### 添加内置工具

在 `tools/builtin/` 下新建模块，并在模块导入时注册工具。处理函数需要接受注入的 `state` 和 `user_id` 参数。以下为最小示例：

```python
from tools.base import ToolDef, ToolResult
from tools.registry import ToolRegistry


def echo_text(text: str, state=None, user_id: str = "") -> ToolResult:
    return ToolResult(success=True, content=text)


ToolRegistry.register(
    ToolDef(
        name="echo_text",
        description="返回指定文本。",
        parameters={"text": {"type": "string", "description": "要返回的文本"}},
        required=["text"],
    ),
    echo_text,
)
```

重启 Agent 后，工具发现机制会导入模块。面板中的工具注册表可用于查看加载结果。

### 添加 Skill

Skill 支持触发词和预设工具动作，可通过面板的「Skill 管理」创建，也可编写带 YAML 元数据的 Markdown 文件。格式、加载方式与示例见 [tools/skills/README.md](../tools/skills/README.md)。

## 微信协议端点

| 端点 | 用途 |
| --- | --- |
| `ilink/bot/get_bot_qrcode` | 获取登录二维码 |
| `ilink/bot/get_qrcode_status` | 查询扫码状态 |
| `ilink/bot/getupdates` | 长轮询接收消息 |
| `ilink/bot/sendmessage` | 发送文本或媒体引用 |
| `ilink/bot/getuploadurl` | 获取媒体上传地址 |

媒体发送路径为：获取上传地址 → AES-128-ECB 加密 → 上传 CDN → 获取媒体引用 → 发送消息。实现见 [channel/upload.py](../channel/upload.py)。
