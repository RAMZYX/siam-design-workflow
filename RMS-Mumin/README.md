# RMS-Mumin Brand Book

Brand book and design system for the Mumin-facing Miqaat registration product (RMS). It is built from the Mumin design system (`design-system/index.html`, Miqaat registration app) and `DESIGN.md` (26 Nov 2026), checked against the app code, on the same standard brand book template as the QCS and Koach books. This folder is the single source of truth for how the Mumin product looks, sounds and behaves. If a mock-up, slide or old screen disagrees, **this folder wins**.

Open **`index.html`** in a browser.

## Structure

| Part | Chapters |
| --- | --- |
| 1 · Brand | Overview, Voice & writing, Logo |
| 2 · Foundations | Colour (with computed contrast), Typography, Spacing & layout, Radius & elevation, Iconography (52 Lucide icons), Motion |
| 3 · Components | 89 components in 7 groups: Forms & actions, Cards & events, Feedback & status, Navigation & overlays, Allocation, Guardian & invites, Layout & structure. Each has version, status, change log, anatomy, states, behaviour, content, responsive, accessibility, do and don't, and tokens. 13 have a live preview |
| 4 · Patterns & usage | Forms; Registration and allocation flow; Empty, loading & error; Showing status; Cards and events; Mobile and web; English and LSD (right to left); Do's & don'ts |
| 5 · Developers & governance | Tokens & setup (with the known gaps between the system and the app), Change history |

## One theme, two directions

The Mumin product has one light theme. English and Lisan ud-Dawat (LSD) use the same components, and LSD only mirrors the layout (`dir="rtl"`). So the template's "Product previews" switch is removed and `tokens.css` has no second theme.

## Folder

```
index.html           The book: BRAND data (Mumin), GUIDE data and the engine
tools/build.js       Regenerates everything below from index.html
tokens/              tokens.json, tokens.css, components.css   (generated)
assets/icons/        The icons the app imports + sprite.svg    (generated)
assets/logo/         miqaat-crest.svg
docs/                One Markdown file per chapter             (generated)
CHANGE-HISTORY.md    Book and component change logs            (generated)
```

## Sources

- `Miqaat-registration-v2/design-system/index.html`: the Mumin-facing design system (foundations and components).
- `DESIGN.md` (26 Nov 2026): the same system written out in full, updated to the current Mumin design.
- The app: `tailwind.config.js`, `src/index.css`, `public/figma/miq-crest-header.svg`, and the Lucide icons the source imports (`lucide-react` 1.52.0).

## What was checked, and what was found

The foundations in the design system and `DESIGN.md` agree (teal and gold ramps, surfaces, ink, status colours, radius, shadows, spacing). Every one of the 89 components in `DESIGN.md` is in the design system. These disagreements were found and are recorded in the book (Change history and "Rules in the codebase"). None was changed in the app.

1. **Contrast figures were wrong.** Ink on ivory is 14.3:1 (the doc said ~11.5), cream on teal 600 is 6.5:1 (~7.4) and gold 600 on ivory is 4.4:1 (~4.6). The book computes every ratio from the hex values.
2. **Gold field labels are just under AA.** Field labels use gold 600 (`#8C7252`), 14 px bold. At 4.37:1 that is below 4.5:1 for text that size.
3. **Border tokens are swapped in 32 places in the component token lists.** The foundations define `--border-soft` as `#F0E6D2` and `--border-card` as `#EBE2D1`; the component pages say the opposite. A few other tokens are mislabelled the same way (`--warn` given the ink value, `--sand` given the ivory value, `--ok` given `#3E5E5E`).
4. **Role badge tints disagree.** Foundations: Registrant green, Dependent amber, Caregiver blue, Guardian violet. The component page: teal and gold tints. The book follows the foundations.
5. **Lucide is in use.** The old design-system Iconography page says it is not a dependency; the app imports 52 Lucide icons.
6. **The app's `tailwind.config.js` still carries older values** (ink, danger, border, surfaces, `forest` scale, `shadow-card`, an undocumented `shadow-sheet`), a teal focus ring instead of the specified gold ring, `prefers-reduced-motion` in scoped blocks only, and `PhoneScreen.tsx` painting `#f6f4ef` instead of `#FAF7F2`.

## Not decided yet, and marked as proposed in the book

Logo minimum size and clear space, the dialog scrim value, the "Warm" personality trait, the capacity meter mapping for "filling fast", and the book owner. Component status is Stable for everything shipped; confirm with the owner.

## Template changes

The engine is the QCS template with small, generic additions, so it still works for any product: a `singleTheme` switch, a `spec` form for components (ordered sections, lists and tables written in Markdown), a computed Contrast table in the colour chapter, `uiIcons` (the few icons the book frame itself needs, kept out of the product's icon registry), and no frame when a component has no preview. Mumin-only component styles are the `mm-` classes in the components block.

## Changing the book

1. Edit the `BRAND` block in `index.html`.
2. Add a row to `BRAND.changes` (version, date, section, change, reason, owner, status) and a log line per component you change.
3. Run `node tools/build.js`.
4. The owner approves before the status moves to Published.

Owner: to be confirmed · Version 1.0 · 1 December 2026
