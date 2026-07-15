---
scene: multimodal-vision
lang: zh
order: 10
eyebrow: 多模态虚拟模型
enabled: true
detailUrl: https://github.com/taichuy/1flowbase/wiki/Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase-CN
detailLabel: 阅读完整视觉工作流教程
---

# 让文本模型获得可控的看图能力。

主文本模型继续负责规划与编码，只在需要理解截图、界面、图表或文档时调用视觉模型，把多模态能力组合进同一个虚拟模型入口。

## Highlights

- 主文本模型始终掌控任务主线
- 视觉模型作为可复用的挂载工具
- 工具调用、结果、Token 与失败完整可追踪

## Gallery

![GLM 5.2 作为主文本模型并挂载多模态工具](assets/home/multimodal-vision/main-model.jpeg "保留文本模型作为主推理入口")
![在 1flowbase 中注册挂载视觉工具](assets/home/multimodal-vision/tool-registration.png "把视觉模型注册成可调用工具")
![视觉工具的 JSON Schema 配置](assets/home/multimodal-vision/vision-schema.png "用明确的工具结构约束视觉输入")
![Claude Code 图片工作流的完整执行轨迹](assets/home/multimodal-vision/trace-log.jpeg "检查完整的多模态执行轨迹")
