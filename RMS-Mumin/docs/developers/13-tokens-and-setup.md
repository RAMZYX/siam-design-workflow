# 13 · Tokens and setup

Every value in this book is a token. Code uses token names, never raw values.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Files

| File | What it is |
| --- | --- |
| `tokens/tokens.json` | Primitives, semantic tokens and scales, as data. |
| `tokens/tokens.css` | The same values as CSS variables. |
| `tokens/components.css` | Styles for every component (`ds-` classes). |
| `assets/icons/` | Every icon as an SVG file, plus a sprite. |

## Install

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Mulish:wght@400;500;600;700;800&display=swap">
<link rel="stylesheet" href="tokens/tokens.css">
<link rel="stylesheet" href="tokens/components.css">
```

The product has one light theme. LSD only mirrors the layout (`dir="rtl"`).

## Primitive and semantic tokens

Primitives hold raw values. Semantic tokens point to primitives and describe a job. Only semantic tokens appear in components.

## Token naming

Name a token by its job, not its colour.

| Family | Pattern | Example | Don't |
| --- | --- | --- | --- |
| Primitive | `<scale><step>` | `e600` | Use primitives directly in components |
| Surface | `<role>` | `ivory` | Hard-code white or black |
| Text | `ink, ink-<level>` | `ink-2` | Use text tokens as backgrounds |
| Brand | `brand, brand-<variant>` | `brand-deep` | Name a token after its colour |
| Status | `<status>, <status>-ink, <status>-tint` | `warn-ink` | Use status colours for decoration |
| Spacing | `space-<size>` | `space-lg` | Use one-off pixel values |
| Radius | `radius-<size>` | `radius-md` | Mix radius sizes inside one component |
| Shadow | `shadow-<purpose>` | `shadow-card` | Invent a heavier shadow |

## Rules in the codebase

- Define a token once and reuse it. Web and Mobile read the same values.
- Route colour through a named token; the app’s tokens are --e50 to --e950, --g50 to --g900, --ivory, --sand, --parchment, --page-bg, --border-soft, --border-card, --ink, --ink-2, --ink-3, --ink-faint.
- Use the spacing scale 4 · 8 · 12 · 16 · 24 · 32 · 48 and the type scale. Keep breathing room.
- Use logical properties (ms-/me-, ps-/pe-, start-/end-, text-start/end, border-s/e, rounded-s/e), never left or right. Directional icons get rtl-flip; always-LTR content gets dir="ltr".
- One primary (filled) button per screen; every other action is outlined or a text link.
- Known gap: tailwind.config.js still carries older values (ink #313131, danger #b23b3b, border #e7dfc9, surfaces #fffdf8 / #f8f4ea, status.green #2b7577, status.blue #2f6db9) that differ from the system. Raise before changing.
- Known gap: the Tailwind forest scale is offset from the --e scale (forest-700 is --e600; forest-600 #2b7577 is in no system step).
- Known gap: the Tailwind shadow-card is 0 1px 3px rgba(22,53,54,.06), 0 8px 24px -12px rgba(22,53,54,.12). The system value is the one in this book. Tailwind also has an undocumented shadow-sheet.
- Known gap: the system specifies a 2.5 px gold focus ring; the app’s dominant treatment is a teal ring-2 at 25–35% opacity.
- Known gap: prefers-reduced-motion is honoured in scoped blocks only, not globally.
- Known gap: PhoneScreen.tsx paints the web page #f6f4ef, where the system page canvas is #FAF7F2.
- Known gap: off-ramp colours exist on single screens (notification panel, Event Journey, City Selection, questionnaire and visa upload, grouped-member rows, Manage Reservations, Success modal, tour). Several are the same red or gold written as different hexes; a consolidation pass is open.
- Known gap: field labels are gold 600 (#8C7252), 14 px bold, uppercase. That is 4.37:1 on ivory, just under the 4.5:1 AA threshold for text that size (DESIGN.md quoted ~4.6:1). Decide whether to darken the label or accept it.
- Known gap: role badge tints disagree inside DESIGN.md. Foundations (3.7) give Registrant green, Dependent amber, Caregiver blue and Guardian violet; the Role badges component page says teal and gold tints for the first three and lists --purple-bg. The book follows the foundations; confirm.
- Known gap: the event card tag must read “Registration · Open / Done / Closed”, never “City selection open”.

## Keep in mind

- Text stays readable on its background: aim for 4.5:1, and use the approved pairs in the colour chapter.
- Gold 600 on ivory is 4.37:1, under the 4.5:1 AA threshold: use it for large text and fills, never small body text. Field labels use it today (a known gap).
- Every interactive element shows the 2.5 px gold focus ring, offset 2 px. Never set outline: none without an equal replacement.
- Fields keep a visible label; errors are written in words next to the field.
- Status, selection and validation never rely on colour alone.
- Icon-only controls have an accessible name; disabled controls say why.
- Touch targets are at least 44 × 44 px with 8 px between them, and nothing essential depends on hover.
- Honour prefers-reduced-motion, and check every screen in English and LSD.

## Updating the book

1. Edit the `BRAND` block in `index.html`.
2. Run `node tools/build.js`.
3. Add a row to the change log in `BRAND.changes` and rebuild.
