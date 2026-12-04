# MiniMax H3: five ways to create video

[![MiniMax H3 five modes on Medux: watch the demo video](https://cdn.medux.io/social/minimax_h3_five_modes/cover.jpg)](https://cdn.medux.io/social/minimax_h3_five_modes/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

MiniMax H3 on [Medux](https://medux.io) covers five video workflows: text, image, first frame, first and last frames, and Omni Reference. The demo walks through each one, from a coastal lighthouse to a seasonal transition and a talking character.

**[Open the MiniMax H3 Workshop](https://medux.io/workshop/minimax-h3-unlimited)** · **[Open MiniMax H3 Omni Reference](https://medux.io/workshop/minimax-h3-omni-reference)**

## The five modes

| Mode | What you provide | Demo example |
| --- | --- | --- |
| Text to Video | A prompt only: subject, action, lighting, mood, camera movement | A coastal lighthouse with rolling waves and cinematic light |
| Image to Video | A reference image plus the movement you want | A cup of coffee by a rain-covered window |
| First Frame to Video | A first frame that sets the opening composition, plus what happens next | A snowy street |
| First & Last Frame to Video | A starting image, an ending image and the transition between them | A summer landscape becoming a snowy winter scene |
| Omni Reference | Several reference images, each with a clear role | A presenter, a coastal setting and a cat in one talking scene |

The main Workshop currently lists four modes. Omni Reference has its own page, requires an eligible paid plan, and accepts 1-8 reference images; reference video and audio uploads are not supported there. The demo interface may differ from the current public controls.

## How to use it

1. **Choose the workflow** that matches your idea.
2. **Enter a clear prompt** and upload the required images or references.
3. **Choose the available format, duration and quality settings.**
4. **Review the estimated credit usage** and generate.
5. **Preview, refine and download.** Start with one clear action, specify the camera behavior and change one detail at a time.

## Example prompts

These are suggested prompts inspired by the demo, not exact transcriptions.

Text to video:

> A red-and-white lighthouse on a rocky coast at sunset. Ocean waves roll against the rocks, warm light breaks through clouds, and the camera slowly moves forward. Natural ocean ambience.

Image to video:

> Animate this café photograph. Rain trickles down the window, steam rises gently from the coffee, and the camera remains steady. Soft warm lighting.

First and last frames:

> Gradually transform the summer mountain lake into a snowy winter landscape. Preserve the general composition as snow spreads across the trees and shoreline.

> [!NOTE]
> Generation consumes credits and free video outputs carry a Medux watermark. Limits, available inputs and prices can change; check the live estimate before generating. Use media you own or have permission to use.

## Use it from an agent or the API

The Workshop modes are available through the `medux_text_image_to_video` MCP tool and the Text/Image to Video REST API.

- Claude: [Text / image to video](../../examples/claude/workshop/text-image-to-video/README.md)
- Codex: [Text / image to video](../../examples/codex/workshop/text-image-to-video/README.md)
- REST: [Text / image to video example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/video/text-image-to-video)

[← Back to the showcase](../README.md)
