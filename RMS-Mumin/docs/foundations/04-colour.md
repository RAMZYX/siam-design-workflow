# 04 · Colour

Primitives are the raw palette. Semantic tokens give each colour a job. Designs and code use semantic tokens only.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Core colours

| Name | Token | Value |
| --- | --- | --- |
| Courtyard teal | `brand` | #216163 |
| Champagne gold | `cta` | #C28D3D |
| Page canvas | `paper` | #FAF7F2 |
| Ink | `ink` | #2C2721 |

## Semantic tokens

### Surface

| Token | Value | Use |
| --- | --- | --- |
| `paper` | canvas-100 (#FAF7F2) | Page canvas · code: --page-bg |
| `paper-deep` | sand-200 (#F0EAE0) | Recessed groups · code: --parchment |
| `card` | ivory-100 (#FCFBF7) | Card surface · code: --ivory |
| `sand` | sand-100 (#F8F4ED) | App background · code: --sand |
| `overview` | canvas-100 (#FAF7F2) | Behind grouped cards (alias of paper) |
| `scrim` | rgba(8,26,27,.5) | Behind dialogs. Teal-tinted, never neutral black. Value proposed: the app has no dialog scrim defined yet |

### Text

| Token | Value | Use |
| --- | --- | --- |
| `ink` | ink-900 (#2C2721) | Primary text, titles · code: --ink |
| `ink-soft` | ink-700 (#5B5142) | Secondary text · code: --ink-2 |
| `ink-muted` | ink-600 (#6F6759) | Placeholders and faint text · code: --ink-3 |
| `ink-faint` | ink-500 (#776C5A) | Faintest read text · code: --ink-faint |

### Border

| Token | Value | Use |
| --- | --- | --- |
| `line` | line-100 (#F0E6D2) | Inputs, soft dividers · code: --border-soft |
| `line-strong` | line-200 (#EBE2D1) | Card border, inner dividers · code: --border-card |
| `ring` | line-200 (#EBE2D1) | Card edge: 1 px warm border · code: --border-card |

### Brand

| Token | Value | Use |
| --- | --- | --- |
| `brand` | e600 (#216163) | Primary action: Continue, Confirm, the sticky footer action · code: --e600 |
| `brand-deep` | e700 (#1C494A) | Primary hover and pressed · code: --e700 |
| `brand-text` | e600 (#216163) | Links and the “Done” registration state |
| `brand-tint` | e100 (#E2EEEE) | Selected rows, icon chips · code: --e100 |
| `brand-tint-text` | e700 (#1C494A) | Text on brand-tint |
| `on-brand` | sand-100 (#F8F4ED) | Label on the teal fill (cream, not white) |
| `focus` | g500 (#C28D3D) | Focus ring: 2.5 px gold, offset 2 px |
| `cta` | g500 (#C28D3D) | Gold CTA: Register, whole-group action, invitation (a spice, never a base) · code: --g500 |
| `cta-deep` | g600 (#8C7252) | Gold labels and large text only · code: --g600 |
| `gradient-header` | linear-gradient(#102223, #163536, #216163) | App header: #102223 → #163536 → #216163 (angle set per component) |
| `gradient-gold` | linear-gradient(#E3C087, #C28D3D) | Gold CTA gradient: #E3C087 → #C28D3D (angle set per component) |

### Status

| Token | Value | Use |
| --- | --- | --- |
| `success` | ok-700 (#28623D) | Success text · code: --ok-ink |
| `success-tint` | ok-100 (#E4F2E9) | Success tint that sits on ivory |
| `success-solid` | ok-600 (#2E7648) | Solid success · code: --ok |
| `warning` | warn-700 (#7C561D) | Pending and warning text; time remaining in a window · code: --warn-ink |
| `warning-tint` | warn-100 (#F8EFDD) | Warning tint |
| `warning-solid` | warn-600 (#A85218) | Solid warning · code: --warn |
| `danger` | danger-700 (#8A3A2E) | Full and danger text · code: --danger-ink |
| `danger-tint` | danger-100 (#F8E9E7) | Danger tint |
| `danger-solid` | danger-600 (#AE4737) | Logout, cancel reservation, genuine errors only · code: --danger |
| `danger-line` | danger-600 (#AE4737) | Error borders |
| `on-danger` | white (#FFFFFF) | Label on the danger fill |
| `info` | info-700 (#315777) | Info text, the Swap action, Relay tag · code: --info |
| `info-tint` | info-100 (#E2EBF3) | Info tint |

### Roles

| Token | Value | Use |
| --- | --- | --- |
| `guardian` | violet-700 (#6D498D) | Guardian role tag only |
| `guardian-tint` | violet-100 (#EEE7F3) | Guardian role tag only |

### Allocation

| Token | Value | Use |
| --- | --- | --- |
| `usage-normal` | e600 (#216163) | Capacity meter fill while seats are available |
| `usage-warning` | warn-600 (#A85218) | Filling fast (template alias; confirm in Capacity meter) |
| `usage-spent` | danger-600 (#AE4737) | Capacity meter when full |

## Primitive palette

### Teal (brand)

| Primitive | Hex |
| --- | --- |
| `e50` | #F2F8F8 |
| `e100` | #E2EEEE |
| `e200` | #C6DCDB |
| `e300` | #A3C2C0 |
| `e400` | #7FA7A3 |
| `e500` | #3E5E5E |
| `e600` | #216163 |
| `e700` | #1C494A |
| `e800` | #163536 |
| `e900` | #102223 |
| `e950` | #0A1415 |

### Champagne gold (accent)

| Primitive | Hex |
| --- | --- |
| `g50` | #FAF7EF |
| `g100` | #F5ECDB |
| `g200` | #EDD8B6 |
| `g300` | #E3C087 |
| `g400` | #DBA95B |
| `g500` | #C28D3D |
| `g600` | #8C7252 |
| `g700` | #71593D |
| `g800` | #4B3C2A |
| `g900` | #2D241A |

### Warm surface and ink

| Primitive | Hex |
| --- | --- |
| `white` | #FFFFFF |
| `ivory-100` | #FCFBF7 |
| `sand-100` | #F8F4ED |
| `sand-200` | #F0EAE0 |
| `canvas-100` | #FAF7F2 |
| `line-100` | #F0E6D2 |
| `line-200` | #EBE2D1 |
| `taupe-300` | #B9B1A3 |
| `ink-900` | #2C2721 |
| `ink-700` | #5B5142 |
| `ink-600` | #6F6759 |
| `ink-500` | #776C5A |

### Status

| Primitive | Hex |
| --- | --- |
| `ok-600` | #2E7648 |
| `ok-700` | #28623D |
| `ok-100` | #E4F2E9 |
| `warn-600` | #A85218 |
| `warn-700` | #7C561D |
| `warn-100` | #F8EFDD |
| `info-700` | #315777 |
| `info-100` | #E2EBF3 |
| `danger-600` | #AE4737 |
| `danger-700` | #8A3A2E |
| `danger-100` | #F8E9E7 |

### Reserved pairs

| Primitive | Hex |
| --- | --- |
| `violet-700` | #6D498D |
| `violet-100` | #EEE7F3 |
| `clay-50` | #FCF6F3 |
| `orange-600` | #BD5F28 |

## Contrast

Ratios are computed from the hex values. Aim for 4.5:1 for text; below that, use the colour for labels and large text only.

| Pair | Colours | Ratio | Grade | Use |
| --- | --- | --- | --- | --- |
| Body text | #2C2721 on #FCFBF7 | 14.29:1 | AAA | Text on cards and the page |
| Secondary text | #5B5142 on #FCFBF7 | 7.51:1 | AAA | Descriptions and meta |
| Placeholder | #6F6759 on #FCFBF7 | 5.39:1 | AA | Placeholders and faint text |
| Faintest text | #776C5A on #FCFBF7 | 4.97:1 | AA | Fine print |
| Button label | #F8F4ED on #216163 | 6.48:1 | AA | Cream label on the teal primary |
| Teal text | #216163 on #FCFBF7 | 6.86:1 | AA | Links and the Done state |
| Success badge | #28623D on #E4F2E9 | 6.26:1 | AA | Badges and Open state |
| Warning badge | #7C561D on #F8EFDD | 5.73:1 | AA | Badges, Not open yet, time remaining |
| Info badge | #315777 on #E2EBF3 | 6.31:1 | AA | Badges, Relay tag |
| Danger badge | #8A3A2E on #F8E9E7 | 6.53:1 | AA | Full status |
| Guardian badge | #6D498D on #EEE7F3 | 5.81:1 | AA | Guardian role tag |
| Gold label | #8C7252 on #FCFBF7 | 4.37:1 | Large text only | Field labels today (14 px bold): just under AA. Large text only |
| Danger button label | #FFFFFF on #AE4737 | 5.59:1 | AA | Danger button |

## Rules

**Do**

- Use teal for structure and the one primary action on a screen; gold only for significance and invitation.
- Pair every status colour with an icon, a shape or a word.
- Keep surfaces warm: ivory cards on a sand ground, with low-contrast warm borders and teal-tinted shadows.
- Set time remaining in a window in warning ink (#7C561D), never red.
- Put a teal scrim (#081A1B) over a photograph that carries text; never neutral black or grey.

**Don't**

- Use gold for destructive or neutral actions, or for small body text on ivory.
- Use red for anything but genuine errors and destructive actions. Good news is never red.
- Use a hard grey line or a neutral grey shadow.
- Colour a Miqaat card with a strip along the top.
- Rely on colour alone to show status, selection or validation.
