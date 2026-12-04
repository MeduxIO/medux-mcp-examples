# Seedance Omni Reference: three images and one clip in one shot

[![Seedance Omni Reference on Medux: watch the demo video](https://cdn.medux.io/social/seedance_omni/cover.jpg)](https://cdn.medux.io/social/seedance_omni/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Seedance Omni Reference on [Medux](https://medux.io) is a reference-guided video workflow. Instead of animating a single image, you give it separate references, such as images and, where supported, a video clip, and describe how the shot connects them. The demo combines a clay fox in a yellow raincoat, a rainy village street, a red umbrella and a walking clip into one new shot.

**[Open the Seedance Omni Reference Workshop](https://medux.io/workshop/seedance-omni-reference)**

## The four references in the demo

| Reference | Role |
| --- | --- |
| Image 1 | Character: a clay-style fox in a yellow raincoat and red boots |
| Image 2 | Environment: a cobblestone village street after rain, lit by shop windows |
| Image 3 | Prop: a bright red umbrella |
| Video clip | Motion: a short walking clip that guides the movement and camera |

## How to use it

1. **Open the Workshop** and choose a Seedance model plus the supported duration, aspect ratio and clarity settings. The listed models are Seedance 2.0 Mini, 2.0 Fast, 2.0 and 2.5.
2. **Upload your references.** Add a character, environment or object image; add a video clip if supported and useful for motion guidance.
3. **Write a prompt that maps each reference to its role.** Specify the subject's action, camera motion, mood and lighting.
4. **Check the credit estimate and generate.** Preview the result, then download the video.

## Example prompt

> The clay fox from image 1, wearing its yellow raincoat, walks down the clay street from image 2 holding the red umbrella from image 3. Copy the walking motion and camera from the reference video. Gentle rain, warm shop lights.

The prompt gives every source a specific job, which makes multi-reference generation easier to direct.

## Tips

- Assign every reference a specific job.
- Start with one clear motion and test short drafts.
- Supported inputs vary by model and interface. Multiple reference images and reference video are supported where available; audio references are not supported in this workflow.
- Use media you own or have permission to use, and respect character and likeness rights.

The `medux_video_generate_omni_reference_to_video` MCP tool and an Omni Reference to Video API cover the same workflow for agents and developers.

[← Back to the showcase](../README.md)
