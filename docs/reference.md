# 配置与使用参考

[返回主页](../README.md) · [架构与扩展](architecture.md) · [Skill 使用说明](../tools/skills/README.md)

## 首次初始化

从项目根目录启动服务时，程序会创建 `workspace/` 及其 `downloads`、`temp`、`output`、`scripts`、`data` 子目录，并创建供代码工具使用的 `workspace/.venv/`。

首次启动还会安装 [config.yaml](../config.yaml) 中 `workspace.venv_packages.basic` 列出的 Python 包。初始化期间需要可用的包下载网络；已完成的安装通过工作区中的标记文件记录。项目根目录的 `.venv/` 用于运行服务，工作区虚拟环境用于执行工具代码。

向量检索使用本地嵌入模型。模型加载优先读取 `workspace/data/models/bge-small-zh`，其次尝试本地缓存，未缓存时再下载配置的模型。模型、Whisper、OCR 等依赖的下载与加载时间取决于网络和设备。

启动时也会尝试连接已启用且凭据齐全的 MCP 服务。相关配置见 [config.yaml](../config.yaml) 的 `mcp` 部分。

## 配置参考

### 环境变量（.env）

以下默认值对应当前仓库配置。模型 API Key 必须填写；提供商、地址和模型名需与所用服务匹配。行为参数优先读取环境变量，否则读取 YAML 对应字段，再使用代码中的回退值。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `LLM_PROVIDER` | `openai` | `openai`（兼容接口）或 `anthropic` |
| `LLM_API_KEY` | 无 | 必填，模型 API 密钥 |
| `LLM_BASE_URL` | `https://api.deepseek.com/v1` | 模型接口地址 |
| `LLM_MODEL` | `deepseek-chat` | 模型名称 |
| `WORKSPACE_DIR` | `项目目录/workspace` | 工作区根目录 |
| `AGENT_BACKEND` | `langgraph` | `langgraph` 或 `legacy` |
| `MAX_TOOL_ROUNDS` | `10` | 模型与工具调用循环上限；对应 `limits.max_llm_calls_per_task` |
| `MAX_HISTORY` | `20` | 历史消息裁剪参数；对应 `limits.max_history` |
| `ADV_MAX_CHARS` | `600` | 回复分段长度；对应 `advanced.max_chars` |
| `ADV_MESSAGES_WINDOW` | `50` | 默认后端触发压缩检查的消息窗口；对应 `advanced.messages_window` |
| `ADV_SHORT_TERM_MAX_MESSAGES` | `50` | 短期记忆摘要压缩阈值；对应 `advanced.short_term_max_messages` |
| `ADV_FILE_SIZE_LIMIT_MB` | `50` | 本地发送文件的大小检查阈值（MB）；对应 `advanced.file_size_limit_mb` |

这些值是配置默认值，不代表模型上下文窗口或微信服务端的固定限制。更多环境变量见 [config.py](../config.py) 和 [`.env.example`](../.env.example)。

### 厂商配置示例

以下是接口配置方式，具体模型名与可用性以对应厂商为准。

| 厂商 | `LLM_PROVIDER` | `LLM_BASE_URL` | `LLM_MODEL` 示例 |
|------|:---:|------|------|
| DeepSeek | openai | `https://api.deepseek.com/v1` | `deepseek-chat` |
| Qwen | openai | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |
| 智谱 GLM | openai | `https://open.bigmodel.cn/api/paas/v4` | `glm-4` |
| OpenAI | openai | `https://api.openai.com/v1` | `gpt-4o` |
| Claude | anthropic | `https://api.anthropic.com` | `claude-sonnet-4-6` |
| 其他兼容 | openai | 自填 | 自填 |

config.yaml 提供更细粒度配置：模型路由、安全策略、工作区 venv、记忆检索权重、Skill 场景定义、MCP 服务器列表等。完整说明见 [`.env.example`](../.env.example) 和 [`config.yaml`](../config.yaml) 内注释。

### 飞书集成

在 `.env` 中配置 `FEISHU_APP_ID` 和 `FEISHU_APP_SECRET`，并为应用开通所用 API 的权限。当前飞书能力通过内置工具和管理面板提供，包含消息发送、文档、云空间、多维表格及日历操作；聊天消息接收入口为微信。

实际可访问的资源取决于应用身份、开放平台权限和资源授权。可以先在面板的「飞书管理」中测试连接，再检查文档或多维表格访问情况。

### 检查点与会话

默认 LangGraph 后端为每个用户配置独立的会话标识，并使用检查点管理暂停与恢复。当前 `requirements.txt` 未包含 SQLite 检查点扩展，未另行安装该扩展时使用内存检查点，进程结束后检查点不保留。因此，同一进程内的任务恢复不代表可以跨服务重启恢复。

代码中另有 SQLite 检查点构建分支，路径为 `workspace/data/checkpoints.db`；部署时需结合所用检查点依赖与实现验证持久化行为。长期向量记忆与图检查点是不同的存储机制。后端选择和构建逻辑见 [core/graph.py](../core/graph.py)。

## 工具分类

下表列出内置工具与桥接工具。Skill 和 MCP 工具会随本地配置变化，实际加载和启用情况以面板中的工具注册表为准。

| 分类 | 数量 | 主要工具 |
|------|:----:|------|
| 文件操作 | 6 | `read_file` `write_file` `delete_file` `list_directory` `search_files` `send_file` |
| 代码执行 | 2 | `run_python` `install_package` |
| 系统工具 | 3 | `run_shell` `clipboard_read` `get_active_window` |
| 系统控制 | 5 | `system_action` `open_app` `list_processes` `check_port` `kill_process` |
| 网络 | 1 | `web_fetch` |
| 下载 | 3 | `http_download` `download_video` `webpage_snapshot` |
| Aria2 | 2 | `aria2_download` `aria2_status` |
| 批量操作 | 2 | `batch_rename` `organize_files` |
| 媒体处理 | 3 | `transcribe_audio` `video_add_subtitles` `ocr_image` |
| 磁盘管理 | 3 | `scan_large_files` `find_duplicates` `disk_usage` |
| 定时监控 | 2 | `schedule_task` `monitor_url` |
| 飞书集成 | 23 | 消息·文档·文档块·多维表格·云空间·日历·权限，支持增删改查 |
| 桥接工具 | 3 | `tool_search` `tool_describe` `tool_call` |
| MCP | 动态 | `mcp_{server}_{tool}` — 运行时动态注册 |

## 可选依赖

按需安装；缺少时对应功能不可用，不影响核心对话。

```powershell
.\.venv\Scripts\python.exe -m pip install pilk faster-whisper  # 语音转录
.\.venv\Scripts\python.exe -m pip install paddleocr paddlepaddle  # 本地 OCR
.\.venv\Scripts\python.exe -m pip install playwright
.\.venv\Scripts\python.exe -m playwright install  # 网页快照所需浏览器
```

后台索引所需的 `watchdog` 已包含在 `requirements.txt` 中。音视频处理还需要系统中可用的 FFmpeg；首次本地语音转录会加载或下载所配置的 Whisper 模型。OCR 和语音工具的可用性取决于对应依赖及模型服务。

## 管理面板页面

| 页面 | 功能 |
|------|------|
| 仪表盘 | 服务状态、启动检测、LLM 调用统计 |
| 模型配置 | LLM 提供商/API Key/模型设置，连接测试 |
| 安全设置 | 风险分级、路径沙箱、AI 审查器 |
| 行为限制 | 超时、调用上限、会话参数 |
| 工作区 | 目录结构、venv 包管理 |
| 记忆检索 | 索引器、检索器权重、嵌入模型 |
| 工具配置 | Aria2/Whisper/OCR/Web/下载等参数 |
| 工具注册表 | 查看/启停/重载已注册工具 |
| 提示词 | 5 个提示词模板在线编辑 |
| Skill 管理 | 查看/AI 生成/创建/删除 Skill |
| 系统控制 | 系统操作定义、应用白名单 |
| MCP 管理 | MCP 服务器连接/断开/工具浏览 |
| 飞书管理 | 飞书连接测试/文档浏览/多维表格管理 |

## 常见问题

<details>
<summary><b>扫码后提示"已连接过此机器"？</b></summary>
先退出 Agent，检查当前微信中的 Bot 绑定状态。需要重新登录时，可先备份项目根目录的 <code>session.json</code>，再移走原文件并重新启动，按终端提示扫码。
</details>

<details>
<summary><b>发送图片微信端显示"图片已过期或被清理"？</b></summary>
检查会话是否有效、文件是否上传成功，以及 <code>channel/client.py</code> 中的协议版本字段是否与当前仓库实现一致。结合终端或面板日志排查上传及发送请求的错误。
</details>

<details>
<summary><b>支持哪些文件格式？</b></summary>
通道支持图片、视频和普通文件等消息，具体处理方式取决于文件类型。发送前的本地大小检查默认是 50MB，可通过 <code>ADV_FILE_SIZE_LIMIT_MB</code> 或 YAML 的 <code>advanced.file_size_limit_mb</code> 调整；这不会改变微信服务端的限制。
</details>

<details>
<summary><b>对话能记住多少上下文？</b></summary>
历史裁剪由 <code>MAX_HISTORY</code> 控制，默认 20；摘要检查窗口和压缩阈值分别由 <code>ADV_MESSAGES_WINDOW</code>、<code>ADV_SHORT_TERM_MAX_MESSAGES</code> 控制，默认均为 50。这些参数控制不同处理阶段，不等同于模型的 token 上限。长期记忆由 ChromaDB 存储，依赖对应组件与嵌入模型可用。
</details>

<details>
<summary><b>可选依赖不装会影响使用吗？</b></summary>
核心对话仍使用 <code>requirements.txt</code> 中的服务依赖。未安装可选依赖时，OCR、网页快照、本地语音转录等对应功能可能不可用，或转用已配置的云端接口；请按所需功能安装和配置。
</details>

<details>
<summary><b>安全机制有哪些？</b></summary>
项目提供路径沙箱、命令风险分级、操作确认、审查与审计等机制。具体行为受工具实现和 <code>config.yaml</code> 的安全配置影响，使用前应检查工作区、应用白名单和命令规则。
</details>

<details>
<summary><b>legacy 和 langgraph 后端有什么区别？</b></summary>
<code>legacy</code> 使用循环处理消息、模型请求和工具调用；<code>langgraph</code>（默认）使用状态图处理消息分类、确认等待、中断和恢复。两者通过 <code>AGENT_BACKEND</code> 选择，详细路径见架构文档。
</details>

<details>
<summary><b>Skill 管理页面为什么没有条目？</b></summary>

首次克隆未附带用户创建的 Skill。可在「Skill 管理」中新建，也可按 [Skill 使用说明](../tools/skills/README.md) 手动创建文件。生成的 Skill 默认保存在本地并由 Git 忽略。

</details>
