---
name: alex-katz
description: >
  Draws and lays out pages in Alex Katz's visual language: flat unmodulated
  color, tightly cropped trees and landscape as SVG,
  a local-time seasonal palette, and scroll-drawn strokes. Use when building or
  reviewing any page, component, illustration, or motion on this site, and when
  asked for a Katz, hard-edge, flat-color, or cutout landscape treatment.
---

# Alex Katz

Imagery leads. Layout supports it: large flat fields, big crops, very little chrome. The picture is drawn in SVG. Do not generate raster images, and do not trace the reference paintings.

The worked sample is [examples/demo.html](examples/demo.html). It is one valid scene, not a template. Invent a new tree for each section of the page. The token block in that file and the block below are the same palette; if they ever disagree, this file wins and the demo should be updated to match.

Read [references/NOTES.md](references/NOTES.md) before drawing. The photographs teach the language. They are not assets to place on the page.

## What this is

Katz’s landscape, for this site, is billboard-flat paint:

- A field of one unmodulated color, large enough to be the page background.
- A tree cropped so hard that the trunk and branches leave the frame.
- Sky as holes punched in the field, or as the field itself when the tree is the light shape (the birch pictures).
- Branches as single confident strokes. One bend, round ends, a clear thick-to-thin order.
- Leaves as blobs or short smears, never as drawn leaves.
- Type sitting on an open patch of the field. The painting is not in a frame on a white page.

Depth comes from overlap: a branch crosses a sky hole. It does not come from shadow, gradient, blur, or texture. The one allowed softness is a sky-hole rim, and only where the palette defines one.

## Do not

- Do not copy a reference composition, branch for branch. Do not paint Katz’s portraits, figures, Ada, beach scenes, or billboards. Subjects here are trees and landscape.
- Do not reproduce the book page: margins, page numbers, fingers, gutter shadow, glare.
- Do not use gradients, drop shadows, glass, noise, paper grain, or texture filters. No `feTurbulence`. No blend modes to invent a third color.
- Do not outline a flat shape in a second color. The edge is where two fills meet. Branches are strokes, not outlined ribbons.
- Do not draw an icon tree: symmetric, centered, full margin around it, uniform 2px lines, perfect circles for foliage.
- Do not generate the tree with an L-system or any obvious self-similar recursion.
- Do not use bounce, spring, or looping motion. Scroll position is the animation.
- Do not put body text across branches, holes, or dabs. Compose a quiet pocket and keep it quiet.
- Do not “fix” orange-against-blue (or yellow-against-blue) by darkening one of them so the pair passes a contrast ratio. Those pairs are close in luminance and far in hue. That is the paint. Text is a separate rule and must pass WCAG.

## Composition

Design the crop before the details.

- The subject is larger than the frame. The trunk leaves through the bottom, or the top and bottom. Branches leave through at least two edges.
- The field is the majority of the picture. If the crop is all canopy, the field still shows between the strokes. It is not a texture that covers the ground.
- Sky holes, when the palette uses them, together cover roughly 8–25% of the frame. Different sizes, clustered where the canopy is, not on a grid.
- Asymmetry. Put the trunk off center. Let one side carry more branches.
- Reserve a quiet pocket for the headline before you draw, and do not stroke through it. On a wide screen that pocket is often the lower left or lower right, which is how the orange picture holds so much empty field. If a viewport cannot keep that pocket (a narrow screen that would put type on the trunk), move the type onto a full-bleed band of `--field` under the crop. Do not put a card behind the words.
- A horizon, when you need one, is one flat band or a single hill blob. Place it high or low, never centered. No perspective, no vanishing point.
- One subject per viewport. A second trunk is allowed when the palette’s `--column` is not the field color. It is still the same tree group, not a forest.

Paint order, back to front: field, sky-hole rims, sky holes, dabs, trunks, streaks, bark, smears, limbs, twigs, flecks. Branches cross in front of holes.

Anchor wide screens with `preserveAspectRatio="xMidYMax slice"` so the quiet bottom of the crop stays in frame. On narrow screens, `xMinYMax slice` keeps the side the type sits on.

## Palette

Each palette is two to four hues plus the text color. A fifth hue is allowed only as a whisper: under about 5% of the area, one job (a rim, or a couple of dabs). If it gets bigger, delete it.

Tokens:

| Token | Role |
| --- | --- |
| `--field` | Page background and the ground of the picture. |
| `--sky` | Sky holes. Set equal to `--field` when this palette has no holes. |
| `--sky-edge` | Soft rim behind a hole. Set equal to `--field` or `--sky` when there is no rim. |
| `--shape` | Main trunk fill. |
| `--column` | Second trunk. To remove it, set this equal to `--field` and do not paint the element (`opacity: 0` or omit it). A field-colored shape still covers whatever was drawn behind it. |
| `--streak` | A narrow vertical inside a pale trunk. Set equal to `--shape` on a dark trunk. |
| `--branch` | Primary limbs. |
| `--twig` | Thin strokes. |
| `--mark` | Bark bites on the trunk. Set equal to `--shape` to hide them. |
| `--smear` | Short thick leaf strokes. Set equal to `--field` to hide them. |
| `--dab` | A few blobs sitting in the field. Set equal to `--field` to hide them. |
| `--fleck` | Small dashes. Set equal to `--field` to hide them. |
| `--text` | All type, the button fill’s opposite, and the focus outline. Must be at least 4.5:1 against `--field`. |

One SVG serves every palette. This is decided: keep one tree and recolor it. Do not build a separate drawing per season. Hide a motif by painting it `--field` (or `--shape`, for marks that should vanish into a dark trunk). If the hidden shape is large, like a second trunk, do not paint it at all: a field-colored fill still covers holes and strokes underneath.

Hues below were sampled from the reference photos and lifted slightly for a backlit screen. Winter and the two autumn chords come from those photos. Spring and summer extend the same rules (flat unnatural color, the same roles) and are open to correction.

Text contrast against `--field` is at least 4.5:1 in every row. Pictorial pairs such as orange/blue are not required to pass that test against each other.

```css
:root,
[data-palette="autumn-dusk"] {
  --field: #E36300; --sky: #3E86B8; --sky-edge: #E36300;
  --shape: #1A120C; --column: #E36300; --streak: #1A120C;
  --branch: #1A120C; --twig: #1A120C; --mark: #1A120C;
  --smear: #E36300; --dab: #2A5644; --fleck: #F6E6C4;
  --text: #1A120C;
}
[data-palette="autumn-day"] {
  --field: #E8B000; --sky: #7EABC0; --sky-edge: #8A9A48;
  --shape: #16120C; --column: #16120C; --streak: #16120C;
  --branch: #16120C; --twig: #16120C; --mark: #16120C;
  --smear: #C25E10; --dab: #C25E10; --fleck: #FFF4D0;
  --text: #1A1408;
}
[data-palette="autumn-dawn"] {
  --field: #F2C48A; --sky: #6E9EBA; --sky-edge: #F2C48A;
  --shape: #2A1C10; --column: #2A1C10; --streak: #2A1C10;
  --branch: #2A1C10; --twig: #2A1C10; --mark: #2A1C10;
  --smear: #F2C48A; --dab: #F2C48A; --fleck: #FFF3DC;
  --text: #2A1C10;
}
[data-palette="autumn-night"] {
  --field: #2A1610; --sky: #1E3A58; --sky-edge: #2A1610;
  --shape: #E7D4BE; --column: #E7D4BE; --streak: #C4B09A;
  --branch: #E7D4BE; --twig: #DCCAB4; --mark: #4A2C22;
  --smear: #2A1610; --dab: #2A1610; --fleck: #F0E0C8;
  --text: #F6EBDD;
}
[data-palette="winter-dawn"] {
  --field: #D5E0E8; --sky: #D5E0E8; --sky-edge: #D5E0E8;
  --shape: #1C1916; --column: #1C1916; --streak: #1C1916;
  --branch: #1C1916; --twig: #1C1916; --mark: #1C1916;
  --smear: #D5E0E8; --dab: #D5E0E8; --fleck: #D5E0E8;
  --text: #1C1916;
}
[data-palette="winter-day"] {
  --field: #234E74; --sky: #234E74; --sky-edge: #234E74;
  --shape: #F3F1EB; --column: #F3F1EB; --streak: #A3A8A4;
  --branch: #F3F1EB; --twig: #E4E0D8; --mark: #382515;
  --smear: #234E74; --dab: #234E74; --fleck: #234E74;
  --text: #F6F3EC;
}
[data-palette="winter-dusk"] {
  --field: #1A3C5C; --sky: #1A3C5C; --sky-edge: #1A3C5C;
  --shape: #E6E1D8; --column: #E6E1D8; --streak: #B4B8B4;
  --branch: #E6E1D8; --twig: #D9D4CC; --mark: #3A2418;
  --smear: #1A3C5C; --dab: #1A3C5C; --fleck: #1A3C5C;
  --text: #F3EEE6;
}
[data-palette="winter-night"] {
  --field: #101826; --sky: #101826; --sky-edge: #101826;
  --shape: #D2CEC6; --column: #D2CEC6; --streak: #A7ABA8;
  --branch: #D2CEC6; --twig: #C4C0B8; --mark: #3A2820;
  --smear: #101826; --dab: #101826; --fleck: #101826;
  --text: #E6E2DA;
}
[data-palette="spring-dawn"] {
  --field: #F6D6CC; --sky: #F6D6CC; --sky-edge: #F6D6CC;
  --shape: #2C1C1A; --column: #2C1C1A; --streak: #2C1C1A;
  --branch: #2C1C1A; --twig: #2C1C1A; --mark: #2C1C1A;
  --smear: #C44B70; --dab: #C44B70; --fleck: #FFF6F2;
  --text: #2C1C1A;
}
[data-palette="spring-day"] {
  --field: #E4E6C8; --sky: #7EAFD4; --sky-edge: #E4E6C8;
  --shape: #242018; --column: #242018; --streak: #242018;
  --branch: #242018; --twig: #242018; --mark: #242018;
  --smear: #D46888; --dab: #D46888; --fleck: #F7F4E8;
  --text: #221E16;
}
[data-palette="spring-dusk"] {
  --field: #E39A8C; --sky: #6E88A8; --sky-edge: #E39A8C;
  --shape: #2A1614; --column: #2A1614; --streak: #2A1614;
  --branch: #2A1614; --twig: #2A1614; --mark: #2A1614;
  --smear: #F0C4C8; --dab: #F0C4C8; --fleck: #F8E8E4;
  --text: #2A1614;
}
[data-palette="spring-night"] {
  --field: #1C2430; --sky: #31445E; --sky-edge: #1C2430;
  --shape: #E8D8D0; --column: #E8D8D0; --streak: #C8BEB8;
  --branch: #E8D8D0; --twig: #DDD0C8; --mark: #5A3834;
  --smear: #C48898; --dab: #C48898; --fleck: #1C2430;
  --text: #F4EAE4;
}
[data-palette="summer-dawn"] {
  --field: #F0C9A4; --sky: #F0C9A4; --sky-edge: #F0C9A4;
  --shape: #24180E; --column: #24180E; --streak: #24180E;
  --branch: #24180E; --twig: #24180E; --mark: #24180E;
  --smear: #5E7A32; --dab: #5E7A32; --fleck: #F0C9A4;
  --text: #24180E;
}
[data-palette="summer-day"] {
  --field: #96A83A; --sky: #3C84C4; --sky-edge: #96A83A;
  --shape: #161C0C; --column: #161C0C; --streak: #161C0C;
  --branch: #161C0C; --twig: #161C0C; --mark: #161C0C;
  --smear: #D6E07A; --dab: #5C7828; --fleck: #F4F0C8;
  --text: #141C0C;
}
[data-palette="summer-dusk"] {
  --field: #DE6A30; --sky: #3A5684; --sky-edge: #DE6A30;
  --shape: #1A100C; --column: #1A100C; --streak: #1A100C;
  --branch: #1A100C; --twig: #1A100C; --mark: #1A100C;
  --smear: #DE6A30; --dab: #2A5644; --fleck: #F8E0C0;
  --text: #1A100C;
}
[data-palette="summer-night"] {
  --field: #101C18; --sky: #1A3044; --sky-edge: #101C18;
  --shape: #D5E0C8; --column: #D5E0C8; --streak: #B0BCAE;
  --branch: #D5E0C8; --twig: #C9D4C0; --mark: #2C241C;
  --smear: #101C18; --dab: #101C18; --fleck: #101C18;
  --text: #E6F0DE;
}
```

How a picture uses them:

- Autumn dusk is the orange chord: orange field, blue holes with a crisp edge, a green whisper in two dabs, cream flecks, one dark trunk. The second trunk is not painted.
- Autumn day is the yellow chord: yellow field, pale blue holes, a green rim, ochre smears, black structure.
- Winter day and dusk are the birch chord: blue field, pale trunks, brown bark, pale limbs. Holes, smears, dabs, and flecks are hidden.
- Night palettes flip the tree to the light color on a dark field, the way the birch sits on blue. Dawn palettes are a dark tree on a pale field.
- Spring adds a pink whisper for blossom blobs. Summer day is a sap-green field with blue holes. Both are extensions, not sampled from the four photos.

### Choosing the palette

Use the visitor’s local clock and calendar. `Date` local getters only. Never UTC, never the server’s zone.

Season by month:

- December, January, February: `winter`
- March, April, May: `spring`
- June, July, August: `summer`
- September, October, November: `autumn`

Time of day, local, minutes included only as a fraction of the hour:

- Dawn: 05:00 inclusive to 08:00 exclusive
- Day: 08:00 inclusive to 16:00 exclusive
- Dusk: 16:00 inclusive to 20:00 exclusive
- Night: 20:00 inclusive to 05:00 exclusive

Set `data-palette` on `<html>` to `season-time` (for example `winter-day`) before first paint, so the page does not flash the wrong field. Recompute when the tab becomes visible, and schedule a single timeout for the next boundary. On that tick, crossfade once into the new palette. Do not poll. Do not animate through the day on your own. Do not blend two palettes into a third set of colors; the crossfade is the transition.

A manual preview holds until the visitor asks for local time again. The demo does this with `?palette=autumn-day`.

### Transitions

900ms, linear, on `fill`, `stroke`, `color`, and `background-color` only. Nothing moves, resizes, or blurs when the light changes. Under `prefers-reduced-motion: reduce`, the duration is 0. The palette still changes.

`--text` is the only text color. Hierarchy is size, face, and placement. Do not introduce a gray that fails 4.5:1. Set `color-scheme: light` so the browser does not recolor the fields.

## Drawing in SVG

Draw in the DOM as paths. No canvas library, no Three.js, no exported PNG. Flat fills and strokes. `shape-rendering: geometricPrecision`. Colors come from the tokens, not from hardcoded paints on the shapes.

ViewBox coordinates below assume a frame on the order of 1440×900. Scale stroke widths with the viewBox. The thinnest twig should stay at least about 1.25 CSS pixels on the smallest phone you support; bump the minimum in a media query if a hairline disappears. Do not use `vector-effect: non-scaling-stroke`.

### Trunk

One closed filled path, `--shape`. Wider where it meets the frame, a slight waist, a notch where the limbs leave. Not a rectangle and not a perfect V. It exits the frame.

```svg
<path class="shape" d="M808 920C798 800 814 676 832 552C842 486 812 444 776 404C746 370 790 418 832 470C874 418 850 468 874 534C908 650 956 790 978 920Z"/>
```

Bark is 3–6 small filled blobs, `--mark`, sitting inside the trunk. They read on a pale trunk and disappear when `--mark` equals `--shape`.

A pale trunk may carry one or two long narrow shards, `--streak`, also inside the trunk. That is the vertical paint in the birch picture. It is not a gradient.

### Branches

Each branch is one gesture: a straight-ish run or a single curve. No S-curves, no zigzags, no spirals. Round caps, round joins.

SVG strokes do not taper. Two constructions are allowed.

1. **Stepped stroke (use this for scroll draw-in).** A limb is two or three colinear paths that share endpoints and step down in width, each with `pathLength="1"`. In a 1440-wide viewBox, primary widths are about 18–36, the next step 8–16, tips 4–6. Twigs are a separate family at about 3–5. The orange picture is a web: a few heavy limbs, more medium ones, many hairlines. The birch picture is the same paths with `--twig` and `--branch` turned pale and the holes turned off. Stop before the field is gone.

```svg
<path class="draw limb" stroke-width="32" pathLength="1" style="--a:0.02;--b:0.28"
      d="M860 424C640 392 400 378 176 348"/>
<path class="draw limb" stroke-width="16" pathLength="1" style="--a:0.16;--b:0.36"
      d="M176 348C60 332-40 304-130 276"/>
```

2. **Filled ribbon**, when one continuous taper matters more than a simple dash. Build a closed path around a centerline whose width goes from thick to zero. Reveal it with a mask that is a round-capped centerline stroke, wider than the ribbon, animated with the same dashoffset:

```svg
<mask id="draw-limb" maskUnits="userSpaceOnUse">
  <path d="M 200 400 C 360 360 520 340 700 320" pathLength="1" fill="none"
        stroke="#fff" stroke-width="48" stroke-linecap="round"
        stroke-dasharray="1" stroke-dashoffset="1"/>
</mask>
<path d="M …ribbon…" mask="url(#draw-limb)" fill="var(--branch)"/>
```

A few limbs should be blunt bars (stroke width around 36–44, short), the way the yellow canopy is cut by black strokes, not only elegant lines.

### Sky holes

Closed paths of four to seven uneven cubic segments. Wider than they are tall, or the reverse. Not ellipses, not rounded rectangles. Four to eight holes.

Where the palette’s `--sky-edge` differs from `--sky`, paint the same path as a thick stroke behind the fill and blur only that stroke (`feGaussianBlur`, standard deviation around 8–14 in a 1440 viewBox). The fill stays crisp. Do not blur branches, trunks, or type.

### Leaves, flecks, shrubs

- Smears: short open paths, stroke width about 16–36, round caps, one direction, clustered in the crown. They are the ochre strokes in the yellow picture. Hidden when `--smear` equals `--field`.
- Dabs: one to three closed blobs in the field, not on the trunk. A distant shrub or a patch of color. This is where a whisper hue is allowed to live.
- Flecks: a handful of small elongated fills near the twigs, not a confetti scatter, not identical copies.

### Horizon

A rectangle, or one blob with a single uneven top, filled with a flat color you add as `--ground` only if a section needs land separate from the field. The tree paints after it and overlaps it. Most scenes do not need a horizon; the orange and yellow pictures have none. Do not invent a default landscape under every tree.

## Motion

Scroll draws the strokes. The flat shapes are already there: field, holes, trunk. Limbs, then twigs, then smears, draw in with `stroke-dashoffset`. Flecks fade in at the end. That matches the paint: the field is a shape, the branch is a stroke.

Drive one unitless custom property, `--draw`, from 0 to 1 as the scene’s sticky stretch is scrolled. Default `--draw` to the finished picture when scripting is unavailable. The demo locks a value with `?draw=1` for checks.

```css
.draw {
  fill: none;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-dasharray: 1;
  stroke-dashoffset: clamp(0, calc(1 - (var(--draw) - var(--a, 0)) / (var(--b, 1) - var(--a, 0))), 1);
}
```

Each path sets `--a` and `--b` (0 to 1, `--b` greater than `--a`) for when it starts and finishes. Primary limbs start near 0. Twigs start after 0.3. Smears occupy the last half. Scrubbing back undraws. Do not play a one-shot when the section enters.

Shapes shift, they do not bounce. Translate sky holes by at most about 2% of the frame, and the branch group by a smaller amount, as a function of `--draw`. No rotation, no scale overshoot. The trunk stays put.

```css
@media (prefers-reduced-motion: reduce) {
  :root { --draw: 1 !important; }
  .sky-shift, .web-shift, .dab-shift { transform: none !important; }
}
```

Reduced motion shows the finished picture, immediately, including the right palette. Color changes are instant. Do not remove the picture.

## Typography

Two type sets. Both stay available. The straightness of one and the painted quality of the other do different jobs next to the same round brushstrokes. Switch by setting `data-type` on `<html>`, or on a section when that section should differ from the page. The custom properties inherit, so a one-line change is the whole switch.

```css
:root,
[data-type="painted"] {
  --font-display: "Shantell Sans", "Arial Black", sans-serif;
  --font-body: "Source Sans 3", sans-serif;
  --display-weight: 700;
  --display-tracking: -0.03em;
  --display-leading: 0.92;
  --display-size: clamp(3.1rem, 5.4vw, 5.4rem);
}
[data-type="straight"] {
  --font-display: "Archivo Black", "Arial Black", sans-serif;
  --font-body: "Source Sans 3", sans-serif;
  --display-weight: 400;
  --display-tracking: -0.02em;
  --display-leading: 0.96;
  --display-size: clamp(2.65rem, 4.4vw, 4.4rem);
}
```

`painted` is the default. Put `data-type="straight"` on the root, or `?type=straight` in the sample. Headlines use `var(--font-display)`, `var(--display-weight)`, and `var(--display-size)`. Body, navigation, and buttons use `var(--font-body)`. Color is `--text` only. No shadow, no stroke, no rotation, no arching. Set `font-synthesis: none` on display type so the browser does not faux-bold Archivo Black.

**Painted.** [Shantell Sans](https://fonts.google.com/specimen/Shantell+Sans) Bold for headlines, [Source Sans 3](https://fonts.google.com/specimen/Source+Sans+3) for body. Shantell is a marker sans drawn with one implement, so a short headline rhymes with the branches without turning into calligraphy. Use it for warm, expressive, personal moments: an about line, a note, a project title that should feel close to the hand. Keep those headlines short. Do not set sentences, navigation, or buttons in Shantell. Use the static Bold. If you load the variable font, set the bouncy axis `BNCE` to 0 and the informal axis `INFM` around 20–40.

**Straight.** [Archivo Black](https://fonts.google.com/specimen/Archivo+Black) for headlines, Source Sans 3 again for body. Archivo Black is the OFL grotesque closest to Arial Black: one weight, uncondensed, vertical, almost no contrast, no bounce. Anton and Oswald are condensed poster faces and do not match that straightness. Use this set for clear, confident, structural moments, where flat straight letters counterweight the round brush: the site name, a section title, an index of projects. Both sets are kept because they are good for different purposes. These uses are a starting suggestion to refine.

**Body, in both sets.** Source Sans 3, weight 400, 1.125rem, line-height 1.5, measure about 38rem. It reads as plain as a system sans, which is the point: the body does not compete with either headline. Italic 400 is for a title of a work inside a sentence. Weight 600 is optional for a single label, not for paragraphs. Do not set body copy in Shantell Sans or Archivo Black.

The sample inlines the Latin faces it paints with, as base64, so `examples/demo.html` opens on its own. `examples/fonts/` holds the same faces as files, plus Source Sans 3 italic and semibold, with the OFL texts, for the page you ship. Headlines stay real HTML text.

Do not use a brush script, a comic face, or a wide poster ultra. Those miss both jobs.

## Layout and UI

The field is the page. `background` is `var(--field)`. Sections are full-bleed. A section is one crop and one idea: a headline, a short text, the tree. Corners are square. Nothing floats, nothing has a shadow, nothing has a radius.

Side padding for a text column is about 5–8vw. Body copy stays in the 38rem measure. A headline may run larger than the column; cropping it on the frame edge is allowed for one moment, not for every heading. Do not center a small illustration over a centered headline.

**Navigation.** Body face, on the field, no bar and no second background. Underlines on links, since the color is already the text color. Current page: a thicker underline. Minimum hit target 44×44px even when the word is smaller. Put the nav in the quiet pocket or in the band under the crop, not across a tangle of branches.

**Sections.** One viewport tall, or close to it. The next section can be the same field or the next palette in the same season. Separation is a change of crop or field, not a 1px rule.

**Project bands.** Not cards. A project is a full-width band: display title, one line of body text, optional tree crop bleeding off one edge.

```css
.project {
  display: block;
  background: var(--field);
  color: var(--text);
  padding: 12vh 6vw;
  text-decoration: none;
  border-radius: 0;
}
.project-title {
  font-family: var(--font-display);
  font-weight: var(--display-weight);
  font-size: var(--display-size);
  line-height: var(--display-leading);
  font-synthesis: none;
}
.project:hover,
.project:focus-visible {
  background: var(--text);
  color: var(--field);
}
```

The hover swaps field and text. It does not lift, zoom, or ease with a spring. Under reduced motion the swap is instant; otherwise 120ms linear is enough.

**Buttons.** Rectangle, 0 radius, 2px solid `--text` border, fill `--text`, label `--field`. Hover and focus: transparent fill, label `--text`. Minimum height 44px. The demo’s “Back to the picture” link is the pattern.

**Footer.** One line, body face, `--text`, on `--field`. Name and the few links the page needs. No sitemap columns, no inverted footer that breaks the palette.

**Photographs of real work** are allowed and are not run through a Katz filter. One photo per view, cropped hard, bleeding off an edge or sitting edge to edge, no frame, no radius, no shadow. Caption in the body face on `--field`. Do not mix a photo and a full tree illustration in the same viewport. Thumbnail grids are out; a list of work is a stack of bands.

## Accessibility

- Body text, navigation, buttons, and the footer meet 4.5:1 against the solid field they sit on. The display face is large, but use the same `--text` so it passes too.
- Do not put text on a branch, a hole, or a dab. Do not add a translucent scrim. If a palette cannot hold the text, the text token is wrong; the tokens in this file already pass.
- Focus: `outline: 2px solid var(--text); outline-offset: 3px` on `:focus-visible`. Do not remove outlines.
- The tree SVG is `role="img"` with a `<title>` that says what the picture is. If the tree is purely decorative beside a heading that carries the content, `aria-hidden="true"` is appropriate instead. Do not do both.
- Controls are real buttons and links. The palette control’s pressed state is a heavier underline and an `aria-pressed` value, and a live region announces the palette name. Color is not the only sign.
- `prefers-reduced-motion` as in Motion. No autoplaying motion, no flashing palette cycle.
- Underline links. Do not rely on color alone.

## Building a scene

1. Set the palette for the moment you are designing, and set the page background to `--field`.
2. Block the quiet pocket for type. Decide which edges the tree will exit.
3. Place sky holes if this palette’s `--sky` is not `--field`.
4. Place the trunk, then bark and streaks only where they will actually show.
5. Draw primary limbs as stepped strokes that leave the frame, then secondary limbs, then twigs. Stop while the field is still the largest shape.
6. Add smears, dabs, and flecks inside the area budget. Drop the whisper hue if it is no longer small.
7. Set HTML type in the pocket, in the two faces above.
8. Wire `--draw` to scroll and the reduced-motion fallback.
9. Run the checklist below at desktop width and at a phone width.

## Checklist

- The field is flat, reaches the viewport edges, and is still the largest shape.
- The palette is one of the sixteen tokens, chosen from local time and date, and it crossfades in 900ms linear (or instantly when reduced motion is on).
- There is no gradient, shadow, branch blur, or texture.
- Something leaves the frame on at least two sides. The tree is not a centered sticker.
- The headline sits on open field and meets 4.5:1. It uses the page’s type set (`painted` or `straight`), it is short, and body copy is Source Sans 3.
- Branches are single gestures with round ends and a thick-to-thin order. Holes are irregular and sit behind branches.
- Scroll scrubs the strokes. Reduced motion shows the finished picture and does not move it.
- UI is square, flat, and on the same tokens. Hover swaps colors; it does not lift.
- The tree is a new one. It is not a trace of the reference photos.
