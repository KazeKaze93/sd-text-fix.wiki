# Getting Started

This page covers the AUTOMATIC1111 / Forge / reForge workflow. For ComfyUI, see [[ComfyUI]].

## Your first fix

1. Generate an image, then press the icon with the letter **A** in the row of tools under `Generate`.

   ![The Text Fix icon under Generate](https://raw.githubusercontent.com/KazeKaze93/sd-text-fix/main/docs/images/tools.jpg)

2. The editor opens over the page with the image. Text found on it is outlined in yellow. Click the line you want to replace.
3. Type the new text. The image updates at once.
4. Press `Blend in with the model` (see [[Model Pass]]), then `To gallery` or `Save`.

Other ways to open the editor:

- The button under the txt2img and img2img galleries.
- Inside the editor, drop a file in, paste one, or open one with the folder icon.

## The editor at a glance

![The editor](https://raw.githubusercontent.com/KazeKaze93/sd-text-fix/main/docs/images/editor.jpg)

| Area | What it holds |
|---|---|
| Top bar | How a click picks text, the search, and what is done with the result. |
| Image | Yellow outlines: what the search found. Green with a number: what is selected. |
| Side panel | A text field for every selected line, the look of the letters, and the model pass. |
| Status line | What to do next, and what went wrong when something did. |

### Viewing the image

- The mouse wheel zooms; a drag moves the image.
- `Original` and `Result` switch between the source and the new text. The `O` key does the same.
- `Compare` shows before on the left and after on the right; drag the divider across the text.
- The eye button in the top bar hides the yellow outlines.

### Top bar tools

| Tool | What it does |
|---|---|
| Select | A click selects one line and only it. |
| Add a line | A click adds one more line to the selection. |
| Extend | A click joins a missed letter or a second word to the active line. |
| Brush | Paint over what has to be erased with the active line. |
| Path | Draw the line the new text of the active line follows. |
| Warp | Bend the letters of the active line with a grid. |
| Find text | Search the whole image again. It also runs by itself when an image arrives. |
| Reach | How far from a click letters are looked for. It grows by itself when the line runs out of it. |

The tools are explained in [[Editing Lines]].

### What to do with the result

| Button | Effect |
|---|---|
| `Use as the image` | Make the result the image to continue with for the next text. `Undo` takes it back. |
| `Save` | Write the result to the host's image output folder (the img2img one, unless a common folder is set), keeping the source image's generation parameters. |
| `To gallery` | Put the result into the gallery of the tab the image came from and close the editor. |
| `img2img`, `Inpaint` | Put it into the gallery, then send it to that tab with the generation parameters, like the host's own buttons under the gallery. |

`Esc` closes the editor.

## Settings and presets

The look and model pass settings are kept between sessions. `Preset`, at the top of `Letters`, stores a whole look (font, colors, outline, shadow, material and the rest) under a name:

- `Save` stores the current look.
- The list brings a stored look back.
- The bin deletes it.

The auto mode and a whole folder can use presets too (see [[Finding Text and Automation]]).
