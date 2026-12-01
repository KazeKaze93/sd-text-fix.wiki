# Finding Text and Automation

## How text is found

Out of the box, text is found by looks: thin marks of one height and color in a row. This misses large, heavy and handwritten lettering, and sometimes takes a lock of hair or an eye for a line.

`Finding the text`, in the side panel, adds an optional neural text detector (PaddleOCR's PP-OCR in ONNX) that does much better at both.

| Setting | Effect |
|---|---|
| Search | `Detector when it is here` (default: the light detector once its models are fetched, by looks until then), `Detector, light`, `Detector, full`, or `By looks alone`. The line below says which one is active. |
| Get it | Fetches a detector's models from Hugging Face into `models/text_fix` of the host (the WebUI's `models` folder, or ComfyUI's `models` folder). Light: a 4.7 MB detector plus the 7.8 MB reader. Full: an 88 MB detector, slower, better on small badges and patches. |
| Start with the old text | A new line's text field starts with what the old letters say, as read by the reader (English letters and signs). Gibberish reads as gibberish: correct it instead of typing the whole line. |

The detector is used by `Find text`, the auto mode, a whole folder and the ComfyUI node. A click on the image still finds text by looks, around the click.

## Auto mode

Under the generation settings of txt2img and img2img, `Text Fix: replace the text by itself` applies a list of new texts to every generated image before it is saved.

- One line per text found. The first line goes onto the most prominent (largest) text, the second onto the next, and so on.
- An empty line leaves that text alone. A line with only a dash (`-`) erases it.
- `Look` is the editor's current look or one of its presets. The refresh button rereads the presets.
- `Blend in with the model` runs the model pass inside the generation at the given strength, using the generation's prompt cleaned of words that ask for text.
- `Keep the image as generated too` (on by default) adds the untouched image to the gallery after the changed ones, and saves it with `-before-textfix` in its name when the host saves images.

The auto mode is only as good as the search. By looks alone it can paint over hair, an eye or a seam and miss large, heavy lettering. Keep the original, or check results before using them.

## A whole folder

The folder icon in the editor's top bar opens `A whole folder at once`:

1. Enter the path of a folder.
2. Enter the list of new texts, in the same format as the auto mode.

Every PNG, JPG and WebP in the folder gets the list, with the side panel's look and, if asked, the model pass using the prompt each image carries. Results go into a new folder `textfix-<date>` in the host's image output folder (ComfyUI: its output folder). The originals are not changed.

A folder can only be named when the host is reached from this computer alone, not with `--listen` or `--share`.

## Known limits

- **Search by looks** needs at least three marks of one height, color and stroke in a row, clearly unlike their surroundings. Short, faint, large or handwritten text is missed; hair, eyes or collar edges are sometimes taken for text. Use the detector, or click what the search missed.
- **Large decorative lettering** is often found in parts. Use `Extend` to join them (see [[Editing Lines]]).
- **Text tilted by more than about 25 degrees** is found letter by letter.
- **Very small text**, a few pixels high, is found poorly.
- **Bent text** is followed only as far as a smooth curve goes (mug, sleeve, banner). Sharp folds are not followed; use `Warp` or `Follow the folds`.
- **Speech bubbles** are found line by line. For lettering whole bubbles, see [Comic Lettering](https://github.com/KazeKaze93/sd-comic-lettering).
- **A1111, Forge and ComfyUI** are not yet tested as thoroughly as reForge.
