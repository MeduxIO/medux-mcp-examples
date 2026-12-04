# Seedance 2.5: from one image to a cinematic shot

[![Seedance 2.5 on Medux: watch the demo video](https://cdn.medux.io/social/seedance25/cover.jpg)](https://cdn.medux.io/social/seedance25/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Seedance 2.5 is a video model from ByteDance's Seed team, available in the Seedance 2.5 Workshop on [Medux](https://medux.io). The demo turns a still image of a red vintage car on a coastal road into a moving shot, then shows Text to Video, where you generate from a written scene with no source image.

**[Open the Seedance 2.5 Workshop](https://medux.io/workshop/seedance25)**

## Two ways to create

| Mode | Input |
| --- | --- |
| Image to Video | Upload a reference image and describe what should move. |
| Text to Video | Describe a scene; no source image is needed. |

## How to use it

1. **Choose a mode.** Select Image to Video or Text to Video.
2. **Provide the input.** Upload a clear reference image, or write the scene for Text to Video.
3. **Describe the shot.** Name the subject, motion, camera and lighting.
4. **Pick settings.** Choose the supported duration, clarity and aspect ratio, then review the live credit estimate.
5. **Submit, preview and download.** When processing finishes, preview the clip and download it.

## Example prompt

Motion prompt used in the demo, with the red car image as the source:

> The red vintage convertible drives along the coastal road toward the camera. Sunlight glints on the chrome, waves break below the cliffs. Smooth tracking shot.

Try changing the camera movement, time of day or subject to make your own variation.

## Tips

- Pick one clear main action.
- Describe the camera: tracking shot, static camera, gentle push-in or slow pan.
- Keep the starting image clear, with a subject that is easy to distinguish.
- Match your framing to the aspect ratio.
- Test a short clip and refine the prompt; check the live estimate before spending credits.

> [!NOTE]
> Available durations depend on your account, and the current model guidance states that real human faces are not supported, so choose suitable source images and prompts.

## Use it from an agent or the API

The same generation is available through the `medux_video_generate_text_to_video` MCP tool and the text-to-video REST API.

- Claude: [Generate a text-to-video](../../examples/claude/generate/generate-create-text-to-video/README.md)
- Codex: [Generate a text-to-video](../../examples/codex/generate/text-to-video/README.md)
- REST: [Create text-to-video example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/generate/create-text-to-video)

[← Back to the showcase](../README.md)
