# MiniMax H3: one prompt, video and sound

[![MiniMax H3 on Medux: watch the demo video](https://cdn.medux.io/social/minimax_h3/cover.jpg)](https://cdn.medux.io/social/minimax_h3/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

MiniMax H3 on [Medux](https://medux.io) is a multimodal video model that generates video with native audio, so one prompt can describe both what the viewer sees and hears, including dialogue and ambience. The demo shows a café conversation, a night-time street guitarist, a busy kitchen, two characters on a rooftop and a rainy neon street.

**[Open the MiniMax H3 Workshop](https://medux.io/workshop/minimax-h3-unlimited)**

## How to use it

1. **Open the Workshop.** The page supports text-to-video and image-to-video.
2. **Choose a starting point.** Use Text to Video, or animate a reference image you have permission to use with Image to Video.
3. **Write a focused prompt.** Describe the character, location, action, camera movement, lighting and sound. Put spoken dialogue in quotation marks so the intended line is clear.
4. **Choose output settings.** Select portrait, landscape or square, and review the duration and credit limits.
5. **Generate, preview and download.** Submit the task, track progress, preview the result and refine as needed.

## Prompt structure

A simple structure to start from:

> [CHARACTER] + [LOCATION] + [ACTION] + [CAMERA] + [LIGHTING] + [DIALOGUE] + [AMBIENT SOUND]

Example prompt:

> A cheerful adult woman sits at a sunlit café window counter, holding a ceramic cappuccino cup. Medium close-up, subtle handheld camera push-in, warm realistic lighting and natural facial movement. She smiles at the camera and says, "First coffee of the day!" Soft café chatter, cups gently clinking and an espresso machine hissing in the background. One continuous cinematic shot.

Tips:

- Start with one main subject and one clear action.
- Use short, natural dialogue if speech matters.
- Describe sounds that belong in the scene.
- Test a shorter clip, then iterate on the prompt.

> [!NOTE]
> Tasks use credits, and free-plan output carries a watermark. Check the live estimate and your plan limits before generating. Use only media and likenesses you have permission to use.

## Use it from an agent or the API

The same generation is available through the `medux_text_image_to_video` MCP tool and the Text/Image to Video REST API.

- Claude: [Text / image to video](../../examples/claude/workshop/text-image-to-video/README.md)
- Codex: [Text / image to video](../../examples/codex/workshop/text-image-to-video/README.md)
- REST: [Text / image to video example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/video/text-image-to-video)

[← Back to the showcase](../README.md)
