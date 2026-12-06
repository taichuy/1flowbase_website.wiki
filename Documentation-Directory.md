# Documentation Directory

This page controls the documentation shown on the 1flowbase website. Tutorial and license pages may live in either the [main 1flowbase Wiki](https://github.com/taichuy/1flowbase/wiki) or the [website Wiki](https://github.com/taichuy/1flowbase_website/wiki); the website imports the linked Markdown whenever it builds.

Each tutorial row uses one stable website slug and may provide a Chinese page, an English page, or both. Keep the table headings and the `English | 中文` category title format unchanged.

## Tutorials

### Use cases | 使用场景

| Slug | 中文 | English |
| --- | --- | --- |
| `glm-vision` | [让 GLM-5.2 在 Claude Code 里看图](https://github.com/taichuy/1flowbase/wiki/Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase-CN) | [Make GLM-5.2 See Images in Claude Code](https://github.com/taichuy/1flowbase/wiki/Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase) |
| `fusion-workflow` | [Fusion 风格多模型工作流](https://github.com/taichuy/1flowbase/wiki/Fusion-Style-Workflow-CN) | [Fusion-Style Multi-Model Workflow](https://github.com/taichuy/1flowbase/wiki/Fusion-Style-Workflow) |
| `smart-routing` | [智能 LLM 路由](https://github.com/taichuy/1flowbase/wiki/Smart-LLM-Routing-for-AI-Agents-CN) | [Smart LLM Routing for AI Agents](https://github.com/taichuy/1flowbase/wiki/Smart-LLM-Routing-for-AI-Agents) |
| `token-bom` | [Claude Code Agent 的 Token BOM](https://github.com/taichuy/1flowbase/wiki/Token-Bill-of-Materials-for-Claude-Code-Agents-CN) | [Token Bill of Materials for Claude Code Agents](https://github.com/taichuy/1flowbase/wiki/Token-Bill-of-Materials-for-Claude-Code-Agents) |

### Evaluation checklists | 场景评估清单

| Slug | 中文 | English |
| --- | --- | --- |
| `gateway-evaluation` | [评估自托管 AI 网关](https://github.com/taichuy/1flowbase/wiki/Evaluate-a-Self-Hosted-AI-Gateway-CN) | [Evaluate a Self-Hosted AI Gateway](https://github.com/taichuy/1flowbase/wiki/Evaluate-a-Self-Hosted-AI-Gateway) |
| `run-review-evaluation` | [构建 AI 运行评审原型](https://github.com/taichuy/1flowbase/wiki/Prototype-an-AI-Run-Review-App-CN) | [Prototype an AI Run Review App](https://github.com/taichuy/1flowbase/wiki/Prototype-an-AI-Run-Review-App) |

### Engineering | 工程手册

| Slug | 中文 | English |
| --- | --- | --- |
| `console-route-registry` | [Console Route Registry 路由注册指南](https://github.com/taichuy/1flowbase/wiki/Console-Route-Registry-Route-Registration-CN) | — |
| `schema-ui-layering` | [Schema UI 分层](https://github.com/taichuy/1flowbase/wiki/Schema-UI-Layering-CN) | — |
| `multi-agent-workspaces` | [Git 工作空间与多 Agent 并发开发手册](https://github.com/taichuy/1flowbase/wiki/Git-Workspaces-for-Multi-Agent-Development-CN) | — |

## License

| 中文 | English |
| --- | --- |
| [1flowbase 开源与社区许可协议说明](https://github.com/taichuy/1flowbase_website/wiki/License-Agreement-CN) | [1flowbase Open-Source and Community License](https://github.com/taichuy/1flowbase_website/wiki/License-Agreement) |

## Editing workflow

1. Write or update the tutorial in the main 1flowbase Wiki.
2. Add or reorder its row above when the website directory needs to change.
3. Save this page. The next website build imports the current Markdown, rewrites links between imported tutorials, and publishes it under `/docs/<slug>/` or `/zh/docs/<slug>/`.
