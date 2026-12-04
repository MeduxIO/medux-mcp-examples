# MiniMax H3 Image: one prompt, any canvas

[![MiniMax H3 Image on Medux: watch the demo video](https://cdn.medux.io/social/minimax_h3_image/cover.jpg)](https://cdn.medux.io/social/minimax_h3_image/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

MiniMax H3 Image on [Medux](https://medux.io) is a text-to-image workflow: write a prompt, optionally add a negative prompt, choose the output width and height in pixels, and generate a still image. The demo turns a short prompt into a snow-covered cabin under the northern lights. This is image generation, not video.

**[Open the MiniMax H3 Image Workshop](https://medux.io/workshop/minimax-h3-image)**

## How to use it

1. **Write your prompt.** Start with the subject, then add the setting, composition, materials, lighting and visual style.
2. **Add a negative prompt (optional).** Name details to avoid, such as unwanted text, watermarks, blur or distracting artifacts.
3. **Set the image width and height.** Plan for the final use, such as a wide banner, a vertical portrait, a square social post or a storyboard frame. Supported dimensions and credit estimates are shown in the tool.
4. **Generate, preview and download.** Adjust one detail at a time and try a new prompt if needed. Completed tasks can be revisited in Account Results.

## Example prompt

> A cozy mountain cabin under the northern lights, surrounded by snow-covered pine trees, warm glowing windows, wide cinematic composition, atmospheric winter night.

## Prompt tips

- Describe the main subject first, not just the mood.
- Specify a camera viewpoint and framing: wide shot, close-up or overhead.
- Name the light: golden hour, soft window light, neon glow or aurora.
- Choose a coherent aesthetic: cinematic photo, watercolor or editorial illustration.
- Design for the actual output aspect ratio instead of cropping later.

> [!NOTE]
> This workflow generates still images. To animate a finished picture, use a separate Image to Video workflow on Medux. Check the live credit estimate before generating.

## Use it from an agent or the API

In the Text to Image Turbo API, select `model_id: minimax-h3-image`. The `medux_text_to_image` MCP tool exposes the same route to agents.

- Claude: [Generate a text-to-image](../../examples/claude/generate/generate-text-to-image/README.md)
- Codex: [Generate a text-to-image](../../examples/codex/generate/generate-text-to-image/README.md)
- REST: [Text to Image Turbo example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/image/text-to-image-turbo)

[← Back to the showcase](../README.md)
