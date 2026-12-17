<p align="center">
  <img src="docs/assets/cover.png" alt="WxAgent：微信消息连接本地电脑" width="100%">
</p>

<h1 align="center">WxAgent</h1>

<p align="center">通过微信使用运行在个人电脑上的 AI 智能体。</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/WeChat-iLink_Bot-07C160?style=flat-square" alt="WeChat iLink Bot">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-6E7681?style=flat-square" alt="License GPL-3.0"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="docs/reference.md">配置参考</a> ·
  <a href="docs/architecture.md">架构与扩展</a>
</p>

## 功能

WxAgent 使用 iLink Bot 协议连接微信，接收消息后调用大模型和本地工具，并通过微信返回文本、图片或文件。核心服务使用 Python，Web 管理面板使用 FastAPI + React。

| 模块 | 支持的能力 |
| --- | --- |
| 模型 | OpenAI 兼容接口与 Anthropic 原生接口，支持模型路由和失败降级 |
| 本地工具 | 文件读写、Python 与 Shell 执行、系统控制、下载和媒体处理 |
| 对话与记忆 | 多轮对话、分段回复、用户会话隔离、长期记忆与偏好检索 |
| 任务 | 定时任务、网页变化监控、Skill 场景扩展 |
| 安全 | 路径沙箱、命令风险分级、操作确认与审计日志 |
| 集成 | 飞书文档、云空间、多维表格与日历工具，MCP 外部工具接入 |
| 管理面板 | 服务启停、模型配置、运行日志、工具和 MCP 管理 |

## 工作方式

```mermaid
flowchart LR
    accTitle: WxAgent 工作方式
    accDescr: 微信消息由本地 WxAgent 处理，Agent 调用模型 API、本地工具或外部集成后返回结果。
    wechat["微信"] <--> agent["本地 WxAgent"]
    agent <--> model["模型 API"]
    agent <--> tools["本地工具"]
    agent <--> integration["飞书 API / MCP"]
```

飞书目前作为工具集成提供文档、消息、日历等操作；微信是聊天入口。后端与消息流详见 [架构说明](docs/architecture.md)。

## 快速开始

需要 Python 3.11+、模型 API Key，以及用于扫码连接的微信。项目以 Windows 为主要运行环境，部分系统工具依赖 Windows。

### 1. 安装

以下使用 PowerShell 克隆仓库并创建独立的服务虚拟环境。后续启动命令均在项目根目录执行：

```powershell
git clone https://github.com/Elaine-one/WxAgent.git
cd WxAgent
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

### 2. 配置模型

编辑 `.env`，填写 API Key、接口地址和模型名称。以 OpenAI 兼容接口为例：

```dotenv
LLM_PROVIDER=openai
LLM_API_KEY=你的APIKey
LLM_BASE_URL=https://api.deepseek.com/v1
LLM_MODEL=deepseek-chat
```

其他厂商、备用模型和工具配置见 [配置参考](docs/reference.md)、[.env.example](.env.example) 与 [config.yaml](config.yaml)。

### 3. 启动

```powershell
.\.venv\Scripts\python.exe main.py
```

按终端提示使用手机微信扫码。连接后即可向 Bot 发送消息。

首次启动会创建 `workspace/` 及其中的工具虚拟环境，并安装 `config.yaml` 中指定的基础包，需要联网下载依赖。服务使用的 `.venv/` 与工具使用的 `workspace/.venv/` 分开维护。向量检索首次使用嵌入模型时，也可能需要下载模型文件，详见 [首次初始化](docs/reference.md#首次初始化)。

也可以在终端中调试，不连接微信（仍需配置模型 API）：

```powershell
.\.venv\Scripts\python.exe main.py --dry-run
```

### Web 管理面板（可选）

首次构建前端需要 Node.js 和 npm。Node.js 需满足锁定依赖的 `^20.19.0 || >=22.12.0` 要求，建议使用 22.12 及以上版本：

```powershell
cd web/frontend
npm ci
npm run build
cd ../..
.\.venv\Scripts\python.exe web/run_web.py
```

打开 <http://127.0.0.1:8765>，可查看服务状态、修改配置和管理工具。前端开发说明见 [web/frontend/README.md](web/frontend/README.md)。

## 界面预览

### 微信对话

<p>
  <a href="docs/assets/wechat-demo.png"><img src="docs/assets/wechat-chat.png" alt="通过微信请求 Python 生成图表并接收图片" width="650"></a>
</p>

在微信中提供数据并请求生成图表，Agent 调用 Python 后返回图片。点击截图可查看完整界面。

<details>
<summary>查看管理面板：工作区配置</summary>

[![工作区目录、子目录与工具虚拟环境包配置](docs/assets/workspace-panel.png)](docs/assets/workspace-panel.png)

面板提供工作区目录、基础包及完整包配置。点击截图可查看原图。

</details>

## 文档

| 文档 | 内容 |
| --- | --- |
| [配置与使用参考](docs/reference.md) | 模型配置、工具分类、可选依赖、面板页面与常见问题 |
| [架构与扩展](docs/architecture.md) | 运行架构、状态流转、目录结构、工具扩展与协议 |
| [Skill 使用说明](tools/skills/README.md) | Skill 目录用途、创建方式、文件格式与触发规则 |
| [前端开发说明](web/frontend/README.md) | 管理面板的开发、构建、路由与 API |

## License

[GNU General Public License v3.0](LICENSE)

Copyright (C) 2026 Elaine-one
