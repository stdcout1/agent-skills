# Upstream Attribution

The design catalogue, search engine, and reference material bundled with this skill come from [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) by Next Level Builder, which is MIT licensed.

Vendored from upstream, so re-syncing means replacing these paths rather than hand-editing them:

- Upstream skill version: **2.15.0** (`skill.json`)
- Upstream commit: `10228aa6ab781b803a3f3fe9e47c19344376d728`

| Path here (relative to the skill) | Upstream path |
|---|---|
| `scripts/`, minus `validate_data.py` and `tests/` | `.claude/skills/ui-ux-pro-max/scripts/` |
| `data/*.csv`, `data/stacks/*.csv` | `.claude/skills/ui-ux-pro-max/data/` |
| `quick-reference.md` and `pro-rules.md`, both inside `references/` | `.claude/skills/ui-ux-pro-max/references/` |

The two reference files are the only vendored text edited after copying: upstream's cross-links between them were rewritten from `references/<file>.md` to `<file>.md` so they resolve relative to `references/`, which is how this repository's link checker reads them. Content is otherwise unchanged.

Deliberately not vendored: upstream's Python test suite (`scripts/tests/`), its data validator (`scripts/validate_data.py`) and the provenance/icon/font-catalog JSON files those two read, and its own `SKILL.md`. None of them are loaded by the search or design-system scripts; they exist for upstream's own CI. The engineering sections of this skill's `SKILL.md` are written for this repository and are not from upstream.

Data counts quoted in `SKILL.md` (styles, palettes, font pairings, UX guidelines, icons, motion presets, charts, stacks) are upstream's published counts; if a re-sync changes them, update that sentence and `data/` together.

## License

MIT License

Copyright (c) 2024 Next Level Builder

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
