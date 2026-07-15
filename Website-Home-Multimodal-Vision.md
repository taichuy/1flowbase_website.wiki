---
scene: multimodal-vision
lang: en
order: 10
eyebrow: Multimodal virtual model
enabled: true
detailUrl: https://github.com/taichuy/1flowbase/wiki/Make-GLM-5.2-See-Images-in-Claude-Code-with-1flowbase
detailLabel: Read the vision workflow guide
---

# Give text models controlled vision.

Keep a strong text model responsible for planning and coding, then let it call a vision model only when an image, UI, chart, or document needs to be understood.

## Highlights

- The main text model keeps control of the task
- Vision is exposed as a reusable mounted tool
- Every tool call, result, token, and failure stays traceable

## Gallery

![GLM 5.2 configured as the main text model with a mounted multimodal tool](assets/home/multimodal-vision/main-model.jpeg "Keep the text model as the main reasoning entry")
![Mounted vision tool registration in 1flowbase](assets/home/multimodal-vision/tool-registration.png "Register vision as a callable model tool")
![JSON Schema configuration for the mounted vision tool](assets/home/multimodal-vision/vision-schema.png "Constrain visual input with a clear tool schema")
![Execution trace for a Claude Code image workflow in 1flowbase](assets/home/multimodal-vision/trace-log.jpeg "Inspect the complete multimodal execution trace")
