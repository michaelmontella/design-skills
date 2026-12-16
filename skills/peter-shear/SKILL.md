---
name: peter-shear
description: >
  Builds pages in Peter Shear's visual language: soft grainy fields, blunt
  dry-brush marks used as the interface,
  small generated abstractions instead of photos, a plain typewriter face,
  and four palettes the visitor switches (light or dark, masculine or
  feminine). Use when designing, building, or reviewing any page in this
  style, and when asked for a Shear, dry-brush, small-abstract, or
  chalky-field treatment.
---

# Peter Shear

A page in this language is a small painting you can read. A soft field, a few blunt marks, a typewriter caption, and a lot of untouched ground. The incidents stay small. The air around them is the larger part of the picture.

This skill is self-contained. Do not borrow color, type, motion, or layout from any other artist skill.

The worked sample is [examples/demo.html](examples/demo.html). It is one page in the language, not a specific site and not a kit to copy section for section. The token tables below are the source of truth. If the sample ever disagrees with them, change the sample.

Read [references/NOTES.md](references/NOTES.md) before drawing. The eleven photographs teach the language. They are not assets to place on the page, and their compositions are not templates.

## The language

Shear's pictures, as photographed here, are small fields of thin, dry paint:

- A ground with a visible grain and a soft, dragged edge. Ochre, sage, olive, and oxblood are the usual room. Yellow, orange, and magenta show up as single pictures, not as the color of every page.
- Bands of color that stop short of the edge, so the ground still shows. The brush direction stays visible.
- One incident in a large empty field: a lump with a pale halo, a small grey square, a broken frame.
- Blunt marks. Thick bars with uneven ends, dots that are not circles, an L that turns once, a few loose strokes clustered to one side.
- Black that is warm and soft (`#271f14` in the photos), never pure `#000`. Lights that are chalky, never pure `#fff`.
- A caption outside the picture, small and factual.

The site uses that language for the whole page: the ground, the type, the navigation, the dividers, the project frames, and the pictures. There is no separate "UI theme" sitting on top of a painting.

## Do

- Keep each incident small and leave a large area with almost nothing in it.
- Rag every color field: grain, a dragged edge, and a slightly uneven wash.
- Let the brush direction show. A bar is pulled sideways. A band is dragged across. A gesture is a short thick stroke.
- Use butt caps and blunt ends. Vary the path every time a mark is stamped, so two bars are not the same curve.
- Set every word in one monospace face at one weight. Hierarchy comes from space and from a mark, not from a bolder font.
- Put captions outside the picture: a title and a year.
- Build chrome out of the same marks as the pictures.
- Switch color only by changing the four token sets. Layout does not change between them.
- Keep body text on `--ground`, in `--ink` or `--ink-soft`.

## Don't

- Don't reconstruct any of the eleven photographs: not the band widths, not the Leo hexagon, not the note-stems as a motif, not a figure out of the rust lump.
- Don't reproduce the book: the white margin, the page number, the gutter, the caption "oil on canvas," the dimensions.
- Don't use photographs, stock imagery, or generated bitmaps of people, places, or objects.
- Don't use hard vector edges, perfect circles, perfect rectangles, hairline rules, or 1px borders.
- Don't use pills, filled buttons, drop shadows, glass, or glossy highlights. A soft wash is paint. A spotlight gradient is not.
- Don't center a hero, don't set a giant headline, and don't lay projects out as a card grid.
- Don't put type on top of a saturated picture. The caption sits on the page ground, beside or under the study.
- Don't use a sans or a serif, and don't use a second weight or an italic.
- Don't animate the page on scroll, don't bounce, don't loop, and don't move the grain.
- Don't tile the gesture cluster into a pattern, and don't turn it into a logo.
- Don't make the feminine palette a pink brand system, or the masculine one a brown dashboard. Both stay inside Shear's range, and both keep a thread of the other (sage in the warm palette, a pale field in the earth palette).

## Composition and spacing

Anchor the column to the left. Do not center it in the viewport. The right side is open field.

- Left inset: `clamp(1.25rem, 8vw, 7.5rem)`.
- Column width: `min(40rem, calc(100% - 2.5rem))`. The lede stays inside `36rem`.
- Name, then one short factual line, then a single loud bar, then the studies.
- Each study is `16rem` wide (viewBox `0 0 300 220`). It does not grow into a hero on a wide screen.
- Space between studies: `4.6rem`. Nudge them off a shared left edge (`0`, `1.6rem`, `0.35rem`, `2rem` in the sample) so they are not a ruled column. On viewports under `640px`, drop the nudge.
- One loud divider on the page (the bar under the intro), in `--loud`. A second bar, if the page needs one before the footer, is shorter and uses `--mark`.
- At most one loose gesture in the open field, and at most one vertical dry stroke in the left margin. Hide the gesture under `1080px` and the edge stroke under `860px` so they don't collide with the column.
- Below `640px` the studies stay at most `16rem` and the column uses the full width minus the inset.

Spacing is not a tight scale. Related words can sit `0.35rem`–`0.85rem` apart. A picture and its caption sit about `0.7rem` apart. Regions sit `2.4rem`–`4.8rem` apart. If a layout feels like a dashboard, the gaps are too small or the incidents are too many.

## Texture

Every color field carries grain and a soft edge: the page ground and every study. Marks are irregular paths first; filters roughen them. If filters are unavailable, the paths and the washes still have to read.

### Page ground

The ground is a flat color plus three large, low-contrast washes. The washes are stains, close in value to the ground, not spotlights.

```css
background-color: var(--ground);
background-image:
  radial-gradient(88% 52% at 0% 0%, var(--wash-a), transparent 68%),
  radial-gradient(70% 46% at 100% 8%, var(--wash-b), transparent 62%),
  radial-gradient(80% 42% at 18% 100%, var(--wash-c), transparent 58%);
```

Grain sits on a fixed layer behind the type, not over the glyphs, so the letters stay sharp. It is one tiled SVG, 160px, `pointer-events: none`, with `feTurbulence` (`fractalNoise`, `baseFrequency` `0.85`, `numOctaves` 2, `stitchTiles="stitch"`) desaturated. Light grounds use `mix-blend-mode: multiply` at opacity `0.34`. Dark grounds use `overlay` at opacity `0.48`. Do not animate it. Do not raise the light opacity above `0.4` or the dark opacity above `0.55` without rechecking the contrast pairs below; the grain eats contrast.

### Studies

One shared filter, referenced by each study. Do not create a turbulence filter per shape, and do not put this filter on `body` or on a full-bleed region.

```xml
<filter id="paint" x="-8%" y="-8%" width="116%" height="116%" color-interpolation-filters="sRGB">
  <feTurbulence type="fractalNoise" baseFrequency="0.02 0.035" numOctaves="2" seed="4" result="wobble"/>
  <feDisplacementMap in="SourceGraphic" in2="wobble" scale="6.5" xChannelSelector="R" yChannelSelector="G" result="ragged"/>
  <feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="2" seed="9" stitchTiles="stitch" result="fine"/>
  <feComponentTransfer in="fine" result="grain">
    <feFuncA type="linear" slope="0.28"/>
  </feComponentTransfer>
  <feBlend in="ragged" in2="grain" mode="multiply"/>
</filter>
```

`scale` stays between `4` and `8`. Past that the field turns to liquid. `numOctaves` stays at 2. The seed and the frequency do not animate.

A second, lighter filter (`#drag`, displacement `scale` `1.7`) roughens bars, frames, and the margin stroke only. Frames sit outside the heavy `#paint` group so the focus mark stays legible.

The picture itself is a wobbly closed path, not a `<rect>`, inset inside the viewBox (`roughly x 36–258, y 32–186`) so the page ground shows in the bitten edge.

### Fallback

If SVG filters fail, keep the wobbly paths, the washes, and the blunt marks. Do not replace them with a hard rectangle or a stock noise image that reads as static. A tiny repeating PNG of grey grain is acceptable as a substitute for the page tile only.

## Color

Two axes, chosen by the visitor, four combinations. Layout, type, and composition stay put. Only the tokens change.

`data-tone` is `light` or `dark`. `data-temper` is `masculine` or `feminine`. The stored value is a single string: `light-masculine`, `light-feminine`, `dark-masculine`, or `dark-feminine`.

### How to read the axes

This is a reading of Shear's own range, so the names can be retuned. It is not a claim about gender, and it is not a stereotype kit.

- **Masculine** means the heavier earth side of these pictures: oxblood, olive, ochre, warm black, khaki. Marks are a little thicker (`--bar-w: 5.6`, `--frame-w: 8.5`, `--rule-w: 7.5`).
- **Feminine** means the softer, warmer, occasionally louder side: magenta, blush, pale grounds, the orange-red dabs, with sage kept in the mix so the page does not leave his palette. Marks are a little thinner (`--bar-w: 4.2`, `--frame-w: 6.5`, `--rule-w: 5.2`).

The photos were taken in warm room light, so the screen values are those hues lifted enough to hold type. On a dark ground, oxblood and magenta are lifted again; the photographed darks would disappear. The hue stays. The value changes. If a token and a photograph disagree about the hue, trust the photograph and correct the token. If they disagree about a value used for text, trust the token.

### Default

When nothing is stored, use `light-masculine`. Of the eleven photographs, most sit on a light earth ground. Magenta and the grey field are single pictures. His black is usually a mark on a light ground, so a dark page is a real choice and not the unchosen state.

### Tokens

Text colors are `--ink` and `--ink-soft`. `--mark` draws bars, frames, and dots. `--loud` is the one loud divider and the loud note inside a picture. `--paint-*` colors are for studies only. Do not set body type in a `--paint-*` color.

Measured WCAG contrast of ink, ink-soft, and loud against the ground. Body pairs are all above 7:1 except light-feminine `--loud`, which is 5.99:1 and is still body-safe. Use `--loud` as a mark first.

**light + masculine** (default)

| Token | Value | Role |
| --- | --- | --- |
| `--ground` | `#E4DCC2` | Page field, lifted khaki |
| `--wash-a` | `#D8C796` | Ochre stain |
| `--wash-b` | `#D4D2B2` | Sage stain |
| `--wash-c` | `#E8D4B6` | Warm stain |
| `--ink` | `#2A2418` | Text. 11.2:1 on the ground |
| `--ink-soft` | `#41472C` | Secondary text. 7.1:1 |
| `--mark` | `#2A2418` | Bars, frames, dots |
| `--loud` | `#6E281C` | Oxblood. 7.7:1 |
| `--select-bg` / `--select-ink` | `#6E281C` / `#F6F1E4` | Selection. 9.4:1 |
| `--paint-ground` | `#C6A24A` | Ochre field inside a study |
| `--paint-band` | `#6A6E34` | Olive |
| `--paint-pale` | `#E9E2C8` | Pale scumble |
| `--paint-incident` | `#6E281C` | Oxblood incident |
| `--paint-muted` | `#8A8674` | Warm grey field |
| `--paint-halo` | `#F4F0E4` | Halo |
| `--paint-loud` | `#6E281C` | Near-solid field |
| `--paint-quiet` | `#C8B8A4` | The small square |
| `--paint-rust` | `#C45C22` | Rust dab |
| `--paint-gesture` | `#F3EEE0` | Open field under loose strokes |
| `--paint-deep` | `#4E1C16` | Darker scumble on a loud field |

**light + feminine**

| Token | Value | Contrast on ground |
| --- | --- | --- |
| `--ground` | `#F7EEEA` | |
| `--wash-a` | `#F0C9C6` | |
| `--wash-b` | `#EAD9CA` | |
| `--wash-c` | `#F8E0DA` | |
| `--ink` | `#3A242C` | 12.5:1 |
| `--ink-soft` | `#5C3C48` | 8.4:1 |
| `--mark` | `#3A242C` | |
| `--loud` | `#9E3452` | 6.0:1 |
| `--select-bg` / `--select-ink` | `#9E3452` / `#FFF8F6` | 6.5:1 |
| `--paint-ground` | `#E7C8C2` | |
| `--paint-band` | `#6E7A4C` | sage, kept on purpose |
| `--paint-pale` | `#FBF6F2` | |
| `--paint-incident` | `#9E3452` | |
| `--paint-muted` | `#C9A9A4` | |
| `--paint-halo` | `#FBF7F4` | |
| `--paint-loud` | `#C24B68` | |
| `--paint-quiet` | `#E6D9D4` | |
| `--paint-rust` | `#D15A38` | |
| `--paint-gesture` | `#FBF6F3` | |
| `--paint-deep` | `#7A2840` | |

**dark + masculine**

| Token | Value | Contrast on ground |
| --- | --- | --- |
| `--ground` | `#2A241C` | Warm black, his bar-black as a field |
| `--wash-a` | `#3C3228` | |
| `--wash-b` | `#33382A` | |
| `--wash-c` | `#3A2C24` | |
| `--ink` | `#E8E0CC` | 11.7:1 |
| `--ink-soft` | `#CDB98A` | 8.0:1 |
| `--mark` | `#E8E0CC` | |
| `--loud` | `#D48980` | 5.6:1, oxblood lifted |
| `--select-bg` / `--select-ink` | `#E8E0CC` / `#2A241C` | 11.7:1 |
| `--paint-ground` | `#3A3228` | |
| `--paint-band` | `#8A9358` | |
| `--paint-pale` | `#E4D8BC` | |
| `--paint-incident` | `#D48980` | |
| `--paint-muted` | `#454038` | |
| `--paint-halo` | `#EFE6D4` | |
| `--paint-loud` | `#7A3830` | |
| `--paint-quiet` | `#D4C4B4` | |
| `--paint-rust` | `#E09868` | |
| `--paint-gesture` | `#3A342C` | |
| `--paint-deep` | `#241C16` | |

**dark + feminine**

| Token | Value | Contrast on ground |
| --- | --- | --- |
| `--ground` | `#3A2230` | Plum black |
| `--wash-a` | `#5A3040` | |
| `--wash-b` | `#4A3048` | |
| `--wash-c` | `#452838` | |
| `--ink` | `#F4E6E0` | 11.9:1 |
| `--ink-soft` | `#E4C8C4` | 9.2:1 |
| `--mark` | `#F4E6E0` | |
| `--loud` | `#E7A0B4` | 7.0:1, magenta lifted |
| `--select-bg` / `--select-ink` | `#F4E6E0` / `#3A2230` | 11.9:1 |
| `--paint-ground` | `#4A3038` | |
| `--paint-band` | `#9AA56E` | |
| `--paint-pale` | `#F3E0DA` | |
| `--paint-incident` | `#E7A0B4` | |
| `--paint-muted` | `#4A3840` | |
| `--paint-halo` | `#F6E8E4` | |
| `--paint-loud` | `#A84868` | |
| `--paint-quiet` | `#E7D8D4` | |
| `--paint-rust` | `#E8A090` | |
| `--paint-gesture` | `#402830` | |
| `--paint-deep` | `#5C2438` | |

`--paint-band` on the light-masculine ground is about 3.9:1. That is a painting color and a marginal stroke, not text.

## The preference control

A small cluster of words, built from the same bars as the rest of the page. No box, no fill, no icon set. It sits with the nav, left-aligned, and wraps under it on a narrow viewport. It does not get pushed to the far corner.

Two native radio groups:

- Legend "Light or dark", visually hidden. Options `light`, `dark`.
- Legend "Masculine or feminine", visually hidden. Options `masculine`, `feminine`.

Each option is a `<label>` with a 44px hit area. A faint ghost of the bar is always there (opacity about `0.16`) so the control reads as marks. The selected bar is painted. Focus paints the bar too.

Persist the choice in `localStorage` under `shear-palette`. Read it in a script in `<head>`, before first paint, and set `data-tone` and `data-temper` on `<html>`. If storage throws, keep the default. Changing the control writes storage and updates the attributes. Do not crossfade the colors. The switch is instant.

A query `?palette=dark-feminine` (one of the four strings) may open that combination for a look. It does not write storage. The control is what persists.

## Marks are the interface

Every chrome element is one of these marks. Stamp a new path each time. Do not reuse one `<symbol>` for every bar on the page.

`stroke-linecap` is `butt`. `stroke-linejoin` is `bevel`. No round caps.

### Bar

A short, slightly bowed stroke. Used under the current nav word, under a hovered or focused link, and as the selected state of the preference control.

```svg
<svg class="bar" viewBox="0 0 70 14" width="52" height="11" aria-hidden="true">
  <path class="dry" d="M3 9 C 18 11, 36 6, 58 9"/>
  <path class="paint" pathLength="100" d="M1 6 C 16 3.5, 38 10, 64 5.5"/>
</svg>
```

The dry path is a second, lighter drag (opacity `0.45`), hidden until the bar is painted. Stroke width is `--bar-w` in viewBox units. Display height is about `11px`. The bar is shorter than the word and not centered under it like an underline. It starts at the left of the word and stops early.

### Dot

A bullet. A lumpy blob, not a circle. About `0.7rem`. Fill `--mark`. Static: bullets are already painted. Vary the path per item.

```svg
<svg class="dot" viewBox="0 0 14 14" aria-hidden="true">
  <path d="M7 1.5C9.7 1.1 12.2 3.3 12.3 6.2C12.4 9.4 10 12.2 7.1 12.3C4 12.4 1.5 10 1.7 6.6C1.9 3.5 4.4 1.9 7 1.5Z"/>
</svg>
```

### Frame

The project frame, from the broken olive rectangle. Four quadratic sides inside the study, not a CSS border and not a mat around a card. Corners miss each other. One side is fainter. On a loud near-solid field (`oneSquare`), the stroke uses `--paint-quiet` so it stays visible; otherwise it uses `--mark`.

Build each side from corner to corner, shorten both ends by `36` to `78` viewBox units, and bow the middle by up to `16` units perpendicular to the side. Stroke width is `--frame-w`.

### Divider

One loud bar, about `11rem` wide and `7px` tall, path bowed, with a drier second stroke at opacity `0.42`. It does not span the column. The footer bar is shorter and uses `--mark`.

```svg
<svg class="rule" viewBox="0 0 180 18" width="176" height="18" aria-hidden="true">
  <path d="M6 12 C 40 14, 96 8, 158 12"/>
  <path d="M2 8 C 34 5, 92 13, 172 7"/>
</svg>
```

### Gesture

Three to five thick strokes, clustered, with an empty side of the field. Stroke width `8`–`18` in viewBox units. Colors cycle `--paint-band`, `--mark`, and `--paint-rust` only. Butt caps. Some strokes at opacity `0.7`–`1` so the ground shows through. Page-level accent: at most one cluster, `aria-hidden`, out of the column.

### Stem

A short vertical stroke hanging off a bar, ending in a blob. Allowed inside a study (`barDots`), at most once on a whole page. It is not a button, not a note icon, and not a list marker.

### Button and link

A button or a text link is the word plus a bar. No fill, no border, no radius. Padding makes a 44px target. The bar paints on hover, focus, and press. Disabled: `--ink-soft`, no bar, `aria-disabled="true"`.

### Where the marks go

| Need | Mark |
| --- | --- |
| Current page in the nav | Bar, already painted |
| Other nav words | Bar paints on hover, focus, or tap |
| Preference choice | Ghost bar; selected bar painted |
| Divider | Loud bar, static |
| Project list | Dot, then title and year. Bar paints on the link |
| Project boundary | Broken frame inside the study |
| Notes list | Dots, static |
| Footer | Shorter mark-colored bar, then the name |
| Empty field | One gesture cluster, or nothing |

## Paint-on

The page is still until a pointer or a finger asks for a mark. Then the mark is brushed on in the direction of its path, like a stroke being pulled. Nothing else moves.

Implementation: interactive paths set `pathLength="100"`, `stroke-dasharray: 100`, `stroke-dashoffset: 100`. Hover, `:focus-visible`, `:active`, and a touch class `.is-on` set `stroke-dashoffset` to `0`. Transition `stroke-dashoffset 0.48s linear`. Linear, not a spring: a brush travels at a steady speed. Frame sides delay by `0s`, `0.07s`, `0.14s`, `0.21s` so the stroke travels around. Total time stays under `0.8s`.

On `pointerdown` where `pointerType` is not `mouse`, add `.is-on` to the link, button, or label. Remove it about `680ms` later, on `pointerup`. Mouse hover is CSS only. Set `touch-action: manipulation` on those targets.

`@media (prefers-reduced-motion: reduce)` sets `transition: none`. The mark still appears, instantly, in its finished state. Do not remove the mark.

Do not animate grain, displacement, color, or scroll position. The palette switch does not transition.

## Typography

One face for everything: **Courier Prime**, regular weight only (400). It is a Courier cut for reading on a screen, flat, without a designed personality beyond the machine. SIL Open Font License 1.1. Copyright 2015 The Courier Prime Project Authors. Self-host the Latin woff2. The sample inlines it so the file renders with no network. Do not request a font from a third-party CDN at runtime.

Fallback stack: `"Courier Prime", "Courier New", Courier, monospace`.

If a page needs a wider character set than the Latin subset, **Noto Sans Mono** (OFL) is the only alternate, and it replaces Courier Prime for the whole page. Do not mix them. Do not use a distressed typewriter face.

```css
font-family: "Courier Prime", "Courier New", Courier, monospace;
font-weight: 400;
font-variant-ligatures: none;
```

| Role | Size | Line height |
| --- | --- | --- |
| Name | `1.375rem` | inherit `1.65` |
| Body, headings, notes | `1.125rem` | `1.65` |
| Captions, years, preference labels | `1rem` | `1.65` |

Nothing that a person must read goes below `1rem`. Headings are the same weight as body. The name is only slightly larger. Do not add letter-spacing. Do not set the name in capitals.

Voice of the words: short and factual. "Ledger" and "2024", not a slogan. The sample titles are placeholders.

## Project abstractions

No photographs. Each project gets one small study, generated from a seed so it is stable and distinct, colored by the active tokens so it changes with the preference.

ViewBox `0 0 300 220`, displayed at `16rem`. The picture is a wobbly field path, then a few incidents, then the frame in a separate group. Colors are CSS variables (`fill` via classes such as `.fill-ground`), so a palette change does not rebuild the geometry.

```js
function mulberry32(seed) {
  var a = seed >>> 0;
  return function () {
    a |= 0;
    a = (a + 0x6D2B79F5) | 0;
    var t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
function hash(str) {
  var h = 2166136261;
  for (var i = 0; i < str.length; i++) {
    h ^= str.charCodeAt(i);
    h = Math.imul(h, 16777619);
  }
  return h >>> 0;
}
```

Pass `kind` when you know which structure you want. If you omit it, use `hash(seed) % kinds.length`. Give the frame its own stream, `hash(seed + ":frame")`, so retuning the picture does not scramble the frame.

Kinds, all implemented in the sample:

| Kind | What it is | Avoid |
| --- | --- | --- |
| `bandsHorizontal` | Ochre (or palette ground) field, one short band at the top, one short band along the bottom, a pale smear that is not a third stripe | A green/white/red tricolor. Full-width equal bands |
| `bandsVertical` | The same idea turned sideways, bands stopping before the edge | Pairing it on the same page with the horizontal kind as a matched set |
| `halo` | Muted field, a wide pale patch, a flatter lump set off to one side of the patch | A circle inside a circle. A face |
| `oneSquare` | Near-solid `--paint-loud` field, one small crooked quad in the upper area, a darker scumble toward the bottom | A centered badge. A second incident |
| `gestures` | `--paint-gesture` field, five strokes clustered to the left, the right side empty | A pattern. Strokes that fill the rectangle |
| `barDots` | A ground, one thick bar that does not span the width, two blobs, optional single stem | A row of identical dots. More than one stem |
| `bandCut` | A field, a pale band, a 5–7 sided opening, one thin line across it | The Leo hexagon. Thin lines used as page chrome |

Thin lines (`stroke-width` about `1.7`) exist only inside `bandCut`. Everywhere else, marks are blunt.

The study SVG is `aria-hidden` when the title sits next to it in the link. If a study is ever shown alone, give it `role="img"` and a short name.

The sample's four studies, so they stay distinct: `ledger` / `bandsHorizontal`, `field` / `halo`, `window` / `oneSquare`, `letter` / `gestures`.

## Accessibility

- Body text is `--ink` or `--ink-soft` on `--ground`. The ratios are in the token tables. Do not put those words on a `--paint-*` field.
- The painted bar or the painted frame is the focus indicator. It uses `--mark` (or `--paint-quiet` on a loud field), and it is several pixels thick. Remove the browser outline only on those controls, and only because the mark replaces it.
- In `forced-colors`, drop the filters and draw a `2px` `CanvasText` outline on `:focus-visible`.
- `prefers-reduced-motion`: no transition. The mark appears in its finished state.
- The preference control is two radio groups with real legends (visually hidden) and 44px targets. Arrow keys move inside a group because the inputs are native.
- Color is not the only selected state. The selected word has a painted bar; the unselected word has only the ghost.
- `touch-action: manipulation` on links, buttons, and choice labels.
- Decorative marks (bars, dots, frames, rules, the margin stroke, the gesture) are `aria-hidden`.
- Provide a skip link. On focus it becomes visible and its bar paints.
- `color-scheme` follows the tone, so form controls and scrollbars match the ground.
- Selection uses `--select-bg` and `--select-ink`.

## Review

A page is in this language when all of these are true:

- There is a large area with almost nothing in it.
- The ground is uneven and grainy, and so is every study.
- Edges are dragged, not ruled. No perfect circle, no perfect rectangle, no hairline.
- Marks are thick, blunt, and not identical to each other.
- The type is Courier Prime (or the one approved alternate), one weight, at `1rem` or larger.
- There are no photographs.
- The four palettes swap by tokens only. The layout does not jump.
- Hover and tap brush a mark on. Reduced motion shows that mark without the animation. Touch works.
- Focus is a mark you can see, at a comfortable contrast, and a keyboard can reach the nav, the radios, and the studies.
- Body text still clears 4.5:1 on the ground in all four combinations, with the grain at the opacities above.
- The choice is stored and restored. With an empty store, the page is light and masculine.
- Each study is small, different from the others, and not a copy of a reference photo.
- There is at most one gesture cluster and at most one loud divider.
- Nothing on the page is a card grid, a pill, a shadow, or a display headline.
