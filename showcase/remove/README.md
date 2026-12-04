# Medux Remove: clean up photos and videos with AI

[![Medux Remove: watch the demo video](https://cdn.medux.io/social/remove/cover.jpg)](https://cdn.medux.io/social/remove/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Medux Remove is a collection of focused AI tools for cleaning up images and videos. The demo opens with a balcony scene and burned-in captions, shows the before and after, then walks through the browser workflow from upload to processed result and the other cleanup options.

**[Open the Remove Workshop](https://medux.io/workshop/remove)**

Use only images and footage you own or are authorized to edit.

## Pick a removal task

| Task | What it does |
| --- | --- |
| Video object remover | Draw a region over the video frame to select an unwanted object; the tool processes the selected area. |
| Video object removal by prompt | Describe the object and its location in text instead of drawing a region. Clear descriptions work best. |
| Video subtitle remover | Removes burned-in captions that are part of the video pixels, for example before adding new subtitles or localizing a clip. |
| Image background remover | Separates the main subject from its background to make a transparent cutout. |
| Video background remover | Removes the background of a video while keeping the moving foreground subject. |
| Logo and watermark cleanup | Dedicated workflows for removing visible logos or draft overlays from footage you own or have permission to modify. |

## How to use it

1. **Choose the task.** Open the Remove Workshop and select the tool for what you want gone: a subtitle, an object, a background or an authorized overlay.
2. **Upload the source.** Add a photo or supported video file. Accepted formats and size limits are shown on the selected tool page.
3. **Guide the edit.** Depending on the tool, draw a removal box, describe the object with a prompt, or run the background-removal workflow.
4. **Process and preview.** Submit the task, compare the output with your original and inspect moving scenes for artifacts.
5. **Download.** Save the result for your next authorized project.

## Tips for cleaner results

- Start with clear footage and keep your original file.
- When selecting an object, include the whole object but avoid covering the subject you want to keep.
- When writing a prompt, describe the object's appearance and position precisely.
- For subtitles, target burned-in text rather than a separate subtitle track.
- Check motion, occlusions and cuts before publishing, and review every frame after logo or watermark removal.
- Results vary with source quality and scene complexity; a short test clip is a good first step.

## Use it from an agent or the API

The Remove Workshop maps to the `medux_video_logo_removal` MCP tool and the video logo removal REST API. Check each tool's documented inputs before automating a workflow.

- Claude: [Video logo removal](../../examples/claude/process/process-video-logo-removal/README.md)
- Codex: [Video logo removal](../../examples/codex/process/process-video-logo-removal/README.md)
- REST: [Video logo removal example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/video/video-logo-removal)

[← Back to the showcase](../README.md)
