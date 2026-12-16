---
name: modernist-miro
description: >
  Draws and lays out a web page as a Joan Miró woven textile:
  a cream cloth ground, thick black right-angle lines whose knobs are the
  navigation, and a few flat wool shapes in the rug's red, cobalt, ochre, and
  green. Use when building or reviewing any page on this site in this skill,
  and when asked for a Miró, tapestry, woven, or modernist-miro treatment.
---

# Miró, woven

## Decisions to ask the builder

Walk through this with the builder before building. One question at a time. Offer the options, name the recommended one, and wait for the answer. Bake each answer into `BUILD` or `SITE_COPY` in `examples/demo.html`. Visitors never see a settings control, a replay button, or a choice that was not chosen.

These are the settings this skill actually has. Do not add others.

### 1. Chain on the first visit

The entrance chain, the first time this browser has no remembered station.

- **On.** The chain plays, then the bead parks on the current section. Recommended. `BUILD.chainOnFirstVisit = true`.
- **Off.** The page opens already at rest, bead parked on the current section. `BUILD.chainOnFirstVisit = false`.

A later visit to a section the bead already reached does not replay the chain, either way.

### 2. Replay

How the builder watches the chain again. The shipped page has no replay control.

- **Builder only.** `?replay` plays the chain on that load. The R key replays it. Recommended. `BUILD.replay = "builder"`.
- **None.** The chain plays only as the first-visit entrance. `BUILD.replay = "off"`.

Reduced motion never plays the chain, including from `?replay` and the R key.

### 3. Composition

Where the yarn and the shapes sit.

- **New each visit.** A load without `?seed=` draws a new field. Recommended. `BUILD.fixedSeed = null`.
- **Locked.** One field, every visit. Set `BUILD.fixedSeed` to that seed. `?seed=` still overrides it, for the builder.

The rug colors do not change. Only which shape gets which of those colors, and where the yarn runs.

### 4. Bead travel

How the bead rolls from the station it rests on to the section that was clicked. It always stays on the yarn.

- **Calmer.** Recommended. Slower, with a soft ease into the roll and out of it, and a small squash as it settles. A long path is capped so it does not drag. `BUILD.bead` is `{ min: 0.55, max: 1.5, pxPerSecond: 520, corner: 0.62, settle: 0.24, squash: 0.14, ease: "gentle" }`.
- **Brisk.** Faster on a straight, a clearer slowdown into a corner, a short squash. `{ min: 0.32, max: 1.0, pxPerSecond: 900, corner: 0.32, settle: 0.12, squash: 0.32, ease: "direct" }`.
- **Quicker.** `{ min: 0.32, max: 0.7, pxPerSecond: 1200, corner: 0.45, settle: 0.1, squash: 0.32, ease: "direct" }`.

`min` and `max` are the travel in seconds, before `settle`. `pxPerSecond` is the pace on a straight. `corner` is the weight at a turn (lower is slower). `squash` is how far the bead flattens as it arrives. `ease: "gentle"` softens the start and the arrival. The sample uses Calmer. Reduced motion still places the bead at once.

### Copy checklist

Ask for these. Do not draft them. Do not invent a project name, a city, a biography, or an email. Anything missing stays as `[Copy: …]` in `SITE_COPY`.

- The name. It is the `h1`, and the document title on the index.
- Each section, one at a time: its id, the knob label (also the `h2`), and the paragraph.
- The sample ships six sections (`index`, `north-room`, `signal`, `plain-table`, `studio`, `contact`). Replace that list only with the sections the page needs.

The builder never writes visitor-facing copy. Palette, type, and reduced motion are not questions. They are fixed below.

The page is a textile. A cream ground, a thick black line that turns on the square, and a handful of flat wool shapes. The line is the navigation: it runs from link to link, and the knobs at its turns and ends are the things you press. Writing sits in the open cream, small and black. The cloth is the whole site, not a banner above a plain document.

The worked sample is [examples/demo.html](examples/demo.html). It is one visit, generated from a seed. It is not a template to trace. Read [references/NOTES.md](references/NOTES.md) before drawing. The photograph teaches the yarn. It is not an asset to place on the page.

Tokens below are canonical. If the sample ever drifts from this file, change the sample.

## Do not

- Do not copy the reference rug: its route, its disc placement, its green, its count of bends. Invent a new field every visit.
- Do not draw Miró’s paintings. No stars, eyes, birds, ladders, moons with faces, or wandering handwriting. The vocabulary is orthogonal yarn and a few flat shapes.
- Do not put the textile in a frame, on a white page, or on a drop shadow. The photograph’s white margin is the table it was shot on.
- Do not use clean vector edges, gradients, glass, or paint texture. The edge is wool: turbulence and displacement, plus a visible weave. A hair of blur after the displacement is allowed so the torn edge reads as fiber. Do not blur the type.
- Do not set type on red, cobalt, ochre, or green. Type sits on cream only.
- Do not add a terminal that is not a link. If it looks like a knob, it goes somewhere.
- Do not draft visitor-facing copy. The page author writes it. Until then, the page shows the `[Copy: …]` placeholders in `SITE_COPY`.
- Do not show the builder’s controls to a visitor. No replay button, no seed picker, no settings on the page.

## The line is the navigation

Six links in the sample, in this order. The visible words are the placeholders in `SITE_COPY`, not names to keep:

| id | Label | Role |
| --- | --- | --- |
| `index` | `[Copy: Index]` | The field you land on |
| `north-room` | `[Copy: North Room]` | A project, when it is named |
| `signal` | `[Copy: Signal]` | A project, when it is named |
| `plain-table` | `[Copy: Plain Table]` | A project, when it is named |
| `studio` | `[Copy: Studio]` | The practice |
| `contact` | `[Copy: Contact]` | Correspondence |

They are real links (`<a href="#north-room">`), in that DOM order, which is also the tab order. The order does not follow the meander. A new visit moves the knobs; it does not reshuffle the keyboard.

The black yarn is one connected network. Every link is a terminal on it. Runs are orthogonal. Turns are right angles. Stroke weight is heavy: about 2% of a wide viewport, clamped between 22px and 30px, and 18px on a narrow screen. Round caps are wrong here. Butt caps, miter joins.

The yarn may leave the viewport, the way a tapestry is cropped. It may not cross the writing. It may cross a color shape; the yarn stays in front of the color.

On a wide screen the network branches once. On a narrow screen it becomes a single vertical path with clear right-angle steps. See Narrow screens.

## Terminals

Each link is one of these, drawn in `--ink`, under the same wool filter as the line:

- **Knob.** A filled circle a little wider than the stroke. Use it at joints and at some ends.
- **Loop.** The yarn circles and closes. Stroke only, cream inside, same weight as the line. The incoming run stops at the ring so it does not cut the opening. Loops are ends, not joints.
- **Keyhole.** A filled round head with a short, thick rectangular neck on a cardinal axis. The neck is shorter than the head is wide, so it does not read as an arrow.
- **Pentagon.** A small irregular five-sided fill, convex, not a regular badge. Large enough that five sides survive the wool.

Every visit uses all four. Joints are knobs, keyholes, or pentagons. The loop is reserved for an end.

The visible terminal and its label are one control. The hit target covers both and is at least 44×44px. The label is the accessible name. Do not hide it in an `aria-label` and do not leave a knob unlabeled.

## Palette

Sampled from [references/woven-rug.jpg](references/woven-rug.jpg). Method and the raw medians are in the notes.

```css
:root {
  --cream: #F0DED5;
  --red: #B90103;
  --blue: #0E4781;
  --ochre: #CB7802;
  --green: #174F42;
  --ink: #11090F;
  color-scheme: light;
}
```

`--cream` is the page background. `--ink` is the yarn and all type. The other four are shape fills only.

Ink on cream is **15.1:1**. That is the only pair type is allowed to use. Measured against the same tokens, so nobody “fixes” a shape by recoloring the words:

| Pair | Ratio | Use |
| --- | --- | --- |
| Ink on cream | 15.1:1 | All text, labels, focus ring |
| Ink on ochre | 5.8:1 | Still do not set type here |
| Cream on red | 5.3:1 | Still do not set type here |
| Cream on blue | 7.2:1 | Still do not set type here |
| Cream on green | 7.2:1 | Still do not set type here |
| Ink on red, blue, or green | under 3:1 | Shapes only |

Color shapes do not have to contrast with each other. They are wool, not text.

## A visit

The field is generated in the browser from a 32-bit seed. A load with no query draws a new seed (`crypto.getRandomValues`). `?seed=11` replays that visit. Resizing keeps the seed. Crossing 720px changes the layout mode; it does not draw a new composition.

The sample uses mulberry32. Any seeded generator is fine if it honors the rules below. The sample is the reference implementation.

Rules that do not bend:

- The writing block is reserved first, on open cream, inset from the edges. Wide: roughly a third of the width and under a third of the height, in a corner or along an edge, not dead center. Narrow: a block beside the line, tall enough for the name and two short sentences.
- Knobs stay inside the field, separated enough that their labels and rings do not collide, and outside the writing.
- Routes are orthogonal polylines. They do not cut the writing, do not pass through another knob, and do not fold back on themselves.
- Each label keeps a clear margin of cream: half the yarn’s width, plus the wool’s fuzz, plus about 12px, and that same 12px from every other label and every color shape. If a label would touch the yarn, move the label. If it still collides, jog the path around it. A letter never sits on the yarn. Labels are 13px, `--ink`, tracking about 0.03em.
- Color shapes avoid the writing, the labels, and the knobs. They may cross the yarn, and the yarn is painted after them.
- Shapes together stay under about 22% of the field. Cream is the majority.
- One red disc. One green shape, and it is the small one. At least one cobalt shape and one ochre shape. Further shapes, if any, are red, cobalt, or ochre. No second green. No extra hues.
- On a wide field the disc may be cropped by the edge. On a narrow field every shape stays fully on the cloth.

Placeholder copy in the sample is short on purpose. Replace the names and sentences when they are supplied. Do not invent a city, a biography, or an email address.

## Color shapes

Orthogonal, like the line, except the disc.

- **Disc.** One circle, always `--red`. It is the sun of this vocabulary. Placement changes. The fill does not.
- **Bar.** A horizontal or vertical rectangle. No rounded corners. The wool rounds them.
- **L.** Two rectangles joined on the square, four orientations. Thickness is a fraction of the arm, not a hairline.

Cobalt tends to be the taller bar or the L. Ochre tends to be the lower, wider bar or the other L. Green is a short bar. These are tendencies, not a fixed map. Which shape wears which color, and where it sits, changes with the seed.

## The weave

Two layers.

The ground is `--cream` plus a thread pattern the eye can see at arm’s length: a horizontal thread about every 4px and a vertical thread about every 5px, in a transparent warm black (`rgba(74, 42, 36, 0.055)` and `rgba(92, 54, 44, 0.04)`). Over that, a full-field fractal-noise overlay, multiplied, low alpha, so the threads are not a perfect grid. The overlay does not catch clicks. Type sits above it so the letters stay sharp; the cloth still shows through the gaps.

Shapes and yarn share one wool filter. Canonical values, in user space:

```xml
<filter id="wool" filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse" color-interpolation-filters="sRGB">
  <feTurbulence type="turbulence" baseFrequency="0.055 0.09" numOctaves="3" seed="4" stitchTiles="stitch" result="nap"/>
  <feDisplacementMap in="SourceGraphic" in2="nap" scale="5.5" xChannelSelector="R" yChannelSelector="G" result="fuzzy"/>
  <feGaussianBlur in="fuzzy" stdDeviation="0.35"/>
</filter>
```

Narrow screens use `scale="4.5"`. The turbulence seed may follow the visit seed so the nap is not identical every time. Frequency, octaves, and scale stay put. Do not run this filter on the HTML text.

Give the filter a region a little larger than the field so a displaced edge is not clipped.

## Motion

The yarn is a machine track. On load, and whenever the visitor asks, a bead enters at one end and runs the whole path. What it strikes is the cause of the next move. The chain is built from the visit seed, so the machine changes when the field changes. No gears, no fades, no springs copied from another skill. Transforms only, one animation frame callback, paused while the tab is hidden.

The track stays fixed under the links. The bead, the knobs, and the shapes move. The writing and the labels do not.

### The traveler

The bead is cream with an ink rim, or red, or ochre, large enough to read on the black yarn, with a small offset shadow and a short fading trail so a still frame still shows which way it was going. It follows one continuous run of the yarn, the longest path that does not reverse or skip. It does not jump.

Speed along that run:

- Down the screen, it accelerates.
- Up the screen, it slows.
- On a flat run it cruises.
- A seesaw can launch it faster into the next stretch.
- Where a run drops, it leaves the yarn a little and squashes on the landing.

A squash is a brief flatten and widen, then a settle. That marks a contact.

### What a knob sets off

The chain is one handoff after another. The bead reaches a knob, and that contact is what starts the next piece. A shape tips and travels until it meets the next shape, and that meeting is what knocks the next shape into a slide. A disc rolls across the cloth and bumps a knob. A bar seesaws and that rise is what launches the bead onward. A last shape falls into the string, the string twangs, and that twang flips the pennant. A viewer paused on any frame should be able to point at the piece that caused the one now moving.

Each of those moves is big enough to see, and long enough to follow: tens of pixels of travel, often well over a hundred, and turns of about 20 to 90 degrees. Each one takes roughly half a second to just under a second, with a small wind-up before it goes and a settle after the hit. Not a twitch.

The coloured shapes are the parts. Use the shapes this visit actually drew, at least the ones that can move without covering type. Several of them stay where they land. After the chain, the cloth is not the picture it was at the start. The knobs themselves settle back under their labels, because the labels do not move.

A move that would cross a label or the writing is not allowed. Choose another direction, or a shorter one, that still reaches the next piece if it can. Text never leaves its cloth and never gets covered.

Do not start the pieces on independent timers. The next move begins at the contact of the one before it. The whole run lasts about 12 to 18 seconds, then the field rests.

### Hands

Hovering or focusing a knob, once the chain is at rest, plays only that knob’s local piece: the knob, then the one shape it causes. It does not restart the whole track.

The bead is the “you are here” mark. Every section has a knob on the yarn. If a section would otherwise sit off the track, a yarn branch runs out to its knob. Clicking a section rolls the bead from the station where it rests to that section’s knob, along the shortest path on the yarn, around the corners, never across open cloth. It speeds up on a straight run, slows into a corner, and squashes as it settles. A knob it passes gives a small nudge. The sample uses the calmer pace: slower than a brisk dash, a soft ease at the start and the arrival, a small squash, and a cap so a long path still finishes in under about two seconds. The page changes when the bead arrives. The station is remembered, so the next page starts the bead where this one left it. The first time the cloth opens, the entrance chain plays and finishes with the bead parked on the current section. A return to that section finds the bead already there. If reduced motion is on, the bead is placed on the destination at once and the page changes immediately.

Replay is for the builder, and only when `BUILD.replay` is `"builder"`. Add `?replay` to the URL, or press R. The page has no replay button.

### Rest

When the chain finishes, the bead is parked on the current section’s knob. The only idle life is a yarn sway of about a pixel and a half, and the bead rolling slowly a few pixels along the yarn at that station. Both stop under reduced motion.

### Reduced motion

`prefers-reduced-motion: reduce` plays no chain and no idle sway. The bead is already parked on the current section, the pennant is already up, and a click puts the bead on the new section and changes the page at once. `?replay` and the R key do not play the chain either.

## Type

One face, on purpose. [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans), weight 400, Latin, SIL Open Font License. The sample inlines it as base64 so `examples/demo.html` makes no font request. `examples/fonts/` holds the same woff2 and `OFL-InstrumentSans.txt` for the page you ship.

```css
font-family: "Instrument Sans", Arial, sans-serif;
font-weight: 400;
font-synthesis: none;
```

Sizes, all on cream, all `--ink`:

- Name: 1.25rem, tracking about -0.014em, line-height 1.15.
- Section title: 0.92rem.
- Body: 0.9375rem, line-height 1.45.
- Knob labels: 13px, tracking 0.03em.

No second weight, no italic, no display face, no all-caps shout. The yarn is the loud thing. Arial is only the fallback if the face has not loaded; measure labels after `document.fonts.ready`.

## Writing

The name is an `h1` that stays. The current page is an `h2` and one short paragraph, in the reserved cream. No card, no rule, no second background.

Every visitor-facing string lives in the `SITE_COPY` block at the top of `examples/demo.html`. The builder does not draft it. The sample shows `[Copy: …]` until each placeholder is replaced. The same words are repeated in the markup so the page still reads with scripts off. Edit the block, then those lines.

The current knob’s label is underlined (2px, offset about 0.28em). The underline is the “you are here,” together with `aria-current="page"`. Color does not carry that alone.

Changing pages swaps that `h2` and paragraph. The sample does it with a hash and `history.pushState`, and the region is `aria-live="polite"` after the first paint so the first load is not announced twice. The URL still works without the script: the sections are in the document, the ground and the type still show, and the links are an ordinary list. The network is the enhanced layer.

A skip link, “Skip to writing,” is first in the tab order.

## Narrow screens

Below 720px the same six links are drawn again from the same seed, as a vertical path.

- Nodes step down the cloth. Their horizontal positions differ by more than the stroke, so each step reads as a right angle rather than a wobble inside the yarn.
- The writing sits in the gap beside that path, on cream.
- One end of the path runs off the top or the bottom edge.
- Labels prefer the open side. They still clear the stroke, the writing, and each other.
- Shapes stay fully inside the viewport.
- The field should fit the first screen when the copy is this short. If a later page has more writing, the cloth grows downward and the path keeps going; do not switch to a different layout.

Targets stay at least 44×44px. `:active` shows the same ring as focus, because hover will not fire.

## Focus

Keyboard focus draws a circle around the terminal, not a rectangle around the whole control. A rectangle cuts the yarn. The circle is 2px `--ink`, offset 6px, on a round element slightly larger than the wool, so the ring sits on cream. The label keeps its place beside it. The ring and the current-page underline can both be true.

Do not remove the indicator. The sample turns off the browser’s rectangle only because the circle replaces it.

## Longer pages

When a project needs more than a paragraph, keep this cloth. Let the writing grow down the cream and let the yarn run along one side, using the narrow rules even on a wide window if that is what keeps the words off the line. Do not introduce cards, columns, a white content well, or a second palette for “the article.”

Photographs of real work, when they exist, sit on the cream as themselves. No woven filter on a photograph. One at a time, no thumbnail grid. Caption in the same face, on cream.

## Accessibility

- Text, labels, and the focus ring meet 4.5:1 on `--cream`. The tokens above already do.
- Do not set text on a shape or on the yarn. If a label would land there, move the label or the shape.
- Every knob has a visible name. The SVG is `aria-hidden="true"`. The links carry the names.
- Tab order is the table above, stable across visits.
- Focus and current-page states are described above. Both are visible without relying on color alone.
- `prefers-reduced-motion` shows the resting machine at once: bead parked, pennant up, no chain, and links navigate immediately.
- Touch does not depend on hover. The network does not move under a finger.
- Without script, the writing and the links are still readable on the cream ground.

## Checklist

- The ground is the cream cloth, edge to edge, with a weave you can see, and the shapes and the yarn have fibrous edges.
- The visit is seeded. A reload without `?seed=` is a different field. The same seed replays.
- The black line connects every link, turns at right angles, and does not cross the writing.
- No label touches the yarn, a color shape, or another label. Cream shows in the margin around every word.
- All four terminals appear. Each one is a labeled link with a 44px target.
- One red disc, one small green, cobalt and ochre both present. No extra hues. Cream is still most of the field.
- Type is Instrument Sans 400, small, `--ink` on `--cream` only.
- The bead follows one continuous yarn route, with a trail and a shadow. Shapes hand off to each other and some rest in a new place. Reduced motion shows that resting pose and does not play the chain. Labels never move or get covered.
- Below 720px the same links reflow into a vertical path with real right-angle steps.
- Focus is a circle on the knob. The current page is underlined and `aria-current`.
- The field is not the reference photograph.
- No replay button, seed picker, or other builder control is visible. Replay, when it is on, is `?replay` or the R key.
- Visitor-facing words are the `SITE_COPY` placeholders, or the words supplied for the page. Nothing in that block was drafted as finished copy.
