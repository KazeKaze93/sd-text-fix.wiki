# Model Pass

`Blend in with the model` (or `Ctrl + Enter`) runs img2img inpainting over the new text only, at a low denoising strength, with the loaded checkpoint. The letters keep their shape; the model adds what paint on that surface would look like.

![The awning as drawn, and after the model pass](https://raw.githubusercontent.com/KazeKaze93/sd-text-fix/main/docs/images/model-pass.jpg)

This page covers the editor on AUTOMATIC1111 / Forge / reForge. In ComfyUI the pass belongs to the workflow; see [[ComfyUI]].

## Settings

| Setting | Effect |
|---|---|
| Denoising strength | How much the model may repaint. 0.25 to 0.35 keeps the letters readable. Higher values bring the gibberish back, one letter at a time. |
| Guide by the letters' edges | Shown when the host has ControlNet models (built into Forge and reForge; the ControlNet extension in AUTOMATIC1111). A canny or lineart model holds the letter edges, so strength can go up to about 0.45. `Guide weight` sets how firmly. It doubles the time of a pass. |
| Variants | 1 to 4 passes, each with its own seed. They appear close up under the image; click one to make it the result. Each takes as long as one pass. |
| Prompt | Filled from the image when it carries generation parameters. An empty prompt works too. |
| Leave out words that ask for text | On by default. Tags such as `large text printed on hoodie`, `sign that says "OPEN"`, `logo` or `english text` are left out of this pass (the field keeps them), and `text, letters, watermark` is added to the negative. LoRA calls are kept. The status line names what was left out. |
| Sampler, Steps, CFG | As in img2img. |
| Resolution | The size the spot is enlarged to. 1024 for SDXL models, 512 to 768 for SD 1.5. |
| Context | How much of the surroundings the model sees. |

## If a letter changes

The pass uses a random seed. When it changes a letter:

- pick another variant,
- run the pass again, or
- lower the strength.

A letter that lies across a dark seam can still be lost, because the model draws the seam back over it.
