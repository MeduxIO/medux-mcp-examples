# Z-Image Turbo: one prompt, custom width and height

[![Z-Image Turbo on Medux: watch the demo video](https://cdn.medux.io/social/z_image/cover.jpg)](https://cdn.medux.io/social/z_image/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Z-Image Turbo on [Medux](https://medux.io) is a text-to-image model. Describe a scene, optionally add a negative prompt, set the output width and height in pixels, then generate, preview and download. The demo turns one prompt into a sleeping ginger cat in a snowy bookshop window and tries portrait, square and wide layouts.

**[Open the Z-Image Workshop](https://medux.io/workshop/z-image)** · [Text to Image Turbo API reference](https://medux.io/api-reference/image/text-to-image-turbo)

## How to use it

1. **Write a detailed prompt.** Describe the subject, setting, lighting and style.
2. **Add a negative prompt (optional).** Name elements to avoid, such as blur, unwanted text or distortions.
3. **Choose image dimensions.** Enter width and height in pixels: a tall canvas for social posts, square for profile or feed images, wide for banners and scene concepts.
4. **Generate, preview and download.** Submit the task, check the result when it is ready and download the image. Check the Workshop for the current credit estimate before generating.

The three formats in the demo come from entering different dimensions. They are not automatic exports, and each run creates one image.

## Example prompt

> A cozy bookshop window on a snowy evening, warm lamplight, a ginger cat asleep on a stack of books, realistic photography.

To explore variations, keep the subject and change one or two details at a time, such as a rainy evening, golden-hour sunlight, a watercolor style or wider framing.

> [!NOTE]
> Z-Image Turbo generates still images. A generated still can be used as the input for a separate image-to-video workflow.

## Use it from an agent or the API

The Workshop uses `model_id: zimage-turbo` through the Text to Image Turbo service. The same capability is available through the `medux_text_to_image` MCP tool and the REST API, which supports prompts, negative prompts and pixel dimensions.

- Claude: [Generate a text-to-image](../../examples/claude/generate/generate-text-to-image/README.md)
- Codex: [Generate a text-to-image](../../examples/codex/generate/generate-text-to-image/README.md)
- REST: [Text to Image Turbo example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/image/text-to-image-turbo)

[← Back to the showcase](../README.md)
