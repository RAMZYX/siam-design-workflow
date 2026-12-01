# 09 · Motion

Calm and unhurried. Motion confirms a change and never performs.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Easing

| Name | Value | Use |
| --- | --- | --- |
| `ease` | cubic-bezier(0.22,0.68,0.24,1) | The app’s one easing (--ix-ease in index.css): interactions and entrances. |
| `linear` | linear | Only for continuous loops such as spinners. |

## Durations

| Duration | Use |
| --- | --- |
| 300 ms | Toast icon glyph draw |
| 520 ms | Toast icon ring draw |
| 2800 ms | Toast, default time on screen |
| 3800 ms | Card toast that closes itself |

Under reduced motion, everything renders in its final state.

## Patterns

- Functional only: a transition confirms an action or a change of state.
- Active is a 1 px press. Hover is web only: a slight darken (teal) or lift (gold). Disabled is 50% opacity.
- Honour prefers-reduced-motion. Today it is honoured in scoped blocks only, not globally (a known gap).
- Do not rely on hover or motion for anything essential.
