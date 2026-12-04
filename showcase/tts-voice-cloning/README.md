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

## Social copy

Ready-to-use copy for sharing this demo, taken from the Medux campaign kit.

### X (Twitter)

**Post 1**

```text
Your voice. A brand-new script. 🎙️

Choose a ready-made AI voice or clone one you own, then turn text into natural-sounding speech. Preview + download in one workflow.

Try Medux TTS: https://medux.io/workshop/tts

#VoiceCloning #TextToSpeech
```

**Post 2**

```text
Can one recording become your next voice-over? 👀

Record (with permission) -> clone your voice -> paste a script -> generate speech.

See the workflow on Medux: https://medux.io/workshop/tts

#AIVoice #AITTS
```

**Pinned reply**

```text
What would you make with an AI version of your own voice? 🎙️

A YouTube intro, an audiobook, or a course?

Pick a public voice or clone one you have permission to use:
https://medux.io/workshop/tts
```

### YouTube

**Title options**

```text
AI Voice Cloning + Text to Speech in ONE Tool?! | Medux TTS
Clone Your Voice, Type a Script, Hear It Speak! | Medux AI TTS
Text to Speech AI: Public Voices vs Voice Cloning (Demo) | Medux
```

<details>
<summary><b>Description</b> (4,815 characters)</summary>


```text
🎙️ CLONE YOUR VOICE. TYPE A NEW SCRIPT. HEAR IT SPEAK.

What if you could write new words and hear them performed by a familiar voice? Medux Text to Speech brings AI voice selection, voice cloning, speech generation, audio preview, and downloads into one browser workflow.

🚀 TRY MEDUX TTS + VOICE CLONING:
https://medux.io/workshop/tts

🌐 Explore Medux: https://medux.io

---
WHAT YOU'LL SEE IN THIS DEMO

1. Pick a public AI voice. The example uses an English male documentary voice named Billy.
2. Write a script. We paste a short welcome message and start speech generation.
3. Preview and download. The completed audio plays directly on the page.
4. Explore different languages. The demo highlights English, Chinese, Japanese, and Spanish voices.
5. Clone an authorized voice. Upload a recording, give it a name, and create a reusable voice.
6. Improve the result. Match the language, use punctuation, and test a short passage.
7. Connect your workflow. See how Medux TTS fits into API and MCP-powered production.

---
WHAT IS AI TEXT TO SPEECH?

Text-to-speech (TTS) turns written words into spoken audio using an AI voice. Instead of recording every update, creators can edit a script, choose a voice, generate audio, listen, and revise.

VOICE CLONING IS DIFFERENT.

With voice cloning, you provide a clean recording of a voice you own or have permission to use. Once the cloning task finishes, that voice becomes an option for synthesizing new text. Cloning creates the voice identity; TTS creates the new spoken performance.

---
HOW TO CLONE A VOICE AND GENERATE SPEECH

STEP 1 - OPEN MEDUX TTS
Visit https://medux.io/workshop/tts and choose Public voices or My cloned voices.

STEP 2 - SELECT OR CLONE
Pick a featured voice, or upload a clean MP3, WAV, or M4A recording that you are authorized to use. Name the new voice and start the cloning task.

STEP 3 - WRITE YOUR SCRIPT
Paste the exact words you want spoken. The Medux script field supports up to 5,000 characters per generation; split longer material into sections.

STEP 4 - GENERATE
When the voice is ready, click Generate speech. Tasks run on the server, so you can return to the result later.

STEP 5 - REVIEW AND DOWNLOAD
Listen to the finished voice-over, check tricky words and pacing, and download the audio for your project.

---
WHAT CAN YOU CREATE WITH MEDUX TTS?

🎬 YouTube narration - product demos, documentaries, tutorials, and short-form videos.
📚 Education - explainers, language lessons, onboarding, and training modules.
🎙️ Podcasts - intros, scripted segments, and draft episodes.
📖 Audiobooks - narration drafts and story previews.
📢 Marketing - ads, launch announcements, and product walkthroughs.
🤖 AI avatars - generate authorized speech, then pair it with Medux Lip Sync for a talking image or video.

---
TIPS FOR MORE NATURAL AI SPEECH

- Match your voice and script language for clearer pronunciation.
- Use commas, periods, and shorter sentences to shape the rhythm.
- Spell out abbreviations that a speech model may misread.
- Generate a short sample before processing a long script.
- Use a clean, minimally noisy reference recording for cloning.
- Listen to the entire result before publishing, especially names and numbers.

---
API + MCP: FROM SCRIPT TO AUDIO IN AN AUTOMATED WORKFLOW

Medux also supports developer workflows through API and MCP. An AI agent can help upload authorized reference audio, start a clone task, monitor processing, generate speech from the resulting voice asset, and retrieve the output. Review the proposed inputs and permissions before running an automated voice job.

---
FREQUENT QUESTIONS

Which languages are demonstrated? English, Chinese, Japanese, and Spanish. Additional voices and styles are available through the broader Voice Library.

Is generation instant? Processing time varies by script length and service load. Preview the result when the task completes.

Can I try it with credits? Eligible accounts may have trial credits, but the balance required to start and final task cost can differ. Check the current estimate on Medux before submitting.

---
VIDEO CHAPTERS
00:00 From text to a real voice
00:13 Choose an AI narrator
00:19 Generate your script
00:26 Listen and download
00:32 Featured languages
00:39 Clone a voice recording
00:53 Tips for better output
01:03 Medux API and MCP

💬 YOUR TURN: What would you create first with an AI version of your own voice: a YouTube intro, a course, an audiobook, or something else? Tell us in the comments!

👉 Try Medux TTS: https://medux.io/workshop/tts
💜 Like, subscribe, and follow for more AI creator workflows.

Only clone voices you own or have permission to use. Disclose synthetic audio when appropriate and never use cloning to impersonate or deceive others.

#VoiceCloning #TextToSpeech #AITTS #AIVoice #Medux
```

</details>

**Tags**

```text
AI voice cloning, voice cloning AI, text to speech, AI text to speech, TTS, Medux TTS, Medux, AI voice generator, clone your voice, voice clone from audio, text to audio, AI speech generator, realistic AI voice, voice over generator, AI narration, YouTube voiceover, speech synthesis, TTS tutorial, AI voice demo, natural sounding AI voice, AI dubbing, voice cloning tutorial, custom AI voice, AI audio tools, audio for lip sync, Medux MCP, AI voice API, create voice from sample
```

**Pinned comment**

```text
🎙️ What would YOU create if your voice could read a brand-new script?

Medux TTS brings two options together:
✅ Choose a ready-made voice for narration
✅ Clone a voice you own or have permission to use

Then paste your script, generate, preview, and download the speech.

🚀 Try it here: https://medux.io/workshop/tts

Quick tip: start with two short sentences, listen for pronunciation, then expand your script. Use punctuation to shape pauses.

💬 Comment below: YOUTUBE / PODCAST / COURSE / AUDIOBOOK - what would you make first?

Subscribe for more Medux AI creation demos. 💜
```

[← Back to the showcase](../README.md)
