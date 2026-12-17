# 配置与使用参考

[返回主页](../README.md)

## 配置参考

### 环境变量（.env）

| 变量 | 必填 | 默认值 | 说明 |
|------|:----:|--------|------|
| `LLM_PROVIDER` | ✅ | `openai` | `openai`（兼容接口）或 `anthropic` |
| `LLM_API_KEY` | ✅ | — | API 密钥 |
| `LLM_BASE_URL` | ✅ | `https://api.deepseek.com/v1` | API 地址 |
| `LLM_MODEL` | ✅ | `deepseek-chat` | 模型名称 |
| `WORKSPACE_DIR` | | `项目目录/workspace` | 工作区根目录 |
| `AGENT_BACKEND` | | `langgraph` | `langgraph`（推荐）或 `legacy` |
| `MAX_TOOL_ROUNDS` | | 10 | 每任务最大工具调用轮数 |
| `ADV_MAX_CHARS` | | 600 | 分段发送字数上限 |
| … | | | 环境变量示例见 [`.env.example`](../.env.example) |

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

## 工具分类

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

```bash
python -m pip install pilk faster-whisper  # 语音转录
python -m pip install paddleocr paddlepaddle  # 本地 OCR
python -m pip install watchdog  # 后台文件索引
python -m pip install playwright
python -m playwright install  # 网页快照所需浏览器
```

媒体处理还需要系统中可用的 FFmpeg。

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
同一微信账号只能绑定一个 Bot。删除 <code>session.json</code> 后重新扫码。
</details>

<details>
<summary><b>发送图片微信端显示"图片已过期或被清理"？</b></summary>
检查 <code>channel/client.py</code> 中 <code>_build_base_info()</code> 的 <code>channel_version</code> 是否为 <code>"2.4.4"</code>。
</details>

<details>
<summary><b>支持哪些文件格式？</b></summary>
图片（png/jpg/gif/webp）、视频（mp4/mov/avi）、普通文件（pdf/zip/doc 等），单文件 50MB。
</details>

<details>
<summary><b>对话能记住多少上下文？</b></summary>
短期：每用户保留最近 20 条消息。长期：ChromaDB 向量记忆跨会话持久化，超 50 条自动压缩摘要。
</details>

<details>
<summary><b>可选依赖不装会影响使用吗？</b></summary>
不会。所有可选依赖均为条件导入，缺少时对应功能自动降级，不影响核心对话和工具调用。
</details>

<details>
<summary><b>安全机制有哪些？</b></summary>
六层防护：路径沙箱、命令风险分级、AI 安全审查、审计日志、数据出境同意、剪贴板脱敏。
</details>

<details>
<summary><b>legacy 和 langgraph 后端有什么区别？</b></summary>
<code>legacy</code>：简单循环，消息→LLM→工具→回复。<code>langgraph</code>（默认）：完整状态机，支持消息分类、人机确认、中断恢复、元命令。推荐 langgraph。
</details>
