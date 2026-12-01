# 06 · Spacing and layout

Mobile first: the 390 px frame is the origin. A base-4 spacing scale and a fluid page from 640 px to 1920 px.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Spacing scale

| Token | Value |
| --- | --- |
| `space-xs` | 4 px |
| `space-sm` | 8 px |
| `space-md` | 12 px |
| `space-lg` | 16 px |
| `space-xl` | 24 px |
| `space-2xl` | 32 px |
| `space-3xl` | 48 px |

## Page layout

The 1240 px redlines are the design canvas; the live page is fluid from 640 px to 1920 px, and beyond that stays 1920 px wide and centred with the page background either side (--content-max). The app bar and page footer stay full width. Side gutters scale with clamp(1.25rem, 4vw, 2.5rem). Cards sit 16 px apart on phone and 20 px on web; page sections 32 px on phone and 48 px on web. Adjacent touch targets keep at least 8 px between them.

| Context | Columns | Gutter | Margin or maximum |
| --- | --- | --- | --- |
| Mobile (0–639 px) | 4 | 8 px | 16 px margins |
| Tablet (640–1023 px) | 8 | 16 px | Fluid clamp |
| Desktop (1024 px and up) | 12 | 24 px | 1240 design canvas · page cap 1920 |

| Measure | Value |
| --- | --- |
| Primary web / mobile switch | 640 px (Tailwind sm:) |
| Touch target | 44 × 44 px minimum |
| Button heights | 52 large · 46 medium · 34 small (pill, fully rounded) |
| Input height | 48 px |
| Sticky mobile footer button | Full width, radius 16, h-52 |

## Web and mobile

What is shared across platforms, and what is intentionally different.

| Area | Shared | Web | Mobile |
| --- | --- | --- | --- |
| Layout | Single column on mobile; multi-column, side rail and tables on desktop | Multi-column, side rail, tables, hover | Single column, bottom sheets, sticky CTA |
| Contextual choice | Same content | Dialog or popover | Bottom sheet |
| Primary action | One per screen | Inline button | Sticky bottom CTA |
| Touch target | At least 44 px | Hover affordances (never essential) | Larger rows |
| Navigation | Same destinations | Top nav and breadcrumb | Simplified, bottom-reachable |
