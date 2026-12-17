# Skill 使用说明

[返回主页](../../README.md) · [架构与扩展](../../docs/architecture.md)

`tools/skills/` 用于存放用户创建的 Skill。首次克隆后，目录内只有说明文件和包初始化文件；创建 Skill 后，管理面板才会显示对应条目。

本地生成的 Skill 可能包含应用名称、目录或工具参数，默认由 `.gitignore` 排除。需要共享时，请先检查文件内容，再明确选择要纳入版本控制的文件。

## 通过管理面板创建

1. 启动 Web 管理面板，打开「Skill 管理」。
2. 选择「新建 Skill」，填写名称、描述、触发词和工具动作；也可使用「AI 生成」后检查结果。
3. 保存后，文件写入本目录并注册到工具系统。可在工具注册表中检查加载情况。

## 手动创建

在本目录下创建 `.md` 文件，例如 `process_status.md`，内容如下：

````markdown
---
name: process_status
type: skill
description: 查看当前系统的进程信息
version: 1.0.0
enabled: true
triggers:
  - 查看当前进程
actions:
  - tool: list_processes
    args:
      sort_by: cpu
      top_n: 5
---

# 当前进程信息

调用系统工具，返回当前进程信息。
````

保存后重启 Agent，使工具发现机制加载该文件。通过微信发送包含触发词的消息后，Skill 会成为候选工具，是否调用由 Agent 决定。触发词采用不区分大小写的子串匹配，建议使用具体短语。

## 字段

| 字段 | 说明 |
| --- | --- |
| `name` | Skill 标识，建议与文件名一致；注册的工具名带有 `skill_` 前缀 |
| `description` | 向模型说明用途 |
| `enabled` | 是否启用，默认 `true` |
| `triggers` | 触发词列表；需要配置后才会注册为可调用工具 |
| `actions` | 工具动作列表，每项包含 `tool` 和 `args` |
| `version`、`author`、`tags` | 可选元数据 |

工具参数以当前工具注册表为准。Skill 的执行仍会调用相应工具，并可能返回操作确认请求。

加载和注册实现见 [tools/registry.py](../registry.py)。
