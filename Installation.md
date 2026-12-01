# Installation

## Requirements

| | |
|---|---|
| Host | AUTOMATIC1111, Forge or reForge; or ComfyUI |
| Python packages | `numpy`, `opencv-python`, `Pillow` 9.2 or newer. Both hosts already ship them, so nothing is installed. |
| Node.js | Not needed. The editor comes prebuilt. |
| Models | None required. The model pass uses the checkpoint you have loaded. |

The optional neural text detector and reader (PaddleOCR's PP-OCR in ONNX, Apache-2.0) are not part of the install. They are fetched later with a button in the editor and run on `onnxruntime`, which both hosts already ship. See [[Finding Text and Automation]].

## AUTOMATIC1111, Forge, reForge

1. Open `Extensions` → `Install from URL`.
2. Paste the repository address and press `Install`:
   ```
   https://github.com/KazeKaze93/sd-text-fix
   ```
3. Restart the web UI.

From a terminal instead:

```
cd extensions
git clone https://github.com/KazeKaze93/sd-text-fix.git
```

## ComfyUI

```
cd ComfyUI/custom_nodes
git clone https://github.com/KazeKaze93/sd-text-fix.git
```

Restart ComfyUI. The node is `Text Fix`, in the category `image/postprocessing`. See [[ComfyUI]].

## Updating

Run `git pull` in the `sd-text-fix` folder, restart the host, then refresh the browser page.

## Fonts

Sixteen fonts are bundled in `fonts/bundled/` (their licenses are in `fonts/bundled/licenses/`). To add your own, put `.ttf` or `.otf` files into `fonts/` and reload; they come first in the font list. See [[Letters and Look]].
