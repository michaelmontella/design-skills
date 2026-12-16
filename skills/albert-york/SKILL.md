---
name: albert-york
description: Use when designing or building a web page in Albert York's visual language. The page is a painting with no frame: a live sky over one of four painted subjects (landscape, cow, wagon, dogs), chalky muted color, thin scumbled oil, and small gallery-label type. Covers layout, color, type, spacing, components, and motion.
---

# Albert York

Albert York painted small pictures in thin, dry oil. A picture is one ordinary thing looked at straight on: a field, a cow, a wagon, two dogs. The paint is worked. Strokes stay visible. Under-color shows through. Nothing performs, and the page has no frame around it.

The photographs in `references/` are the models. The pictures actually placed on the page are the painted rasters in `assets/`. Each subject is a pre-cut figure (`landscape.webp`, `cow.webp`, `wagon.webp`, `dogs.webp`) layered on its own painted ground (`*-ground.webp`). They were generated from those references. Do not invent a new animal or a new object, and do not redraw a subject as vectors or flat shapes. The sample at `examples/demo.html` is the working version of this skill.

## Do

- Fill the viewport with the painting. A live sky above, the painted field and subject below. No border, no wood frame, no worn edge on the screen.
- Use the raster for the subject. The paint is thin scumbled oil: warm underpainting, dragged strokes, soft broken edges. Place it over the live sky with the sky of the file masked out.
- Keep color chalky and grayed. White is cream. Black is green-black. Red is brick. Blue is gray-blue. Green is olive or yellow-green. Ochre stays earth.
- Set small, plain type in the field, with a lot of field around it.
- Let weather move slowly. The painted subject stays still.

## Don't

- Do not draw a wooden frame, a rusty margin, or any picture-moulding. The wood in the source photographs is the physical panel. Crop it off. Do not paint it back.
- Do not draw animals, wagons, or sheds as vectors, icons, polygons, stick figures, or flat fills. A subject for this skill is a painted raster.
- Do not use saturated color, cards, heroes, or a busy interface.
- Do not animate drawing, scrolling strokes, or parallax.
- Do not use Shantell Sans, Archivo Black, Source Sans 3, a monospace or typewriter face, or any brush, crayon, script, or handwriting face.
- Do not borrow another artist skill's palette, trees, or motion.

## The page

The painting is the page. It scrolls. The sky band stays the height of the horizon; extra writing only lengthens the field.

The horizon follows the subject, because each reference is composed differently:

| Subject | Horizon on a wide screen | What the first view is |
| --- | --- | --- |
| landscape | about 64vh, clamped 140–640px | Sky occupies most of the picture. Sheds and bushes sit on the horizon. The field is the lower band. |
| cow | about 22vh | A pale sky band. The cow stands large in the field. |
| wagon | about 20vh | A thin sky. The wagon sits in the field. |
| dogs | about 50vh | Sky and ochre ground split the picture. The dogs stand against the sky. |

Under 720px, use about 92% of that fraction, and keep the horizon at least 150px. Nav and the controls sit in the sky, in the sky's ink. The label, the list, and the footer sit in the field, in a left column about 32rem wide, inset about 8vw (1rem on a phone). They start below the subject, with field between the feet and the words.

## Surface

The sky is painted in a canvas: a flat sky color, then short horizontal strokes in neighboring tones. The subject is not drawn there. The painted ground is drawn on top of the sky, and the pre-cut figure is drawn on top of the ground. Both already carry their alpha. Nothing is color-keyed at runtime. Rebuild when the subject, the light, or the size changes.

The raster's horizon sits on the page horizon. Scale it to the width of the viewport, then shrink only enough that the animal, the wagon, or the sheds stay fully inside the first screen, including on a phone. On a narrow screen the horizon is at least as tall as the controls, so the words in the sky do not cover the subject. Below the picture, continue the field in the field color with a few horizontal strokes, so the writing has ground under it.

The figure's alpha comes from an offline segmentation (ISNet), grown by about a pixel so the fur stays, then feathered one to two pixels. The edge is the painted edge. There is no halo, no stair-step, and no smeared rim. The ground is a separate plate: the field, with the sky already clear and a short soft meeting along the land. Where the alpha is open, the live sky shows through, including around the dogs, who stand up into the sky. The field of the picture is extended to the edges of the viewport, so the panel never shows a rectangular border.

Clouds are a second canvas of pale horizontal strokes, only in the sky above the subject, translated about 36px back and forth over 140 seconds. Rain is about 40 short streaks. Snow is about 24 small flakes. Both are already scattered, so a still frame still shows the weather.

## A new subject painting

Paint it from the reference for that subject, in York's manner: thin scumbled oil, a warm underpainting, strokes that stay visible, soft broken edges, chalky color. One ordinary thing, looked at straight on.

Then:

1. Crop off the panel. The brown wood and any white margin around the photograph are not part of the picture.
2. Run a segmentation model offline (ISNet or the same kind of matte) on the animal, the wagon, or the sheds. Grow the mask about a pixel, then feather it one to two pixels. Keep the painted color. Do not color-key the edge and do not smear pixels outward to build it.
3. Save two WebPs about 1600px wide, in `assets/`: the figure, and the painted ground with the sky already clear. Record in `references/NOTES.md` that they were generated from the reference.
4. Embed both files in the sample so the page does not fetch them. Draw the ground, then the figure. Line the ground's horizon up with the live sky, and grade both with the light controls below.

## The four subjects

The visitor picks one. Time of day, season, and weather recolor the live sky and grade the painted layer. They do not change which picture it is.

**Landscape.** `assets/landscape.webp`, from `low-horizon-sheds-and-field.jpg`. No animal. Sheds and dark bushes along a low horizon, a broad green field below. The painted sky is masked out so the live sky occupies the top of the page.

**Cow.** `assets/cow.webp`, from `brown-cow-olive-field.jpg`. A brown-and-white cow in profile in an olive field, large, with a soft shadow on the grass. Distant bushes sit on the horizon.

**Wagon.** `assets/wagon.webp`, from `wheelbarrow-raw-wood-edges.jpg`. A wooden wagon in a green field, one spoked wheel, distant trees on the horizon. The control still says Wagon.

**Dogs.** `assets/dogs.webp`, from `two-dogs-ochre-ground.jpg`. A white dog in front of a brown dog, both in profile on ochre ground. Their bodies stand up into the live sky. The ground stays ochre when the other pictures are green.

Alt text, on a visually hidden image:

- Landscape: "A low horizon, with sheds and dark bushes along a green field."
- Cow: "A brown and white cow standing in profile in a field."
- Wagon: "A wooden wagon standing in a green field."
- Dogs: "A white dog and a brown dog standing in profile."

There is no free-text description and no generator for other kinds.

## Light, season, and weather

Three controls, always, applied on top of the chosen subject. The live sky uses the OKLCH values below. The painted layer is graded gently on top of that, so the oil still reads as oil.

Grading is a canvas filter plus a thin veil, and a little snow dust on the field when the season is winter or the weather is snow:

- Dawn: slight sepia, a warm veil.
- Afternoon: a little warmth.
- Dusk: darker, warmer, a low red-brown veil.
- Night: darker and bluer, a deep blue veil.
- Spring and summer: a small shift toward green.
- Autumn: a little more sepia and ochre.
- Winter: paler, less chroma.
- Cloudy: lower saturation, a gray veil.
- Rainy: cooler, hazier, a blue-gray veil.
- Snow: paler still, and scattered cream specks on the field and the subject, not a white sheet.

Keep each of these small. Stacked, they should still look like the same painting.

| Time | Sky L / C / hue | Field L | Shadow x | Shade | Warm |
| --- | --- | --- | --- | --- | --- |
| dawn | 0.78 / 0.024 / 32 | 0.62 | -26 | 0.08 | 0.18 |
| morning | 0.86 / 0.022 / 205 | 0.66 | -14 | 0.02 | 0.02 |
| noon | 0.90 / 0.016 / 198 | 0.70 | 2 | 0 | 0.03 |
| afternoon | 0.82 / 0.028 / 58 | 0.63 | 22 | 0.06 | 0.16 |
| dusk | 0.50 / 0.028 / 28 | 0.38 | 28 | 0.20 | 0.10 |
| night | 0.36 / 0.014 / 210 | 0.30 | 8 | 0.32 | -0.05 |

Season shifts field hue and chroma, and nudges the sky hue. Spring 118 / 0.078, summer 112 / 0.092, autumn 86 / 0.07, winter 104 / 0.038. Sky hue shifts: spring -8, summer 0, autumn +20, winter +8.

Weather: sunny lifts the sky a little and keeps a clear shadow. Cloudy grays the sky and shortens the shadow. Rainy lowers and cools everything. Snowy chalks the field and the subject and cuts the chroma. Snow at dusk or night only lifts the field a little.

Convert with OKLCH. If a channel leaves 0–1, lower the chroma and try again. Sky chroma stays under about 0.034. Field chroma stays under about 0.10.

Ink is `#241f16` on a light ground and `#f3efe4` on a dark one. Dusk and night prefer the light ink. If the pair is under 4.6:1, step the field lighter by day or darker at dusk and night until it clears. The sky's ink is chosen the same way against the top of the sky. Do not fade secondary words; size and italic carry the hierarchy.

A summer morning in sun is a pale gray sky and the painting close to its own color. An autumn afternoon is warmer and duller. A winter snow is chalk and a few specks, not a white sheet. The dogs' ground stays ochre through those shifts. Night is the same picture, darker and bluer, with the light ink still readable on the field.

## The control

Words in the sky, 14px, no fill, no pill, no icon. The chosen word is underlined. The others stay the same color.

- Subject: Landscape, Cow, Wagon, Dogs
- Time of day: Dawn, Morning, Noon, Afternoon, Dusk, Night
- Time of year: Spring, Summer, Autumn, Winter
- Weather: Sunny, Cloudy, Rainy, Snowy

Each row is a `radiogroup`. Arrow keys move inside it. One tab stop per group. On a narrow screen the block drops under the nav and aligns left.

The choice repaints at once. A polite live region announces it after the first paint. The sample writes `subject`, `time`, `season`, and `weather` on the hash so a state can be opened again. That hash is sample-only.

## Type

Libre Baskerville, regular and italic, SIL Open Font License 1.1 (Pablo Impallari and Rodrigo Fuenzalida, 2012; reserved name Libre Baskerville). A plain transitional serif, the size of a museum label. Roman for notes, italic for the title of a work. The license is in `examples/fonts/OFL-LibreBaskerville.txt`. Embed the latin woff2. Do not request a font from the network.

Fallback, only if the face fails: Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif.

Nothing is larger than 18px.

| Role | Size | Style |
| --- | --- | --- |
| Name, section label | 13px | roman, uppercase, tracking about 0.16em |
| Nav, control, year, footer | 14px | roman |
| Body | 17px | roman, line-height 1.6 |
| Title of a work | 18px | italic |

The name is smaller than the body. Links are the text color, always underlined, offset about 0.18em. They do not turn blue.

## Motion

- Clouds drift, about 36px, 140 seconds, alternate.
- Rain and snow fall slowly, as above.
- The painted subject does not move. Do not hang a separate shape on it.
- People are not a subject here. Sheds and the wagon stay still.
- `prefers-reduced-motion: reduce` turns every animation off. Rain and snow remain as still marks.

Use `transform` only. Do not animate the filter or the layout.

## Components

**Nav.** Work, About, Notes, in the sky. Current page underlined. No bar, no menu icon.

**Home.** The chosen subject, then the name, one or two short sentences, and the list of work. The four project titles in the sample are placeholders.

**Work list.** Italic title, roman year, one sentence. No card, no thumbnail.

**Project page.** The same painting and the same controls. One of the four subjects, named for that page. The title is the italic label. A "Work" link returns.

**Buttons.** The controls are the buttons. Any other action is text with an underline, at least 32px tall, no fill.

**Footer.** The name, 14px, with field above it. No dark band.

## Accessibility

- Body text is 17px. Nothing that must be read is under 13px. Ink on field and ink on sky clear 4.5:1. The mix aims at 4.6:1.
- The picture has alt text from the list above. The canvases and the weather are hidden from assistive tech.
- The controls are radio groups, usable from the keyboard, with a 2px outline in the current ink, offset 3px.
- A skip link is the first control. It sits off-screen until focused.
- Theme changes are announced once, not on the first load.
- Reduced motion freezes the clouds, the rain, and the snow.
- In `forced-colors`, hide the canvases and the precipitation and let the type use system colors.

## Review

- Is the painting full-bleed, with no frame and no rusty margin?
- Is the subject the raster for that choice, with the live sky showing through a soft edge, and the animal or the wagon fully on the screen?
- Does dusk read warm and low, night darker and bluer, snow paler with a little dust, and a sunny morning still like the painting?
- Is the label still readable on the field?
- Is the type small and serif, and is motion slow or still?
- With reduced motion, is everything stopped?
