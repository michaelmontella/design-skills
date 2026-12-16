---
name: claude-monet
description: >-
  Draws and lays out pages in the visual language of Claude Monet's water
  garden at Giverny. The garden is a painted
  picture, not a drawing made in code: a willow curtain, an arched footbridge
  the visitor crosses by scrolling, and lily water. Hour light is a grade on
  that painting. A haze lifts as you approach, and a pointer lens reveals the
  brushwork. Use when building or reviewing any page in this language, and
  when asked for a Monet, Giverny, water-lily, or footbridge treatment.
---

# Claude Monet — the water garden

This is a language for a whole site: home, work, writing, about, and contact. The garden is one painted picture. Code does not draw the willow, the bridge, or the pond. Code covers the viewport with that picture, grades it for the hour, softens it when the visitor is far, and sharpens it as they come close.

Read `references/NOTES.md` and use `references/footbridge-scene.jpg` as the scene. The two older photographs are for judging the motif and the evening color. They do not go on the page.

## The painted scene

`footbridge-scene.jpg` is a 16:9 painting of the garden in bright midday light: hanging willow, a green arched footbridge with a pale rail and balusters, reeds at the banks, and lily water. It is the threshold.

Cover the viewport with it (`object-fit: cover`). Put the focal point on the arch, about halfway across and a little above center (around 50% across, 28% down), so a tall phone crops the sides and still keeps the bridge in frame. Do not letterbox it. Do not draw a second bridge on top of it.

The sample inlines a compressed JPEG of that painting, around 350KB, as base64, with the font. The page makes no network requests.

## Crossing the bridge

Scrolling is a slow push-in, then a pass over the arch.

- At the top of the page the whole garden is in frame, softened (below).
- As the visitor scrolls, the view zooms and pans toward the arch until the bridge is large and high in the frame. The haze lifts, and the painted brushwork is clear.
- The view then pans down off the arch onto the lily water, so the visitor has crossed.

The bridge is only this passage. It is not the navigation. A text navigation — the name, Work, Writing, About, Contact — stays available the whole time.

After the crossing, each section is another place in the same painting, cropped and zoomed, with a little softness:

- Work sits on the bright lily water.
- Writing sits toward the willow.
- About sits toward the reeds on the far bank.
- Contact sits on the lower water.

Keep a calm stretch of water behind the words. The crop may show willow or reeds at the edges of the frame.

`prefers-reduced-motion`: one still view of the painting at the current hour. No zoom, no pan, no lens. The sections are still reachable. The words still sit on the mist veil.

## Haze and the lens

Far from the bridge, the painting is softened with a gentle blur and a light veil in the hour's color. The blur is light enough that the garden is still the painting. It must not turn the picture into mud, and at midday it must not darken it.

As the visitor scrolls toward and across the bridge, that haze goes away and the full brushwork shows.

A fine pointer (mouse or pen, not a touch) opens a soft-edged circle on the garden. Inside it, the painting is crisp and about 1.15 times larger, so the brushstrokes read. Do not draw a ring. Do not run the lens over type, the navigation, or the hour control. Reduced motion turns the lens off.

## Light, by the hour

The painting is midday. Do not repaint it for other hours. Grade it.

Read the visitor's local clock. Interpolate the grade in linear-light RGB between the keyframes, and check again each minute. `?hour=` from 0 through 23, decimals allowed, holds the clock. A small control — earlier, the hour, later, and a return to local time — sits off the bottom of the view until it is focused.

Midday (about 12:00 to 15:00) is the painting as it is: no tint, no darkening, full brightness. The pond stays the bright green of the picture.

Other hours shift hue with a `color` blend (the painting keeps its light and dark) and, at night, a multiply that lowers brightness. A little extra veil, in the hour's color, belongs to the far haze and fades as the visitor approaches.

| Hour | Light | Tint | Tint strength | Brightness |
| --- | --- | --- | --- | --- |
| 5 | Cool pearl | `#8eb4c8` | 0.55 | 1.08 |
| 8 | Morning, still cool | `#c5d6a8` | 0.22 | 1.03 |
| 12–15 | The painting itself | none | 0 | 1 |
| 17:30 | Warm gold | `#e0943a` | 0.50 | 1.02 |
| 19:30 | Rose | `#d07068` | 0.46 | 0.97 |
| 21:30 | Lilac dusk | `#7a68b0` | 0.62 | 0.78 |
| 23 | Deep violet-blue | `#3a3470` | 0.72 | 0.58 |

Before 5:00 and after 23:00, interpolate night toward dawn. Dusk and night change the light only. They do not replace the footbridge garden with an edgeless lily field.

The words use their own pale mist, listed with the type below, so the type stays dark-on-light while the garden around it goes violet.

## Type

Cormorant Garamond, SIL Open Font License, weights 300 and 400 only. No italic, no script, no sans. Inline the files. The license sits beside the sample in `examples/OFL.txt`.

It is a light French old-style, used quietly, the way a museum catalogue uses Garamond.

| Role | Weight | Size | Tracking |
| --- | --- | --- | --- |
| Name | 300 | `clamp(2.2rem, 4.2vw, 3.15rem)` | almost none |
| Section | 300 | `clamp(2.05rem, 4.2vw, 3.05rem)` | almost none |
| Entry | 400 | `1.65rem` | almost none |
| Body | 400 | `1.2rem`, line-height 1.6, measure about 34rem | none |
| Labels and navigation | 400 | about `0.8rem` | `0.22em` to `0.24em`, small caps |

Labels are written in lowercase and set as small caps. The name is not small caps.

## Where the words sit

No cards. No border, no border-radius, no drop shadow, no solid rectangle, and no straight edge.

The mist is painted on the garden. Directly behind the words is a calm, nearly opaque field of the hour's mist color: a smooth surface, with no noise and no stipple. Around that field, a handful of broad horizontal strokes (about six to twelve) overlap loosely. Each stroke is wide, on the order of 30 to 80 pixels, with tapered ends and soft edges, and the paint fades along its length. The strokes stick out by different amounts, so the silhouette is irregular. The same wash sits behind the threshold name and behind every section, at every hour.

The navigation has no bar and no drips. One soft horizontal stroke runs behind the links, nearly opaque where the words are, and feathers downward into the painting. A second, shorter stroke breaks the lower edge so it does not rule a straight line. If the links wrap, the band grows with them. Do not leave a wrapped link on the bare painting. The links stay legible at every hour, including dusk and night.

Mist and ink, by hour. Body text needs 4.5 to 1. These pairs stay well above that on the opaque part of the wash. Keep the glyphs inside that opaque part. The feather is padding, not a place for letters.

| Hour | Mist | Ink |
| --- | --- | --- |
| 5 | `#e7f1ee` | `#15211c` |
| 8 | `#eef3e4` | `#1a2218` |
| 12–15 | `#f4f6ea` | `#1a2214` |
| 17:30 | `#f7f0e2` | `#1c1610` |
| 19:30 | `#f6ebe6` | `#1c1414` |
| 21:30 | `#e4dcee` | `#16141c` |
| 23 | `#ddd6ea` | `#14121c` |

The navigation is that same soft horizontal stroke. If the links wrap, the stroke follows the taller band. Do not leave a wrapped link on the bare painting.

Focus is a 2 pixel ink outline with a mist outer ring.

## Pages

- **Home.** The painting, the name in a mist pool low enough to leave the bridge clear, and the crossing.
- **Work.** Three pieces of work. One column, on the lily water.
- **Writing.** A few short notes. Do not invent a bibliography.
- **About.** Two or three sentences.
- **Contact.** One way to write. The sample uses `hello@example.com` as a placeholder. Replace it before the page ships.

Anchor links land with the heading clear of the navigation (`scroll-margin-top` about `4.75rem`).

## Another page, or another painting

Commission or paint a new 16:9 scene when a page needs a different view. Same garden, bright midday light, no letters in the picture. Place the bridge so a cover crop focused on the arch still holds the bridge on a phone. Other hours come from the grade, not from a second painting, unless you truly need a different motif.

You may also crop the existing painting, as the sample does for the far bank. Do not generate the garden in code. Do not trace the reference photographs.

## Accessibility and performance

- Ink on the opaque mist meets WCAG AA for body text at every hour.
- Navigation, the contact link, and the hour buttons are at least 44 by 44 pixels.
- The canvas is decorative. A short sentence at the start of the content says that scrolling crosses the footbridge.
- Skip link, then navigation, then the page, then the hour control.
- `:focus-visible` only.
- Reduced motion, as above. `forced-colors` lets the system draw the washes and the focus ring.
- Blur the painting once into cached layers. Scroll only moves and composites them. The lens repaints a small circle.
- Cap the pixel ratio around 1.5.
- No network requests from the page.

## Do

- Start from a painted picture of this garden.
- Keep midday as bright and green as that picture.
- Let scrolling be the walk up to the bridge and across it.
- Let the pointer reveal the brushwork.
- Keep the type light, roman, and widely tracked in the labels.

## Do not

- Do not draw the willow, the bridge, or the pond in code.
- Do not put words in a card, a rounded rectangle, or a bordered box.
- Do not darken the midday painting.
- Do not use the late violet water lilies as the layout. They only inform the evening grade.
- Do not make the bridge the navigation, or a hero that sits still while an ordinary page scrolls away.
- Do not use a thin sans, and do not use an italic script.
- Do not borrow the palette, the type, the motion, or the layout of another skill in this repository.

## Rejected

- A code-drawn procedural scene. The garden is a painting.
- UI cards behind the words, including rounded white boxes.
- The late violet water lilies as the lead.
- The bridge as the navigation.
- The bridge as a hero and nothing more.
- Pure dabs, with no painted picture.
- Pure haze, with the brushwork never returning.
- A thin sans.
- An italic script.
