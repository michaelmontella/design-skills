# Vendored foundations

These nine skills are a verbatim copy of the public design shelf in [charles-skills](https://github.com/LemonFace0309/charles-skills).

- Source: https://github.com/LemonFace0309/charles-skills
- Folder: `skills/design/`
- Commit: `c2770e4322fd404bb8406a67df049eb7093702ab`
- Date vendored: 2026-12-15
- Author: LemonFace0309 / Charles (Charles Liu)

## License

[LICENSE](LICENSE) is the source repository's MIT license, copied unchanged.

The source README states one exception: `charles-unslop` is CC BY 4.0, like the unslop skill it adapts, and its `SKILL.md` says to keep that credit. The credit is still in the copied skill. Fonts inside `charles-create-graphics` keep the license files the source placed beside them (SIL Open Font License texts under `style/*/fonts/`).

## Skills

- [charles-color-analysis](charles-color-analysis/)
- [charles-create-graphics](charles-create-graphics/)
- [charles-design-principles](charles-design-principles/)
- [charles-extract-aesthetic](charles-extract-aesthetic/)
- [charles-polish](charles-polish/)
- [charles-store-screenshots](charles-store-screenshots/)
- [charles-unreasonable-craft](charles-unreasonable-craft/)
- [charles-unslop](charles-unslop/)
- [charles-ux-animation](charles-ux-animation/)

Each folder includes its `SKILL.md`, `README.md`, and whatever else the source shipped with it (`references/`, `scripts/`, `kit/`, `style/`, `evals/`, `examples/`, fonts, agents).

## Path edits

None. No file in these folders was rewritten.

Each skill stands on its own. No `SKILL.md` points at a path outside its folder, such as `../../scripts` or a shared script at the root of charles-skills. Relative links that climb with `../` stay inside this directory:

- Sibling links such as `../charles-polish/` still resolve, because the nine folders sit next to each other here, as they did under `skills/design/`.
- `charles-create-graphics/kit/fusion/README.md` links to `../../references/fusion.md`, which is still that skill's own `references/fusion.md`.

`charles-polish/scripts/` already contains its own copies of the capture scripts owned by `charles-unreasonable-craft/scripts/` in the source (`web-frames.mjs`, `lib.mjs`, `sheet.mjs`, `edges.mjs`, `sim.sh`, `package.json`, `package-lock.json`). Those copies were left in place. Nothing was moved into `_shared/`.

The source repo's `scripts/eval.mjs` is what runs each skill's `evals/` cases. No file inside a skill points at it, so it was not copied. Re-running those evals means using that runner from a clone of charles-skills.

## How to re-sync

1. Clone https://github.com/LemonFace0309/charles-skills, or fetch it, and check out the commit you want. Record that full SHA.
2. Replace `skills/foundations/<skill-name>/` with `skills/design/<skill-name>/` for each skill listed above. Copy the nine skill folders only. Do not copy the other shelves (`drops`, `editing`, `qol`).
3. Replace `skills/foundations/LICENSE` with the source `LICENSE` if that file changed.
4. Search the new copies for a path that leaves the skill folder (`../..` into `scripts/`, `templates/`, `site/`, or another shelf). If a skill now depends on a repo-level file, copy that file into `skills/foundations/_shared/` and change only the relative path that points at it. Record every such edit in this file: the file, the old path, and the new path.
5. Do not modify artist or brand folders under `skills/` (anything outside `skills/foundations/`).
6. Confirm each `.cursor/skills/<skill-name>` symlink still points at `../../skills/foundations/<skill-name>`.
7. Update the commit SHA and the date in this file, and adjust the skill list if the shelf added or removed one.
