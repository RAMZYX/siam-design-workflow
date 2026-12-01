# 07 · Radius and elevation

Corner radius, borders and shadows, and the rule for when to use each.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Radius

| Token | Value | Use |
| --- | --- | --- |
| `radius-xs` | 8px | Inputs, checkboxes, small tiles (6–8 px) |
| `radius-sm` | 14px | Buttons, chips, toasts (12–14 px) |
| `radius-md` | 18px | Cards and panels (16–18 px; Tailwind rounded-card is 16 px) |
| `radius-lg` | 22px | Bottom sheets, top corners (20–22 px) |
| `radius-full` | 9999px | Pills, badges, avatars, every button |

## Surface rule

Ivory surfaces with a warm 1 px border, floating on a sand ground. Depth comes from teal-tinted shadows, never neutral grey ones. Level 0 (inputs, rows) is flat; cards lift on hover on the web only. Level 0 · Flat, 1 · Card, 2 · Button, 3 · Overlay.

## Shadows

| Token | Value | Use |
| --- | --- | --- |
| `shadow-card` | `0 1px 3px rgba(22,53,54,.05), 0 10px 26px -14px rgba(22,53,54,.14)` | Level 1. Cards and panels |
| `shadow-btn` | `0 6px 18px -6px rgba(22,53,54,.18), 0 2px 6px 0 rgba(22,53,54,.06)` | Level 2. Buttons |
| `shadow-pop` | `0 22px 50px -18px rgba(22,53,54,.30), 0 8px 20px -10px rgba(22,53,54,.16)` | Level 3. Dialogs, menus and popovers |

## Borders

| Use | Token | Width |
| --- | --- | --- |
| Card edge | `ring` | 1 px |
| Divider | `line` | 1 px |
| Controls | `line-strong` | 1 px |
| Focus ring | `focus` | 2 px, 2–3 px offset |
