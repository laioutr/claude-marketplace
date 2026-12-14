---
name: design-critique
description: "Pre-handoff QA gate for designs on a Laioutr project. Validates a finished Figma design (or an export), or a page built in Laioutr Studio, against three gates: WCAG 2.1 AA (contrast, focus, keyboard, touch target, semantics), design-system consistency (only canonical tokens/components, no detached instances/hardcodes) and buildability (every region maps to defineSection/defineBlock + Vue). NOT for building — that is the ui-designer / create-layout. Delivers severity-separated findings (Critical/Warning/Nit) with before/after. Triggers: '/design-critique', 'review the design', 'is this AA-compliant', 'design review', 'can this go to code', 'accessibility check', 'design-system consistency check'. (DE: 'prüf das Design', 'ist das AA-konform', 'kann das in Code')"
---

# design-critique — pre-handoff QA gate

Validates a finished design **before** it goes live or is handed over to code. Does not write, does not build — it checks and reports.

## Sources (always load first)

Project-copy files live under `.claude/design-manager/` in the user's project; read the project copy first, never write into the plugin directory.

- `memory/patterns/accessibility-baseline.md` — WCAG 2.1 AA checklist + token contrast matrix
- `memory/design-system/tokens.md` + `components.md` + `atomic-structure.md` (project copies) + `color-scheme.md` — what is canonical (tokens, pages, theming modes)
- `memory/principles/design-principles.md` — quality bar
- Figma: `get_design_context`, `get_screenshot`, `get_variable_defs` of the node under review

## The three gates

### Gate 1 — WCAG 2.1 AA
- **Contrast:** text 4.5:1, large text/UI components 3:1. Check against the token contrast matrix.
- **Focus:** visible focus indicator on all interactive elements.
- **Keyboard:** logical tab order, no keyboard traps.
- **Touch target:** ≥ 44×44px for interactive elements.
- **Semantics:** clean heading hierarchy (one H1, no skipped levels), labels for inputs, meaningful alt concepts.

### Gate 2 — Design-system consistency
- **Only variable-bound** properties — no hardcoded hex/pixels, **no design styles** (color/text/effect).
- Semantic variables **alias to primitives** (no raw value in a semantic variable), modes correct (theme × color scheme × light/dark).
- New/changed values live as a **variable in the library** (the project's design-system file), not on the layer.
- **Component instances**, no detached copies. Sorted onto the **right atomic page** (alphabetical + side by side, clean on canvas + in the layer list).
- Naming vocabulary followed, no duplicates of existing UI-kit components.
- **Color architecture (mandatory, frequently missed):** `color schemes` = **purely semantic** (generic `text/*` / `background/*` / `icon/*` + STRING selectors). **All color assignments in `theme`** (component-owned `theme › <comp>/<variant>/*`). A component-specific color token in `color schemes` = **Critical**. Scheme awareness only via generic semantic tokens and/or a STRING variant selector.
- **Component-owned padding/radius (mandatory):** padding (4 sides) + radius (4 corners) bound to the component's own `<comp>/*` tokens, **not** generic `Spacing/*` / radius reused on the node. Missing → Warning.
- **0 orphans:** retired/renamed tokens have 0 consumers.

### Gate 3 — Buildability
- Every region maps to an existing or deliberately new component (`defineSection`/`defineBlock`).
- Responsive behaviour defined (mobile + desktop).
- No "painterly" elements that cannot be reproduced in code.

## On the platform: a page built in Studio, no Figma

The Laioutr Cockpit's AI Designer checks every task the AI Developer built, and a person may ask for the same review over
the Laioutr MCP server. Figma is not there; the gates are applied to Studio's data.

- **Read** the page with `studio_get_page_tree` and its props, and each global section it references once with
  `studio_get_section`, its `globalSectionId` passed as `sectionId`. The style tokens are `studio_get_style_tokens`; the
  project's languages are `project_list`'s `locales`. In the AI Designer's check this data arrives with the request.
- **Gate 1, as far as the props show it:** an image whose `alt` is missing, empty or only a file name (`hero.jpg`), in any
  language; a skipped heading level where a prop sets the level; a button without text.
- **Gate 2:** colours, type and spacing set through the theme's tokens and the sections' design options, not typed
  values; the corporate defaults of `memory/design-system/corporate-design.md` (header and footer as global sections,
  buttons `s`/`m`, no centered body text, media `fill`).
- **Gate 3:** every section and block is one the catalog has, in a slot that allows it.
- **Against its description** (the AI Designer's check): every part the description asks for is there in substance, the
  sections and blocks it names in its order, with the texts, colours, type, spacing and imagery it describes as far as the
  props can show them. A missing part, another order or a clear contradiction is Critical; a small difference of wording
  or a token close to the one described is no reason to send it back.
- **Languages**, in a project with several: a text of more than four words set for one language only (`static`, not
  `static-localized`; ids, paths, colours, links, names, phone numbers and email addresses are not texts), and values for
  a language the project does not have. These are the rules of the Operations Center's `design-reviewer`, so a page this
  check accepts is not flagged there.
- **Comparing with an original picture** (the deployed page beside the design it should look like): compare what a visitor
  sees, part by part from top to bottom: the layout (which parts there are, their order, alignment, width and how content
  is arranged in columns or rows), the colours (backgrounds, gradients, texts, buttons, borders: their hue, lightness and
  where each is used), the type (font, size, weight, case), the imagery (photos, illustrations, logos, badges, icons, and
  where they sit), the texts and buttons, and the spacing. A part of the original the page lacks is a difference, and so
  is a part the page has that the original does not. **Colours count as much as layout**: a flat colour where the original
  has a gradient or a picture, another hue, or a light background where the original is dark is a difference, never a
  detail. Name each difference concretely enough to rebuild it, never "looks different".

## Output

```
## Design critique: <design/node>
**Verdict:** ✅ Ready / ⚠️ Fix before handoff / ⛔ Blocked

### Critical (stops handoff)
- [Gate] <finding> → Fix: <before/after>

### Warning (fix before handoff)
- …

### Nit (optional)
- …

### Gate status
- WCAG 2.1 AA: ✅/⚠️/⛔
- Design-system consistency: ✅/⚠️/⛔
- Buildability: ✅/⚠️/⛔
```

> **If the report is saved as a file:** `${DESIGN_MANAGER_OUTPUT_DIR:-./design-manager-output}/<YYYY-MM-DD>/design-critique-<node>.md` — never into the plugin directory and never into `.claude/design-manager/` (that folder holds curated project knowledge only).

## Rule

- **Critical findings stop the handoff.** No design with a failed AA gate or an unmapped region goes to code.
- For fixes, go back to `create-layout` / `component-library-build` / `ui-designer` — the critique does not build itself.
