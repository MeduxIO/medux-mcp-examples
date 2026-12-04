# Wan 3.0: turn one image and one motion prompt into a video

[![Wan 3.0 on Medux: watch the demo video](https://cdn.medux.io/social/wan3/cover.jpg)](https://cdn.medux.io/social/wan3/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Wan 3.0 on [Medux](https://medux.io) animates a still image with a text motion prompt. The demo starts from a forest waterfall photo and produces a moving shot with flowing water, drifting mist and a slow camera push-in. The same workflow also covers illustrated characters, product shots and nature scenes.

**[Open the Wan 3.0 Workshop](https://medux.io/workshop/wan3)**

This Workshop page is an image-to-video workflow, not a text-only video generator.

## How to use it

1. **Open the Workshop.**
2. **Upload a source image** you own or have permission to animate. Photos and illustrations can both work.
3. **Write a motion prompt** describing the subject, action, environment and camera movement.
4. **Choose settings** from the currently available duration, clarity and aspect-ratio options.
5. **Check the live credit estimate**, then submit the task.
6. **Preview and download** the finished video.

Available settings and prices depend on your account and the current model catalog.

## Example prompt

> Water cascades over the mossy rocks while mist drifts through the light rays. Ferns sway gently. Slow push-in camera.

The source image already supplies the rocks, waterfall, ferns and light, so the prompt only describes what moves.

## Writing motion prompts

Structure: subject, action, environmental motion, camera move, lighting or mood. Start with one main action and one camera move, and simplify if the scene looks too busy. Other examples from the demo:

- Illustration: "A fox pauses in a snowy forest as snowflakes fall. Its ears twitch gently. Slow cinematic camera drift. Soft winter light."
- Product: "Fresh steam curls above a coffee cup as the camera slowly moves closer. Warm cafe light, gentle depth of field."
- Landscape: "Ocean waves roll toward a rocky shore, clouds drift slowly, and the camera makes a subtle forward push."

A sharp image with a clearly recognizable main subject gives the best starting point.

## Use it from an agent or the API

The same workflow is available through the `medux_video_generate_image_to_video` MCP tool and the Image to Video REST API.

- Claude: [Generate an image-to-video](../../examples/claude/generate/generate-create-image-to-video/README.md)
- Codex: [Generate an image-to-video](../../examples/codex/generate/image-to-video/README.md)
- REST: [Image to Video example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/generate/create-image-to-video)

[← Back to the showcase](../README.md)
