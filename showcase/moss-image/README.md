# MOSS Image: from a prompt to a portrait

[![MOSS Image on Medux: watch the demo video](https://cdn.medux.io/social/moss_image/cover.jpg)](https://cdn.medux.io/social/moss_image/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

MOSS Image SFT on [Medux](https://medux.io) is a text-to-image model: write what you want to see, optionally list details to avoid, choose an output size, and generate a still image you can preview and download. The demo creates a fictional botanist portrait in a misty glasshouse.

**[Open the MOSS Image Workshop](https://medux.io/workshop/moss-image)**

## Pick a format

| Format | Size | Good for |
| --- | --- | --- |
| Square | 1024 × 1024 | Thumbnails, social graphics, visual concepts |
| Portrait | 768 × 1344 | Characters, posters, vertical creative assets |
| Landscape | 1344 × 768 | Scenery, mood boards, wide illustrations |

Choose one format per generation, based on where you intend to use the image.

## How to use it

1. **Write a clear prompt** describing the subject, setting, style and lighting.
2. **Add a negative prompt (optional)** for details you want to discourage.
3. **Select square, portrait or landscape.**
4. **Review the credit estimate** and click Generate Image.
5. **Follow the task status,** preview the completed still and download it. The task keeps processing on the server once submitted, and finished outputs also appear in Account Results.

## Demo prompt

> Original character portrait of a fictional 35-year-old woman botanist in a green field jacket, holding a fern in a misty glasshouse, soft daylight, realistic photograph

The demo's example negative prompt includes: blurry, low resolution, deformed hands, watermark, text.

This is a starting point, not a guaranteed recipe. Negative prompts can help but cannot guarantee perfect hands, text or anatomy. Change one detail at a time and review each result.

> [!NOTE]
> MOSS Image creates still images, not video. To animate a finished picture, use a separate Medux Image to Video workflow. For any real person's likeness, use only images you have permission to use; all depicted people must be adults.

## Use it from an agent or the API

The same generation is documented through the Text to Image Turbo API and the `medux_text_to_image` MCP tool, with explicit MOSS Image SFT model selection and asynchronous result retrieval.

- Claude: [Generate a text-to-image](../../examples/claude/generate/generate-text-to-image/README.md)
- Codex: [Generate a text-to-image](../../examples/codex/generate/generate-text-to-image/README.md)
- REST: [Text to Image Turbo example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/image/text-to-image-turbo)

[← Back to the showcase](../README.md)
