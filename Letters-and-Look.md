# Letters and Look

These settings live in the editor's side panel. They are kept between sessions and can be stored as presets (see [[Getting Started]]).

## Fonts

The font list shows, in order: the fonts you put in `fonts/`, the 16 bundled ones, then a few plain, heavy system fonts. Each is shown in its own face. Add `.ttf` or `.otf` files to `fonts/` and reload to use your own.

`Match`, beside the font list, measures the old letters of the active line (stroke thickness, contrast between thick and thin strokes, letter width, slant) and lists the five most similar fonts. It is a guess by shape, not a reading of the letters: on 51 test lines in 30 fonts the right font came first in about a third of cases and among the five in four of five. Treat the list as five fonts to try.

## Letters

| Setting | Effect |
|---|---|
| Color, Old letters' color | When on, every line keeps the color of its old letters. Picking a color turns it off. |
| Second color | The lower part of each line in `Lower color`. `Sharp / smooth`: 0 meets at the middle of the line, 100% runs one color into the other. |
| Size | 1.00 makes letters as tall as the old ones. |
| Spread to the old width | A shorter text is spread toward the old width, first by letter spacing, then by widening the letters slightly. |
| Strokes as thick as the old letters' | Thickens or thins the font's strokes to match. When off, `Thinner / bolder` sets it by hand. |
| Hand-made unevenness | Tilts, shifts and resizes each letter slightly, like hand lettering. The button beside it rerolls. |

The swatch beside each text field shows the color the letters will have.

## Outline and shadow

| Setting | Effect |
|---|---|
| Outline, Width | Outline color, and width in letter heights. 0 means no outline. |
| Shadow, Strength | Shadow color, and how dark it is. 0 means no shadow. |
| Right, Down, Blur | Where the shadow falls and how soft it is, in letter heights. |

## Material

`The letters are` picks one of:

- `Paint`
- `Embroidery`: slanted satin stitches, darker where the thread enters the cloth, standing slightly off it.
- `Worn stencil`: bridges across the letters and patches where the paint did not take.
- `Neon`: a tube with a white-hot core and a glow on the wall.
- `Engraving`: cut into the surface, with light catching one wall of each cut.

`Strength` sets how much of the material shows.

## On the surface

| Setting | Effect |
|---|---|
| Light and shadow of the surface | Letters get brighter or darker with the surface under them, so highlights and folds run over the text. |
| Follow the folds | Letters bend with the folds and bumps of the surface, as its light and shadow suggest. |
| Opacity, Soft edges | How solid the paint is, and how sharp its edges are. |
| Move right, Move down | A nudge, in letter heights. `Place` puts the text back. |
