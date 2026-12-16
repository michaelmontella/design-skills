---
name: bob-thompson
description: >
  Draws and lays out a web page in Bob Thompson's visual
  language: crayon and oil-pastel cutouts clustered on white paper, and one
  mythic scene inside a thick hand-drawn dark border. Saturated complementary
  pairs, simplified nearly faceless figures, and two type modes (scrawled
  hand lettering or tight clean type). Use when building or reviewing any
  page, component, figure, color, type, or motion in this style, including
  a cutout index, a framed project scene, or a scene described as up to
  three characters.
---

# Bob Thompson

The page is a sheet of paper with crayon on it. Home and index pages are a cluster of cut-out pieces. A project page is one framed scene. Figures are simplified, mythic, and drawn in SVG. Do not generate raster images, and do not trace the reference photographs.

The worked sample is [examples/demo.html](examples/demo.html). It is one valid cluster and a few valid scenes, not a template to copy figure for figure. The token block below is the source of truth. If the demo disagrees, change the demo.

Read [references/NOTES.md](references/NOTES.md) before drawing. The photographs teach the language. They are not assets to place on the page.

## What this is

Thompson’s pictures, for this site, are wax crayon and oil pastel handled flat:

- Color is put down in saturated blocks that meet at an edge. A red shape sits against a green shape. They are not blended into a third color.
- Bodies are simple masses. A person is a head, a torso, two arms, two legs. An animal is a body, a head, legs, and one or two marks that make the species readable (ears, a beak, spikes, a tail).
- Heads are blank, or they are masks: two dots and a short mouth. Hair, when it exists, is a separate color mass around the head.
- The crayon shows. Stroke direction, paper tooth, and a rough edge are part of the drawing.
- On an index, the pieces are cut out and dropped on white paper. They overlap, they tilt a little, and white paper stays visible between them.
- On a project page, one scene fills a portrait field inside a thick, dark, hand-drawn border. Short handwriting sits in the lower corners.

## Do not

- Do not copy a reference arrangement, pose, or the words written in a corner. The red rider, the yellow mount, the green animal, and the pale figure in the framed photograph are one existing picture. Invent a different cast.
- Do not draw a realistic face, hands, or anatomy. Nudes are the same simplified body as any other person, in the `flesh` color. No genitals, no nipples, no detailed joints.
- Do not use gradients, drop shadows, blur, glass, or a card with a soft corner. Depth is overlap.
- Do not put the pictures in a grid, a column of boxes, or a centered icon with even margin on every side.
- Do not blend a complementary pair. Red stays red up to the edge of the green.
- Do not animate anything except the cluster assembling on load. No looping motion, no figure that follows the pointer, no drawing that scrubs with scroll, no palette that changes with the clock.
- Do not set type in Shantell Sans, Archivo Black, Source Sans 3, or any monospace or typewriter face.

## Two compositions

Every page is one of these. Do not mix them in one viewport.

### Cutout cluster

Home and any index (the work page, a list of projects).

- The page background is `--paper`.
- Each project becomes one or more cut-out pieces: a figure, a mounted rider, or a small setting scrap.
- A piece is either a silhouette (the figure’s own edge) or a scissor-cut slab of a complement color with the figure on it. Yellow and flesh figures need the slab, because they disappear on white paper. Darker figures can sit directly on the paper and clash with the piece they overlap.
- Edges are scissor-cut: mostly straight runs, then a notch or a clipped corner. A thin paper rim around the piece keeps overlapping colors from melting together.
- Pieces tilt between about −11° and 11°. They overlap. Sizes vary. A beast or a horse is larger than a bird or a child.
- White paper remains. Leave channels between groups. Let a few pieces drift toward the edges. Do not pack the sheet solid, and do not space the pieces like a catalog.
- The project name is a short scrawl on a paper slip, on the main piece of that project only. Other pieces of the same project are still links, with an accessible name, and no second slip.
- On a narrow screen, loosen the pile into two loose columns so each piece stays easy to tap. Keep the overlap and the tilt.

### Framed scene

One project page.

- Paper margin around a single portrait picture.
- The border is part of the picture. It is `--border`, thick (around 28–40px at a 760px-wide drawing), darker than anything inside, and both its outer and inner edges wobble. A warmer brown streak (`#4A2A18`) can ride the inner edge. Run the crayon filter on the border so it is wax, not a CSS box.
- Inside the border the field is full. Sky, water, ground, trees. No large area of bare paper inside the frame.
- Up to three characters, placed in three bands: air (birds, flying angels), action (riders, standing and fighting figures, beasts), ground (reclining, seated, dogs, cats). If two figures want the same band, shift them sideways so they overlap a little. Do not center a single figure like a sticker.
- A rider and a horse in the same scene are drawn as one mounted group: the horse’s color, the rider’s color, the rider seated on the back with arms raised.
- Two short scrawls sit in the lower corners, on the paint, always in the scrawl face. Put each line on a small torn paper patch so the words stay dark-on-light no matter what color the ground is. The left line is the inscription. The right line is the title. Keep both under 18 characters so the two patches do not meet.
- The page heading and the paragraph live on the paper outside the frame, in the active type mode. They are not painted across the figures.

## Crayon

Draw every colored shape as SVG, then run it through a wax filter. The filter does two jobs: a fine turbulence displaces the edge so it is not a clean vector, and a stretched turbulence multiplies a directional grain so the fill looks dragged in one direction.

Use two filters so neighboring shapes do not all drag the same way:

- `wax` — grain stretched horizontally (`baseFrequency` about `0.045 0.65`).
- `waxV` — grain stretched vertically (`baseFrequency` about `0.65 0.045`).

Pick `waxV` when the shape’s color is one of the steep hatch angles (green, blue, cobalt, leaf). Otherwise use `wax`. Displacement scale stays small, around 2.4. Larger than that, and the mass falls apart.

Build a figure as one filled silhouette, smoothed, not as a skeleton of thin strokes. A useful way to keep the edge soft is to list a chunky outline and run it through two passes of corner-cutting (each edge replaced by a 3/4 and 1/4 split) before the fill. Animals that need a species mark (a beak, an ear, spikes, a tail) can add one or two extra shapes in the complement color or in black.

Setting bands are the same treatment on large scissor-edged rectangles: one direction of grain per band, no gradient.

## Color

Every composition is built from complementary pairs placed side by side. Black is an accent, not a member of a pair. White paper is the table the cluster sits on. It is not a paint color inside a frame.

| Token | Hex | Pair |
| --- | --- | --- |
| `--red` | `#E23A22` | `--green` |
| `--green` | `#1E8A34` | `--red` |
| `--yellow` | `#F0C400` | `--blue`, or `--violet` if blue is already the ground |
| `--blue` | `#2A5BD4` | `--yellow` |
| `--violet` | `#6B32C4` | `--yellow` |
| `--orange` | `#F0560C` | `--cobalt` |
| `--cobalt` | `#153A96` | `--orange` |
| `--pink` | `#E84588` | `--leaf` |
| `--leaf` | `#6B9E18` | `--pink` |

Support colors, not pairs:

| Token | Hex | Use |
| --- | --- | --- |
| `--paper` | `#F7F4EE` | Page, inscription patches, the rim of a cutout |
| `--ink` | `#1B120E` | All interface text, focus, eyes that are not on a black head |
| `--black` | `#1B120E` | Accent only: a beast’s spikes, a mane, tree trunks, a mask-head, a bird |
| `--border` | `#26160E` | The frame |
| `--flesh` | `#F3D2A2` | A pale body. Pair it with `--cobalt` or `--green` |
| `--earth` | `#8A4E28` | Shore and tree-scene ground |

### Figure against ground

- The body is one half of a pair. The shape it touches — ground band, wing, hair, slab, or the neighbor — is the other half.
- Wings of an angel are the complement of the body. Hair is the complement, or black if the wings already took the complement.
- A rider and a horse are different hues. Each must clash with the ground or with a slab behind it. A yellow rider on an orange horse over blue water is legal: yellow clashes with the water, orange clashes with a cobalt bird or a cobalt slab.
- If a figure’s color does not clash with the color behind it, paint a scissor slab of the complement behind that figure only. Keep the slab smaller than the setting. Do not repaint the whole scene.
- A black figure clashes with yellow. On any other ground, give it a yellow slab, or let it overlap a yellow piece.
- One scene: one dominant pair, plus at most one accent pair. The setting may add its own bands (see below). Do not introduce a hue that nothing clashes with.
- Analogous colors do not clash. Red/orange/pink are one family. Blue/cobalt are one family. Green/leaf are one family. Do not use two of the same family as a pair.

Setting bands:

- `sea` — a yellow strip at the top, blue water, earth shore. A few short paper-colored strokes on the water.
- `trees` — yellow sky, earth ground, green and leaf canopy heavier on one side, black and earth trunks. Not a row of identical trees.
- `field` — blue sky, leaf ground, a darker green band along the bottom, a few short black grass marks.
- `none` — split the field into two scissor shapes, each the complement of one of the characters.

Text does not use these pairs for contrast. See Accessibility. The pairs are paint. They are allowed to be close in lightness.

## Figures and the scene generator

A project stores one scene. The same scene becomes the framed picture and the cutouts.

```json
{
  "id": "shore",
  "title": "Out from shore",
  "inscription": "for the shore",
  "setting": "sea",
  "characters": [
    { "type": "rider", "color": "yellow", "pose": "fighting" },
    { "type": "horse", "color": "orange", "pose": "rearing" },
    { "type": "bird", "color": "cobalt", "pose": "overhead" }
  ]
}
```

Fields:

- `characters` — 1 to 3. Drop extras.
- `type` — `man`, `woman`, `child`, `angel`, `rider`, `horse`, `dog`, `cat`, `bird`, `beast`. Treat `dragon` and `winged` as `beast` and `angel`. There is no nude type: a pale body is `man`, `woman`, or `child` with `color: "flesh"`.
- `color` — a token name from the table. If a line of description has no color, assign the next pair in order (`red`, `yellow`, `orange`, `pink`) so neighbors can clash.
- `pose` — `standing`, `walking`, `seated`, `reclining`, `flying`, `rearing`, `lunging`, `fighting`, `overhead`. Defaults: bird `overhead`, angel `flying`, beast `lunging`, rider `fighting`, horse `rearing` when a rider is present else `standing`, cat `seated`, everyone else `standing`.
- `setting` — `sea`, `trees`, `field`, or `none`.
- `title` — the page heading and the right-hand scrawl.
- `inscription` — the left-hand scrawl. Short, lowercase, not a sentence.

Generator rules:

1. Paint the setting across the inner field.
2. Place each character in the band its pose names. A rider plus a horse collapse into one mounted group in the action band. A horse with no rider is its own figure.
3. Scale roughly: beasts, horses, and mounts largest; angels and adults next; dogs, cats, and birds smaller; children smallest, with a larger head.
4. Test each figure against the ground color of its band. If they do not clash, add a complement slab behind that figure.
5. Draw the border on top of the field so the inner edge crops the paint.
6. Add the two corner scrawls on paper patches.
7. For the cluster, emit one cutout per character. A rider and a horse are one mounted cutout, not two. If `setting` is not `none`, also emit one setting scrap: the bands only, no extra characters, with a thin ink edge rather than the project-page border.
8. The accessible name of the picture is a sentence built from the config: “A yellow rider fighting, an orange horse rearing, and a cobalt bird overhead, by the sea.”

The sample’s generator lives in [examples/demo.html](examples/demo.html). Follow its structure when you build a page. Change the cast. Do not reuse the sample’s four scenes as the real projects unless the owner has written those scenes.

A line of plain language maps onto the config. Read up to three type words. The color is the color word in the four words before the type. The pose is the pose word in the next few words. “By the sea”, “under the trees”, and “in a field” set `setting`. Example: “a red rider on a yellow horse with a blue bird overhead” is a red rider, a yellow horse, and a blue bird, setting `none` unless the line also names a place.

## Type

Two modes, switched on the root element: `data-type="match"` or `data-type="contrast"`. Both must stay readable. Body copy is at least 1.125rem.

### match

The writing is drawn on the same sheet as the pictures.

- Display, navigation, buttons, and the footer name: **Rock Salt** (OFL, Font Diner / Sideshow). Size it large. It is a scrawl, like the handwriting in the corner of a picture. Do not track it tight.
- Paragraphs and form text: **Kalam** at 400 (OFL, Indian Type Foundry). It is a pencil hand, slower than the scrawl, and it holds a paragraph. Use 700 only for a rare emphasis.
- Titles may tilt about −1.5°. A short crayon underline can sit under the name.

### contrast

The pictures stay wild. The writing gets out of their way.

- Display and body: **Outfit** (OFL, The Outfit Project), weight 600 for headings and 400 for paragraphs. Tracking about −0.045em on headings and −0.014em on body. No tilt.
- Buttons lose the uneven corner and become a tight rectangle. The fill behavior does not change.

### What does not switch

Corner inscriptions, the slips on cutouts, and any writing that is part of a picture stay in Rock Salt in both modes. They are drawn into the crayon, not set as interface type.

Use `match` when the page is short and the writing should feel made with the pictures: the work cluster, a title, a button. Use `contrast` when someone is reading: a project description, a longer note, anything past a few lines. The owner can set the mode per page. The sample exposes both.

Fonts in a shipped page are inlined (or otherwise self-hosted) woff2 files. The sample inlines latin subsets. Keep the OFL copyright notices with the files. See [examples/OFL.txt](examples/OFL.txt).

## Motion

The cluster assembles. On load, the cutouts drop in one by one and settle, like scraps of paper landing.

- Each piece starts above its resting place, invisible, tilted a few degrees past its final angle.
- It falls, overshoots by a few pixels, and lies flat at its final rotation. Duration about 760ms. Ease `cubic-bezier(.16, .82, .28, 1)`. No bounce loop.
- Stagger the pieces by about 115ms so they arrive one at a time.
- When the last piece has settled, leave them still. Do not replay the drop on every visit to the page.
- A newly generated sketch may drop its own pieces in. The rest of the cluster stays put.
- Hover and focus do not move a piece.

Reduced motion: if `prefers-reduced-motion: reduce`, or the page is opened with the motion turned off, show the settled cluster immediately. No drop, no opacity fade. Set this before paint so the pieces do not flash.

The framed scene does not animate.

## Components

Build these on paper, with the tokens above. No second palette for chrome.

**Nav.** The name and a short list of links on the paper, in the display face. No bar, no fill behind the row. The current link is underlined and carries `aria-current="page"`. A crayon dash under the name is enough of a mark.

**Work cluster.** The composition above. Each piece is a link to its project. One paper slip, in Rock Salt, names the project on its main piece.

**Framed project.** A link back to the cluster, the title in the active display face, one short paragraph, the framed SVG, one more paragraph if needed. The picture’s own scrawls stay inside the border.

**Buttons.** A real `button` or a link that looks like one. Paper fill, ink text, a 3px ink edge with a slightly uneven corner in `match` and a tight corner in `contrast`. Hover and the pressed state fill with `--cobalt` and paper text, plus a 4px `--yellow` bar along the bottom so the state is not color alone. `--cobalt` on `--paper` is about 9:1. Do not fill a button with yellow, pink, orange, red, or leaf.

**Links.** Ink, underlined, underline offset so the line clears the descenders. The underline is present in both type modes. A cutout link has no underline; its focus ring is the signal.

**Captions and inscriptions.** Rock Salt, short, on a paper patch when they sit on paint. The slip on a cutout is the caption. The two corner lines are the inscriptions. Do not write a paragraph inside the frame.

**Footer.** The name in the display face, then one or two lines of body text on the paper. No dark band.

**Demo-only panel.** The sample has a box for typing a scene. Mark it `data-demo-only`. Do not ship that box on the site.

## Accessibility

- Interface text is `--ink` on `--paper` (about 16:1). That covers the name, navigation, headings, paragraphs, slips, and footer in both type modes.
- Inscriptions are `--ink` on a `--paper` patch, including when the ground under them is red, green, or earth. Do not put the words straight on those colors. Red and green against either ink or paper miss 4.5:1.
- Buttons in the pressed or hover state are paper text on `--cobalt`.
- Do not set body text across a figure. The paragraph sits on paper beside or below the frame.
- Focus: `outline: 3px solid var(--ink); outline-offset: 3px` on `:focus-visible`. Do not remove it.
- The framed SVG is `role="img"` with a title and an `aria-label` equal to the generated description. Cutout SVGs are `aria-hidden` because the link name carries the meaning. Give each cutout link a distinct name: the project title plus the piece (“Out from shore, the rider”).
- Controls are buttons and links. The type switch is a group of buttons with `aria-pressed`.
- `prefers-reduced-motion` as in Motion. No flashing, no autoplaying cycle.
- Hit targets on the cluster stay large enough to tap after the narrow-screen reflow.
- Color is never the only signal. Links are underlined. The pressed type button has the yellow bar as well as the cobalt fill.

## Building a page

1. Decide the composition. Cluster for an index. Framed scene for a project.
2. Write the scene config from the owner’s description. Stop at three characters.
3. Assign colors from the pairs. Check every figure against the ground it touches. Add a slab where they do not clash.
4. Draw the figures as smoothed masses, run the wax filter, and roughen the cut edges.
5. For a cluster, place the pieces by hand so they overlap and leave paper showing. Wire the load animation and the reduced-motion path.
6. For a project, draw one border, fill the interior, and add the two corner scrawls on paper patches. Set the heading and the paragraphs outside the frame.
7. Set `data-type`. Use `contrast` if the page is mostly reading.
8. Run the checklist at a wide width and at a phone width.

## Checklist

- The index is cutouts on white paper. Pieces overlap, tilt, and show a scissor edge. White paper still shows.
- A project page is one scene inside a thick dark hand-drawn border. The interior is filled. Two short scrawls sit in the lower corners on paper patches.
- Colors are the complementary pairs, side by side, plus black as accent. No blend between a pair.
- Figures are simplified masses. Heads are blank or masks. A pale body has no sexual detail.
- The crayon filter is on the shapes. Edges are rough. Stroke direction changes between neighbors.
- Type is `match` or `contrast`. Body text is readable. Inscriptions stay in Rock Salt. The face is not Shantell Sans, Archivo Black, Source Sans 3, or a monospace.
- The cluster drops in once on load and then stays still. Reduced motion shows the settled pile immediately.
- Nothing else moves.
- The scene config has at most three characters and drives both the frame and the cutouts.
- Text on paper meets 4.5:1. Focus is visible. Cutout links have names. The picture’s accessible name is the scene description.
- The picture is a new one. It is not a trace of the reference photos.
