# Image to Video: one photo, a moving scene

[![Image to Video on Medux: watch the demo video](https://cdn.medux.io/social/image_to_video/cover.jpg)](https://cdn.medux.io/social/image_to_video/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Image to Video on [Medux](https://medux.io) animates a still photo or illustration from a motion prompt, using one of six AI video models. The demo starts from a coastal image and brings it to life: waves roll onto the sand, a sailboat drifts across the bay and seabirds glide past white cliffs.

**[Open the Image to Video Workshop](https://medux.io/workshop/image-to-video)**

## Models

Choose from Wan 3.0, Seedance 2.0 Mini, Seedance 2.0 Fast, Seedance 2.0, Seedance 2.5 and MiniMax H3. Each model has its own supported duration, clarity, aspect ratio and credit rates, so review its live settings and guidance before generating.

## How to use it

1. **Upload an image.** Use one clear JPG, PNG or WebP photo or illustration that you have permission to use.
2. **Choose a model.** Set a supported duration, clarity and aspect ratio.
3. **Write a motion prompt.** Describe what should move and how, with specific actions.
4. **Check the credit estimate.** The estimate changes with the model and video settings. Confirm it before you submit.
5. **Generate, preview and download.** The task processes on the server. Review the output and download the video when it is ready.

## Example prompt

> Gentle waves roll onto the beach and wash across the sand. A sailboat drifts slowly across the bay as seagulls glide above the white cliffs. Keep the camera steady and the coastline consistent.

## Tips

- Keep the movement specific: "waves gently roll ashore" works better than "make everything move".
- Describe the camera: locked-off, slow push-in, gentle pan or another simple move.
- Say which subjects and background details should stay consistent.
- Test short clips first and compare results before longer generations.
- Check each model's guidance, since supported inputs, output options and content restrictions differ.

## Use it from an agent or the API

The same generation is available through the `medux_video_generate_image_to_video` MCP tool and the matching REST API.

- Claude: [Create an image-to-video](../../examples/claude/generate/generate-create-image-to-video/README.md)
- Codex: [Image to video](../../examples/codex/generate/image-to-video/README.md)
- REST: [Create image-to-video example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/generate/create-image-to-video)

[← Back to the showcase](../README.md)
