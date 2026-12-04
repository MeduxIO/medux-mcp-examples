# First & Last Frame to Video: two frames, one continuous shot

[![First & Last Frame to Video on Medux: watch the demo video](https://cdn.medux.io/social/first_last_frame_to_video/cover.jpg)](https://cdn.medux.io/social/first_last_frame_to_video/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

First & Last Frame to Video on [Medux](https://medux.io) lets you set both how a shot begins and how it ends. You provide a first frame, a last frame and a motion prompt, and the model generates the transition between them. The demo turns a snow-covered cabin into the same cabin in spring.

**[Open the First & Last Frame to Video Workshop](https://medux.io/workshop/first-last-frame-to-video)**

## How to use it

1. **Upload the first frame.** Choose the image that opens the video.
2. **Upload the last frame.** Choose the image that defines the ending.
3. **Describe the motion.** Explain what changes over time: subjects, camera movement, environment, lighting and pace.
4. **Choose a model.** The workflow currently offers Seedance 2.0 Fast, Seedance 2.5 and MiniMax H3. Supported durations and output settings vary by model.
5. **Review the estimate and generate.** Check the current credit estimate before you submit. The task keeps processing on the server, and you can then preview and download the clip.

## Example prompt

> A cinematic time-lapse of a cabin in a birch forest. Snow melts, fresh leaves grow, and winter gradually becomes spring. Slow camera push-in, natural light.

## Tips

- Keep the main subject and composition recognizable in both images.
- Describe one main change and a simple camera move.
- Match perspective and art style where possible.
- Start with a short clip before trying more ambitious transitions.
- Use images you own or have permission to animate.

Other transitions to try: day to night, before and after, a product reveal, or an animation between two illustrations of the same scene.

## Use it from an agent or the API

The same generation is available through the `medux_video_generate_first_last_frame_to_video` MCP tool and the matching REST API.

- Claude: [Create a first-last-frame video](../../examples/claude/workshop/create-first-last-frame-to-video/README.md)
- Codex: [Create a first-last-frame video](../../examples/codex/workshop/create-first-last-frame-to-video/README.md)
- REST: [Create first-last-frame-to-video example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/generate/create-first-last-frame-to-video)

[← Back to the showcase](../README.md)
