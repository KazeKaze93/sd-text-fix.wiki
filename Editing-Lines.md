# Editing Lines

The line you are working on is the active one; it has a frame in the side panel. A click on a selected line makes it active.

## Several lines at once

1. Switch the click tool to `Add a line`.
2. Click each text in turn. They are numbered in click order, and each gets its own text field.

A line left empty leaves that text as it is.

![Three lines selected and replaced](https://raw.githubusercontent.com/KazeKaze93/sd-text-fix/main/docs/images/lines.jpg)

If the search splits one line in two, or a click misses a letter, switch to `Extend` and click the missing part: it joins the active line.

## Shaping the selection

The active line has handles:

| Handle | Effect |
|---|---|
| The four corners | Where the new text goes. Pull one corner to make the text taller at that end, or to fit a sign seen at an angle. |
| The round handle above the line | The bend. Drag it up or down to arc the line over a mug, a banner or a sleeve. |
| The handle in the middle | Moves the whole place for the text. |

Handles change only where the new text is written; the old letters are still erased where they were. `Shape` in the line's row restores the place the letters gave.

## A block of lines

Lines of a speech bubble or a sign can be handled together:

1. Select them with `Add a line`.
2. Press `Join` in the `Text` header. They become one block with one text field.

A line break in the field starts a new line of text. The lines share the block's height and each is centered. `Split` takes the block apart again. `Clear`, also in the header, unselects everything.

![Three lines joined into one block, with the handles of the selection](https://raw.githubusercontent.com/KazeKaze93/sd-text-fix/main/docs/images/block.jpg)

## Erasing

- `Erase only` in a line's row erases the old letters and writes nothing.
- For leftovers the search missed (a stray letter, an underline, a mark next to the text), pick the line, switch to `Brush`, set its size and paint. The strokes are erased together with that line's letters. `Strokes` in the line's row removes them; `Esc` leaves the brush.

## Along a path

`Path` writes the active line's new text along a line you draw: drag from where the text should start to where it should end, in any curve. The old letters are still erased in place, so the new text can go somewhere else entirely, such as around a badge or along a ribbon. `Path` in the line's row puts the text back in the old place.

## Warp and folds

`Warp` shows a grid of points over the active line's new text: three rows (top, middle and bottom of the letters) and four columns along the line. Drag a point and nearby letters follow smoothly, as over a bump, seam or fold. `Warp` in the line's row undoes it.

`Follow the folds`, under `On the surface` in the side panel, does this automatically: lit cloth bulges, shaded cloth sinks, and the letters follow as with a displacement map. It is a guess from brightness, not a model of the surface. See [[Letters and Look]].

## Row buttons, summary

| Button | Effect |
|---|---|
| Erase only | Erase without writing. |
| Shape | Undo the hand-set shape. |
| Strokes | Remove the brush strokes. |
| Path | Write in the old place again. |
| Warp | Undo the hand warp. |
| Split | Take a block apart. |
