---
name: color-field
description: >
  Draws and lays out a web page as a dense field of dry
  pastel patches on a colored paper ground. Text sits in clearings where the
  patches thin out. The visitor picks the paper, and the patch colors
  rebalance around that choice. Patches near a fine pointer lift and brighten.
  Use when building or reviewing any page, component, or motion on this site,
  and when asked for a color-field, pastel-patch, or chalk-field treatment.
---

# Color field

The page is a sheet of pastel paper covered with a dense field of chalk patches. Type sits in clearings, where the patches thin until the words are on bare paper. The visitor chooses the paper color. The patches stay in the same places and take on pigments that belong with that paper.

The worked sample is [examples/demo.html](examples/demo.html). It is one field and a few placeholder projects, not a template. Build a new field for each page from the rules below. Read [references/NOTES.md](references/NOTES.md) before drawing. The photographs teach the mark and the density. They are not assets to place on the page.

If a token here and the sample ever disagree, this file wins. Update the sample to match.

## What this is

A patch is a short stack of blunt pastel drags:

- Four to six bands, roughly parallel, sharing one direction.
- Each band is one continuous drag with a blunt end, not a row of dots and not a smooth filled rectangle.
- The drag is mostly one color, with a fine grain of lighter and darker chalk along it, and a few nicks where the paper shows through.
- Bands in a patch differ in length, so the outer edge is broken.
- About one patch in eight has a second hue dragged across it. About one in three has a shorter pale scuff.
- The whole patch is turned a little. Most turns fall between about −32° and −14°. Some sit nearer horizontal. A few are steeper.

The field is many of these, edge to edge, on every page. The paper shows between them as a network of gaps. It also shows inside the drier parts of a stroke. Coverage outside a clearing is high: the paper is a gap, not the majority of the picture.

Draw the patches in a canvas (or an equivalent raster surface) that is transparent. The page background is the paper, so every unpainted pixel is the ground. Do not paint the ground a second time inside the canvas.

## Do not

- Do not copy either reference composition, the signature, or the printed line above the second photograph.
- Do not build the page from stacked color planes, contour lines, or a sun disc.
- Do not use tilted squares as links, buttons, or navigation. Navigation is ordinary type in the top clearing.
- Do not invent a new palette on each visit. The papers and their pigments are fixed. The same paper always gives the same pigments.
- Do not imitate a palette knife (ridges of thick paint) or handwriting in ink.
- Do not tie motion to scroll, and do not move the field at a different rate from the page.
- Do not paint patches as watercolor washes, soft gradients, or flat vector shapes with no grain.
- Do not put a card, a tinted panel, or a drop shadow behind the type. The clearing is bare paper.
- Do not cover glyphs. A patch may raggedly approach a clearing. It may not cross the text.

## Composition

The field is position in the document. It scrolls with the page, one pixel of field for one pixel of scroll.

Place patches from a seeded generator so the same width rebuilds the same field. Do not call `Math.random`. The sample seeds with `0x5eed`, mixed with the viewport width and with whether the viewport is narrow (under 700px).

Desktop placement, as a starting point:

- Patch height about 72–112px. Width about 0.94–1.32 times the height.
- Horizontal step about 0.84–0.96 of the patch width, plus 10–22px, so neighbors nearly touch and still leave paper.
- Vertical step about 66–88px. Drift each row a few pixels so the rows are not a brick grid.
- Turn: half the patches between −32° and −14°, most of the rest between −14° and +8°, a few between −46° and −32°, and a few between +8° and +22°.

On a narrow screen, shrink patches (height about 46–76px) and tighten the step so the field still reads as dense rather than as a handful of large blocks.

Neighboring patches should not share a pigment index. Cycle the index if the draw repeats.

### Clearings

Every text block, including the mast, is a clearing. Mark the element and measure its border box in document coordinates.

- If a patch center lies inside a clearing, do not draw it.
- If the patch body would reach the inner text box (about the border box inset by 6px, tested with roughly 0.4 of the patch’s longer side), do not draw it.
- Within about 46px outside the box, keep a patch only by a seeded chance that rises from nearly none at the edge to all of them at 46px. That is the thinning, not a fade and not a hard rectangle.
- Give the text its own padding (about 1.1–1.5rem) so a ragged edge still cannot touch a glyph, and so a focus ring has paper under it.

Separate clearings with a band of field. On a wide screen that band is on the order of 7–11rem, so after the fringe there is still a full-density strip. On a narrow screen the column is nearly full width, the side margin is small, and the field shows mainly above and below each block. Keep at least about 5.5rem between stacked clearings there.

The mast is one full-width clearing at the top of the page. The name, the index link, and the paper control all sit in it. Do not build the nav out of patches.

A wide page can hold the text column toward the left (inset about 5vw, max width about 36–38rem) and leave the rest of the width as field. Do not center the text in a card.

## Surface

Paint each patch into its own sprite in local space, then draw the sprite turned, at the patch center. Rebuild sprites when the paper changes or the device pixel ratio changes. Cap the pixel ratio at 2.

One band:

1. A single butt-capped stroke along the band, about 90% of the band’s thickness, nearly opaque (around 0.94).
2. A scatter of short dashes, lighter and darker than the band color, a couple of pixels long, following the stroke. This is the tooth. It is grain, not a second pattern of stripes.
3. Three or four short nicks erased with destination-out, so the paper shows through the chalk. Keep them thin (about 1px) and short. They must not slice the band into bricks.

Band thickness is a little under the spacing of the bands (about 0.86–1.04 of `height / count`), so a hair of paper can remain between drags and the direction still reads. Vary where each band starts and stops by up to about a quarter of the patch width.

Do the second-color streak and the pale scuff with the same drag, shorter, and not on every patch.

Composite with source-over. Do not blur the patch. Do not use a blend mode to invent a third color.

## Papers

Five papers. The visitor picks one. The choice is remembered in `localStorage` under `color-field-paper`. A `?paper=` query (one of the ids below) shows that paper for the view and does not overwrite the saved choice until the visitor picks a swatch.

Ink is the text, the focus ring, and the chip border. Every ink below is at least 4.5:1 against its paper.

| Id | Paper | Ink | Contrast |
| --- | --- | --- | --- |
| `olive` | `#8A8744` | `#14120C` | 5.0:1 |
| `gray` | `#E4E2D6` | `#1C1B16` | 13.3:1 |
| `sand` | `#E4CFA8` | `#241C14` | 11.0:1 |
| `blue` | `#C3D4DE` | `#142028` | 10.9:1 |
| `blush` | `#E8CBC4` | `#2A1816` | 11.1:1 |

Olive is the default, and it is the field in the second reference, lifted just enough for the ink to clear 4.5:1. Gray is the paper in the first reference. Sand, blue, and blush are other pastel papers in the same family: warm, cool, and rose, none of them neon and none of them black.

### Pigments

The base list is the chalk from the references, weighted so reds, maroons, pinks, and greens appear more often than teal, cobalt, ochre, peach, cream, and near-black. The sample’s `BASE` array is that list. Keep the weights by repeating entries. Do not add hues outside this family.

Rebalance, per paper, is deterministic:

- Olive mixes each base color 3% toward the paper. The list was written for olive, so it should stay close to itself.
- Gray, sand, blue, and blush mix 16% toward that paper.
- If the result’s relative luminance is within 0.075 of the paper, push it 48% toward near-black `#100C0A` or toward chalk white `#F8F2E6`, whichever increases the separation.

Same patch index, new pigment. Do not reshuffle positions when the paper changes.

The control is a radio group labeled Paper. Each option shows a small square chip of that paper and its name in the same ink as the page. The selected name is semibold, and the selected chip carries a 2px ink outline. Hit area at least 44px. The chip border is the current ink, so a chip that matches the page still has an edge.

## Type

Nunito Sans, SIL Open Font License. The files and the license text live in `examples/fonts/`. Inline the woff2 in the page as a base64 data URI. Do not request a font from the network.

Use the variable font on the `wght` axis. Body at 400. The name, headings, project titles, and the selected paper name at 600. Do not go up to a black display weight.

Sizes in the sample: the page title `clamp(2.5rem, 6.4vw, 4.35rem)`, project titles about 1.32rem, body 1.125rem (1.05rem under 680px), line-height 1.5. Letter-spacing on the large title about −0.02em. Underline links in the text column. The mast links are underlined on hover, and the current index link stays underlined.

All text uses the paper’s ink. Do not fade a secondary line below 4.5:1. Hierarchy is size and weight.

## Motion

Nothing plays on load. The field is fully drawn on the first paint.

A fine pointer (`hover: hover` and `pointer: fine`), when the user has not asked for reduced motion:

- Patches whose centers fall within 156px of the pointer ease toward a lift of 8px and a brightness of about 1.48 at the pointer, falling off with the square of the distance.
- Lifted patches draw above the others.
- When the pointer leaves, they ease back and the field is redrawn at rest.
- Scrolling cancels the lift immediately and redraws the field at rest. Scroll does not animate anything.

`prefers-reduced-motion: reduce`: the field stays still. Paper changes are instant. There is no CSS transition on the ground.

Touch and any pointer that is not a fine hover:

- Do not track a sticky hover.
- A tap that does not scroll, and that does not land on a link, button, or the paper control, pulses the patches under the finger (the same lift and brighten) over about 280ms and returns them to rest.
- A tap on a control activates the control and does not pulse the field.

## Accessibility

- Text is real HTML. The canvas is decorative and `aria-hidden`.
- Contrast for text is the table above. The focus ring is 2px of the same ink, offset 3px, via `:focus-visible`. Do not remove the outline without that replacement.
- The paper control is a named radio group. The selected state is weight plus an outline, not color alone.
- A skip link moves focus to the main content. On a route change, move focus to the page heading.
- Under `forced-colors: active`, hide the canvas and use the system colors. Leave the paper chips paintable (`forced-color-adjust: none`) so the choice is still visible, and keep the text labels.
- Narrow layout: the mast stacks, the paper options wrap, clearings keep side margin, and the gaps between clearings still show field. No horizontal scroll.
- `::selection` swaps ink and paper. That pair has the same ratio as the text.

## Sample

Open `examples/demo.html` in a browser. It has an index and four project pages, reached by hash (`#/work/north-room` and the others). The project names and sentences are placeholders. Replace them with the real work. Do not treat the sample’s patch coordinates as the page’s.

The missing-route state is a single clearing and a link back to the index.
