# TTS and voice cloning: pick a voice or clone your own, then type the script

[![Medux text to speech and voice cloning: watch the demo video](https://cdn.medux.io/social/tts_voice_cloning/cover.jpg)](https://cdn.medux.io/social/tts_voice_cloning/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Text to Speech on [Medux](https://medux.io) turns a written script into spoken audio. You can use a public AI voice or clone a voice you own or have permission to use. The demo picks an English documentary voice named Billy, generates speech from a short welcome message, previews and downloads the audio, then shows how to clone a voice from a recording.

**[Open the TTS Workshop](https://medux.io/workshop/tts)** · [Tutorial: TTS with Codex and MCP](https://medux.io/tutorials/tts_codex_mcp)

## How to use it

1. **Open the Workshop.** Choose Public voices or My cloned voices.
2. **Select or clone a voice.** Pick a featured voice, or upload a clean MP3, WAV or M4A recording you are authorized to use. Name the new voice and start the cloning task.
3. **Write your script.** Paste the exact words to be spoken. The script field supports up to 5,000 characters per generation, so split longer material into sections.
4. **Generate.** When the voice is ready, click Generate speech. Tasks run on the server, so you can come back to the result later.
5. **Review and download.** Listen to the result, check names, numbers and pacing, then download the audio.

Cloning creates the voice identity; TTS creates the new spoken performance with it. The demo highlights English, Chinese, Japanese and Spanish voices.

## Tips for better speech

- Match the voice language to the script language.
- Use commas, periods and shorter sentences to shape the rhythm.
- Spell out abbreviations a speech model may misread.
- Generate a short sample before processing a long script.
- Use a clean, low-noise reference recording for cloning.

> [!NOTE]
> Only clone voices you own or have permission to use, and disclose synthetic audio when appropriate. Never use cloning to impersonate or deceive others.

## Use it from an agent or the API

The same speech generation is available through the `medux_speech_create_audio` MCP tool and the Create Audio REST API.

- Claude: [Generate audio](../../examples/claude/generate/generate-create-audio/README.md)
- Codex: [Generate audio](../../examples/codex/generate/generate-create-audio/README.md)
- REST: [Create audio example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/generate/create-audio)

[← Back to the showcase](../README.md)
