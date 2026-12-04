# Krea 2 Turbo: one prompt, three formats

[![Krea 2 Turbo on Medux: watch the demo video](https://cdn.medux.io/social/krea2_turbo/cover.jpg)](https://cdn.medux.io/social/krea2_turbo/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Krea 2 Turbo on [Medux](https://medux.io) turns a text prompt into a still image in square, portrait or landscape format. The demo covers the whole flow: prompt, optional exclusions, image size, generation, preview and download.

**[Open the Krea 2 Turbo Workshop](https://medux.io/workshop/krea2-turbo-unlimited)**

## Pick a format

| Format | Size | Good for |
| --- | --- | --- |
| Square | 1024 × 1024 | Profile visuals, social posts, digital art |
| Portrait | 768 × 1344 | Character portraits, fashion concepts, reference images for short-form video |
| Landscape | 1344 × 768 | Wide scenes, fantasy environments, moodboards, concept art |

Each run creates one still image. Generate separately to compare framing.

## How to use it

1. **Describe your image.** Give a clear subject, action or pose, environment, lighting and style.
2. **Add a negative prompt (optional).** Name details to avoid, such as unwanted text, blur, distortion or a watermark. A negative prompt is guidance, not a guarantee.
3. **Pick an output size.** Choose square, portrait or landscape for your final use.
4. **Generate and review.** Submit the task, check the result and download the image. Processing continues on the server after the task is accepted, even if you leave the page.

## Example prompt

> Cinematic portrait of a fictional 45-year-old lighthouse keeper wearing a thick wool sweater and yellow raincoat, standing on a stormy coast at dusk, realistic photography, dramatic natural light, finely detailed textures.

Optional negative prompt:

> blurry, low resolution, distorted hands, unwanted text, watermark

Change one detail at a time, such as lighting, framing or style, to compare results.

> [!NOTE]
> Krea 2 Turbo generates still images. To animate a finished picture, download it and use a separate [Image to Video](https://medux.io/workshop/image-to-video) workflow.

## Use it from an agent or the API

The same generation is available through the `medux_text_to_image` MCP tool and the Text to Image Turbo REST API.

- Claude: [Generate a text-to-image](../../examples/claude/generate/generate-text-to-image/README.md)
- Codex: [Generate a text-to-image](../../examples/codex/generate/generate-text-to-image/README.md)
- REST: [Text to Image Turbo example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/image/text-to-image-turbo)

[← Back to the showcase](../README.md)
