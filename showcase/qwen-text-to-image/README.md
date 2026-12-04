# Qwen Image 2.1: one scene, three looks

[![Qwen Image 2.1 on Medux: watch the demo video](https://cdn.medux.io/social/qwen_text_to_image/cover.jpg)](https://cdn.medux.io/social/qwen_text_to_image/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Qwen Image 2.1 on [Medux](https://medux.io) turns a text prompt into an image. The demo shows one cabin reimagined as a snowy night, a painted forest and a bright spring scene, then generates a vintage red tram from a single written scene. This is the text-to-image tool, not the separate Qwen Image Edit tool.

**[Open the Qwen Text to Image Workshop](https://medux.io/workshop/qwen-text-to-image)**

## How to use it

1. **Write a descriptive prompt.** Include the subject, environment, camera angle, lighting and style you want.
2. **Add a negative prompt (optional) and set the size.** Use the negative prompt to discourage unwanted details, then enter width and height in pixels.
3. **Generate.** Click Generate Image. The task runs on the server, and you can check its status in your account.
4. **Preview and download.** Revise the prompt to explore a new mood, season or composition.

## Example prompt

> A red vintage tram climbing a steep cobblestone street at sunrise, pastel houses, cinematic photograph, realistic details.

Negative prompt:

> blurry, low resolution, text, watermark

Canvas used in the demo: width 1344 px, height 768 px.

Try changing "sunrise" to "rainy evening" or "golden hour" and compare the atmosphere. Each generation may produce a different result.

## Prompt tips

- Start with one clear subject and avoid competing focal points.
- Specify a location and a recognizable environment.
- Describe the lighting: sunrise, soft window light, overcast or neon.
- Choose a style: cinematic photograph, watercolor, 3D art or illustration.
- Pick a canvas size for the intended use, then iterate.

## Use it from an agent or the API

The same generation is available through the `medux_text_to_image` MCP tool and the Text to Image Turbo REST API. The API uses `model_id: qwen-image-21` with a prompt, optional `negative_prompt`, `width` and `height`, and returns results asynchronously.

- Claude: [Generate a text-to-image](../../examples/claude/generate/generate-text-to-image/README.md)
- Codex: [Generate a text-to-image](../../examples/codex/generate/generate-text-to-image/README.md)
- REST: [Text to Image Turbo example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/image/text-to-image-turbo)

[← Back to the showcase](../README.md)
