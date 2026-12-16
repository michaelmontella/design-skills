---
name: etel-adnan
description: >
  Designs a web page in Etel Adnan's visual language:
  stacked planes whose top edges are simple mountain contours, a pigment
  palette composed fresh on each visit, palette-knife ridges in the paint,
  a sun disc as the menu, and small tilted color squares as the links.
  Use when building or reviewing any page, component, color, type, or motion
  for this site in Adnan's manner, including a hard-edge landscape of flat
  color planes.
---

# Etel Adnan

Color is the page. A visit is one small painting, tall enough to scroll: a sky, a few mountains, a disc, and a handful of words. The paint is flat from across the room and thick up close. The feeling is joyful and intimate. Few events, a lot of field.

The worked sample is [examples/demo.html](examples/demo.html). It is one home page at one seed, not a template to trace. Read [references/NOTES.md](references/NOTES.md) before drawing. The photographs teach the language. They are not assets to place on the page, and no page may reconstruct one of those compositions.

## What this is

- Full-bleed planes of flat color, stacked down the page. Each plane after the sky has a top edge that is a hill: a band, a slope, a dome, one ridge, or two ridges.
- Planes overlap. A shape may interlock, the way a half-dome sits in the corner of a landscape and runs off the frame.
- A pigment box, not a rainbow. Cadmium, earth, olive, ultramarine, cream. Warm against cool. One small red or orange, kept small.
- A disc: flat, slightly irregular, sometimes with a second disc offset so a crescent shows. It is the menu.
- Small tilted squares and stubby rectangles: the links and buttons. A second color shows at the edge, like a slab of paint over another slab.
- Knife ridges inside the color. The color itself does not change. The surface does.
- Handwriting for short headings. A quiet text face for reading.
- Motion that feels like distance: planes drift at different speeds, and the disc sinks as you read. Calm. Still, when the visitor asks for less motion.

## Do not

- Do not copy a reference painting, its silhouette, its disc placement, or its exact colors. Invent a new stack from the rules.
- Do not put the painting on a white page. Color goes to the viewport edge. Ignore book margins, page numbers, and printed captions.
- Do not outline a shape. The edge is where two fills meet. No stroke, no drop shadow, no card, no rounded rectangle, no gradient sky.
- Do not use a wavy divider with many peaks. A contour has at most two ridges. The curves are slow.
- Do not lay the page out as a grid of swatches. References 07 and 08 teach which colors may touch, and they teach the small rectangle. They do not teach layout, cloth edges, or stripe texture.
- Do not make the surface grain, speckle, scratches, dry-brush, or a field of even pinstripes. Ridges are few, thick, and directional, with flat color between them.
- Do not use a compass circle for the disc, and do not give it a glow, a shadow, or a gradient.
- Do not set paragraphs in the handwriting face. Headings are short.
- Do not fill a whole section with the accent red or orange. That color stays a small slab.
- Do not animate with bounce, spring, or spin.

## Stacked planes

The page is a column of planes. The first is the sky: a flat top, flush with the viewport. Every later plane overlaps the one above it, and its top edge is a contour. The overlap is larger than any scroll shift, so a gap never opens onto a default background. The document background is the sky color, in case of overscroll.

Suggested rhythm for a home page, which the sample uses:

1. Sky. Min-height about 100vh. The disc and the name live here. Padding at the bottom clears the overlap.
2. A mountain plane. Overlap about 36vh. This is the silhouette in the first screen. A half-dome in a third color interlocks on one side and may rise into the sky. Text stays on the open side, below the contour.
3. Work. A lower contour. The squares sit in the field with room around them.
4. Footer. A quiet band or slope.

A project page uses the same stack: a title plane, then planes for the writing and for images. An image is a flat rectangle on a plane, edge to edge of its own box, with no frame and no shadow.

Content sits inside the filled part of the plane, never in the transparent part above the contour, where it would inherit the wrong ink. Give each contoured plane enough padding-top to clear the lowest point of its contour (the sample allows valleys down to about 36% of the plane). Text measure stays narrow, about 34–40rem, so the field stays large. On viewports under 760px, stack the text full width, keep it clear of the disc, and let the interlocking dome shrink into a corner below the words.

Planes paint in document order. Later planes cover earlier ones where they overlap. The disc is a control, so it paints above the planes and stays reachable. See Motion.

## Contour generator

Seeded, so a visit is stable. Use the same seed as the palette, with a separate draw stream so colors and shapes both repeat for `?palette=`.

Coordinates are a 0–100 box. The path is the top edge, then `L 100 100 L 0 100 Z`. Draw it as an SVG mask (`preserveAspectRatio="none"`) on the color and on the knife layer, not on the text. Smooth the edge with a cardinal spline, tension about 0.3. Clamp control points so a curve cannot loop. Add at most a couple of percent of vertical jitter. No high-frequency wobble.

Types, in order of how much mountain they are:

| Type | Use | Shape |
| --- | --- | --- |
| flat | The sky only | The rectangle |
| pair | The first mountain, wide screens | Two ridges. Peaks near the top of the box, one clearly taller. A valley between them. Bases near 32–36 |
| ridge | A single mass, and the first mountain on narrow screens | One peak, placed off center. Bases near 30–36 |
| dome | A broad hump, or the interlocking half-dome | One arc. The half-dome is a separate element, cropped by the viewport |
| slope | A plane that should stay roomy | One shoulder. The high side and the low side differ. No peak in frame |
| band | The footer, and any plane that should feel like a horizon | Almost level. Deviation of only a few percent |

Rules:

- The sky is flat. The next plane is a pair on wide screens and a ridge under 760px. Do not repeat a type on two neighboring planes.
- At most two peaks in the whole edge.
- On narrow screens, do not use pair. The valley collapses and the silhouette turns to mud.
- The interlocking dome is not a section. It is a second masked shape, a different plane color, placed so it does not cover the text. Choose its color as the pigment that separates from both the sky and the plane it sits on.

## Palette

A visit composes a new palette. It does not pick from a list of themes and stop. The keys below only bias the sky and a few requirements. Every accepted palette still has to pass the same rules.

### Seed

Hash the seed string and drive a mulberry32 (or equivalent) generator. If the URL has `?palette=`, that value is the seed, so a review can be repeated. With no parameter, mint a new seed on each load. The sample's "New colors" control mints a seed and writes it into the URL. That control is demo-only. The production site does not offer a palette picker.

One seed drives the palette, the contours, the disc, the square rotations, and the knife. A visit is one painting.

### Pigments

Colors are tubes of paint, stored as HSL centers. Jitter hue by about ±6, saturation and lightness by a few points, and do not leave the neighborhood of the center. Chalk visits pull saturation down and lightness up, and still have to name the hue.

Skies: cobalt `218 88% 26%`, coral `8 76% 60%`, cadmium `49 88% 43%`, golden `42 86% 60%`, night `226 62% 9%`, rose `4 64% 54%`, lavender `224 52% 82%`, burnt `16 78% 52%`.

Warms: terracotta, ochre, cream, peach, pink, gold, maroon, sand.

Cools: ultramarine, navy, teal, sage, green, periwinkle, and at most one slate gray.

Bridges, the olive family: olive, olive-gold, sap, lime. At most two bridges in a palette. They may satisfy either the warm quota or the cool quota.

Accents, small only: vermilion, red, orange.

Pale discs: pale yellow, cream, peach, gold. Deep discs, for a light sky: cobalt, olive, maroon.

### Keys

Pick the key from the seed, then retry the rest of the palette without changing the key.

| Key | Sky | Extra requirement |
| --- | --- | --- |
| coast | cobalt | Include an olive or a terracotta or a sand |
| coral | coral, burnt, or rose | Ordinary rules |
| cadmium | cadmium or golden | Ordinary rules. The disc will usually be a deep one |
| night | night | A plane with lightness at least 70, and a green or an olive, so the night stays joyful |
| chalk | lavender | The chalk shift. A deep plane only has to reach lightness 48 |
| jigsaw | rose, coral, golden, or cadmium | Six or seven planes |

Plane count, besides the sky: 4 to 6, or 6 to 7 for a jigsaw. The page uses four surfaces (sky, mountain, work, footer) plus the dome. Spare pigments fill the squares.

### Acceptance

Reject and retry, up to several dozen times, then use a known-good coast fallback and record that the fallback was used.

- Neighbors differ by hue distance greater than 20, or by lightness greater than 16. Do not repeat the same tube side by side.
- Prefer alternating warm and cool. A same-family neighbor is allowed sometimes, the way two mountains share a family, as long as they still differ.
- At least two warms and two cools, counting bridges toward whichever side is short.
- At least one light plane (lightness ≥ 70, or ≥ 76 on chalk) and one deep plane (≤ 34, or ≤ 48 on chalk).
- No neon: no cyan, no magenta, no electric green, no hot orange-red that has left cadmium coral behind. No mud: a mid lightness needs enough saturation to name the hue; a cream stays warm; a deep stays navy, olive, or maroon rather than neutral black.
- At most one gray.

### Ink

Two inks only. Warm near-black `#1c140e`. Warm paper `#f4efe4`. For each plane, pick the ink with the higher contrast. It must reach 4.5:1. If it does not, nudge the plane's lightness away from the failing side and test again. Do not put a third hue on the type.

The disc must clear the sky at 3:1. Try a pale disc first. If the sky is the light (cadmium, golden, lavender), use a deep disc. The accent is chosen so it is not a twin of a large plane. Square fills must clear their parent plane at about 2.3:1 so the slab is visible, and their label must clear the slab at 4.5:1.

## Knife surface

The paint is oil pushed with a knife. From a step back the plane is one color. Up close, a few thick drags run mostly horizontally, with a lighter lip and a darker trough, and then the color is flat again.

Build it once per visit, not per frame:

- An offscreen canvas, roughly 1500 by 1000, filled with neutral gray (50%).
- Eight to ten drags. Each is a long band, about a third to three quarters of the tile, thickness roughly 22–50px, with a single slow bend. Not a full-width stripe, and not a rounded capsule.
- Across the short side of a drag, the gray goes light above the center and dark below, fading at the tips and at the edges.
- Composite the gray image over the plane with `mix-blend-mode: overlay` and no tiling. 50% gray leaves the color untouched, so the flat areas stay flat. Do not use a noise function, a grain overlay, or a turbulence filter. Do not draw the ridges as separate rectangles sitting on the color. They are a modulation of the color.
- Mask the knife with the same contour as the fill. Do not run it over the type.
- One light direction for the whole visit, so the page is one surface.

## The disc

The disc is a button, the menu, and the only round thing on the page.

- Draw it as a closed spline through about ten points on a circle, with the radius varying by roughly ±8%. It must read as a disc, not as a pebble and not as a compass circle.
- Flat fill. No stroke. On about half of visits, draw a second disc behind it, offset up and to the side, in a crescent color that separates from both the sky and the main disc. If it would not show, skip it.
- Size at least 4.75rem, and larger on a wide screen (the sample uses up to about 8.25rem). The hit target is the whole disc.
- Place it in the upper sky, in the open field beside the name, not locked into the corner like a logo. On a narrow screen, sit it at the top right and keep the title clear of it.
- Hover: a few pixels of lift and a slight scale, about 180ms. Active: a small press. Focus: a 3px outline in the sky's ink, offset outside the disc, radius following the button.
- It toggles the menu (`aria-expanded`, `aria-controls`). Escape closes and returns focus. Choosing a link closes the menu. The menu items are squares.

On the home page the menu is the planes: Work, Notes, Contact. On other pages the same disc opens the menu, and the menu includes Home.

## Squares

Standalone links and buttons are slabs of color. They are the small rectangles in the paintings, promoted into the interface.

- A square or a stubby rectangle, hard corners, rotated somewhere between about −7° and 7°. The angle is seeded per control and does not change on its own.
- Fill from the palette: the accent, the disc color, or another plane, as long as the slab is visible on its parent and the label clears the slab.
- An under-slab, a second pigment, offset by about 6px down and to the right, visible at rest. Hover increases the offset and lifts the slab a few pixels. Active tucks the offset back and presses down. 180ms, no bounce.
- Label in the text face, centered, short enough to fit. Project squares are large, around 7.5–9.5rem, and not all the same size. Menu and footer slabs can be shorter rectangles. Every hit target is at least 44 by 44px.
- Focus: 3px solid in the slab's ink, offset outside the rotation. Do not rely on color alone. The label is the name.
- Inline links inside a paragraph are not slabs. They are the words, underlined in the accent, with enough padding that the line is easy to hit. A square inside a sentence would break the reading.

The sample's "New colors" slab and the line that prints the seed are demo-only. Do not ship them.

## Type

Headings use **La Belle Aurore** (Kimberly Geswein, OFL). It is a French pen hand: connected, loose, written rather than drawn. The stroke is a nib. It is not a brush script and not a crayon. Use it only for short lines — the name, a section title, the signature in the footer — at a large size (`clamp` from about 3.4rem to 6.6rem for the name, a step smaller for section titles) with line-height around 1.12 so descenders are not clipped. Do not letterspace it. Do not imitate Adnan's own handwriting. This is a pen of the same kind, not a tracing.

Reading text uses **Atkinson Hyperlegible** (Braille Institute of America, OFL), regular weight, about 1.125–1.2rem, line-height about 1.55, measure under 40rem. The letterforms stay distinct when the ground color changes every visit. It is a quiet sans. It is not a serif, and it is not monospaced.

Do not substitute Shantell Sans, Archivo Black, Source Sans 3, or Courier Prime. Do not substitute a brush script, a crayon or marker face, a black display gothic, or a monospace. The license files live in `examples/fonts/`. The sample embeds both families as base64 so the file stands alone.

Ink is the plane's ink. Type sits directly on the color. No panel behind it.

## Motion

Respect `prefers-reduced-motion`. When it is set, do not translate anything. The disc is absolutely placed in the sky and scrolls away with the page. Planes stay put. Hover transitions are off.

Otherwise:

- On scroll, each plane translates vertically by a small amount based on its distance from the middle of the viewport. Give them different speeds (the sample uses roughly 0.025, 0.14, 0.08, and 0.16). Clamp the shift to about ±46px. The overlap is several times larger, so the planes never tear open.
- The disc sinks: its vertical translation is about `0.2 × scrollY`, capped near 38vh on a wide screen and about 12vh on a narrow one. It moves down the open side of the field. It does not bounce.
- Do the work in one `requestAnimationFrame` on a passive scroll listener. The knife image is not redrawn.
- Anchor jumps may be instant. The sample does not smooth-scroll, so a reduced-motion setting and a screenshot land on the same frame.

## Components

**Nav.** The disc, as above. The menu is a short column of squares near the disc, in DOM order after the button, so tab order is disc then links. Hidden when closed.

**Hero.** The sky plane. The name in the handwriting face. One short sentence in the text face. Nothing else. The mountain of the next plane rises into the bottom of the first screen.

**Project list.** A heading in the handwriting face, then three or four project squares in a loose row, uneven sizes and rotations, not a rigid grid. On a narrow screen, two columns. Each square's accessible name is the project title.

**Project page.** Title plane with the project name. Later planes hold the description and the images. Images are flat rectangles. The end of the page offers the next project as a square.

**Buttons.** The same slab as a link, with `type="button"` when it is not a navigation. Same states.

**Footer.** A quiet contour. The name in the handwriting face, then one or two squares (mail, and whatever else is real). No sample seed line.

## Accessibility

- Contrast is computed per plane, every visit, as specified under Palette. Do not ship a palette that failed the 4.5:1 check.
- The disc and every slab show a visible focus ring. `:focus-visible` only.
- The disc is a button. The menu is a disclosure, not an ARIA menu. Escape closes it. A skip link, styled as a slab, is the first focusable control and points at the work.
- Targets are at least 44px. Color is not the only signal: slabs have text, and hover moves as well as showing the under-slab.
- Reduced motion keeps the painting still.
- Under forced colors, slabs and the disc keep a system border so they remain visible.
- Contours and the knife are decorative. The DOM order is the reading order. `lang` is set.

## Review checklist

- The first screen reads as one painting: sky, disc, a short handwritten name, a mountain entering from below. Not a white document, not a card grid, not a logo in the corner.
- Contours are simple. Count the peaks. More than two on one edge is a failure.
- A second visit, or "New colors" in the sample, produces a different painting that still obeys the pigment rules. `?palette=` repeats it.
- Text on every plane clears 4.5:1. The disc clears the sky at 3:1.
- The knife reads as thick paint. It is not grain, not scratches, and not a stack of floating rectangles. Flat color remains the first impression.
- Squares are tilted slabs with a second color at the edge, at least 44px, with a visible focus ring.
- Scrolling sinks the disc and shifts the planes at different speeds. With reduced motion, nothing drifts.
- The handwriting is only on short headings. Body text is the quiet sans.
- No reference painting has been reconstructed. References 07 and 08 did not become the layout.
