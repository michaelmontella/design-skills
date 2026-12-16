---
name: brown-traylor
description: >
  Draws and lays out a web page in the visual language shared
  by Joan Brown and Bill Traylor: generated people and animals, torn cardboard
  sections, three colors to a picture, and brush-script headings. Use when
  building or reviewing any page, component, figure, color, type, or motion
  for this style.
---

# Brown and Traylor

People and animals live on found card. A picture uses three colors and no more. The drawing is flat, a little wrong in the proportions, and clear about what it is. The worked sample is [examples/demo.html](examples/demo.html). It is one valid page. Invent new poses and new card edges for the page you are building. If the sample and this file ever disagree, this file wins.

Read [references/NOTES.md](references/NOTES.md) before drawing. The photographs are teachers. They are not assets to place on the page, and they are not templates to trace.

## What this is

- A profile or a flat front. One eye. A nose or a snout that makes the direction obvious.
- Bodies and clothes as cut shapes. Limbs as slabs, thicker at the shoulder than at the wrist, not sticks with ball joints.
- Animals as silhouettes: a readable body, a head, an ear that breaks the outline, four legs or two legs with toes, a tail.
- Pattern as scattered dots, short dashes, or a few larger spots. Never a perfect grid.
- Each section is its own scrap of card, with a torn edge, stains, and empty card around the figure.
- Headings are a brush script. Body type is plain.

## Do not

- Do not trace a reference, restage its arrangement, or copy a particular bird, dog, house, or figure.
- Do not letter the red name in `black-animal-with-red-brush-script.jpg`, and do not draw a signature as decoration.
- Do not add a fourth hue. Stains, “white” skin, and “white” fur are tints of a color already in the trio.
- Do not shade a figure with a gradient, a highlight, or a cast shadow. Depth is overlap.
- Do not draw an icon: symmetric, centered, equal legs, a smile, eyelashes, a glint in the eye.
- Do not leave long straight facets that read as a low-poly model. Wobble the edge, then ease it, so it feels cut or brushed.
- Do not animate with jitter, bounce, or a looping idle. The only motion is the figures noticing the pointer, and it eases.

## Cards, and the table they sit on

The page background is the table, `#D9D3C8`, a dull plaster. It is not one of the three paints. No sentence sits on it. Faint stains on the table are black or white at low opacity, which only changes value.

Every section, the nav, the controls, and the footer is a scrap:

- The face of the scrap is the trio’s ground color.
- The edge is a polygon, not a border-radius. Most of the edge stays close to the box. One corner is cut back, or one side slants, so the scrap looks torn. Keep text inside a padding of at least `1.4rem`, clear of the deepest bite.
- Stains are two or three soft ellipses, black at about 12% and white at about 16%, placed differently on each scrap.
- A soft drop shadow under the scrap only, about `0 9px 12px` at 16% of a dark brown. Do not shadow the type.
- Rotate scraps between about `-1deg` and `1deg`. On a narrow screen, stack them in one column and keep a rotation under half a degree. Do not let a scrap cover another scrap’s type.
- Leave empty card. A figure does not have to fill the scrap. The yellow bird’s empty brown is the model.

Desktop layout is a loose scatter: the nav and the paint control share the top, the name and one large figure share the next scrap, project scraps are unequal widths, and one wider scrap holds the whole cast. It is not a row of equal cards.

## The three colors

Each picture has three roles:

| Role | Use |
| --- | --- |
| Ground | The card |
| Body | The main painted thing: a dress, a solid animal, a wall |
| Mark | Drawing, roof, table, bird legs, pattern when it clears the fill |

A tint or a shade of one of those three is allowed (mix toward white or black). A new hue is not. “White” skin or fur is the ground mixed 82% toward white. It still needs the mark outline, because on a light card the fill barely differs from the card.

Text uses an ink that clears the ground at **4.5:1**. Large script also clears at **4.5:1**, not the 3:1 large-text bar, because the brush joins are thin. A figure fill clears the ground at **3:1**. A pattern color clears the fill it sits on at **3:1**, or it is not used there.

Prefer the mark for pattern. If the mark fails on that fill, use the body, then the paper tint, then the ground. Bird legs are always the mark.

These are the trios. Do not invent another until it passes the same checks.

| Id | Name | Ground | Body | Mark | Ink | From |
| --- | --- | --- | --- | --- | --- | --- |
| `red-clothes` | Red clothes | `#E6D3B8` | `#B42318` | `#2A140E` | `#2A140E` | The two women |
| `yellow-bird` | Yellow bird | `#845027` | `#F8D028` | `#0C0804` | `#FFF6D2` | The yellow bird |
| `blue-bird` | Blue bird | `#E4D3C4` | `#1A237E` | `#6E3A28` | `#1A237E` | The cobalt bird |
| `spotted` | Spotted dog | `#E6CBA8` | `#2C1810` | `#C23B2E` | `#2C1810` | The dotted animals |
| `black-animal` | Black animal | `#F4F1EA` | `#161616` | `#C4312A` | `#161616` | The black animal |
| `handstand` | Handstand | `#3A7248` | `#FFD8D0` | `#0A123C` | `#F4F1EA` | The pink figure on green |

`yellow-bird` body against ground is about 4.45:1. Use it for the figure. Write with the pale yellow ink, which clears at about 6:1. `handstand` mark against ground is about 3.2:1, enough for a roof or a table, not for small type. Write with the paper ink.

### The visitor’s control

A scrap near the top holds two groups of buttons.

**Paint.** One button per trio. The button shows the three swatches and the trio’s name. `aria-pressed` marks the active one. The active button is filled with the body color and labeled in a color that clears that fill at 4.5:1.

**Lettering.** The script color, separate from the trio. Offer only these, and disable any that fail 4.5:1 on the current ground:

| Name | Hex |
| --- | --- |
| Soot | `#1A100C` |
| Rust | `#6E3A28` |
| Red | `#A81814` |
| Cobalt | `#1A237E` |
| Yellow | `#FFE566` |
| Pink | `#FFE4DC` |
| Paper | `#F4F1EA` |
| Pale yellow | `#FFF6D2` |

Red is the default when it passes (it does on Red clothes). When a new trio knocks the current script color under 4.5:1, switch to the first letter color that passes and say so in an `aria-live="polite"` region. Buttons are real `<button>` elements, at least 44px tall, with the color name in the text. A swatch alone is not the name.

Persist the trio id and the letter hex in `localStorage` under `brown-traylor-v1`. A query `?trio=` and `?letter=` may set them on load; accept only ids and hexes from the tables above.

## Figures

Draw with SVG. No traced bitmaps. No icon font.

Every figure is seeded from its cast label so the same sentence draws the same individual on every page. Split the random stream:

- `label + ":face"` — head, hair, eye placement
- `label + ":body"` — torso, spots, animal body
- `label + ":pat"` — dot positions
- `label + ":limb:" + pose` — arm and leg bends

Use a stable hash into mulberry32. Do not use `Math.random()`.

Poses are chosen by the slot, not by the seed: `stand` (hand on hip), `walk`, `wave` (one arm up), and for animals `crouch` (body lower, as under a table). The face and the pattern stay put when the pose changes.

### Shared drawing

- Build a silhouette from a short list of points. Subdivide each edge once, push the midpoint sideways by a few pixels, then run a light smooth through the points so the edge wobbles without becoming a faceted gem. Heads of people can stay more angular.
- Limbs are tapered polygons: wide at the root, narrower at the end, with one bend. Do not cap them with a circle. A circle hand reads as a lollipop.
- **Drawn** figures (people, white animals, patterned animals) get a mark-colored stroke about 2.7 units wide, painted under the fill so the line sits on the card, plus a second thinner stroke offset by about a pixel at 40% opacity. That is the pencil.
- **Cut** figures (a solid animal with no pattern) have no pencil. Give them a rim in the fill mixed about 30% toward black, about 1.6 units wide, so the brush edge is firm. Same hue.
- Eyes are one dot. Animals may add a smaller pupil if it clears the eye color. No catchlight.
- A house, when a card needs one, is a wobbly rectangle wall in the body color, a triangle roof in the mark, a door and a window knocked back to the ground color, a chimney, and four short posts. A table is a thick top and two splayed legs in the mark. Do not put people on the roof.

### People

ViewBox about `0 0 260 520`. Feet share a baseline near the bottom so a shorter person looks shorter instead of floating. Face right in local coordinates; flip the whole figure for the other direction.

Profile head, one path: chin, jaw, a nose that sticks out, brow, crown, back of the skull. One eye on the front half. A short stroke for the mouth. Hair is a separate cap: a bob for a woman, a short cap for a man, thinner for `old`. A hat, only if the line says hat, is a brim and a crown in the clothing color.

Neck is a short wedge, overlapped by the head and the clothes.

Clothing:

- `dress` — bodice plus a longer A-line skirt. Dots or dashes land on the skirt.
- `tunic` — the same, shorter. Default for `child`.
- `pants` — a shirt block and two trouser slabs. Default for `man`.

Shoes are small blunt polygons in the darkest of mark and body.

Age scales, applied to head radius, torso, and legs:

| Age | Head | Torso | Legs |
| --- | --- | --- | --- |
| child | 1.20 | 0.70 | 0.58 |
| young | 1.08 | 0.90 | 0.86 |
| middle | 1.00 | 1.00 | 1.00 |
| old | 0.96 | 0.90 | 0.88 |

Middle age is the ordinary adult. Do not add wrinkles or a stoop as a cartoon.

Poses, facing right:

- `stand` — far arm out to an elbow then back to the waist; near arm hangs.
- `walk` — arms in a mild opposite swing.
- `wave` — near arm raised, far arm down.

### Dog

ViewBox about `0 0 390 250`. A long horizontal body, chest a bit deeper than the back, belly slightly sagged. Four legs, not the same angle, narrower than the body, ending in a small paw. A tail that can lift. A skull, a snout that sticks forward, a nose, one eye large enough to read, one ear that rises clear of the skull. `wolf` in the label lengthens the snout and the ear. `floppy` in the label hangs the ear; otherwise the ear is pricked, because a pricked ear survives the silhouette.

### Cat

ViewBox about `0 0 330 230`. Lower and rounder than the dog, shorter snout, two ears, three whiskers on the near side, a longer tail with a kink. `crouch` shortens the legs and drops the body so it can sit under a table drawn behind it.

### Bird

ViewBox about `0 0 320 430`. A heavy body, a neck, a small head, a triangular beak, one eye. Wings are two blades when the pose is `stand` or `walk`, and one folded blade when the pose is `crouch`. Legs and toes are the mark color, thin, with three toes each. The tail is a taper. This is the yellow-bird lesson: one body color, dark legs.

### Pattern

| Word | Marks |
| --- | --- |
| spot, spots, spotted | 7–12 uneven ellipses |
| dot, dots, dotted | 14–20 small ellipses, radius varying, not a grid |
| dash, dashes, stripe, striped | 14–22 short strokes at a slight slant |
| (nothing on a person) | dots |
| (nothing on an animal) | no pattern, and the animal is cut rather than drawn |

Scatter by testing random points against the clothing or body polygon. Same seed, same marks.

## The cast

Up to three figures. They are the site’s inhabitants and should recur, in different poses, on more than one page. Write either JSON or a short line. The sample has a form for the lines. That form is only on the sample. The shipped page reads the config.

### JSON

```json
{
  "cast": [
    {
      "id": "white-middle-aged-woman",
      "type": "woman",
      "label": "white middle-aged woman",
      "age": "middle",
      "sex": "female",
      "skin": "white",
      "clothing": "paint",
      "pattern": "dots",
      "hat": false
    },
    {
      "id": "red-dog",
      "type": "dog",
      "label": "red dog",
      "fur": "red",
      "pattern": "none",
      "wolf": false
    },
    {
      "id": "white-cat",
      "type": "cat",
      "label": "white cat",
      "fur": "white",
      "pattern": "none"
    }
  ]
}
```

`type` is `woman`, `man`, `child`, `dog`, `cat`, or `bird`. `age` is `child`, `young`, `middle`, or `old`. `skin`, `clothing`, and `fur` are color words: `white`, `cream`, `black`, `gray`, `brown`, `red`, `yellow`, `blue`, `pink`, `orange`, `green`, or `paint`. `paint` means the body color of the current trio. `pattern` is `none`, `dots`, `dashes`, or `spots`. `hat` and `wolf` are booleans. `frame` may be `dress`, `tunic`, or `pants`; if omitted, women wear a dress, men wear pants, children wear a tunic.

### Lines

The sample stores three strings. Parse each one:

- Empty line: that slot is vacant.
- If the line names no type, reject it: “Name a woman, man, child, dog, cat, or bird.” Do not redraw until every filled line parses.
- Types, first match: `child`/`kid`/`baby`; `woman`/`lady`; `girl` (woman, and `young` if no age was given); `man`/`guy`; `boy` (man, `young` if no age); `wolf` (dog with `wolf`); `dog`/`puppy`/`hound`; `cat`/`kitten`; `bird`.
- Age words override: `middle-aged`, `old`/`elderly`, `young`, `baby`. A bare woman or man is `middle`. A bare child is `child`.
- Color words in order. `in a red dress` or `red shirt` sets clothing. For a person, the other color is skin; one color alone is skin, and clothing stays `paint`. For an animal, the first color is fur. No color on an animal means `paint`.
- `hat` sets the hat. `pants` or `dress`/`skirt` sets the frame.
- Pattern words as in the table above. People with no pattern word still get dots.

### How a color word becomes paint

There is one strong paint per picture, the body color. It cannot be both red and blue.

| Word | Fill |
| --- | --- |
| white, cream | Ground mixed 82% toward white. Drawn, with the mark outline. |
| black, gray | Whichever of mark and body is darker. |
| Any other hue word | The body color. |

So “red dog” is a solid animal in the body color. On Red clothes that color is red, and the dog is red. On Yellow bird the same dog is yellow. On Handstand the dog is pink. The accessible name stays the owner’s words (“Red dog, walking”). The cast is recognized by shape, ears, spots, and which bodies are filled versus outlined. White cat beside red dog is the outlined animal beside the solid one, in every trio.

If two animals both ask for the body color, they share it. Distinguish them with species and pattern, not with a fourth hue.

## They notice you

Track one pointer. `pointermove` and `pointerdown` both update it, so a finger works. Ease the stored point toward the pointer by about `0.14` each frame. Do not follow the raw point.

For each figure, map the neck point through the SVG’s screen matrix.

- If the pointer stays more than about 96px to one side of the neck for about 220ms, flip the figure to face that side. The wait stops the figure flickering when the pointer crosses the middle.
- Tilt the head toward the pointer’s vertical position, clamped to about ±14 degrees. Ease it; do not snap.
- Slide the eye a few pixels toward the pointer, and account for the flip so the eye moves on the screen’s axes.
- Animals only: if the pointer is within about 130px, or the pointer is over the figure, or this figure was the last one tapped, perk. Ease a 0–1 amount by about `0.12` a frame. Ears rotate up (about −22 degrees for a pricked ear, −38 for a floppy one). The tail rotates up (about −30 for a dog, −34 for a cat, −18 for a bird). The head lifts a few pixels and tips up a little more. People look, but they do not perk.
- A tap marks that animal as perched in the perk until another figure is tapped.

`prefers-reduced-motion: reduce` turns the loop off. Figures stay in the pose they were given, facing the way the slot set, with no tilt and no perk. Listen for the preference changing.

No idle motion. No scroll-linked drawing.

## Type

**Script.** [Norican](https://github.com/googlefonts/NoricanFont), SIL Open Font License 1.1, by The Norican Project Authors. It is a joined brush: heavy on the downstroke, thin on the join, a little loose. That is the stroke character of the red writing in the seventh reference, and it is not that writing. Roughen it with an SVG `feDisplacementMap` fed by a fine `feTurbulence`, scale around `1.15`, so the edge is not a clean vector. Keep the scale small enough that a two-word title still reads. Use it for the page title, section titles, and project titles. Do not use it for nav, buttons, or paragraphs. Color is the visitor’s lettering color.

**Body.** [Nunito](https://github.com/googlefonts/nunito), SIL Open Font License 1.1, weights 400 and 700. It is a plain, slightly round sans, readable at 18px on a stained card, and it is not a handwriting face. The script does the handmade voice. Nunito does the reading. License texts live in `examples/fonts/`. Embed both as woff2, subset to Latin, with no request to a font host.

Set script headings in a size that can wrap. Norican is wide. `clamp(3.4rem, 8vw, 6.1rem)` is a fair page title. Project titles can sit near `2rem` to `2.75rem`. Give them line-height around `1` so the swashes are not clipped, and a degree or so of rotation.

## Components

**Nav.** A scrap. Links in Nunito 700, underlined, 44px tall. They go to real sections.

**Project scrap.** A short script title, one or two sentences, then a figure or a figure and a house or a table. The article is not a link unless the project has a real destination.

**Buttons.** Nunito 700, 44px minimum, a slightly uneven radius so the control feels cut, a 2px ink border. The pressed paint button fills with the body color.

**Links.** Ink color, underline about 2px, offset so it does not collide with Nunito’s round bottoms.

**Footer.** A small scrap. The name in Nunito, not in the script.

**Sample cast form.** Only in the sample. Three text fields, labels, errors in an `alert` role, and a submit button. Persist the three strings with the theme.

## Accessibility

- Ground text and script meet 4.5:1 against the card, as checked in the trio and lettering tables. If a color fails, do not offer it.
- Focus is `:focus-visible`, a 3px solid ink outline, offset 3px. On a button filled with the body color, the outline uses the same color as that button’s label.
- Do not convey the active trio or the active script by color alone. The name is in the button, and `aria-pressed` is set.
- Disabled lettering buttons stay visible and say they are too faint, so the choice is explained.
- Announce paint and lettering changes, and a failed cast line, in a polite live region.
- Each figure is `role="img"` with a `<title>` and `aria-label` built from the owner’s line plus the pose: “Red dog, walking.” Decorative houses and tables are `aria-hidden`.
- The cast form’s errors name the missing type. Empty slots are simply absent.
- A skip link points at the work.
- Reduced motion, above.
- Keyboard: every control is a native button, link, or field. Do not build a custom widget that needs a roving tabindex.

## Review

A page is right when:

- You can name every figure at a glance: woman, man, child, dog, cat, or bird.
- The same three individuals are recognizable on a second scrap, even in another pose.
- You can point at the three paints and not find a fourth hue.
- Script is only on headings, and it still reads after the brush filter.
- Body text is Nunito, at least 18px, and it clears the card.
- Scraps look cut and stained, and the type is not sliced by the clip.
- Moving the pointer turns a head without shaking it. An animal perks when you come close. With reduced motion, nothing moves.
- The paint and lettering controls work from the keyboard, remember the choice, and refuse a script color that sinks into the card.
- Nothing on the page is a traced reference, and the red name from the seventh photo is not written anywhere.
