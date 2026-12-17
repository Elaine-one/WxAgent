# 架构与扩展

[返回主页](../README.md)

## 架构

```
+---------------------------------------------------+
|                   WeChat Client                    |
|                 (User Interface)                   |
+-----------------------+---------------------------+
                        |  iLink Protocol
                        v
+---------------------------------------------------+
|               Communication Layer                  |
|                                                   |
|     client . receiver . sender . login . session  |
|     upload . message                              |
+-----------------------+---------------------------+
                        |
                        v
+---------------------------------------------------+
|                Agent Runtime Core                  |
|                                                   |
|     graph --> dispatcher --> agent_loop --> nodes  |
|                                                   |
+---------+-----------------------------+-----------+
          |                             |
          v                             v
+--------------------+       +----------------------+
|  Model Abstraction |       |    Infrastructure    |
|                    |       |                      |
|  universal         |       |  memory              |
|  router            |       |  security            |
|  fallback          |       |  mcp_client          |
|  streaming         |       |  parsers             |
+---------+----------+       +----------------------+
          |
          v
+---------------------------------------------------+
|                    Tool Runtime                    |
|                                                   |
|  file . code . system . feishu . web . media      |
|  aria2 . download . monitor . disk . batch        |
|                                                   |
|                     58+ Tools                      |
+-----------------------+---------------------------+
                        |
                        v
+---------------------------------------------------+
|               Local Execution Layer                |
|                                                   |
|     File System . Browser . Terminal . Media      |
+---------------------------------------------------+
```

### LangGraph 状态图（默认后端）

```
User Message
    |
    v
+----------+
| classify |  LLM identifies message type
+--+--+--+-+
   |  |  |
   |  |  +-- interrupt --> handle_interrupt ----> react
   |  |
   |  +-- meta --> handle_meta --> END
   |
   +-- new_task --> react ----> respond --> END
   |                 |
   |                 +-- need_confirm --> wait_user
   |                                          |
   +-- confirm ----------------------> handle_confirm
                                           ^       |
                                           +-------+
                                            loop back
```

- **classify**：LLM 判断消息类型（新任务 / 确认回复 / 中断 / 元命令）
- **react**：LLM 推理 + 工具调用循环（最多 10 轮）
- **wait_user**：危险操作人工确认（Y/N），最多 3 轮
- **Checkpoint**：SQLite 持久化，支持跨消息中断恢复

### 数据流

```
"What's on my desktop?"
       |
       v
  +---------------+
  |    WeChat     |  user sends message
  +-------+-------+
          |
          v
  +---------------+
  |   channel/    |  (1) receiver gets msg, dedup
  |   receiver    |  (2) extract text + media
  +-------+-------+
          |
          v
  +---------------+
  |     core/     |  (3) dispatcher routes msg
  |  dispatcher   |  (4) match skill triggers
  +-------+-------+
          |
          v
  +---------------+
  |   classify    |  (5) LLM classifies -> new_task
  |  (intent cls) |
  +-------+-------+
          |
          v
  +---------------+
  |     react     |  (6) LLM decides to call tool
  |  (reasoning)  |  (7) generates tool_call
  +-------+-------+
          |
          v
  +---------------+
  |    tools/     |  (8) tools/builtin/file.py
  |    builtin    |      -> os.listdir() runs
  +-------+-------+
          |
          v
  +---------------+
  |     react     |  (9) tool result -> LLM
  |  (continues)  |  (10) generates reply text
  +-------+-------+
          |
          v
  +---------------+
  |  dispatcher   |  (11) split <=600 chars/bubble
  |  (splitter)   |  (12) channel/sender delivers
  +-------+-------+
          |
          v
  +---------------+
  |    WeChat     |  user sees the reply
  +---------------+
```

## 项目结构

```
WxAgent/
├── main.py                  # 主入口：消息循环、防抖去重、初始化
├── config.py                # 全局配置 + System Prompt 动态构建
├── config.yaml              # YAML 细粒度配置
│
├── channel/                 # 微信通道层（iLink 协议）
│   ├── client.py            #   HTTP 客户端、AES 加密、InboundMessage
│   ├── receiver.py          #   长轮询收消息
│   ├── sender.py            #   发文本/媒体消息
│   ├── login.py             #   扫码登录
│   ├── upload.py            #   CDN 文件上传（AES-128-ECB）
│   ├── session.py           #   Session 持久化
│   └── message.py           #   消息签名、防抖合并
│
├── core/                    # 核心引擎层
│   ├── graph.py             #   LangGraph 状态图 + builder
│   ├── dispatcher.py        #   多用户会话调度（LRU + TTL 24h）
│   ├── agent_loop.py        #   Legacy 简单循环
│   ├── state.py             #   AgentState 定义
│   ├── deps.py              #   依赖注入
│   └── nodes/
│       ├── classify.py      #   意图分类（meta/confirm/interrupt/new_task）
│       └── react.py         #   ReAct 推理 + 动态 Skill 注入
│
├── llm/                     # LLM 抽象层
│   ├── universal.py         #   统一接口（OpenAI/Anthropic 策略模式）
│   ├── format_openai.py     #   OpenAI 兼容格式
│   ├── format_anthropic.py  #   Anthropic 原生格式
│   ├── router.py            #   多模态任务路由
│   ├── fallback.py          #   主模型失败降级
│   ├── streaming.py         #   流式输出 + 段落智能分段
│   └── base.py              #   基础接口
│
├── tools/                   # 工具层（58 工具）
│   ├── base.py              #   ToolDef / ToolResult 数据类
│   ├── registry.py          #   ToolRegistry 注册表
│   ├── bridge.py            #   桥接工具（tool_search/describe/call）
│   ├── search.py            #   ToolSearchEngine
│   └── builtin/             #   内置工具：file · code · system · feishu · ... (12 个模块)
│
├── memory/                  # 记忆系统
│   ├── manager.py           #   短期 + 长期 + 偏好提取
│   ├── short_term.py        #   对话压缩（超 50 条自动摘要）
│   ├── long_term.py         #   ChromaDB + BGE-small-zh 向量嵌入
│   ├── retriever.py         #   混合检索（向量 + 关键词 + 时间衰减）
│   └── indexer.py           #   后台文件索引
│
├── security/                # 安全体系（6 层防护）
│
├── parsers/                 # 文件解析器（PDF/Word/Excel/图片）
│
├── mcp_client/              # MCP 协议层
│   ├── client.py            #   MCP 客户端
│   ├── server.py            #   MCP 服务端
│   ├── loader.py            #   动态注册到 ToolRegistry
│   └── transport.py         #   传输层（stdio / SSE / 飞书 MCP）
│
├── web/                     # Web 管理面板
│   ├── run_web.py           #   启动入口（uvicorn, :8765）
│   ├── api/                 #   FastAPI 后端（6 路由模块）
│   └── frontend/            #   React 前端（13 页面）
│
├── tasks/                   # 异步任务 + APScheduler
└── observability/           # 日志 + 指标采集
```

***

## 扩展指南

### 添加新工具

在 `tools/builtin/` 下新建模块，注册即可被 LLM 发现：

```python
from tools.base import ToolDef, ToolResult
from tools.registry import ToolRegistry

def _my_handler(query: str, state=None, user_id: str = "") -> ToolResult:
    result = do_something(query)
    return ToolResult(success=True, content=result)

ToolRegistry.register(
    ToolDef(
        name="my_tool",
        description="做什么用的工具。当用户说xxx时使用。",
        parameters={"query": {"type": "string", "description": "查询关键词"}},
        required=["query"],
    ),
    _my_handler,
)
```

### 可扩展方向

| 方向 | 思路 |
|------|------|
| 数据库查询 | 工具直接查 MySQL/PostgreSQL，Bot 变身数据助手 |
| 多 IM 平台 | 扩展 channel/ 包，接入飞书消息/QQ/钉钉/Telegram |
| 邮件发送 | SMTP 发邮件，Bot 变成办公助理 |

## 协议

基于腾讯官方 iLink Bot API：

| 端点 | 用途 |
|------|------|
| `ilink/bot/get_bot_qrcode` | 获取登录二维码 |
| `ilink/bot/get_qrcode_status` | 轮询扫码状态 |
| `ilink/bot/getupdates` | 长轮询收消息 |
| `ilink/bot/sendmessage` | 发文本 / 媒体引用 |
| `ilink/bot/getuploadurl` | 获取 CDN 预签名上传地址 |

CDN 上传链路：`getUploadUrl` → AES-128-ECB 加密 → POST CDN → `x-encrypted-param` → sendmessage 发送媒体引用
