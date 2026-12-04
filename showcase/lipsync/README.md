# Lip Sync: same face, new voice

[![Medux AI Lip Sync: watch the demo video](https://cdn.medux.io/social/lipsync/cover.jpg)](https://cdn.medux.io/social/lipsync/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

AI Lip Sync on [Medux](https://medux.io) takes a face from a photo or a video and synchronizes its lip movements to a speech audio file. The demo compares the same business presenter with original and replacement audio, then turns a portrait into a talking video from a voice track.

**[Open the Lip Sync Workshop](https://medux.io/workshop/lipsync)**

## Two ways to use it

- **Portrait plus audio:** a still image becomes a talking video.
- **Existing video plus new speech:** the visible face is re-synced to a new voice-over or line of dialogue.

## How to use it

1. **Choose a face.** Upload a well-lit portrait (JPG, PNG, WebP) or a source video (MP4, MOV, WebM, AVI). The speaker's mouth should be clearly visible.
2. **Add your speech audio.** Upload a clean voice file such as MP3, WAV, M4A, AAC, OGG or FLAC. If you have no audio yet, create a voice-over with Medux Text to Speech first.
3. **Review the credit estimate.** Check the estimate for your selected source and audio before you submit.
4. **Generate.** The task runs on Medux servers, and processing time depends on clip length and current service load. You can follow its status while it runs.
5. **Preview and download.** Check the timing and mouth shapes, then download the version you want.

## Tips for natural results

- Use a sharp, front-facing image with an unobstructed mouth.
- Choose speech with minimal background music or noise.
- Start with a short sample before a longer clip.
- Avoid heavy face occlusion, extreme angles and fast interruptions where possible.
- Preview lips, timing and face stability before publishing.

Output quality varies with the source image or video, the audio and task conditions.

> [!NOTE]
> Use faces, footage and voices you own or have permission to use. Obtain consent where needed and disclose synthetic media when appropriate.

## Use it from an agent or the API

The same generation is available through the `medux_video_create_audio_driven` MCP tool and the matching REST API.

- Claude: [Create an audio-driven video](../../examples/claude/generate/generate-create-audio-driven-video/README.md)
- Codex: [Lip sync](../../examples/codex/generate/lipsync/README.md)
- REST: [Create audio-driven video example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/generate/create-audio-driven-video)

[← Back to the showcase](../README.md)
