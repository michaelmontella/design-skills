---
name: hilma-af-klint
description: >
  Lays out a web page in Hilma af Klint's visual language:
  a strong central vertical axis, one large lobe or pod holding the page's
  text, and smaller circles, blooms, and spirals orbiting it as the navigation.
  Covers a dusky mauve ground and a chalky light ground, roman numerals,
  old-style serif type, a tempera surface, and blooms that unfurl. Use when
  building or reviewing any page, component, or motion in this style, and when
  asked for an af Klint, diagrammatic, or symbolic-abstract treatment.
---

# Hilma af Klint

The page is a diagram painted in tempera. One large form sits on the vertical axis and holds the words. Smaller forms orbit it, and those forms are the navigation. The ground is a colored field, edge to edge.

The worked sample is [examples/demo.html](examples/demo.html). It is one valid homepage, not a template. Invent the next page's orbit. Do not trace a painting. Read [references/NOTES.md](references/NOTES.md) before drawing. The photographs teach the language. They are not assets to place on the page.

If this file and the demo ever disagree about a token or a path, this file wins. Update the demo to match.

## What this is

Af Klint's language, for this site, is symmetrical drawing on a matte ground:

- A dusky mauve ground, or a warm off-white ground. The visitor chooses. The ground runs to the edge of the viewport.
- One large form on the vertical center: a lobe (wide, round, tapering to a point at the bottom) or a pod (pointed at the top, round at the bottom).
- Meridian lines inside that form, pale or dark, some dashed, describing its volume the way longitude lines describe a fruit.
- Roman numerals set in the forms.
- Satellites: nested circles with colored rims, red clover-like blooms on thin stems, and open spirals drawn inside discs.
- Paint that is chalky. Fills are slightly uneven. The ground is mottled. Nothing is glossy.

The sheet is symmetric about the vertical axis. A form on the left is repeated on the right with the pair colors swapped: yellow with blue, pink with green, cream with ink. A form on the axis is drawn once. Link labels stay upright. They are not mirrored into backwards type.

A page with one lobe and a few discs on an empty ground is a failed page. The large paintings are packed to the edges. That is the bar.

## Layers and density

These numbers are hard rules. Count them before you call a section done.

- **Coverage.** At least 70% of each section's viewport is painted by a form. The only open ground is the clearing inside the text lobe, where the words sit. Do not leave a bare field around the lobe.
- **Count.** Each section contains at least 150 distinct SVG elements, in three depths:
  - Large shapes that overlap and run off the edges: giant circles, halved discs, ovals, thick arcs.
  - Middle shapes: rosettes, spirals of at least three turns, shell and snail spirals, lobes, tendril bundles.
  - Fine shapes: a fan of radiating lines, a ring of 16 to 32 petals, dotted and dashed rings, tiny crosses, seeds, stars, and short script.
- **The lobe is not alone.** The cleft lobe sits inside a system of concentric rings. Rings, a petal ring, and a ray fan continue behind it and show around its outline.
- **Symmetry.** Left and right match, with the pair colors swapped. Do not put a flower on one side and a different kind of form on the other.
- **Outlines.** Nearly every filled shape has a thin stroke in the contrasting pair color.
- **Steps and overlaps.** A large fill is a stepped gradient of 3 to 6 tones of one hue, hard stops, not a gloss. Where two fills cross, both are translucent enough that the overlap reads as a third mixed color. The text lobe itself stays opaque, so the words stay on one color.
- **Bundles.** A stem or a long curve is 5 to 12 parallel lines, not one stroke.
- **Script.** Short decorative words sit on curves in Italianno (OFL), for example "lux ora" or "via pax". They are `aria-hidden`. They are not headings and they are not body text. Do not copy a word, a signature, or a sentence off a painting. Headings and paragraphs stay in the two serif faces.

A disc wider than 36px is a link or a button. Seeds, stars, letters, and strokes are ornament: no hover, `aria-hidden`.

Each section still changes its dominant large shape. Hero is the cleft lobe inside rings. Work is overlapping ovals and halved discs. About is a cream oval whose rays stop before the words. Contact is bundles of arcs crossing the sheet, with one disc for the action. Do not stamp the hero lobe onto the other sections.

Words inside a halved disc sit on a cream circle in the middle, with a dark numeral. Do not draw a cross through that circle.

## Do not

- Do not reproduce a reference painting, its symbol map, its handwritten words, its signature, its pencil note, or its catalog caption. The book page around a picture is not part of the design.
- Do not put the paintings, or crops of them, on the site.
- Do not set headings or paragraphs in a script face. Italianno is only for the short curve labels described above. Do not use Shantell Sans, a brush face, a crayon face, or a monospace face.
- Do not use a monospace or typewriter face.
- Do not build a top bar, a card grid, a sidebar, or a rounded rectangle. A form from the vocabulary below is the container.
- Do not animate the scroll, the cursor, or the page load. The only motion is the unfurl, and it runs only on hover, keyboard focus, or a tap.
- Do not draw a stroke on as the page scrolls. Do not "paint" a shape on. Do not assemble the page by dropping pieces in.
- Do not add drop shadows, glows, blur, glass, or a dark vignette. The rim of a form is a painted stroke, not a shadow.
- Do not "fix" a low-luminance pair that is supposed to be paint (yellow on mauve, red on mauve, ochre on the paper) by darkening it until the shapes pass a text contrast ratio. Those pairs are far apart in hue. Text is a separate rule and must pass WCAG.
- Do not leave a disc wider than 36px that is not a link or a button. Smaller seeds, dots, letters, and strokes are ornament: no hover, `aria-hidden`, and placed as a mirrored pair or as part of a stem.
- Do not scatter marks at random. Every ornament belongs to a pair, a stem, or a diagram line.
- Do not put the satellites on a strict grid.

## Central axis

Every page has one vertical axis at the center of the viewport.

- The vessel (the lobe or the pod) is centered on it. One vessel per page.
- On a wide screen the field is packed to the edges. The lobe is the clearing for type, and it sits inside the concentric rings, not in a bare margin.
- On a narrow screen the same packed drawing scales with the width. The text stays inside the lobe at 17px or larger. Pair the side links so they remain at least 44px.
- The axis is the mirror line. Meridians live inside the lobe. A dashed construction line may also run the height of a section, behind the forms.

## Form vocabulary

Draw these in SVG. Do not generate raster illustrations. Stroke caps and joins are round. Recolor with the tokens. Do not invent a new container (no rectangle, no triangle-as-card, no illustrated flower with veins).

Diagram marks (a cross, a star, a dot, an arc) repeat in mirrored pairs. Keep them out of the text. Do not rebuild the red cross or the red triangle from the pale-ground sheet.

### Lobe

The cleft lobe. Two round chambers, a shallow cleft on the axis, a point at the bottom. It is the text clearing, and it is drawn on top of the concentric rings. ViewBox `0 0 640 600`.

```svg
<path d="M320 600C265 572 210 545 140 500C40 430 12 330 32 230C52 130 120 70 200 52C250 40 290 70 320 108C350 70 390 40 440 52C520 70 588 130 608 230C628 330 600 430 500 500C430 545 375 572 320 600Z"/>
```

Safe text block: a centered column about 40% of the width, sitting in the upper half (`top` near 43% when the column is centered on its own midpoint). The point at the bottom is not a place for type. If the words do not fit, shorten them or scale the lobe up. Do not let a glyph cross the stroke.

Meridians, two per side, outside that column. They meet near the bottom point. One pair is solid ink, one pair is a pale dash (`stroke-dasharray: 1.5 8`).

```svg
<path d="M230 130C145 230 140 370 210 490C248 545 290 580 316 598"/>
<path d="M410 130C495 230 500 370 430 490C392 545 350 580 324 598"/>
<path d="M188 150C100 250 95 390 175 510"/>
<path d="M452 150C540 250 545 390 465 510"/>
```

Paint order: outer rim, fill, inner rim, meridians. The HTML text sits above the SVG.

### Pod

The egg. A point at the top, a swell through the body, a round base. Use it for a project page, and for the homepage vessel under 900px, where the lobe's text column would be too narrow. ViewBox `0 0 520 720`.

```svg
<path d="M260 18C175 72 48 210 40 370C32 530 95 640 175 682C220 706 300 706 345 682C425 640 488 530 480 370C472 210 345 72 260 18Z"/>
```

Safe text block: a centered column about 52% of the width, vertically centered. Meridians stay in the left and right quarters.

```svg
<path d="M195 80C110 230 105 450 185 640"/>
<path d="M325 80C410 230 415 450 335 640"/>
<path d="M155 100C80 240 75 450 150 620"/>
<path d="M365 100C440 240 445 450 370 620"/>
```

### Nested circle

A disc with a colored rim, a fill, and often a second thinner rim. ViewBox `0 0 200 200`. The rim stroke is centered on the circle, so the fill is painted after the outer stroke and covers the inner half of it.

```svg
<circle class="rim-outer" cx="100" cy="100" r="86"/>
<circle class="fill" cx="100" cy="100" r="86"/>
<circle class="rim-inner" cx="100" cy="100" r="86"/>
```

Outer stroke about 6 on a small circle, about 3 on the lobe in the mauve ground and about 5 in the light ground. The inner stroke is about 2 and is yellow. On the mauve ground the lobe's inner stroke is omitted (opacity 0). On the light ground the lobe and the ochre project circle show it, so the rim reads as blue outside and yellow at the edge of the fill.

Text sits in a centered block about 70% of the diameter: a numeral, then a short name of one or two words. Always visible. A circle does not unfurl.

### Bloom

A clover of four round petals on a thin curling stem. A second bloom on the same page may have five petals so the two are not copies. ViewBox `0 0 220 220`. The petals are circles, not illustrated leaves.

Four petals, center `110,110`, radius 32, placed up, right, down, and left. Five petals: the same circle rotated in 72 degree steps, drawn a little higher (`cy="58"`, radius 28) so the rotation spreads them. A small cream heart (radius 14 to 16 on the four-petal, about 30 on the five-petal if a numeral sits in it) is painted after the petals.

```svg
<path class="stem" d="M132 148C156 168 176 166 186 196"/>
<path class="stem" d="M186 196C196 208 184 214 174 206"/>
<g class="petals">
  <circle cx="110" cy="62" r="32"/>
  <circle cx="158" cy="110" r="32"/>
  <circle cx="110" cy="158" r="32"/>
  <circle cx="62" cy="110" r="32"/>
</g>
<circle class="heart" cx="110" cy="110" r="16"/>
```

The stem is not inside the petal group. It does not scale when the bloom opens. Petal fill is `--red`. Stem stroke is `--red-deep`, width about 1.7.

### Spiral

An open coil inside a disc, with a tail that reaches the rim. Not a closed icon and not a spinner. ViewBox `0 0 200 200`. The disc uses the deep fill. The coil is a yellow stroke, width about 2.4, no fill.

```svg
<circle class="rim-outer" cx="100" cy="100" r="86"/>
<circle class="fill" cx="100" cy="100" r="86"/>
<g class="coil">
  <path d="M188 122C196 68 154 20 104 20C52 20 22 58 24 104C26 156 70 186 120 176C164 166 182 126 158 98C138 74 102 70 84 96C68 120 92 146 120 134"/>
</g>
```

Leave an eye in the middle large enough for a numeral. A second spiral on the same page should be a different coil, not a duplicate of this path.

## Text inside forms

The words are HTML, over the SVG, so they wrap, select, and are read by assistive technology. Do not set body copy as SVG `<text>`.

- The vessel holds the page's main text: a numeral, a heading, and a short paragraph. Two or three sentences. If it needs more, it is a pod, and it is taller, not a lobe with overflowing type.
- A project circle holds a numeral and a name of one or two short words.
- A bloom or a spiral holds either a short label (a nav word) or a numeral plus a name. The name is what unfurls. The numeral, when there is one, is always visible.
- Measure at 320, 390, 768, and 1280. At each width, no glyph crosses the stroke and no line sits on a meridian. Pull the meridian out or narrow the column. Do not put a scrim behind the words.
- Body size does not go below 17px. 18px (`1.125rem`) is the default. Line height about 1.4 inside a form, 1.45 elsewhere.
- Center the column. The forms are symmetric. Left-aligned text in a round form looks like a mistake.

## Orbiting navigation

The orbit is the navigation. There is no separate menu.

- Each satellite is an `<a>` or a `<button>` whose accessible name is the label, whether or not the label is currently visible. Do not `aria-hidden` the label. Hide it with opacity.
- Document order is the tab order: skip link, ground control, vessel (and any link inside it), the page links, the project links, the footer.
- A circle shows its label always. A bloom or a spiral shows its label on hover, on `:focus-visible`, and on the first tap when the device has no hover.
- On a coarse pointer, the first tap opens the form and does not navigate. The second tap follows the link. A pointer that can hover navigates on click, because the label is already showing. Keyboard activation follows the link. `prefers-reduced-motion` shows every label and follows the link on the first activation.
- Open one unfurl at a time. A tap outside closes it.
- The hit target is the whole form, at least 44 by 44px. These forms are larger than that.

## Grounds

Set `data-ground="dark"` or `data-ground="light"` on the root. Dark is the mauve field. Light is the paper field. Neither is a near-black theme.

The control is two round buttons, 44px, fixed at the top right, in a group labeled "Ground". The light button is an ochre disc with a blue rim. The dark button is a mauve disc with a yellow rim. Those two swatches do not change with the page. The pressed one has a second ring in `--ink`, separated from the swatch by a gap of the current ground. Persist the choice in `localStorage` under `hilma-ground`. If nothing is stored, use `prefers-color-scheme`. Write the attribute in a script in the document head, before the body paints.

### Dark tokens

Mauve ground, yellow vessel, red blooms, deep green discs, blue-gray discs, blush and cream discs.

| Token | Value | Role |
| --- | --- | --- |
| `--ground` | `#9d86a4` | Page ground. Ink on it is 5.5:1. |
| `--ground-warm` | `#b48e9c` | Rosier mottle. |
| `--ground-cool` | `#7d6896` | Cooler mottle. |
| `--ground-deep` | `#866888` | A deeper stain. |
| `--ink` | `#1c140f` | Text on the ground, on yellow, on cream, on blush. |
| `--cream` | `#f4ead8` | Text on a deep disc. Hearts of blooms. |
| `--blush` | `#e7cfc0` | Paper-circle fill. |
| `--yellow` | `#f0b000` | Spiral stroke, rims. |
| `--red` | `#d42a30` | Bloom petals. |
| `--red-deep` | `#b01822` | Stems, contour on the mauve ground. |
| `--blue` | `#2a4c82` | A rim. |
| `--vessel` | `#f0b000` | Lobe and ochre-role fills. |
| `--vessel-hot` | `#ffe070` | Lightest step of a fill. |
| `--vessel-mid` | `#e2a400` | Middle step of a stepped fill. |
| `--vessel-deep` | `#c48400` | Deeper patch in a fill. Ink on this is 5.8:1. |
| `--deep` | `#2c4a28` | Spiral disc. Cream on it is 8.3:1. |
| `--deep-hot` | `#3e6840` | Lighter patch in that disc. |
| `--slate` | `#3e5568` | Blue-gray project circle. Cream on it is 6.5:1. |
| `--slate-hot` | `#56748a` | Lighter patch. |
| `--paper` | `#e7cfc0` | Notes circle. |
| `--paper-hot` | `#f4e3d6` | Lighter patch. |
| `--contour` | `#b01822` | Outer stroke of the vessel. |
| `--line` | `#1c140f` | Solid meridians. |
| `--line-pale` | `#f7e6dc` | Dashed meridians. |
| `--focus` | `#1c140f` | Focus ring. |

Yellow on this ground, red on this ground, and green on this ground are close in luminance. That is the paint. Do not darken the ground to separate them.

### Light tokens

Warm paper, ochre fills, saturated blue and red and yellow rims. No green. The deep disc becomes cobalt. The blue-gray project circle becomes a cream disc with a red rim and ink text.

| Token | Value | Role |
| --- | --- | --- |
| `--ground` | `#f3ead7` | Paper. Ink on it is 14:1. |
| `--ground-warm` | `#e7d8bc` | Warmer stain. |
| `--ground-cool` | `#efe4d0` | Cooler stain. |
| `--ground-deep` | `#e4d5bc` | Deeper stain. |
| `--ink` | `#24170f` | Text on paper, ochre, and cream. |
| `--cream` | `#f7f1e4` | Text on cobalt. |
| `--yellow` | `#e2ae14` | Spiral stroke and inner rim. |
| `--red` | `#c01520` | Petals and a rim. On the paper, 5.2:1, so it may also be small text. |
| `--red-deep` | `#9e1018` | Stems. |
| `--blue` | `#163a86` | The loud rim. On the paper, 8.8:1. On ochre, 5.3:1. |
| `--vessel` | `#e0b04a` | Lobe fill. Ink on it is 8.7:1. |
| `--vessel-hot` | `#f6d48a` | Lightest step of a fill. |
| `--vessel-mid` | `#d4a03c` | Middle step of a stepped fill. |
| `--vessel-deep` | `#b88828` | Deeper patch. Ink on it is 5.5:1. |
| `--deep` | `#163a86` | Spiral disc, now cobalt. Cream on it is 9.4:1. |
| `--deep-hot` | `#2a5aaa` | Lighter patch. Cream on it is 5.9:1. |
| `--paper` | `#f7f1e4` | Notes and the blue-gray circle's light-ground fill. |
| `--contour` | `#163a86` | Outer stroke of the vessel. |
| `--line` | `#24170f` | Solid meridians. |
| `--line-pale` | `#163a86` | Dashed meridians, so they read on ochre. |
| `--focus` | `#163a86` | Focus ring. |

Ochre on the paper, and a yellow stroke on the paper, are close in luminance. A text-bearing form on this ground always has a blue or a red rim, never a yellow rim alone.

### Texture

The ground is not a flat fill.

- Three large radial washes, using `--ground-warm`, `--ground-cool`, and `--ground-deep`, at low presence. They are stains, not orbs.
- A fixed, non-interactive overlay of two fractal-noise tiles (a fine one and a coarser one), `mix-blend-mode: multiply`, opacity around 0.4. It sits under the type. It does not receive clicks.
- Each large fill is a radial gradient from `--*-hot` through the main color to `--*-deep`, with the light center off to one side (around 40% 35%). That is the uneven tempera. Do not add a highlight, a bevel, or a shadow.
- Do not displace the silhouette. A displacement filter eats the edge and leaves a ghost under the form.

## Type

Two OFL Garalde faces carry the page. A third face is only for the short curve labels.

- **Cormorant Garamond** (Christian Thalmann, SIL Open Font License) for numerals, headings, and the short labels inside forms. It is a high-contrast old style, slightly narrow, which is why a numeral and a name can sit in a circle. Use weight 600 for numerals and 500 for headings and labels. Numerals are smaller than the heading. They are markers, not drop caps. Letter-spacing about 0.12em on a numeral.
- **EB Garamond** (Georg Duffner and Octavio Pardo, SIL Open Font License) for paragraphs and the footer. It is a text face in the same family, with sturdier hairlines at 18px, so a paragraph inside a curve stays readable. Weight 400.
- **Italianno** (SIL Open Font License) for the short words set on curves. One weight. It is not used for a heading, a numeral, or a paragraph.

Do not set a long paragraph in Cormorant. Do not set a numeral in EB Garamond. Fallback, if a face fails, is Palatino. License texts are in `examples/fonts/`.

The numerals in the paintings are pale and low-contrast. On the site they are `--ink` on a light fill and `--cream` on a deep fill, because they have to be read. That is a deliberate change.

## Motion

The field turns like a set of gears. The text does not.

Group each spinning shape in its own `<g>`. Animate with CSS transforms only: `transform-box: fill-box` and `transform-origin: center`, so a ring turns about itself. A ring of dots or petals is one group, so the pieces travel around the shared center. Do not animate each petal as its own gear.

**What turns.** Concentric rings, petal rings, rosettes, halved discs, spirals, ray fans, dotted and dashed rings, stars, seeds, crosses, and the discs that are links. A link's words stay outside the rotating group, so a numeral does not spin.

**Gear rules.** Nested or neighboring rings alternate direction, one clockwise and the next counterclockwise. Duration is between 20 and 120 seconds per turn. Smaller rings are faster than the rings outside them. Keep the ratios simple so the set feels linked: an inner ring near 24–40s, the next one out near 50–70s, the outer rings near 90–120s.

**Mirrors.** The twin on the other side of the axis uses the same duration and the opposite direction. The picture stays symmetric while it moves.

**Secondary motion**, on a nested group so it does not replace the gear turn:

- A petal ring eases between `scale(1)` and about `scale(1.045)`.
- A spiral also rocks about 30 degrees each way, so it winds and unwinds.
- A ray fan eases to about `scale(1.035)` and back.
- A tendril bundle sways about 2 degrees from its top end. The opposite bundle sways the other way.

**What never turns.** The cleft lobe that holds the page text. It may breathe, `scale(1)` to `scale(1.012)` over about 9 seconds, and nothing more. The heading, the paragraph, numerals, and link labels do not move. Curve script stays on its path.

**Unfurl.** A bloom or a spiral link still opens on hover, focus, and the first tap without hover. That transition is under a second and sits inside the slower gear turn. The label fades in and stays upright.

**Pace.** Scrolling may raise the playback rate, up to a little over twice, and it eases back to 1 when the scroll stops. A pointer near a gear may nudge that gear a few degrees. Both are optional. Pause every animation when the tab is hidden.

**Controls.** A 44px button, a circle like the ground control, pauses and plays the motion. `aria-pressed` and the name switch between "Pause motion" and "Play motion".

**Reduced motion.** Under `prefers-reduced-motion: reduce`, no gear, no pulse, no sway, no wind, no lobe breathe, and no scroll or pointer effect. Blooms are open, labels are visible, and the unfurl does not animate. The pause button may remain.

## Components

### Header and the ground control

There is no header bar. The name of the page is the heading inside the vessel. The fixed chrome is the ground control and the 44px pause button, both small circles in the corner. A skip link, visually hidden until focused, points at the vessel.

### Central content form

An `<article>` containing the lobe SVG, the pod SVG, and a `.copy` block. Under 900px, hide the lobe and show the pod. At 900px and above, the reverse. The copy is the same node. Position it with the safe-area rules above. The numeral is a `<p>`, the title is the page's one `<h1>`, the introduction is a paragraph. A link inside the paragraph is `--ink`, underlined, with the underline in `--red-deep` and an offset of about 0.18em. The underline is always there.

### Project list

The projects are orbiting forms, not a list of rows. Each one is a link to that project's page. Give them numerals in order, starting at II if the homepage vessel is I. Vary the forms: a large circle, a smaller circle in the other fill, a bloom, a spiral. Names stay short enough to fit the circle at 180px wide.

### Project page

Same axis, same ground, same type. The vessel is a pod. The numeral and the title and the text sit inside it. The orbit is a bloom back to the index and small circles for the neighboring projects. Do not add a column of metadata beside the pod. If a fact matters, it is a line inside the pod or a small circle.

### Buttons

A button is a nested circle or a short pod with its label always visible. Minimum 44px. The ground control is the model. Do not unfurl a button. Its action should be readable before it is pressed.

### Links

In the orbit, the form is the link. In a paragraph, the link is ink text with a persistent underline, as above. Do not introduce a second link color.

### Footer

On the axis, after the last form. A short dashed curve, then one line in EB Garamond at 16px or larger. No columns of links.

## Accessibility

- Text pairs above are the allowed ones. Body text at least 4.5:1. A numeral at 24px weight 600 may use 3:1, but the pairs in the tables already clear 4.5, so use those.
- Do not put type in `--red` on yellow, or `--cream` on the mauve ground. Cream on `#9d86a4` fails.
- Focus: `outline: 2px solid var(--focus)` with an offset of about 5px, on `:focus-visible` only. Remove the default outline only when that ring replaces it. On a round form, a large border radius on the outline is fine.
- The ground buttons expose their names ("Light ground", "Dark ground") and `aria-pressed`.
- Unfurl links expose `aria-expanded`.
- `prefers-reduced-motion` shows labels and disables the transform, as under Motion.
- The noise overlay is `pointer-events: none` and `aria-hidden`.
- Color is not the only signal that a form is a link. The label is text, and focus is a ring.

## Checklist

- One cleft lobe, on the axis, holding the page's main text, inside concentric rings. No glyph crosses the stroke at 320, 390, 768, or 1280. Numerals on a light fill are `--ink`.
- Each section covers at least 70% of its viewport and contains at least 150 SVG elements. Left and right match, with yellow/blue, pink/green, and cream/ink swapped. Hero, work, about, and contact do not share one motif.
- Under 900px the vessel is the pod and the orbit stacks on the axis. Ornament that would cover the words is dropped; the botanical stem, the rosette, and the spiral stay.
- A disc wider than 36px is a real control. Seeds, letters, meridians, and ghost lines are not.
- Blooms and spirals unfurl on hover, on focus, and on the first tap without hover. The second tap navigates. Links are at least 44px.
- Rings, rosettes, spirals, fans, and dotted rings turn as gears: neighbors alternate direction, inner rings are faster, and a mirror twin turns the other way at the same speed. The text lobe does not turn. Reduced motion freezes every gear. A 44px control can pause the motion.
- Both grounds are in the tokens above. The control persists. Text pairs match the tables.
- The ground is mottled and carries ghost geometry. Large fills are stepped. Overlaps are translucent. No shadow, no displaced edge.
- Numerals and link labels are Cormorant Garamond. Paragraphs are EB Garamond. Curve labels are Italianno, and they are not her texts.
- The page does not contain a reference painting, a traced symbol map, or a word copied off one.
