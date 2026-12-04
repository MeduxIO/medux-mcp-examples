# Seedream: one prompt, five models

[![Seedream on Medux: watch the demo video](https://cdn.medux.io/social/seedream/cover.jpg)](https://cdn.medux.io/social/seedream/video.mp4)

<sub>Click the cover to watch the demo video.</sub>

The Seedream Workshop on [Medux](https://medux.io) generates images from a prompt, with optional reference images, across five Seedream models. The demo runs one seaside café prompt through each model to compare the looks, walks through the workflow, then uses a bicycle reference image to create a new scene.

**[Open the Seedream Workshop](https://medux.io/workshop/seedream)**

## The five models

- **Seedream 4.0**
- **Seedream 4.5**
- **Seedream 5.0**
- **Seedream 5.0 Lite**
- **Seedream 5.0 Pro**

Availability and supported settings may vary by account.

## How to use it

1. **Choose a model** available to your account.
2. **Set the output options.** Pick the aspect ratio, image quantity and clarity where supported. Portrait, square and landscape compositions are all possible.
3. **Write the prompt.** Describe the subject, environment, lighting, composition and style.
4. **Add reference images (optional).** The page supports up to eight, subject to the selected model's current limits.
5. **Check the credit estimate and generate.** Tasks run server-side, and successful results can also be found in Account Results.
6. **Preview and download** the images you like.

## Example prompt

> A sunlit seaside cafe on the Amalfi Coast, a glass of lemonade on a blue tiled table, warm summer breeze, cinematic editorial photography, natural colors, fine detail.

Change one element at a time, such as golden-hour light, a different camera angle or added flowers, to see its effect.

## Tips

- Specify a clear main subject and setting, plus composition details such as close-up, wide shot or eye level.
- Describe light and atmosphere, not just art style.
- Set the destination format before you generate.
- Compare models with the same prompt, and check your credits after changing the model or settings.
- For reference-guided work, start with a clear image you own or are authorized to use, say which elements should stay recognizable and what to change, and use references deliberately.
- Results vary between runs; review details before publishing.

## Use it from an agent or the API

The same generation is available through the `medux_image_generate_text_to_image` MCP tool and the Text to Image REST API, which accept model selection, a prompt and reference image IDs.

- Claude: [Create a text-to-image](../../examples/claude/workshop/create-text-to-image/README.md)
- Codex: [Create a text-to-image](../../examples/codex/workshop/create-text-to-image/README.md)
- REST: [Create text-to-image example](https://github.com/MeduxIO/medux-api-examples/tree/main/examples/generate/create-text-to-image)

[← Back to the showcase](../README.md)
