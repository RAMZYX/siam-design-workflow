# 11 · Patterns

Recurring combinations of components and the rules behind them.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Forms

- One column for most forms. Labels are uppercase noun phrases, always visible, with a one-sentence description that explains why.
- Fields are 48 px tall. The input value is 16 px so mobile browsers do not zoom.
- The error is “This field is required.” unless a field has a more specific problem, and it sits directly beneath the field.
- State the file type and size cap before the person uploads.
- One primary button per screen, pinned as a sticky footer on mobile.

## Registration and allocation flow

- Event journey milestones run: Registration, City, Zone, Raza, Seat, Pass, Miqaat.
- A step indicator shows where the person is and what is done; the members step carries its progress inline: “Members 0/3”.
- The success modal ends the registration with “Done”; it has no dismiss and moves the journey forward.
- Allocation hints are one sentence in two halves joined by an em dash: what happened, then what to do next. They name the city.

## Empty, loading and error

- Loading: use skeletons in the shape of the content, and an inline spinner with the label kept on a button.
- Empty: a full sentence that explains the blank, with the next step.
- Errors say what to do, not what failed, and never blame.
- A closed registration window is neutral; nothing is wrong.

## Showing status

- Registration status is a neutral chip with the word “Registration”, a 7 px dot and the state word; the dot and the word take the state’s colour.
- States: Done (teal), Open (success), Not open yet (warning, with a countdown below), Not eligible (warning, with the reason in words), Closed (neutral).
- Allocation states are Available, Selected, Pending, Full, Unavailable and Expired, each with a colour and a label, an icon or a shape.
- Time remaining is warning ink, never red. Red is for genuine errors and destructive actions only.

## Cards and events

- One shell for every card: ivory surface, warm 1 px border, 16–18 px radius, teal-tinted card shadow, lift on hover (web only).
- One clear title and one primary action per card. Status is a labelled pill.
- A gold border marks only the actively selected card.
- Never hide the event date or the capacity. Miqaat cards carry no coloured strip on top.

## Mobile and web

- Resize, don’t just shrink: swap dialogs for bottom sheets and pin the primary action as a sticky bottom CTA.
- Never scale a dense table down to phone width, and never rely on hover for anything essential.
- Never crowd two primary actions into a mobile footer. Side-by-side buttons that do not fit stack full width, main action on top.
- Check every screen at 1280 px and 375 px.

## English and LSD (right to left)

- English is the single source of truth. LSD reads right to left, so the same components mirror: there is no separate RTL design.
- Flips: text and page alignment, breadcrumb order, stepper direction, table column order, sidebar side, back and next arrows, edge icons and badges, toasts, menus, close buttons.
- Stays: brand marks and the crest, photos, non-directional icons, numbers, ITS IDs, phone and email, OTP digit order, date and time parts.
- Never changes: font sizes and weights, colours, component sizes, radius, shadows, spacing, hierarchy or breakpoints.
- Check every screen in both directions. Text with no LSD version stays English.
