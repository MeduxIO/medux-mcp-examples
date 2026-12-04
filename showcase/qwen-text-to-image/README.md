# Qwen Image 2.1: one scene, three looks

[![Qwen Image 2.1 on Medux: watch the demo video](https://cdn.medux.io/social/qwen_text_to_image/cover.jpg)](https://cdn.medux.io/social/qwen_text_to_image/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

Qwen Image 2.1 on [Medux](https://medux.io) turns a text prompt into an image. The demo shows one cabin reimagined as a snowy night, a painted forest and a bright spring scene, then generates a vintage red tram from a single written scene. This is the text-to-image tool, not the separate Qwen Image Edit tool.

**[Open the Qwen Text to Image Workshop](https://medux.io/workshop/qwen-text-to-image)**

## How to use it

1. **Write a descriptive prompt.** Include the subject, environment, camera angle, lighting and style you want.
2. **Add a negative prompt (optional) and set the size.** Use the negative prompt to discourage unwanted details, then enter width and height in pixels.
3. **Generate.** Click Generate Image. The task runs on the server, and you can check its status in your account.
4. **Preview and download.** Revise the prompt to explore a new mood, season or composition.

## Example prompt

> A red vintage tram climbing a steep cobblestone street at sunrise, pastel houses, cinematic photograph, realistic details.

Negative prompt:

> blurry, low resolution, text, watermark

Canvas used in the demo: width 1344 px, height 768 px.

Try changing "sunrise" to "rainy evening" or "golden hour" and compare the atmosphere. Each generation may produce a different result.

## Prompt tips

- Start with one clear subject and avoid competing focal points.
- Specify a location and a recognizable environment.
- Describe the lighting: sunrise, soft window light, overcast or neon.
- Choose a style: cinematic photograph, watercolor, 3D art or illustration.
- Pick a canvas size for the intended use, then iterate.

## Use it from an agent or the API

The same generation is available through the `medux_text_to_image` MCP tool and the Text to Image Turbo REST API. The API uses `model_id: qwen-image-21` with a prompt, optional `negative_prompt`, `width` and `height`, and returns results asynchronously.

- Claude: [Generate a text-to-image](../../examples/claude/generate/generate-text-to-image/README.md)
- Codex: [Generate a text-to-image](../../examples/codex/generate/generate-text-to-image/README.md)
- REST: [Text to Image Turbo example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/image/text-to-image-turbo)

## Social copy

Ready-to-use copy for sharing this demo, taken from the Medux campaign kit.

### X (Twitter)

**Post 1**

```text
One cabin. Three completely different looks. 🏡❄️🌸

Qwen Image 2.1 turns text into cinematic scenes - from a snowy night to a painted world. We also generated a vintage red tram. 🚋

Try it on Medux: https://medux.io/workshop/qwen-text-to-image

#QwenImage #AIArt
```

**Post 2**

```text
That red tram? Created from a text prompt. 🚋✨

Describe the scene, set your image size, add an optional negative prompt, and generate with Qwen Image 2.1.

Try it: https://medux.io/workshop/qwen-text-to-image

#TextToImage #GenerativeAI
```

**Pinned reply**

```text
Want to recreate the tram from our demo? 🚋

Prompt: A red vintage tram climbing a steep cobblestone street at sunrise, pastel houses, cinematic photograph, realistic details.

Try it: https://medux.io/workshop/qwen-text-to-image

What scene should we create next?
```

### YouTube

**Title options**

```text
Qwen Image 2.1: ONE Cabin, 3 Different Looks! | Medux AI Image Generator
Text to Image with Qwen 2.1: Winter, Spring & a Cinematic Tram
I Tried Qwen Image 2.1 on Medux - From a Text Prompt to an Image
```

<details>
<summary><b>Description</b> (4,679 characters)</summary>


```text
🏡 ONE CABIN. THREE LOOKS. ONE RED TRAM - ALL CREATED WITH AI. 🚋

A cozy cabin changes from winter night to painterly fantasy to spring, while one prompt creates a cinematic vintage tram.

Try Qwen Image 2.1 on Medux: enter a prompt, choose image dimensions, optionally add a negative prompt, and generate.

🚀 TRY QWEN TEXT TO IMAGE ON MEDUX:
https://medux.io/workshop/qwen-text-to-image

🔗 EXPLORE MEDUX:
https://medux.io

------------------------------
🎬 WHAT YOU'LL SEE IN THIS VIDEO

01 | One cabin, three looks
See a wooden cabin reimagined as a snowy night, a painted forest, and a bright spring scene.

02 | A real text-to-image prompt
We prompt a red tram on a cobblestone street at sunrise, with pastel houses and cinematic detail.

03 | Negative prompt + custom dimensions
We add a short negative prompt and set a landscape canvas (1344 x 768 pixels in the demo) before submitting the generation.

04 | Image preview and download
Watch the generated red tram appear in the results area, ready for review and download.

05 | API + MCP workflows
Discover the Text to Image Turbo API and MCP tool for supported AI agents.

------------------------------
🎨 WHAT IS QWEN IMAGE 2.1?

Qwen Image 2.1 is the text-to-image model used by the Qwen Text to Image Workshop on Medux. It converts descriptions into images across different lighting and art styles.

Start with language rather than a source photo. Generate, review, and refine.

Popular creative uses include:
- Cinematic scenes and photography concepts
- Fantasy landscapes and illustrations
- Storyboards, character and environment concepts
- Poster, thumbnail, and social visual ideas
- Backgrounds for videos and presentations
- Image assets for larger AI media workflows

------------------------------
💡 HOW TO GENERATE A QWEN AI IMAGE

STEP 1: Open the Medux Qwen Text to Image Workshop.
https://medux.io/workshop/qwen-text-to-image

STEP 2: Write a descriptive prompt. Include the subject, environment, camera angle, lighting, and style you want.

STEP 3: Add a negative prompt if you want to discourage unwanted details, then set width and height in pixels.

STEP 4: Click Generate Image. The task runs on the server, and you can check its status in your account.

STEP 5: Preview and download the image. Revise your prompt to explore a new mood, season, or composition.

📸 THE EXACT RED TRAM PROMPT FROM OUR DEMO

A red vintage tram climbing a steep cobblestone street at sunrise, pastel houses, cinematic photograph, realistic details.

Negative prompt:
blurry, low resolution, text, watermark

Canvas used in the demonstration:
Width: 1344 px | Height: 768 px

Try changing "sunrise" to "rainy evening" or "golden hour," then compare how the atmosphere changes. Each generation may produce a different result.

------------------------------
🧠 FIVE TIPS FOR BETTER TEXT-TO-IMAGE PROMPTS

1. Start with one clear subject. Avoid competing focal points.
2. Specify a location and a recognizable environment.
3. Describe lighting: sunrise, soft window light, overcast, or neon.
4. Choose a style: cinematic photograph, watercolor, 3D art, or illustration.
5. Select the canvas size for the intended use, then iterate.

Keep negative prompts focused, and review each result before publishing.

------------------------------
⚡ BUILD WITH MEDUX API + MCP

Need to generate images from an app or AI agent? The Medux Text to Image Turbo API supports Qwen Image 2.1 using model_id: qwen-image-21. Its request fields include a prompt, optional negative_prompt, width, and height, with asynchronous task results.

The medux_text_to_image MCP tool serves compatible agents; consult official docs for setup.

You can also take your generated image into other Medux workflows, including image editing, image-to-video, or AI avatars when the relevant inputs are supported.

------------------------------
🎁 WANT TO TRY IT?

Eligible new accounts may receive trial credits; availability and usage costs depend on the current plan and task. Check the latest details before generating.

🚀 QWEN TEXT TO IMAGE:
https://medux.io/workshop/qwen-text-to-image

🔗 MEDUX HOME:
https://medux.io

------------------------------
💬 WHICH LOOK WOULD YOU PICK?

❄️ Winter night
🎨 Painterly forest
🌸 Bright spring
🚋 Or the red vintage tram?

Tell us what you would generate in the comments, and subscribe for more AI image experiments, practical prompts, and Medux tutorials.

CHAPTERS
00:00 One cabin, multiple moods
00:14 Write the prompt and choose settings
00:27 Generate the red tram image
00:39 Three cabin looks: night, painted, spring
00:49 API/MCP and where to try Qwen

#QwenImage #QwenImage21 #AIImageGenerator #TextToImage #Medux
```

</details>

**Tags**

```text
Qwen Image 2.1, Qwen text to image, Qwen AI image generator, Qwen Image, qwen-image-21, Medux, medux.io, AI image generator, text to image AI, AI art generator, generate images from text, Qwen image tutorial, AI prompt tutorial, image generation, AI photography, cinematic AI image, AI concept art, AI landscape generator, red vintage tram AI, winter cabin AI, negative prompt, custom image size, AI image prompts, AI tools, generative AI, text to image turbo, Medux MCP, AI image API
```

**Pinned comment**

```text
🚋 Want to recreate the red tram image from this demo?

PROMPT:
A red vintage tram climbing a steep cobblestone street at sunrise, pastel houses, cinematic photograph, realistic details.

NEGATIVE PROMPT:
blurry, low resolution, text, watermark

CANVAS:
1344 x 768 px

🚀 Try Qwen Image 2.1 on Medux:
https://medux.io/workshop/qwen-text-to-image

💬 Your turn: would you generate a snowy cabin, a painted landscape, a spring scene, or something completely different? Share your prompt idea below!
```

[← Back to the showcase](../README.md)
