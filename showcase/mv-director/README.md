# MV Director: one photo, one song, an AI music video

[![MV Director on Medux: watch the demo video](https://cdn.medux.io/social/mv_director/cover.jpg)](https://cdn.medux.io/social/mv_director/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

MV Director on [Medux](https://medux.io) combines a performer photo, an audio track you supply and optional creative direction into a performance-led music video. The demo turns a still portrait into a pop singer on a stage with cyan and violet haze. MV Director does not compose a song from a text prompt; the soundtrack is yours.

**[Open the MV Director Workshop](https://medux.io/workshop/mv-director)**

## How to use it

1. **Upload a singer photo.** Use a clear JPG, PNG or WebP portrait, ideally with an unobstructed face and consistent lighting. A sample portrait is available.
2. **Add your song.** The Workshop supports MP3, WAV, M4A, AAC, OGG and FLAC files, or you can start with a sample track.
3. **Describe your performer (optional).** Write a concise persona with outfit, mood and setting.
4. **Generate the music video.** Submit the request and check the task status. Generation runs on Medux servers, and you can return to Account Results while it processes.
5. **Preview and download.** Check whether the persona and soundtrack fit your concept, then download the video.

The demo pairs a 12-second audio segment with a 12-second output. That is this example, not a fixed generation time or output length.

## Sample persona

Inspired by the demo, not a verbatim transcript:

> A platinum-bob pop singer wearing a silver sequined jacket over a black turtleneck, singing into a vintage microphone in soft cyan and violet stage haze. Confident energy, intimate performance close-ups.

## Tips

- Start with a sharp, well-lit portrait of a single performer.
- Use a clean, finished audio file and trim unwanted silence.
- Keep the persona focused: one outfit, one stage, one mood.
- Match the direction to the song's energy.
- Review the result for visual consistency and the fit between audio and performance.

> [!NOTE]
> Use only music and likenesses you own or are authorized to use. Check the live credit estimate and plan limits before generating.

## Use it from an agent or the API

The same generation is available through the `medux_mv_director` MCP tool and the MV Director REST API.

- Claude: [MV Director](../../examples/claude/workshop/mv-director/README.md)
- Codex: [MV Director](../../examples/codex/workshop/mv-director/README.md)
- REST: [MV Director example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/video/mv-director)

[← Back to the showcase](../README.md)
