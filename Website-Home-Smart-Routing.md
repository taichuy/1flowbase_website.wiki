---
scene: smart-routing
lang: en
order: 30
eyebrow: AI gateway routing
enabled: true
detailUrl: https://github.com/taichuy/1flowbase/wiki/Smart-LLM-Routing-for-AI-Agents
detailLabel: Read the smart routing guide
---

# Route each task through the right model path.

Keep one stable model endpoint for Claude Code, Codex, and other clients while the workflow selects a specialist model, fallback, or tool path from the request context.

## Highlights

- Clients keep one familiar endpoint and model name
- Routing logic stays visible and editable in the workflow
- Latency, token use, and failures remain attributable to each path

## Gallery

![Claude Code calling a stable 1flowbase model endpoint](assets/home/smart-routing/client-demo.png "Keep the client integration unchanged")
![Smart routing tool and model path configuration in 1flowbase](assets/home/smart-routing/tool-registration.png "Make routing rules explicit in the workflow")
![Smart routing execution log showing the selected path](assets/home/smart-routing/run-log.png "See which path ran and why")
