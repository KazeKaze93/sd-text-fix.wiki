# ComfyUI

Install the repository into `ComfyUI/custom_nodes` (see [[Installation]]). It adds the `Text Fix` node (category `image/postprocessing`) and the `Text Fix Blend` node.

## Using the editor

1. Place `Text Fix` after `VAE Decode` and run the workflow once.
2. Press `Open editor` on the node. The same editor as in the web UI opens with the image the node received (see [[Getting Started]]).
3. Select lines and type text. The selection, the text and the look are kept in the node.
4. Run the workflow again. The output matches what the editor showed.

## Text Fix without the editor

Without the editor, the node picks the text itself.

| Input | Meaning |
|---|---|
| `text` | One line per text found, in the order of the numbers on the `found` output. An empty line leaves that text alone. Ignored once lines are picked in the editor. |
| `font`, `color` | `color` is `auto` (the old letters' color) or `#rrggbb`. |
| `point_x`, `point_y` | Both 0: search the whole image. Otherwise the location of the one text to replace, as a share of width and height. |
| `size`, `spread`, `match_stroke`, `unevenness`, `shading`, `opacity`, `soften`, `seed`, `weight`, `shift_x`, `shift_y` | The look of the letters, as in [[Letters and Look]]. The editor writes them too. |

Outline, shadow, the second color, the material and `Follow the folds` have no inputs of their own; the editor stores them in the node with the selected lines.

| Output | Meaning |
|---|---|
| `image` | The image with the text replaced. |
| `mask` | The places that were written on, for the inpainting pass. |
| `found` | The image with everything found outlined, and what is replaced numbered. |

## Text Fix Blend: the model pass

In ComfyUI the model pass is part of the workflow. `Text Fix Blend` does it in one step: it cuts out the new text's area with `padding` pixels around it, enlarges it to `resolution`, repaints it at a low `denoise` (0.25 to 0.35) and pastes it back with soft edges.

| Input | Meaning |
|---|---|
| `image`, `mask` | From `Text Fix`. |
| `model`, `positive`, `negative`, `vae` | From the workflow's checkpoint and text encoders. |
| `seed`, `steps`, `cfg`, `sampler_name`, `scheduler`, `denoise` | As in a KSampler. |
| `resolution`, `padding` | The size the area is enlarged to (1024 for SDXL, 512 to 768 for SD 1.5), and how much of the surroundings the model sees. |

Leave words that ask for text out of the positive prompt, and put `text, letters, watermark` in the negative. See [[Model Pass]] for why.
