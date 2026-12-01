# 10 · Components

The full component library. Every component lists its version, status and change log, then purpose, anatomy, variants, states, behaviour, tokens and usage. Styles: `tokens/components.css`.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Library

Library v1.0.0 · 89 components · updated 1 Dec 2026. Versions follow major.minor.patch: major for breaking changes, minor for additions, patch for fixes.

| Component | Category | Version | Status | Updated |
| --- | --- | --- | --- | --- |
| [ITS lookup](#its-lookup) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Question option](#question-option) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Form field](#form-field) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [File upload](#file-upload) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Buttons](#buttons) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Icon buttons](#icon-buttons) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Links](#links) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Text input](#text-input) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Text area](#text-area) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Select](#select) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Date picker](#date-picker) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Search](#search) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Selection controls](#selection-controls) | Forms & actions | 1.0.0 | Stable | 1 Dec 2026 |
| [Reservation summary card](#reservation-summary-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Host city card](#host-city-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [My Preferred City card](#my-preferred-city-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Other Cities card](#other-cities-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Event / Miqaat card](#event-miqaat-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Upcoming card](#upcoming-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Member card](#member-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [City card](#city-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Zone card](#zone-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Registration card](#registration-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Miqaat Banner](#miqaat-banner) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Fasal Announcement](#fasal-announcement) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Miqaat pass card](#miqaat-pass-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Video Card](#video-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Guidelines PDF](#guidelines-pdf) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Action Card](#action-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Table](#table) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Event Journey Calendar](#event-journey-calendar) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Event Journey card](#event-journey-card) | Cards & events | 1.0.0 | Stable | 1 Dec 2026 |
| [Phase badge](#phase-badge) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Allocation hint](#allocation-hint) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Members chip](#members-chip) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Notification card](#notification-card) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Role badges](#role-badges) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Status indicators](#status-indicators) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Alerts](#alerts) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Toasts](#toasts) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Allocation status](#allocation-status) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Empty state](#empty-state) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Notification badge](#notification-badge) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Status Tracker](#status-tracker) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Important Notice](#important-notice) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [New Questions Card](#new-questions-card) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Loaders & skeletons](#loaders-skeletons) | Feedback & status | 1.0.0 | Stable | 1 Dec 2026 |
| [Success modal](#success-modal) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Notification Panel](#notification-panel) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Tour Coach Mark](#tour-coach-mark) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Tabs](#tabs) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Breadcrumb](#breadcrumb) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Chips](#chips) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Bottom sheet](#bottom-sheet) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Modal / dialog](#modal-dialog) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Tooltip](#tooltip) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [AI Assistant](#ai-assistant) | Navigation & overlays | 1.0.0 | Stable | 1 Dec 2026 |
| [Capacity meter](#capacity-meter) | Allocation | 1.0.0 | Stable | 1 Dec 2026 |
| [Allocation countdown](#allocation-countdown) | Allocation | 1.0.0 | Stable | 1 Dec 2026 |
| [Queue position](#queue-position) | Allocation | 1.0.0 | Stable | 1 Dec 2026 |
| [Step indicator](#step-indicator) | Allocation | 1.0.0 | Stable | 1 Dec 2026 |
| [Guardian transfer card](#guardian-transfer-card) | Guardian & invites | 1.0.0 | Stable | 1 Dec 2026 |
| [Invitation card](#invitation-card) | Guardian & invites | 1.0.0 | Stable | 1 Dec 2026 |
| [Guardian pill](#guardian-pill) | Guardian & invites | 1.0.0 | Stable | 1 Dec 2026 |
| [Guardian / caregiver badge](#guardian-caregiver-badge) | Guardian & invites | 1.0.0 | Stable | 1 Dec 2026 |
| [Pending acceptance](#pending-acceptance) | Guardian & invites | 1.0.0 | Stable | 1 Dec 2026 |
| [App Bar](#app-bar) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Page Shell](#page-shell) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Mobile CTA bar](#mobile-cta-bar) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Sticky Footer](#sticky-footer) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Split View](#split-view) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Card Grid](#card-grid) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Section Card](#section-card) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Form Grid](#form-grid) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Accordion](#accordion) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Divider](#divider) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Wizard](#wizard) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Detail Rail](#detail-rail) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Quick Actions grid](#quick-actions-grid) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Confirmed View](#confirmed-view) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Floating Pass panel](#floating-pass-panel) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Sticky action bar](#sticky-action-bar) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Sidebar allocation lists](#sidebar-allocation-lists) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Responsive swap](#responsive-swap) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Single-column page](#single-column-page) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Centred form page](#centred-form-page) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Full-bleed status page](#full-bleed-status-page) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Journey dashboard](#journey-dashboard) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |
| [Login landing](#login-landing) | Layout & Structure | 1.0.0 | Stable | 1 Dec 2026 |

## ITS lookup

`v1.0.0` · Stable · Forms & actions

“Add People to group” — the 8-digit ITS search that finds a mumin and adds them to the registration. One input, one gold search button, and four possible answers underneath: a match, a linked guardian + dependent group, no match, or a validation error.

**Variants:** Empty — the resting state · Focused — web only (teal border, white fill, 3px ring) · Error — invalid or duplicate ITS · Match found — single member · Match found — guardian + dependents, added together · No members found

**Anatomy**

- **Card** — radius 16 · border #EBE2D1 · bg white · p-20 · shadow 0 4px 18px −10px rgba(22,53,54,.16)
- **Heading** — Marcellus — web **22 / 26** +0.2px, mobile **20 / 28** — #163536
- **Field row** — mt-16 (mobile mt-12) · gap-10 (mobile 9)
- **Input shell** — h-48 · flex-1 · radius 12 · border 1px #EBE2D1 · bg #FCFBF7 · overflow-clip
- **Input text** — web 15px, inset 13px · mobile **16px**, inset 11px · #2c2721 · maxLength 8 · inputMode numeric
- **Placeholder** — “Enter 8-digit ITS ID” — web #6F6759 · mobile **#6f6759**
- **Search button** — 48px circle · gradient #E3C087 → #C28D3D · shadow 0 6px 22px −8px rgba(22,53,54,.18) · aria-label “Search” · active opacity .8
- **Error row** — mt-8 · gap-6 · 14px filled #AE4737 circle with a white “!” · 12 / 16 · 500 · #AE4737
- **Result card** — mt-12 · radius 16 · border #EBE2D1 · bg white · p-20 (sm:24) · shadow 0 10px 28px −12px rgba(22,53,54,.28) · fadeInUp 320ms
- **Match badge** — 16px circle-check stroked #28623D · label 13px / 700 #28623D — “Match found”
- **Avatar** — 72px circle · bg #216163 · initials 26px / 700 white
- **Name / meta** — mt-14 · 17px / 700 #163536 — meta mt-4 · 13.5px #5B5142 · “{Gender} · Age {n} · ITS {8 digits}”
- **Add button** — h-46 · radius-full · gradient #E3C087 → #C28D3D · px-30 · 15 / 700 #1C494A · 18px person-add glyph
- **Linked banner** — radius 10 · bg #E2EBF3 · px-12 py-9 · 12.5 / 700 #315777 — “Guardian + dependent · added together”
- **Linked footer** — border-t #F0EAE0 · pt-16 · “{n} members” 13px / 600 #5B5142 opposite the Add button
- **No results** — mt-12 · radius 16 · **border dashed** #EBE2D1 · bg #F8F4ED · px-20 py-26 · centred · 22px magnifier #B9B1A3

**States**

- **Empty** — Placeholder only; the search button is always enabled
- **Typing** — Digits only, capped at 8 by maxLength
- **Focused — web** — border #216163 · bg #FFFFFF · ring 3px #216163 at 12% · 200ms
- **Hover — web** — border #EBE2D1 → #EDD8B6
- **Focused — mobile** — **No styling at all** — the browser’s own focus ring is what shows
- **Error** — Input border #AE4737 + the red row beneath · noticeIn 320ms
- **Match — single** — Centred avatar card with the Add button
- **Match — linked** — Teal banner, one row per person, and a member count in the footer
- **No match** — Dashed empty-state card — never a blank area

**Behaviour**

- Search is explicit: it fires on the gold button or on **Enter**, never as you type. An 8-digit ID is a lookup, not a filter.
- Two validation errors precede any lookup — **“Please enter a valid 8-digit ITS ID.”** when the length is not 8, and **“This member is already in your list.”** when the ITS is already in the group.
- The three outcomes are mutually exclusive: a result card, a no-match card, or an error row. Setting any one clears the other two.
- A member with linked dependents cannot be added alone — the Add button takes the **whole group**, because the group is the smallest allocatable unit.
- A search that returns nothing renders the dashed “No members found” card, never an empty region.
- Adding clears the input and every result state, so the field is ready for the next ITS.

**Content**

- The placeholder states the exact format: “Enter 8-digit ITS ID”.
- Errors say what to do — “Please enter a valid 8-digit ITS ID.” — and the duplicate case names the real reason: “This member is already in your list.”
- Meta is always “{Gender} · Age {n} · ITS {id}”, middot-separated, in that order.
- The empty state offers a next step: “Try searching with a different ITS ID or member name.”
- “Match found” is the confirmation, not “Success” or “Found 1 result”.

**Responsive**

- Web (≥640px): the card sits in the left sidebar of the two-panel Add-People layout — heading 22 / 26, input text 15px inset 13px, and a full focus treatment (teal border, white fill, 3px ring) plus a hover border.
- Mobile (<640px): the card is full-width in the page flow — heading 20 / 28, input text **16px** inset 11px, a darker #6f6759 placeholder, and **no focus or hover styling**.
- The 48px input and 48px search button are identical on both, so the control row never changes height.
- The result, no-result and error blocks are byte-identical between branches — only the field row above them differs.

**Accessibility**

- The search button carries **aria-label="Search"**; its glyph is decorative.
- Enter submits, so the search is reachable without the mouse.
- **inputMode="numeric"** brings up the number pad on mobile, and **maxLength 8** makes over-typing impossible.
- Mobile input text is **16px**, which prevents the iOS zoom-on-focus (DESIGN.md §4).
- “Match found” pairs its green with a check glyph and a word; the error pairs red with a filled “!” and a sentence.
- **The mobile branch has no focus style.** Its shell defines only default and error borders, and the input sets **outline-none** — so keyboard focus falls back to the user agent’s own ring (the blue outline seen in testing) rather than the system’s. The web branch does define one. Reconciling the two is.
- The input has no **<label>** — the placeholder is its only description, against.
- The error row is not in a live region, so it is not announced when it appears.

**Tokens**

- `--border-soft` — #EBE2D1 — card and input border
- `#FCFBF7` — Input fill — not in DESIGN.md
- `--g300 → --g500` — #E3C087 → #C28D3D — search button and Add button
- `#1C494A` — Add-button ink
- `--e600` — #216163 — avatar fill · web focus border and ring
- `#28623D` — “Match found” — not --ok #3E5E5E
- `#AE4737 / #AE4737` — Error border and text — a **fourth and fifth** red, distinct from --danger #AE4737
- `#E2EBF3 / #315777` — Linked-group banner (= --info-bg / --info)
- `#EBE2D1 / #F8F4ED / #B9B1A3` — No-results card
- `#6f6759 / #6F6759` — Placeholder — two different inks between platforms

**Do**

- Keep the search explicit — button or Enter.
- Keep mobile input text at 16px.
- Add a linked guardian and dependent together, never separately.

**Don't**

- Don’t search as the user types — an ITS is a lookup, not a filter.
- Don’t show a result card and an error row at once.
- Don’t leave a failed search as a blank area — use the dashed card.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Question option

`v1.0.0` · Stable · Forms & actions

The full-width bordered row the questionnaire uses for every choice — Yes/No, accommodation type, travel mode, dietary needs. The whole row is the control, not just the mark beside the label, so an elderly user never has to hit a 20px target.

**Variants:** Radio — unselected · Radio — selected (label goes 700, border teal, fill #E4F2E9) · Radio — error (the field was left empty on submit) · Checkbox — unselected · Checkbox — selected · Checkbox — error · Yes / No pair — the recurring gating question · With the error line beneath

**Anatomy**

- **Row** — min-height **52px** · w-full · radius 12 · border 1px · px-14 py-10 · gap-10 · text-left
- **Default** — border #EBE2D1 · bg #FFFFFF — hover border #B9B1A3 · bg #FCFBF7
- **Selected** — border **#216163** · bg **#E4F2E9**
- **Error** — border #EFC9C6 · bg #F8E9E7 — hover border #EFC9C6
- **Radio mark** — 22px · from /figma/radio-checked.svg · radio-unchecked.svg
- **Checkbox mark** — 20px · from /figma/checkbox-checked.svg · checkbox-blank.svg
- **Label** — 14 / 20 · #2c2721 — weight **400 → 700** when selected
- **Yes / No pair** — mt-8 · grid-cols-2 · gap-10
- **Error line** — FieldError — mt-6 · 12px / 600 · #AE4737 · “This field is required.”

**States**

- **Default** — Sand border on white
- **Hover — web** — Border warms to #B9B1A3 and the fill to #FCFBF7
- **Selected** — Teal border, mint fill, and the label steps to 700
- **Error** — Rose border and fill — set only after the user has tried to continue
- **Error + hover** — Border deepens to #EFC9C6
- **Selected after error** — The error styling is dropped entirely — selection wins

**Behaviour**

- The whole row is a **<button>**. The mark is an image inside it, never the hit area — this is applied to form controls.
- Selection changes **three** things at once: border colour, fill, and the label’s weight. That is what makes it survive grayscale.
- The error state appears only after a submit attempt, never while the user is still filling the form in — an empty field is not an error until they try to move on.
- A checkbox row is the same component as a radio row with a different mark; there is no separate multi-select treatment.
- Yes/No is always a two-column grid, never a stacked pair or a switch — the recurring gating question reads identically everywhere it appears.

**Content**

- Option labels are short noun phrases in sentence case: “Shared Accommodation”, “Personal Vehicle”, “Wheelchair Assistance”.
- The gating question is always exactly “Yes” and “No”, in that order.
- The error line is fixed copy — “This field is required.” — and never names the field, because it sits directly beneath it.

**Responsive**

- Identical on both platforms — **min-height 52px**, 12px radius, 14/20 label. Nothing shrinks, because this is the densest reading surface in the product.
- Options stack full-width in a single column; only the Yes/No pair is a 2-column grid, at every width.
- On web the row gains a hover treatment; on mobile it is tap-only.
- Inside a section card the rows inherit the card’s 18px (mobile) / 22px (web) padding, so the row width changes but its height never does.

**Accessibility**

- A real **<button>** per option — keyboard-reachable and activatable with Enter/Space.
- Minimum height **52px**, comfortably over the 44px floor.
- Selection is border + fill + weight, never colour alone.
- Error is a rose row **plus** a written line beneath — never the tint on its own.
- The mark images carry **alt=""**, correctly, because the label beside them is the accessible name.
- The rows are plain buttons with no **role="radio"** / **role="checkbox"** and no **aria-checked** or group semantics, so a screen reader hears a list of buttons rather than a choice set —.

**Tokens**

- `--e600` — #216163 — selected border
- `#E4F2E9` — Selected fill — not in DESIGN.md
- `--border-soft` — #EBE2D1 — resting border
- `#B9B1A3 / #FCFBF7` — Hover border and fill
- `#EFC9C6 / #F8E9E7 / #EFC9C6` — Error border, fill, hover
- `--danger` — #AE4737 — the error line
- `--ink` — #2c2721 — label ink (Figma card-name ink, not --ink #2c2721)

**Do**

- Keep the whole row tappable.
- Change border, fill and weight together on selection.
- Show the error only after a submit attempt.

**Don't**

- Don’t shrink the row below 52px to fit more options.
- Don’t use a switch for the Yes/No question.
- Don’t rely on the rose tint alone to signal a missing answer.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Form field

`v1.0.0` · Stable · Forms & actions

The wrapper every questionnaire answer sits in — a gold uppercase label, an optional required asterisk, an optional NEW badge, the control, and a red line underneath when it is left empty. Plus the numbered section card that groups them.

**Variants:** Label — plain · Label — required (red asterisk) · Label — admin-added question (NEW badge) · Text input — default · Text input — invalid · Text input — read-only · Field with the error line · New-question wrapper — gold tint until answered · Section card — the group these sit in

**Anatomy**

- **Label** — 13px · 700 · uppercase · +0.6px · **#8C7252**
- **Required mark** — A literal “ *” in #AE4737, appended to the label
- **NEW badge** — ml-8 · h-17 · radius-full · bg #F8EFDD · px-8 · 10px / 700 uppercase +0.4px · #7C561D
- **Description** — mt-4 · 13 / 19 · #6F6759 — used where the question needs a sentence of context
- **Text input** — mt-8 · h-48 · radius **8** · border #EBE2D1 · bg white · px-15 · **16px** value · placeholder #6F6759
- **Text input — invalid** — border #EFC9C6
- **Text input — read-only** — bg #F8F4ED · rendered readOnly, not disabled
- **Error line** — mt-6 · 12px / 600 · #AE4737
- **New-question wrapper** — radius 12 · border #E3C087 · bg #F8EFDD · p-12 — drops away once answered
- **Section card** — radius 16 · border #EBE2D1 · bg white · p-18 (sm:p-22) · Marcellus 17 / 24 #163536 heading · body mt-16, gap-16
- **Section — grid mode** — Drops the leading number and adds shadow 0 4px 18px −10px rgba(22,53,54,.16)

**States**

- **Default** — Gold label, sand-bordered control
- **Required** — Red asterisk on the label — before any submit attempt this is the only signal
- **Error** — Control border turns rose **and** the red line appears — only after a submit attempt
- **New question** — Whole field wrapped in a gold-tinted box with a scroll-target id, until it is answered
- **Read-only** — #F8F4ED fill; the value is still selectable text

**Behaviour**

- The input value is **16px** — deliberately, because anything smaller makes iOS Safari zoom on focus (DESIGN.md §4).
- The required asterisk is always present; the red line is not. The asterisk says “this will be needed”, the line says “you skipped it”.
- A NEW field carries a scroll-target id so the edit-form screen can jump straight to it, and keeps its gold tint **until answered** — the tint is progress, not decoration.
- Read-only fields use **readOnly**, not **disabled**, so their text stays selectable and readable.
- The section card is numbered by default; a caller opting into **grid** drops the number and gains a shadow, so the same sections can stack as a denser application form.

**Content**

- Labels are uppercase noun phrases, no ending punctuation: “UPLOAD YOUR VISA”, “TRAVEL MODE”.
- Descriptions are one sentence and explain _why_: “A valid visa copy (PDF) is required to confirm eligibility for this Miqaat.”
- The error is always “This field is required.” unless a field has a more specific problem.
- Section headings are short and numbered in the default layout.

**Responsive**

- Label, control and error are identical on both platforms — only the section card’s padding changes, **18px mobile → 22px web**.
- The input stays **48px tall with 16px text** at every width; it is never compressed on mobile.
- Sections stack in one column by default; the opt-in grid mode lets them sit two-up on wide screens.
- The NEW wrapper’s 12px padding is the same on both, so a highlighted question does not reflow between platforms.

**Accessibility**

- The gold label is 13px uppercase — at ~4.6:1 on white it clears AA for a label but not for body text, which is exactly the use DESIGN.md §5.5 permits.
- Required is marked by an asterisk **and**, once submitted, a written sentence.
- The error line is real text under the field, not a tooltip.
- 16px input text avoids the iOS zoom trap.
- The labels are **<p>** elements, not **<label>**, and are not tied to their control with **htmlFor** — so tapping a label does not focus the field and a screen reader will not pair them. Against.
- “New” is conveyed by a badge and a tint; the badge text carries it, so the tint alone is not load-bearing.

**Tokens**

- `--g600` — #8C7252 — the field label
- `#AE4737` — Required asterisk — not --danger
- `#F8EFDD / #7C561D` — NEW badge
- `#E3C087 / #F8EFDD` — New-question wrapper
- `--border-soft` — #EBE2D1 — input + section border
- `#EFC9C6` — Invalid input border
- `#F8F4ED` — Read-only fill
- `--danger` — #AE4737 — the error line
- `--e800` — #163536 — section heading

**Do**

- Keep input text at 16px so mobile Safari does not zoom.
- Show the asterisk always and the red line only after a submit attempt.
- Let the NEW tint fall away once the question is answered.

**Don't**

- Don’t drop the label to a placeholder —.
- Don’t use disabled where read-only is meant.
- Don’t put the error in a tooltip or a toast; it belongs under the field.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## File upload

`v1.0.0` · Stable · Forms & actions

The visa upload — a dashed gold drop zone that becomes a file row once something is attached. It is the only file input in the product, and there is no file backend behind it: the PDF is read client-side and stored as base64.

**Variants:** Empty — the dashed drop zone · Uploading · Uploaded — the file row with Download and Remove · Error — wrong type · Error — too large · Compact — inside a questionnaire section · Full card — on Event Details

**Anatomy**

- **Full card** — w-full · radius 18 · border **2px** #EBE2D1 · bg #FCFBF7 · p-16 · shadow 0 6px 22px −8px rgba(22,53,54,.18), 0 2px 8px −4px rgba(22,53,54,.1)
- **Full card title** — 14 / 20 · 700 · #2c2721 — “Upload your visa”
- **Compact label** — 13px · 700 · uppercase · +0.6px · #8C7252 — the same FieldLabel idiom as every other question
- **Description** — mt-4 · 13 / 19 · #6F6759
- **Drop zone** — mt-14 (compact mt-8) · w-full · radius 12 · border **2px dashed** #E3C087 · bg #FCFBF7 · px-14 py-20 · gap-6 · centred — hover border #C28D3D · disabled opacity .6
- **Cloud icon** — 22px · stroked #8C7252 at 1.6
- **Drop-zone label** — 13 / 18 · 700 · #216163 — “Tap to upload visa (PDF)”
- **Size hint** — 11 / 15 · #6F6759 — “Max 4.0 MB”
- **File row** — mt-14 (compact mt-8) · radius 12 · border 1px #EBE2D1 · bg white · px-12 py-10 · space-between
- **PDF glyph** — 20px · stroked #AE4737 with a “PDF” label baked into the SVG
- **File name / meta** — 13 / 18 · 700 · #2c2721, truncates · meta 11 / 16 · #6F6759 — “{size} · Uploaded {date}”
- **Download** — h-30 · radius 8 · border #EBE2D1 · px-10 · 12px / 700 · #216163 — hover border #C28D3D
- **Remove** — h-30 · radius 8 · border #EFC9C6 · px-10 · 12px / 700 · #AE4737 — hover bg #FCF6F3
- **Error line** — mt-8 · 12 / 17 · 600 · #AE4737

**States**

- **Empty** — Dashed drop zone with the cloud, label and size hint
- **Uploading** — Label swaps to “Uploading…”; the control is disabled at opacity .6
- **Uploaded** — Drop zone is **replaced** by the file row — the two never show together
- **Error — type** — “Please upload a PDF file.”
- **Error — size** — “File is too large — max 4.0 MB.”
- **Error — unreadable** — “Could not read that file — please try again.”
- **Hover — web** — Dashed border deepens #E3C087 → #C28D3D

**Behaviour**

- Accepts **PDF only**, capped at **4 MB**. The cap is small on purpose: the file is base64-encoded into localStorage, so a large one would blow the storage quota.
- There is **no file backend**. Upload and download are simulated entirely client-side — the file is read with FileReader and stored as a data URL.
- The real **<input type="file">** is hidden; the visible control is a button that clicks it. The input’s value is reset after every pick so re-selecting the same file still fires.
- Uploading against one event makes that event active first, so the document is always saved to the right journey even if a different event was being edited.
- The drop zone and the file row are mutually exclusive — there is exactly one state visible at a time.
- Type is checked by MIME **and** by the .pdf extension, so a file with a missing MIME type still passes.

**Content**

- State the type and the cap before the user picks, not after.
- Errors say what to do: “Please upload a PDF file.”, not “Invalid file”.
- The file row shows the size and the upload date, so a stale document is obvious.
- “Remove” is the destructive label — never “Delete” — and it needs no confirmation, since re-uploading is trivial.

**Responsive**

- The control is identical on both platforms — same dashed zone, same 12px radius, same 20px vertical padding.
- Only the container changes: the **full card** (radius 18, 2px border, tinted #FCFBF7) on Event Details, and the **compact** form — no card at all — inside a questionnaire section that already provides one.
- Compact tightens the gap above the control from 14px to 8px; nothing else moves.
- The file row’s Download and Remove stay side by side at every width; the file name truncates instead of wrapping them.

**Accessibility**

- The visible control is a real **<button>**; the file input is hidden but still the actual mechanism.
- Errors are written sentences under the control, never a tooltip or a toast.
- Download is a real **<a download>**, so it behaves like a link.
- The label states the accepted type and the limit up front — “Tap to upload visa (PDF)” and “Max 4.0 MB” — rather than only failing afterwards.
- The drop zone is 111px tall, far over the touch floor.
- The error is not in a live region, so a screen reader is not told when an upload is rejected —.
- Copy says “Tap to upload” on both platforms, including desktop where it is a click —.

**Tokens**

- `#E3C087 / --g300` — Dashed border
- `#C28D3D / --g500` — Dashed border on hover
- `#FCFBF7` — Drop-zone fill — not in DESIGN.md
- `--g600` — #8C7252 — the cloud glyph and the compact label
- `--e600` — #216163 — drop-zone label · Download
- `--ivory` — #FCFBF7 — full-card fill
- `#AE4737` — PDF glyph
- `#AE4737 / #EFC9C6 / #FCF6F3` — Remove and error — a third red, distinct from both --danger and #AE4737
- `Limit` — 4 MB · PDF only

**Do**

- State “PDF” and “Max 4.0 MB” before the user picks.
- Replace the drop zone with the file row — never show both.
- Use the compact form inside a section that already has a card.

**Don't**

- Don’t raise the 4 MB cap — it is a localStorage limit, not a UI choice.
- Don’t confirm a Remove; re-uploading is one tap.
- Don’t nest the full card inside a questionnaire section — that is a double border.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Buttons

`v1.0.0` · Stable · Forms & actions

Buttons trigger an action — register, reserve, confirm, invite. Hierarchy is strict: one teal primary action per view, everything else steps down.

_The primary teal pill carries the single most important action on a screen._

**Variants:** Primary — teal pill · Gold — invitation / honoured · Outline — secondary · Sticky confirm · Danger · Ghost · Swap — teal outline · move one reservation · Swap all — teal solid · move every reservation at once · Outline — page entry · desktop (Event timeline) · Gold — page entry · mobile sticky footer (Event timeline) · AI — Ask Help (conversational help launcher)

**Anatomy**

- **1. Container** — Fixed-height pill (46–52px) · radius 999px — FULLY ROUNDED for every button: primary, gold, outline, danger, confirm sheets, sticky footer, small 34–40px actions and text buttons (21 Oct 2026; was 14px for gold/confirm). Cards, inputs, option rows and the preferred-city slot cards keep their corner radius.
- **2. Label** — Mulish 700 · 14–16px · +0.2 tracking
- **3. Leading icon** — Optional 18–20px line icon, only when it speeds recognition
- **4. Surface** — Teal gradient · gold gradient · outline · or solid per variant
- **5b. Swap sizing** — Both swap actions are h-34 · radius-full · px-16 · 13 / 700 with a 15px exchange glyph. **Swap** (one reservation) is _outlined_ — border 1px #315777 on white, hover #F2F8F8. **Swap all** (every reservation) is _solid_ #315777 with white ink and shadow 0 4px 14px −6px rgba(22,53,54,.3). Both use active:scale(.97).
- **6. Page-entry sizing** — The Event-timeline entry is the one action that changes variant by platform — desktop **outline** h-48 · radius full · border 1px #216163 · 15 / 700 #216163 · gap-10 · px-20 · hover #F2F8F8; mobile **gold** h-52 · w-full · radius full · bg #C28D3D · 15 / 700 #163536 · shadow 0 16px 36px −14px rgba(22,53,54,.4) · active scale .99
- **5. Focus ring** — 2.5px gold ring, 2px offset

**States**

- **Default** — Resting token colours + shadow
- **Hover** — Slight darken (teal) / lift (gold) — web only
- **Active** — 1px press translate
- **Focus-visible** — 2.5px gold focus ring
- **Disabled** — 50% opacity, no pointer
- **Loading** — Inline spinner, label retained, disabled until settled

**Behaviour**

- One teal primary action per view — every additional action steps down a variant.
- Destructive actions use the danger variant and always confirm first (sheet / dialog).
- Buttons act; they never navigate — use a link for navigation.
- An icon joins the label only when it genuinely speeds recognition.
- **Teal is the swap colour.** Moving an existing reservation is neither a primary action nor a destructive one, so it takes #315777 rather than teal or gold — it must never read as “done”, which is what the teal Selected pill means. Outline moves one member; solid moves everyone, and the two never render at the same time as “Select all”.
- A single action may **change variant** across platforms when its placement changes. The Event-timeline entry is outline on desktop, where it sits inline in the Miqaat Detail right column, and gold inside the mobile sticky footer — gold because it is the only action there, and a second teal pill beside the primary CTA would break. This is a placement decision, not a separate component.

**Content**

- Verb-first, object second: “Confirm registration”, “Invite mehmaan”, “Remove member”.
- Sentence case, no ending punctuation.
- Destructive labels name what changes — “Leave city”, never “Are you sure?”.

**Responsive**

- On mobile the primary action pins to a sticky bottom CTA.
- Full-width on mobile forms; inline on desktop.
- If a label clips, shorten the text — never the button.
- When a button moves into the mobile sticky footer it takes that footer’s geometry — full-width, radius 16, h-52 — not its desktop shape. See **Sticky Footer**.

**Accessibility**

- Real **<button>** element — keyboard and screen-reader support for free.
- Visible gold focus ring on every variant.
- Label contrast clears AA on all surfaces (cream on teal ~7.4:1).
- Disabled uses the disabled attribute, never colour alone.
- Minimum target 44×44px.

**Tokens**

- `--e600` — #216163
- `--g500` — #C28D3D
- `--radius-full` — 9999px
- `--radius-sm` — 14px
- `--shadow-btn` — 0 6px 18px -6px rgba(22,53,54,.18)
- `#C28D3D` — Event-timeline gold — a **flat** fill, not the #E3C087 → #C28D3D gradient the Gold variant uses, and in no ramp
- `#163536` — Its label ink — not in the --e* ramp
- `12px / 16px` — Its radii — neither is the documented 14px button radius
- `#315777 / --info` — Swap and Swap all
- `#F2F8F8` — Swap hover — not in DESIGN.md

**Icon placement, sizes and real inventory**

Four icon placements across every hierarchy and three sizes. Miqaat has no formal Large / Medium / Small scale today — see the real inventory below — so these three map onto the most consistent heights already shipping: 52px (StickyFooter primary CTA), 46px (gold / chat CTAs) and 34px (the City / Zone action-chip family). Identical on web and mobile for full CTAs; the one platform difference is flagged in the inventory below.

**Every height actually shipped**

Also in circulation: **icon-only square buttons** at 48 / 28 / 26 / 24 / 22 / 20px — every one rounded-full . This doc claims a 44px icon-button standard elsewhere; none was found at exactly 44px in the shipped code, and most close / remove ✕ buttons sit at 26px or smaller. **Padding-only rows and text links** (“Go back”, “Change”, “View all”, “Mark all as read”) render at roughly 18–21px with no padding buffer, also under the floor. **Card-style selectable buttons** (city cards, allocation option cards) are sized by content, from 60px up — a separate identity from the CTA scale above, not a floor violation.

| Height | Radius | Type | Where | Note |
| --- | --- | --- | --- | --- |
| 54px | rounded-full | — | gold CTA | Duplicates the 50px gold CTA in the same file — |
| 52px | 14px | 15 / 700 | StickyFooter primary CTA, confirm sheets, Submit / Save / Done | The most consistent button in the app — used as “Large” above |
| 50px | full | 14–15 / 700 | MiqaatDetail & MiqaatList hero and banner CTAs | 2px off the 52px reference for no documented reason |
| 46px | full | 14–15 / 700 | AskHelp chat actions, Invite / Add gold CTAs | Matches the doc’s stated 46px profile — used as “Medium” above |
| 44px | full | 14 / 700 | MiqaatList `btnBase` family, guardian-transfer CTA | Meets the touch floor exactly |
| 42px | full / 12px | 14 / 700 | ArazCard, InviteMehmaanCard, RazaStatusCard and three other one-offs | Five components landed on the same value independently — no shared class |
| 40px | full / 12px | 13–14 / 700 | City & relay dropdown triggers, Review “Edit” |  |
| 38px | full / 10–12px | 13–14 / 700 | HostCityMove labels, MiqaatList swipe actions, Araz Add / Edit |  |
| 36px | full / 10px | 13–14 / 700 | AddPeople Cancel / Edit, ZoneAllocation “Change zone”, bell & logout icon buttons (36×36) |  |
| 34px | full | 12.5–13 / 700 | The single most common explicit height — City / Zone / Host-city Select, Swap and Reserve chips | Used as “Small” above |
| 32px | full | 12–13 / 700 | Zone & City “Remove all” / “Swap all” compact rows |  |
| 30px | full | 12–12.5 / 700 | City Selection “Select / Request” (one instance), HostCityMove “Cancel request”, Visa “Remove” | **Below the 44px touch floor** |
| 28px | full / 8px | 12 / 600 | City Selection compact card chips, Notification filter chip | **Below the floor** |
| 24px | full / 12px | 12 | AddPeople “Assign” chip, PreferredCity “Skip” chip | **Below the floor** |

**Do**

- One teal primary per view; paint secondary as outline.
- Use gold only for invite / honoured actions.
- Confirm destructive actions first.

**Don't**

- Don’t place two teal primaries together.
- Don’t use gold for neutral or destructive actions.
- Don’t use a button for navigation.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Icon buttons

`v1.0.0` · Stable · Forms & actions

A single icon in a 44px tappable square — for compact, repeated actions like the notification bell, search or back. Always carries an accessible label.

**Anatomy**

- **1. Container** — 44×44px, radius 12px, soft border, ivory surface
- **2. Icon** — 20–22px line icon, currentColor
- **3. Label** — Visually hidden — aria-label

**States**

- **Default** — Soft border, ivory
- **Hover** — Gold border + sand fill
- **Focus-visible** — Gold focus ring
- **Disabled** — 50% opacity

**Accessibility**

- Every icon button has an **aria-label** naming the action.
- 44×44px minimum target.
- Never the only way to reach a critical action on mobile — pair with text where possible.

**Tokens**

- `--border-soft` — #EBE2D1
- `--radius-sm` — 12px
- `--e600` — #216163

**Do**

- Give every icon button an aria-label.
- Use for well-known, repeated actions.

**Don't**

- Don’t use for primary or unfamiliar actions.
- Don’t shrink below 44px.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Links

`v1.0.0` · Stable · Forms & actions

Inline text links for navigation and secondary actions — an teal underline, with a gold variant reserved for honoured actions.

**States**

- **Default** — Teal, subtle underline
- **Hover** — Full underline
- **Focus-visible** — Gold focus ring
- **Visited** — Same as default (app context)

**Accessibility**

- Links navigate; buttons act — never swap them.
- Underline is always present, so links aren’t distinguished by colour alone.

**Tokens**

- `--e600` — #216163
- `--g600` — #8C7252

**Do**

- Use links for navigation and read-more.
- Keep link text descriptive.

**Don't**

- Don’t use “click here”.
- Don’t style a link as a primary button.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Text input

`v1.0.0` · Stable · Forms & actions

The single-line field for ITS IDs, names and short values. Gold label above, 48px height, clear focus ring, and error / success variants.

**Variants:** Default · Error · Success · Disabled

**Anatomy**

- **1. Label** — Gold (#8C7252) 14px 700, +0.6 tracking, above the field
- **2. Field** — 48px, ivory, soft border, radius 8px
- **3. Value/placeholder** — 16px, ink / faint placeholder
- **4. Helper** — 12px below — hint or error

**States**

- **Default** — Soft border
- **Focus** — Teal border + 3px teal ring
- **Error** — Danger border + helper text
- **Success** — Teal border
- **Disabled** — Recessed fill, 50% opacity

**Accessibility**

- Label is a real **<label>** tied to the input — never placeholder-as-label.
- 16px value text prevents mobile zoom and aids older eyes.
- Errors are text + colour, announced to screen readers.

**Tokens**

- `--border-soft` — #EBE2D1
- `--e600` — #216163
- `--danger` — #AE4737
- `--radius-xs` — 8px

**Do**

- Keep the label visible above the field.
- Explain the fix in the error text.

**Don't**

- Don’t rely on placeholder as the only label.
- Don’t signal error with colour alone.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Text area

`v1.0.0` · Stable · Forms & actions

Multi-line input for notes and messages — same border and focus language as the text input, resizable vertically.

**States**

- **Default** — Soft border
- **Focus** — Teal border + ring
- **Error** — Danger border
- **Disabled** — Recessed

**Accessibility**

- Labelled like the text input.
- Resizes vertically only, so layout stays stable.

**Tokens**

- `--border-soft` — #EBE2D1
- `--e600` — #216163

**Do**

- Use for free-form notes and messages.
- Show a character limit when one applies.

**Don't**

- Don’t use for a single short value.
- Don’t disable resize entirely.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Select

`v1.0.0` · Stable · Forms & actions

A dropdown for choosing one option from a known list — relation, city, zone. Custom chevron, matches the input’s 48px ivory styling. In the registration forms (Arrival, Accommodation, Mawaid, time of day) the list itself is themed too — never the browser’s own list.

**States**

- **Default** — Soft border, chevron
- **Focus / open** — Teal border, chevron turned up, list card below (or above)
- **Chosen row** — Cream with a teal tick
- **Disabled** — Recessed

**Accessibility**

- Plain Mulish select (no skin): a button with **aria-haspopup="listbox"** and a **role="listbox"** of **role="option"** rows.
- Keys: ↑ ↓ Home End move, Enter / Space choose, Esc closes, typing jumps to a match. A click outside closes it.
- Chevron is decorative; the control is fully operable.

**Tokens**

- `--border-soft` — #EBE2D1
- `--e600` — #216163
- `--radius-xs` — 8px
- `List card` — radius 14 · #E7DFC9 border
- `Chosen row` — #FBF3DC

**Do**

- Use for a known, single-choice list.
- Keep option labels short; never let an option wrap.
- Use the themed list wherever a list can be long or sits beside a date or time.

**Don't**

- Don’t use for multi-select — use chips.
- Don’t hide the current value.
- Don’t fall back to the browser’s own list in the registration forms.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Date picker

`v1.0.0` · Stable · Forms & actions

A date field with its own calendar — used for the Arrival and Departure dates in the registration forms. The field shows the date as 10-Jun-2026 with a calendar icon; the calendar opens under it (or above, when there is no room). Days outside the window the admin allows are greyed out and cannot be chosen. Stored as yyyy-mm-dd.

**States**

- **Default** — Soft border, gold calendar icon, “Select date” in grey
- **Open** — Teal border, calendar card below (or above)
- **Chosen day** — Teal circle, white bold number
- **Unavailable day** — Grey, not clickable
- **Disabled** — Recessed

**Accessibility**

- The field is a button with **aria-haspopup="dialog"**; the calendar is a **role="dialog"**; every day is a button with its full date as the label (and “not available” when greyed).
- Keys: ← → move a day, ↑ ↓ move a week, Enter chooses, Esc closes; the arrows at the top change month freely — days outside the admin window simply stay greyed out.
- Dates stay left-to-right in RTL; only the month and weekday words are translated (RULE: times and dates).

**Tokens**

- `Card` — radius 14 · #E7DFC9 border
- `Chosen day` — #216163 / white
- `Today` — ring #C9A45C
- `Unavailable` — #C2C7C7

**Do**

- Show the admin’s window under the field and in the calendar footer.
- Open the calendar on the first month of the window when today is outside it.

**Don't**

- Don’t use the browser’s own calendar in the registration forms.
- Don’t let an unavailable day be chosen.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Search

`v1.0.0` · Stable · Forms & actions

A rounded pill field with a leading magnifier — used to filter rosters, members and cities inside lists and sheets.

**States**

- **Default** — Rounded pill, leading icon
- **Focus** — Teal border + white fill
- **Filled** — Clearable value

**Accessibility**

- Field has an accessible label (“Search members”).
- Results update announce politely; no critical action hidden behind search.

**Tokens**

- `--border-soft` — #EBE2D1
- `--radius-sm` — 12px

**Do**

- Place at the top of a filterable list.
- Show a clear/empty affordance.

**Don't**

- Don’t make search the only way to find something.
- Don’t auto-submit destructive actions.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Selection controls

`v1.0.0` · Stable · Forms & actions

Checkbox, radio and switch — the gold-bordered controls for choosing members, relations and options. Checked fills teal.

**Variants:** Checkbox · Radio · Switch

**States**

- **Default** — Gold 1.5px border
- **Checked / On** — Teal fill
- **Focus-visible** — Gold focus ring
- **Disabled** — 50% opacity

**Accessibility**

- Native inputs under the skin; 22px+ target with a large tappable label row.
- State conveyed by fill + check, not colour alone.

**Tokens**

- `--g500` — #C28D3D
- `--e600` — #216163

**Do**

- Use radio for one-of-many, checkbox for many.
- Make the whole row tappable.

**Don't**

- Don’t use a switch for a form value that needs Save.
- Don’t shrink the target on mobile.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Reservation summary card

`v1.0.0` · Stable · Cards & events

The card at the top of Modify Reservation — which Miqaat this is, when it runs, which city was allocated, and whether the Raza has been issued. Four facts, in the order the user asks them.

**Variants:** Pending — no city, no Raza yet · City allocated · Raza issued — thumbnail + View

**Anatomy**

- **Card** — radius 16 · border #F0E6D2 · bg white · p-14 · shadow 0 6px 22px −8px rgba(22,53,54,.12)
- **Event image** — 64 × 64 · radius 12 · object-cover
- **Title** — Marcellus 19 / 24 · #2c2721
- **Date / time rows** — mt-6 then mt-4 · gap-6 · 14px glyph stroked #6F6759 at 1.2 · 13px #5B5142
- **City row** — mt-14 · radius 10 · px-12 py-11 · bg #F2F8F8 · 24px teal circle with a 13px white landmark · label 13 / 500 #5B5142
- **City value** — 14px / 700 — **#6F6759 when unallocated**, #216163 once a city is held
- **Raza — pending** — h-48 · radius 12 · px-16 · bg #F8EFDD · label 15 / 500 #5B5142 · 7px dot + 15 / 800 +0.2px #7C561D
- **Raza — issued** — radius 16 · px-16 py-12 · gap-14 · bg #E4F2E9 · thumbnail 60 × 76 radius 10 border #E3C087 · Marcellus 17 label · 17 / 800 #28623D “Issued” · View pill h-42 radius-full border #EBE2D1

**States**

- **Not allocated** — City value greys to #6F6759 — the row still renders, so the absence is explicit
- **City allocated** — Label changes to “City allocated” and the value turns teal
- **Raza pending** — The compact amber pill — nothing to view yet, so no thumbnail and no button
- **Raza issued** — The wide teal card with the letter thumbnail and a View action
- **Issued — whole card clickable** — role="button" + Enter/Space, with stopPropagation so a nested card does not double-fire

**Behaviour**

- The city row never disappears. An unallocated reservation shows “Not allocated” in grey rather than hiding the row — the user came here to check exactly that.
- The Raza row changes **component shape**, not just colour: pending is a 48px status pill because there is nothing to open; issued becomes a card with a thumbnail and a View action.
- View navigates to the in-app Raza page — **never** a download or a new tab.
- The issued card is clickable in full, not only on the pill, but stops propagation so it can safely nest inside another clickable card (it also renders on the Home banner).

**Content**

- Labels are bare nouns — “City”, “Raza status” — and become “City allocated” only once one is held.
- “Not allocated” is the fixed copy for an empty city; never a dash or a blank.
- Date and time keep the event’s own formatting: “Fri, 26 Jun 2026” and “05:00 AM IST”.

**Responsive**

- Full-bleed with 16px side margins on mobile (**mx-16**), content-width on web (**sm:mx-0**) — the padding and every inner size are otherwise identical.
- The 64px image, 19px title and both status rows do not scale between platforms.
- The issued Raza card keeps its thumbnail and View pill side by side at every width; the label wraps first.

**Accessibility**

- Every status pairs its colour with a word — “Not allocated”, “Pending”, “Issued”.
- The issued card is a real button by role with Enter and Space bound.
- The letter thumbnail carries a meaningful **alt** (“Raza letter”); the date, time and city glyphs are decorative.
- Amber #7C561D on #F8EFDD and green #28623D on #E4F2E9 both clear AA at 15–17px.

**Tokens**

- `--border-card` — #F0E6D2 — card border
- `#F2F8F8` — City row fill — not in DESIGN.md
- `--e600` — #216163 — city icon, allocated value
- `--ink-3` — #6F6759 — unallocated value, meta glyphs
- `#F8EFDD / #7C561D` — Raza pending fill and ink
- `#E4F2E9 / #28623D` — Raza issued fill and ink
- `--g300` — #E3C087 — thumbnail border
- `#5B5142` — Row labels — not --ink

**Do**

- Keep the city row visible when nothing is allocated.
- Let the Raza row change shape between pending and issued.
- Send View to the in-app letter page.

**Don't**

- Don’t hide a row because its value is empty.
- Don’t show a View action while the Raza is pending — there is nothing to open.
- Don’t open the letter in a new tab or as a download.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Host city card

`v1.0.0` · Stable · Cards & events

The big card at the top of City Selection — the city occupying the host slot, under a “Top preferred city” label. It carries the whole pick-and-reserve action in one place: select the city, then reserve everyone into it without moving elsewhere on the page.

**Variants:** Unselected — sand border, white fill, outlined “Select” pill · Selected — gold border, cream fill, gold glow, and “Select all” appears · Mobile — radio replaces the Select pill

**Anatomy**

- **Card** — radius 14 · px-18 py-16 (mobile px-14 py-12) · border 2px · hover translateY(−1px) 200ms
- **Border / fill / shadow** — Resting 2px #EBE2D1 · white · 0 4px 18px −12px rgba(22,53,54,.10) — Selected 2px #C28D3D · #FCFBF7 · 0 10px 26px −12px rgba(168,132,62,.55) — Already-in-this-city 2px #F0E6D2 · #FAF7F2
- **Watermark** — HostCardPattern — a geometric SVG traced from Figma, stroke #FCFBF7 at 0.862069, viewBox 0 0 419 120, preserveAspectRatio xMidYMid slice, absolute inset-0, pointer-events-none
- **Top label** — mb-12 (mobile mb-8) · gap-8 · 18px gold star · Marcellus 17 / 21 (mobile 15 / 19) · #163536
- **City icon tile** — 46 × 46 (mobile 38) · radius 12 · border #E2EEEE → selected #E3C087 · bg #F2F8F8 → selected #F5ECDB · dome glyph 24 (mobile 20) stroke #216163 1.5
- **Kind label** — 14 / 18 (mobile 13 / 17) · 700 · #5B5142 — reads “Host city” or “Relay city” from the _occupying_ city’s real type, not the slot
- **Preferred tag** — radius-full · bg #F5ECDB · px-8 py-2 · 10px / 700 uppercase +0.3px · #8C7252 · 10px filled star
- **City name** — 20 / 26 (mobile 18 / 23) · 700 · #2c2721 · truncates, never wraps
- **Select all — web** — h-34 · radius-full · px-16 · 13 / 700 · gradient #E3C087 → #C28D3D · #1C494A · shadow 0 4px 14px −6px · reserve-all-glow
- **Select all — mobile** — h-28 · px-12 · 12 / 700 — same gradient
- **Remove all** — Replaces Select all once every group is assigned — border #EFC9C6 · white · #AE4737 · hover #FCF6F3
- **Swap all** — h-34 (mobile 28) · bg #315777 · white · icon 15 (mobile 12) — never renders at the same time as Select all
- **Select pill — web only** — h-34 · radius-full · px-14 · gap-7 — resting 1.5px #C28D3D, transparent, 13px hollow ring, label #8C7252 · selected 1.5px #216163, fill #216163, 15px white check, white label
- **Radio — mobile only** — 22 × 22 · radius-full — resting 1.5px #C28D3D on white · selected solid #216163 with an 11px white check
- **Already-in-this-city** — h-34 pill, 1.5px #EBE2D1, white, PinDot + “Already in this city” 13 / 700 #6F6759 — mobile shrinks to px-9 py-3, 11px, “Current”
- **Status line** — mt-12 (mobile mt-8) · 14px (mobile 13px) · 700 · #AE4737
- **Capacity bar** — mt-8 h-9 (mobile mt-6 h-7) · radius-full · track #EFC9C6 · fill #AE4737 · width transition 500ms

**States**

- **Resting** — Sand border, white fill, “Select” pill / empty radio
- **Selected** — Gold border, cream fill, gold glow, “Selected” pill or filled radio, and the Select-all pill appears
- **All groups assigned** — “Select all” becomes “Remove all” — outlined red, not a second gold button
- **Swap available** — Holding reservations elsewhere replaces Select all with a teal “Swap all”
- **Already in this city** — Whole card goes non-interactive: no role, no tabIndex, no click, cursor default — a static “Already in this city” pill replaces every action
- **Request mode** — Closed window / missed deadline — “Select” reads “Request”, “Selected” reads “Requested”, “Select all” reads “Request all”. “Remove all” never changes.
- **Hover — web** — translateY(−1px), 200ms ease-out

**Behaviour**

- The card is one big **role="button"** with **aria-pressed** and Enter/Space handling — picking the city is a click anywhere, not a hunt for the pill.
- “Select all” lives **inside** the card on purpose: reserving everyone happens right where the city was just picked, instead of a separate button elsewhere on the page.
- The host card always reads **“Filling fast”** and draws a fixed **70%** bar — never the literal seat count. Arrange My Cities can put a relay city (with its own seat pool) in this slot, and a real number would read as mismatched.
- The kind label follows the occupying city, so a relay city promoted into the host slot still reads “Relay city”.
- Select all and Swap all are mutually exclusive — the two never render together.
- “Already in this city” exists because Change-city-&-zone is for moving _elsewhere_; offering Select here would be a no-op that reads as a staged change.
- The Select pill turned solid **#216163** deliberately, to match the PHASE 1 · LIVE badge directly above it (teal was tried first and dropped).

**Content**

- The label above the name is the city _kind_ — “Host city” / “Relay city” — never the slot position.
- “Filling fast” is fixed copy here; other cards may show “N seats left”.
- “Select all” means every group, not every member — the group is the smallest allocatable unit.

**Responsive**

- Web (≥640px): padding 18 × 16, icon 46, name 20 / 26, action group = Select all + Select / Selected pill, right-aligned via ml-auto.
- Mobile (<640px): padding 14 × 12, icon 38, name 18 / 23, and the Select pill is **replaced** by a 22px radio — the label is dropped, not shrunk, so the row stays on one line at 390px.
- Both keep the title and actions on a **single row**; the name truncates rather than wrapping the actions to a second line.
- Status line and bar step down together: 14 → 13px text, 9 → 7px bar, mt-12 → mt-8.

**Accessibility**

- **role="button"** + **tabIndex=0** + **aria-pressed** on the card, with Enter and Space bound.
- The inner radio and pills **stopPropagation**, so a nested action never double-fires the card.
- The radio carries its own **aria-label** — “Selected” / “Select” (or “Requested” / “Request”).
- Selection is signalled by border, fill, shadow _and_ a written label — never colour alone.
- “Filling fast” is a word, not just a red bar.
- The non-interactive state removes role, tabIndex and handlers rather than relying on **disabled** styling alone.
- Card is the only place on the screen with two gold-family actions (Select all + Select pill); neither is the teal primary, so holds.

**Tokens**

- `--border-soft` — #EBE2D1 — resting border
- `#C28D3D` — Selected border · Select-pill ring — not in the --g* ramp
- `#FCFBF7` — Selected fill — not in DESIGN.md
- `--g300 → --g500` — #E3C087 → #C28D3D — Select all gradient
- `#1C494A` — Select-all label — not in the --e* ramp
- `--e600` — #216163 — selected pill / radio fill
- `#AE4737` — Filling-fast ink + bar — not --danger #AE4737
- `#EFC9C6` — Bar track — not in DESIGN.md
- `#315777 / --info` — Swap all
- `#FCFBF7` — Watermark stroke

**Do**

- Keep Select all inside the card, next to the pick it acts on.
- Keep the name truncating so the action row never wraps.
- Let the kind label follow the occupying city, not the slot.

**Don't**

- Don’t show a literal seat count on this card — it always reads “Filling fast”.
- Don’t render Select all and Swap all together.
- Don’t keep the card interactive when it is already the allocated city.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## My Preferred City card

`v1.0.0` · Stable · Cards & events

The user’s own ranked shortlist from the Preferred City screen, surfaced between the Host city card and the Other Cities grid so their picks are reachable without searching for them.

**Variants:** Resting — no pick active in this card · Active pick inside — the inline Select all appears

**Anatomy**

- **Card** — radius 16 · border 1px #EBE2D1 · bg #FFFFFF · p-16 · shadow 0 4px 18px −10px rgba(22,53,54,.16)
- **Header** — gap-8 · 18px gold star · Marcellus 17 / 21 · #163536
- **Select all — conditional** — ml-auto · h-34 · radius-full · px-16 · 13 / 700 · gradient #E3C087 → #C28D3D · #1C494A — only when the active city is one of _this card’s_ picks
- **Swap all — conditional** — ml-auto · h-34 · bg #315777 · white · “Swap all to {city}” · truncates
- **Grid** — mt-12 · grid-cols-3 · gap-10
- **Cell** — City tile — unchanged

**States**

- **Populated** — Three-column grid of the ranked picks
- **Empty** — The card returns **null** — no empty shell, no “no preferences” placeholder
- **Active pick inside** — Select all / Swap all appears in the header
- **Active pick elsewhere** — Header carries the title only
- **Unknown city** — A pick that is not one of this event’s live cities is still selectable, treated as having open capacity

**Behaviour**

- The host city is filtered out by id — it has its own card, and listing it twice would let the same city be picked from two places.
- The card **renders nothing at all** when the shortlist is empty, rather than an empty state applies to data that should exist; here there simply is no section).
- Select all appears in this header only when the active city is one of these picks — the same slot the Host card and Other Cities card use, so exactly one Select all is on screen at a time.
- A preferred pick outside this event’s live set becomes a synthetic city with open capacity rather than a blocked tile: the user ranked it, so it stays choosable.
- Every cell is the same City tile as the Other Cities grid — one component, one behaviour.

**Content**

- Title is fixed: “My Preferred City”.
- Swap all reads “Swap all to {city}” and truncates rather than wrapping the header.

**Responsive**

- Web (≥640px): a white card — radius 16, border #EBE2D1, p-16 — with a Marcellus 17 / 21 heading and a **3-column grid** of 60px cells, 10px gap.
- Mobile (<640px): **no card at all.** The same picks become a horizontally scrolling row of 130 × 64 chips, preceded by an 18px gold star and an **11px uppercase +0.6px #6F6759** label reading “My Preferred City” — mb-8 above the row, mb-14 below it.
- So the section survives the platform change but the container does not: the serif heading becomes a micro-label, and the grid becomes a scroll row — resize, don’t shrink).
- Both hide entirely when the shortlist is empty — no card, no label.

**Accessibility**

- The star is decorative; “My Preferred City” is the real heading.
- Cells inherit the City tile’s button semantics and disabled handling.
- Select all names what it acts on; Swap all names the destination city.

**Tokens**

- `--border-soft` — #EBE2D1
- `--e800` — #163536 — title
- `#C28D3D` — Star stroke
- `--g300 → --g500` — Select-all gradient
- `#315777 / --info` — Swap all

**Do**

- Reuse the City tile so preferred picks behave like every other city.
- Exclude the host city — it has its own card.
- Return null when the shortlist is empty.

**Don't**

- Don’t render an empty card with a placeholder.
- Don’t give preferred picks their own selection treatment.
- Don’t show Select all here while another card also shows one.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Other Cities card

`v1.0.0` · Stable · Cards & events

Every remaining city, grouped into per-country accordions with a search box above them. Collapsed by default and one country open at a time — a flat grid of 39 cities was unscannable.

**Variants:** Collapsed — the resting state, every country closed · Expanded — one country open at a time · Searching — no matches

**Anatomy**

- **Card** — radius 16 · border 1px #EBE2D1 · bg #FFFFFF · p-20 · shadow 0 4px 18px −10px rgba(22,53,54,.16)
- **Header** — gap-8 · 22px crescent stroked #C28D3D 1.7 · Marcellus 20 / 24 · #163536 · “Other Cities ({n})”
- **Search** — mt-14 · h-48 · radius 12 · border #EBE2D1 · bg #FCFBF7 · px-14 · gap-10 — focus-within: border #216163, bg white, ring 3px #216163/12
- **Search input** — 15px · #2c2721 · placeholder #6F6759 · “Search city names...”
- **Search icon** — 18px · #6F6759 · sits _after_ the input, on the right
- **Accordion list** — mt-14 · flex-col · gap-8
- **Country row** — radius 12 · border 1px #EBE2D1 · overflow-hidden
- **Country header** — px-14 py-12 · name 14 / 700 #2c2721 · hover #FCFBF7
- **Count + chevron** — gap-8 · count 12px #6F6759 · chevron 13px #6F6759 1.6 · rotate-180 when open
- **Expanded panel** — grid-cols-3 · gap-10 · border-t #EBE2D1 · p-10
- **Cell** — City tile — unchanged
- **No results** — py-12 · centred · 13px · #6F6759 · “No cities found.”

**States**

- **Collapsed** — Every country closed — the resting state
- **One open** — Opening a country closes the previous one
- **Searching** — Every country force-opens, pre-filtered to matches; countries with no match are removed entirely
- **Auto-expanded** — Picking a city expands its country, so a just-picked city is never hidden inside a collapsed group
- **No results** — A single centred “No cities found.” line
- **Active city inside** — Select all / Swap all appears in the header

**Behaviour**

- Only **one country is open at a time** — clicking a second collapses the first.
- Search does two things at once: it force-opens every remaining country and **removes** countries with zero matches, rather than showing them empty.
- When the active city changes, its country auto-expands. This fires on selection change only, not on every render — a just-picked city can never end up hidden.
- The count beside each country is the count _after_ filtering, so it always matches what opening the row will show.
- Cells are the same City tile as My Preferred City — one component across both grids.
- Select all / Swap all occupies the same header slot as the other two cards, so only one is ever on screen.

**Content**

- The header counts every city: “Other Cities (39)”.
- The placeholder is “Search city names...” — with three dots, not an ellipsis character.
- Empty result copy is a full sentence: “No cities found.”

**Responsive**

- Web (≥640px): the right-hand sidebar card — radius 16, p-20, Marcellus 20 / 24 heading, a 48px search field and per-country accordions whose panels are 3-column grids of 60px cells.
- Mobile (<640px): **no card, no accordions, no inline search.** An 11px uppercase #6F6759 “Other Cities” label sits opposite a **“View all ›”** link (13px / 700 #2c2721, 12px chevron), above a horizontally scrolling row of 130 × 64 chips.
- “View all” opens the **All Relay Cities** bottom sheet: a Marcellus 24 / 30 title, a **radius-full h-44** search pill on #F8F4ED (not the card’s 12px-radius 48px field), and the full list as full-width 14px-radius rows with a 24px radio each.
- This is the clearest dialog→sheet swap in the product: the desktop card’s three jobs — browse, search, select — are split into a row (browse) plus a sheet (search + select).

**Accessibility**

- Country headers are real **<button>**s and the chevron rotation reflects state.
- The search field is a real input with a visible placeholder — but has **no associated <label>**, against.
- “No cities found.” is rendered text, never an empty container.
- Focus-within moves the border to teal and adds a 3px ring, so the field is clearly focused.
- Cells inherit City tile semantics.

**Tokens**

- `--border-soft` — #EBE2D1 — card, search and row borders
- `--e800` — #163536 — title
- `--e600` — #216163 — focus border + ring
- `#C28D3D` — Crescent stroke
- `#FCFBF7` — Search fill
- `#FCFBF7` — Row hover
- `--ink-3` — #6F6759 — count, chevron, placeholder-adjacent icon

**Do**

- Keep one country open at a time.
- Remove non-matching countries while searching instead of showing them empty.
- Auto-expand the country of a newly picked city.

**Don't**

- Don’t flatten this back into one long grid.
- Don’t leave a country header visible with zero results under it.
- Don’t rely on the placeholder as the field’s only label.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Event / Miqaat card

`v1.0.0` · Stable · Cards & events

The MiqaatList registered-event card (RegisteredCard) — crest + name, a city tag and date on one line, a single status row, and, when a phase closes with nothing to do, an amber notice. On web the image sits left (228px); on mobile it sits on top (172px). **Registration is told as two facts, not one** (2026-09-10): a **status tag** — a chip matching the Colombo city badge exactly, `#FAF7F2` on `#EBE2D1`, radius 14 — carrying Done · Open · Closed · Not open yet; and beneath it a **window line** that names its own window, e.g. “Registration closes in **6d 2h** | Wed, 05 Aug 2026 · 11:59 PM”. One line could only ever report one of the two, so a registered mumin could not see how long they had left to modify. The chip stays neutral in every state — only the dot and the value carry status colour (see Color → Registration status) — and the time remaining is set in `#7C561D`, weight 800, not red: red is reserved for errors. The card is **300px minimum on web** (was 248, which was shrink-to-fit against a 246–254px natural height), the card has **no top strip** (the crimson→gold gradient cap is gone — it put an alarm colour on every card), and the gold urgent ring is gone — it fired on closed events too, since a closed window also reads 00 days. **Titles wrap** instead of truncating. The Lisan al-Dawat subtitle is off: it was making cards different heights from each other for no informational gain.

**Anatomy**

- **Home photo card — Photo rows (approved design, 21 Oct 2026)** — Web 1024px+: three columns — photo (status tag on it) | details (emblem + title, date with the Hijri date UNDER it, host-city chip; vertically centred) | cream deadline panel #FDF9EF, border #EFE6D0, radius 14, padding 20: countdown label + 4 tiles sharing the full width + Opens/Closes on …, or (no countdown) the card message — amber closed notice / green Your city & zone; then the buttons pinned to the panel bottom. Columns: 1.3fr | 1fr | 0.85fr (photo ≥340, details ≥300, panel ≥320); from 1280px 1.2fr | 1fr | 1fr with the panel ≥480 — proportional, so wide screens leave no empty middle. Buttons SIDE BY SIDE at equal widths: Modify Reservation (outlined teal) LEFT, the one main action RIGHT; they stack full width (main on top) only when both labels do not fit — phones. Phone / tablet: photo, details, panel stacked. (Home card lab Variation 1.)
- **Outer card** — radius 18 · border #F0E6D2 (urgent #C28D3D) · bg #fff · shadow 6/22/-8 + 2/8/-4 · mobile flex-col / web flex-row
- **Image** — mobile h-172 full-width (top) · web w-228 auto-height (left)
- **Raza badge** — left/top 12 · radius 12 · px12 py8 · label 9px #6F6759 · value 13px/800 #7C561D · dot #7C561D
- **Crest → title** — EventEmblem 29px · gap-9
- **Title** — Marcellus 21 / 26 mobile · **24 / 30 from 640px** · #163536 · truncated to one line — a wrapping title made its card taller than its neighbours
- **Content padding** — 18 mobile · 26 from 640px
- **Buttons** — h-44 / 14px mobile · h-50 / 15px from 640px
- **City + date row** — mt-10 · one line · gap-x-10 · city tag then date · **no calendar glyph** — it was the width that forced the date onto a second line on a phone
- **Date text** — 12 / 18 on mobile, 13 / 18 from 640px · #5B5142 · Hijri #8C7252 after a gold hairline
- **Status row** — mt-12 · status tag (chip + 7px state dot + word, see Color → Registration status) · date right-aligned on web, underneath on mobile
- **Countdown** — mt-8 · tile 54×56 · radius 12 · num 20/24 · unit 9/12 · neutral #FAF7F2/#F5ECDB/#163536 · urgent #FCF6F3/#F0E6D2/#7C561D (Live countdown) — never red
- **City row** — mt-6 · h-40 · radius 10 · px14 · bg #FAF7F2 · label 14 #5B5142 · value 14 #6F6759 · pin 19
- **Notice** — radius 12 · border #E3C087 · bg #F8EFDD · px13 py11 · icon 16 #7C561D · text 12.5/17 #71593D
- **Footer (buttons)** — 2-col grid gap-14 pt-16 · web-wide → flex-col-reverse w-220 · btn h-44 radius-full

**States**

- **Registration open** — “Register now” gold CTA — see Upcoming card
- **Registered** — Status row reads Registration · Done
- **Registered · pending** — Raza badge Pending
- **Closes soon** — Neutral countdown tiles + deadline
- **Final day (00)** — Urgent: amber Live-countdown tiles + gold border
- **Closed unallocated** — Amber “City selection has closed” notice replaces the CTA

**Accessibility**

- Whole card is one link with a descriptive label.
- Status, deadline and “Not allocated” are text — never colour alone.
- Countdown exposes the absolute deadline as text.

**Tokens**

- `--border-card` — #F0E6D2
- `--radius-md` — 18px
- `--e800` — #163536
- `--g600` — #8C7252
- `Status` — --e600 · --ok-ink · --warn-ink · --ink-3 (Color → Registration status)
- `Height` — min-h 226px below 640px · 248px above — a floor, not a fixed height

**Equal height is a floor, not a fixed height**

Every card carries min-h-[226px] below 640px and min-h-[248px] above it. Ten of the eleven cards on Home land exactly on it; the one carrying a closed-window notice is taller, which is the point — a card with more in it is allowed to be bigger, a card with less is not allowed to be smaller. Truncating the title and merging the city/date line is what brought the natural heights close enough together for one floor to do the job. Web is taller because its elements are bigger — title, padding, buttons, status row and date all step up at 640px — not because the card is padded out; all eleven land on 248 there.

**Do**

- Keep the exact card geometry (radius 18, tiles 54×56, city row h-40).
- Switch the countdown to the amber Live-countdown tiles only on the final day — never red.
- Show the notice when a phase closes with nothing to do.

**Don't**

- Don’t stretch the role/status pills to fill cells.
- Don’t signal “final day” by colour alone — the gold border and the countdown tiles carry it together.
- Don’t name a selection stage here — the card says Registration, never “City selection” or “Zone selection”. Those are steps in the journey, and their window lives on the detail page beside the control that acts on it.
- Don’t add a second status chip beside the row — one status element per card.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Upcoming card

`v1.0.0` · Stable · Cards & events

The MiqaatList upcoming / open-registration row (UpcomingRow) — a compact image-left card with crest + name, date, a “Registration closes in …” line and a gold Register-now CTA. Like every list card it shows **one** status element — Registration and its state (Open · Closes in · Closed) — carries no Lisan al-Dawat subtitle, and keeps its title on a single line. The image stays left on both platforms; only the content block switches from stacked (mobile) to a row with the CTA on the right (web).

**Anatomy**

- **Outer card** — radius 16 · border #F0E6D2 · bg #fff · shadow 5/18/-8 + 2/6/-4 · row layout
- **Image** — w-96 mobile / w-112 web · stretches to card height
- **Crest → title** — EventEmblem 26px · gap-9
- **Title** — Marcellus 16 / 20 · #163536 · truncated to one line
- **City + date row** — mt-9 · one line · gap-x-10 · city tag then date · no calendar glyph
- **Date text** — 12 / 18 mobile · 13 / 18 from 640px · #5B5142 · Hijri #8C7252
- **Closes-in line** — mt-11 · label 12.5 #6F6759 · dot #AE4737 · value 12.5/800 #AE4737 (green #3E5E5E when “City opens”, teal #315777 when “open in”)
- **Sub-line** — mt-3 · 12/16 #6F6759
- **Register now** — h-38 · radius-full · px20 · 13px/700 · gold #E3C087→#C28D3D · #163536 · full-width mobile / auto web

**States**

- **Open · gold** — “Register now” gold CTA + red “Nd Nh left”
- **City opens** — Green accent + “City opens in”
- **Registration closed** — Amber “Registration has closed” notice + Ask Help
- **View details** — Outline “View details →” (right-aligned on web)

**Accessibility**

- Whole row is a link; the CTA is a real button ≥38px.
- Time-left is coloured text + dot, plus the absolute date on the sub-line.

**Tokens**

- `--border-card` — #F0E6D2
- `--g300` — #E3C087
- `--g500` — #C28D3D
- `--danger` — #AE4737

**Do**

- Keep the CTA h-38 (not the 44px footer size).
- Show the absolute deadline on the sub-line.

**Don't**

- Don’t use the gold CTA for a closed/neutral state.
- Don’t colour the time-left pill only — keep the label.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Member card

`v1.0.0` · Stable · Cards & events

A person row — avatar, name, relation meta and role badge, with an optional guardian pill for dependents. The building block of every roster.

**Anatomy**

- **1. Avatar** — 36–38px, teal, white initials
- **2. Name** — Mulish 700 14px
- **3. Meta** — Relation · gender · age · ITS
- **4. Role badge** — Registrant / Dependent / Caregiver
- **5. Guardian pill** — Optional, for dependents

**States**

- **Default** — Ivory row, soft border
- **Selected** — Checkbox checked / gold border
- **With guardian** — Adds under-care pill

**Accessibility**

- Role and status are labelled badges, not colour alone.
- Row target is large and forgiving.

**Tokens**

- `--e600` — #216163
- `--border-soft` — #EBE2D1
- `--radius-sm` — 14px

**Do**

- Always show the role badge.
- Show who a dependent is under the care of.

**Don't**

- Don’t leave a dependent with no guardian shown.
- Don’t truncate the name.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## City card

`v1.0.0` · Stable · Cards & events

One selectable city. Web and mobile are **two different components**, not one card that resizes — a fixed-height grid cell on the web, a wider horizontal chip on mobile, and a full-width row inside the “All Relay Cities” sheet. Same three states everywhere: Available · N added · Not available.

**Variants:** Web · Available — the resting grid cell · Web · Selected — gold border, cream fill · Web · N added · Web · Not available — disabled, red info glyph · Web · Host city displaced into the grid · Mobile · Available — the resting chip · Mobile · Selected · Mobile · N added · Mobile · Not available — 60% opacity, tap the (i) for the reason · Sheet row — inside “All Relay Cities” · Sheet row · selected

**Anatomy**

- **Web cell** — h-60 (fixed) · w-full grid column · radius 12 · border **1.5px** · px-12 · flex-col justify-center
- **Web name** — 14 / 18 · 700 · #2c2721 · truncates
- **Web status** — mt-3 · **fixed h-16** · 12px / 600 — the fixed height is why a count never resizes the cell
- **Web hover** — translateY(−1px) + shadow 0 8px 18px −10px rgba(22,53,54,.3) — enabled cells only
- **Mobile chip** — **min-w-130 · min-h-64** · radius **14** · border **2px** · px-14 py-10 · shrink-0 in a scroll row
- **Mobile name** — 15 / 20 · 700 · #2c2721
- **Mobile status** — mt-4 · 13px / 600 (Not available: mt-3 · 700)
- **Mobile unavailable** — background #F8F4ED **plus opacity .6** — the web cell has no opacity change
- **Sheet row** — w-full · radius 14 · border **1px** · px-16 py-14 · space-between
- **Sheet name / status** — 15px / 700 · status mt-3 · 13px / 700
- **Sheet radio** — 24px · border 2px #E3C087 · 12px filled dot when selected
- **Sheet unavailable** — opacity **.5** · cursor default
- **Selected — all three** — border #C28D3D (web) / #E3C087 (mobile + sheet) on #FCFBF7
- **Host tag — web only** — radius-full · px-5 py-1 · 9px / 700 uppercase · bg #F5ECDB · #8C7252

**States**

- **Available** — Green “Available” — the resting state on all three
- **Selected** — Gold border + cream fill; the status line switches to the added count
- **N added** — Shown when selected _or_ already holding members — never “0 added” across a whole row
- **Not available — web** — disabled button · pointer-events-none · cursor not-allowed · grey fill · red-stroked info glyph
- **Not available — mobile** — Rendered as a **div**, not a button, so the (i) inside stays tappable · opacity .6
- **Not available — sheet** — opacity .5 · click is a no-op · red “Not available”
- **Host displaced** — Web only — a gold HOST tag when Arrange My Cities pushes the real host city into the grid
- **Reason — web** — “Capacity is full.” on **hover**, above the cell
- **Reason — mobile** — “Capacity is full.” on **tap** of the (i) — a 150px dark tooltip that toggles

**Behaviour**

- The mobile chip is a **div** when unavailable, not a disabled button. That is deliberate: a disabled button swallows the tap, and the (i) inside is the only way to learn _why_ the city is unavailable on a touch device.
- Web uses a **fixed 16px status slot** so a grid of cells never jitters as counts change; mobile uses a **min-height** instead, so a chip with one line and a chip with two still align in the scroll row.
- “{n} added” appears only on cities that actually hold members, or on the active one — never “0 added” repeated across every card.
- All three renderings share the same three status words, so a city reads the same wherever it is seen.
- Selecting an already-selected city **deselects** it on mobile (the chip toggles); the web grid cell does not toggle.
- The sheet row is the only rendering with an explicit radio — the sheet is a committed choice, so the selection needs a visible control.

**Content**

- Exactly three status strings: “Available”, “{n} added”, “Not available”.
- Note the casing difference between platforms: the web grid and mobile chip both use “Not available”, while the allocation row pill uses “Not Available”.
- HOST is the only badge a city card ever carries.
- The unavailable reason is a full sentence: “Capacity is full.”

**Responsive**

- Web (≥640px): a **fixed 60px grid cell**, 3-up with a 10px gap, inside the My Preferred City card and each Other Cities country panel.
- Mobile (<640px): a **min-130 × min-64 chip** in a horizontally scrolling row (scrollbar hidden), under an 11px uppercase section label rather than inside a card.
- The mobile chip is deliberately larger in every dimension — 14px radius vs 12, 2px border vs 1.5, 15px name vs 14, 13px status vs 12 — because it is a thumb target in a scroll row, not a cell in a grid.
- A third rendering exists on mobile only: the full-width row inside the **All Relay Cities** bottom sheet, reached from “View all”.

**Accessibility**

- Web is a real **<button>** with the **disabled** attribute; mobile swaps to a div precisely so the reason stays reachable.
- Every state is a written word — Available · N added · Not available.
- “Not available” pairs its ink with a red-stroked info glyph on both platforms.
- Mobile’s (i) has **aria-label="Why not available?"** and is keyboard-focusable (**tabIndex 0**).
- Web tap targets are 60px, mobile chips 64px — both clear the 44px floor.
- The web “Capacity is full.” tooltip is **hover-only**, so on a touch-capable desktop the reason is unreachable there — mobile solves this with the tap toggle.

**Tokens**

- `--border-soft` — #EBE2D1 — resting border, all three
- `#C28D3D` — Web selected border
- `#E3C087` — Mobile + sheet selected border, and the sheet radio
- `#FCFBF7` — Selected fill
- `#F8F4ED` — Unavailable fill
- `#28623D` — “Available” — not --ok #3E5E5E
- `--ink-2` — #5B5142 — “N added”
- `--danger` — #AE4737 — “Not available”
- `Opacity` — .6 mobile chip · .5 sheet row · web uses none

**Do**

- Keep the web status slot at a fixed 16px and the mobile chip at a min-height.
- Keep the mobile unavailable chip as a div so its (i) stays tappable.
- Keep the same three status words across all three renderings.

**Don't**

- Don’t treat these as one card that resizes — the interaction differs, not just the size.
- Don’t print “0 added” — show “Available”.
- Don’t put the only explanation of “Not available” behind hover.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Zone card

`v1.0.0` · Stable · Cards & events

A zone within a city — a linked teal header strip, venue name and its own capacity. Full and available states mirror the city card.

**States**

- **Available** — Teal header, seats left
- **Full** — Recessed, danger seats
- **Selected** — Gold border

**Accessibility**

- Capacity is a labelled number.
- Linked zones share the city’s teal band for grouping.

**Tokens**

- `--info` — #315777
- `--info-bg` — #E2EBF3

**Do**

- Show remaining seats.
- Group zones under their city.

**Don't**

- Don’t hide the venue name.
- Don’t colour-only for full.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Registration card

`v1.0.0` · Stable · Cards & events

The form-completion card for a member — editable, new-questions (amber) and locked (grey) variants track where each person stands.

**States**

- **Editable** — Teal “editable” strip
- **New questions** — Amber border + count
- **Locked** — Grey, lock pill
- **Complete** — Success check

**Accessibility**

- Status is a labelled strip, not colour alone.
- Locked state explains why.

**Tokens**

- `--warn` — #7C561D
- `--warn-bg` — #F8EFDD

**Do**

- Show what’s left to complete.
- Explain a locked form.

**Don't**

- Don’t hide new-question counts.
- Don’t lock without a reason.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Miqaat Banner

`v1.0.0` · Stable · Cards & events

The detail-page hero for a Miqaat — deep-teal gradient, ITS crest, English + Lisan al-Dawat title, date/time, Raza-status pill, a phase countdown and up to two CTAs. Height has a floor: at least 640px on mobile and 460px on web while a countdown shows (520px / 360px without one); taller content grows it (14 Oct 2026). **Both dark banners now carry a gold lattice** (2026-09-10) — this hero and the Home Ashara banner, via `.hero-pattern` over **public/figma/hero-pattern.svg**. It is a pointy-top honeycomb with a six-pointed star at each cell centre and a small hexagon on every lattice vertex, drawn in `#E3C087` at **0.16** opacity, tiled at **46px**. Seamless by construction: the tile is exactly one lattice period each way (60 × 103.92) with neighbouring cells drawn past the edges. It is masked off the text in **pixels, not percent** — the text block is a fixed width whatever the banner does, so a percentage stop crept under the countdown as the window narrowed. Fixed stops hold a **69px clear gap** after the last countdown cell at every width. **Hidden below 1024px**: a phone has no empty right side to fill, and the lattice would sit behind the text rather than beside it.

_Web is a wide horizontal banner (content left over the photo, auto-width CTAs). Mobile stacks to a single column with the CTAs in a 2-up grid. Teal gradient #102223 → #163536@50% → #216163; the Raza pill is the RazaStatusCard (pending) component._

**Anatomy**

- **Banner** — radius 20 mobile / 24 web · padding 18×24 mobile / 32×30 web · gradient #102223→#163536→#216163
- **One Miqaat card (Scenarios → Home → One Miqaat, web 1024px+; 21 Oct 2026)** — Centred white card instead of the rail banner when Home shows only Ashara (phones/tablets keep the rail). Width clamp(720px, min(58vw, 125dvh), 1400px) · radius 24 · border #E7DFC9. Photo banner on top, height clamp(120px, min(17vw, 25dvh), 380px), shade #081A1B .62→.78, Raza tag + emblem + title + date | Hijri centred. Body centred: pin + host city, green city & zone chip (#E4F1E9 / #1F7A4D), countdown in cream tiles (#F8F4EA, border #E7DFC9, gold units #A8843E 12px), buttons (secondary = outlined teal #216163 on white), demo control. EXCEPTION to the type scale, so the card fills big screens yet always fits the first screen: sizes grow with width AND height — title clamp(26px, min(2.9vw, 5.4dvh), 56px); date/city clamp(15px, …, 19px); tile digits clamp(22px, …, 44px); tile height clamp(52px, …, 112px); buttons clamp(44px, …, 60px) tall. Checked 1024×600 → 2560×1440, no scroll.
- **Photo shade (side-rail banner, 21 Oct 2026)** — Brighter look: photo brightness 1.14 / saturate 1.1; shade #081A1B only behind the text (web 100° .82→.50→.06→0; mobile .70→.35→.70); frosted countdown card #0A1E1F @ .34 — see Foundations → Color → Image overlay
- **Crest** — h-46 mobile / h-58 web
- **Title (Marcellus)** — 27/31 mobile · 36/42 web
- **Arabic (Amiri)** — 15/22 mobile · 18/26 web
- **Raza pill** — h-48 · radius 12 · bg #F8EFDD
- **Countdown tile** — flex-1 · radius 12 · num 22 mobile / 26 web · unit 9 mobile / 10 web
- **CTA** — h-50 pill · gold #E3C087→#C28D3D for Register now and View Raza only; teal #216163 (white label) for every other main action — Manage city preference, Select city, Select zone, View details; frosted glass for Modify Reservation (15 Oct 2026). Same rule on the Home event cards and the detail page right card.

**States**

- **Not registered** — No tag above the title (the “New Miqaat” badge was removed, 14 Oct 2026) + Register CTA
- **Registered · pending** — Raza pill Pending
- **City open** — Manage City Layout CTA
- **Raza issued** — Raza pill issued

**Accessibility**

- Title contrast on teal clears AAA.
- Countdown exposes the full date as text.
- Every icon paired with a label.

**Tokens**

- `--e900` — #102223
- `--e800` — #163536
- `--e600` — #216163
- `--g300` — #E3C087
- `--live-bg` — #F8EFDD

**Do**

- Keep the teal gradient and crest.
- Show the phase the countdown targets.

**Don't**

- Don’t go below the minimum height (640 / 460px with a countdown, 520 / 360px without) or cap it — it is a floor, not a fixed height.
- Don’t use the gold CTA for a backward / neutral action.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Fasal Announcement

`v1.0.0` · Stable · Cards & events

The official Fasal announcement panel — a deep-teal surface carrying the Bismillah, the fasal text, the Host City, and the relay-center chips.

**Anatomy**

- **Panel** — radius 20 mobile / 24 web · teal gradient · padding 18×20/16
- **Inner frame** — radius 14 · border rgba(227,205,150,.25) · padding 18×20 mobile / 48×28 web
- **Header label (Official Fasal Announcement)** — 12px mobile / 14px web · 800 · +1.4 tracking · uppercase · #E3C087 — never below 12px
- **Sub-label (50+ Relay Cities)** — 12px · 800 · +1.2 tracking · uppercase · #E3C087
- **Bismillah (Amiri)** — 18/32 mobile · 22/36 web
- **Host pill** — h-35 · radius full · gold-α border
- **Relay chip** — h-37 · radius 10 · gold-α border

**States**

- **Declared** — Full announcement shown
- **Pre-declaration** — Hidden until fasal

**Accessibility**

- Arabic uses Amiri with dir set.
- Host and relay names are text, not colour-coded only.

**Tokens**

- `--e900` — #102223
- `--e600` — #216163
- `--g300` — #E3C087

**Do**

- Keep the teal surface for the announcement.
- Show host + relays clearly.

**Don't**

- Don’t restyle it into an ivory card.
- Don’t drop the host-city label.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Miqaat pass card

`v1.0.0` · Stable · Cards & events

The mumin’s pass, printed as a **boarding pass** — portrait, event identity in both scripts, date and venue, a punched tear line, then the stubs presented at the gate. It replaced a flat label/value list that left most of the 40% Pass column empty. A pass is a document about a **person** attending a **thing**; a card naming only a seat could belong to anyone. **No barcode.** Nothing scans these yet and a fake one would imply otherwise. It stands to the **full height of the status card** beside it (`xl:items-stretch` + `h-full`), with the slack distributed evenly between its blocks rather than pooled in one gap. **It is not always shown.** Two cases drop it and let the status take the full width: a member with **no pass** (under 10 — the reason moves to a notice under the status card, so the rule is never lost silently), and a **multi-day pass**, which is told in full by the Pass Listing table underneath and would only be repeated here.

**Anatomy**

- **Container** — radius 18 · border #EBE2D1 · bg #FCFBF7 · h-full flex-col
- **Upper half** — flex-1 · justify-between — header, holder, event, date/venue; slack spreads between these blocks (measured 32–34px per gap)
- **Holder** — MuminAvatar 56px with the gold ring · name 17/22 w800 · PassStatusCell beneath
- **Tear line** — h-20 · two 20px notches inset -10px, painted in the page background · dashed #E3C087 rule inset 14px
- **Stubs** — grid-cols-3 · label 10px upper 0.9px tracking · value 22/26 w800 #163536
- **Multi-day variant** — Stubs become Day passes · Seat · Gate, and the sittings move to the Pass Listing table

**States**

- **Issued** — Block · Seat · Gate as figures
- **Child (under 10)** — Card not rendered; an amber notice under the status card explains why, and status takes the full width
- **Multi-day** — Card not rendered; the Pass Listing table carries every sitting

**Accessibility**

- Seat, gate and block are text, never colour or position alone.
- The holder’s portrait carries a name beside it — the avatar is never the only identification.

**Tokens**

- `--sand` — #FCFBF7 — card fill
- `--border-soft` — #EBE2D1 — card border
- `#F0EAE0` — Internal dividers
- `--g600` — #8C7252 — MIQAAT PASS eyebrow
- `#E3C087` — Tear-line rule · avatar ring
- `--e800` — #163536 — stub figures

**Do**

- Keep it the only place a single-day pass is shown on the page.
- Let it stretch to the status card’s height rather than fixing a height.

**Don't**

- Don’t add a barcode or QR until something actually scans it.
- Don’t render it beside a Pass Listing table — that is the same pass twice.
- Don’t show a stub of dashes for a member who gets no pass; drop the card and say why.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Video Card

`v1.0.0` · Stable · Cards & events

The “Watch Introduction” video card — an teal gradient surface with a play button and a caption band. A fixed-height card, taller on web.

_Height is fixed: 200px mobile, 300px web (not aspect-ratio)._

**Anatomy**

- **Card** — h-200 mobile / h-300 web · radius 18 · border-2 #EBE2D1 · gradient 135° #102223→#216163
- **Play button** — 66px circle · bg rgba(248,244,234,.92) · 41px outer ring
- **Caption** — 14px · 600 · white · over bottom gradient band (h-49.7)

**States**

- **Idle** — Play button visible
- **Playing** — Opens the video (product)

**Accessibility**

- Play control is a labelled button.
- Caption is real text, not baked into an image.

**Tokens**

- `--e900` — #102223
- `--e600` — #216163
- `--border-soft` — #EBE2D1

**Do**

- Keep the fixed heights (200 / 300).
- Label the play action.

**Don't**

- Don’t use an aspect-ratio that reflows unpredictably.
- Don’t bury the caption in the image.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Guidelines PDF

`v1.0.0` · Stable · Cards & events

The organiser guidelines card — a PDF affordance with a faded document preview and a “View document” chip that opens the full rules.

**Anatomy**

- **Card** — radius 18 · border-2 #EBE2D1 · bg #FCFBF7 · hover border #C28D3D
- **Header** — padding 16 · PDF icon 22 (#AE4737)
- **Title** — 14 / 20 · #2c2721
- **Preview** — h-150 · radius 10 · border 1 · fade-to-white
- **View chip** — radius full · bg #216163 · 11px white

**States**

- **Default** — Faded preview + View chip
- **Open** — GuidelinesPreviewPopup (max-w 640)

**Accessibility**

- Whole card is a labelled button.
- PDF nature is stated in text, not icon-only.

**Tokens**

- `--border-soft` — #EBE2D1
- `--e600` — #216163
- `--danger` — #AE4737

**Do**

- Fade the preview to signal “more”.
- Keep View document reachable.

**Don't**

- Don’t show the full doc inline uncontrolled.
- Don’t rely on the red icon alone.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Action Card

`v1.0.0` · Stable · Cards & events

The tappable option card used by the Ask-Help assistant (ChatDestinationPicker) — an icon circle, a title and a one-line description on a soft tint. One card per intent, documented individually so its size is explicit.

_One card at its real size — 236px max on web; full-width and always tappable on mobile._

**Variants:** Register (info / blue) · City selection (pink) · Zone selection (green) · Track my requests (amber) · Cancel reservation (danger)

**Anatomy**

- **1. Icon circle** — 40px round, ivory, tinted line icon
- **2. Title** — Mulish 800 · 15px
- **3. Description** — 12px · one line · ink-faint
- **4. Surface** — 16px radius · soft tint per intent · card shadow

**States**

- **Default** — Resting tint
- **Hover** — Lift + shadow (web)
- **Pressed** — 1px press
- **Focus** — Gold focus ring
- **Disabled** — 50% opacity

**Accessibility**

- Each card is a real button with a descriptive label.
- Icon paired with text — never icon-only.
- ≥44px tap height on mobile; the whole card is the target.

**Tokens**

- `--surface-2` — #F8F4ED
- `--radius-md` — 16px
- `--info` — #315777
- `--g500` — #C28D3D
- `--danger` — #AE4737

**Do**

- Keep one clear title + one line of help.
- Use the tint to group by intent, not to signal status.
- Make the whole card tappable.

**Don't**

- Don’t rely on the tint alone to convey meaning.
- Don’t shrink below a tappable size on mobile.
- Don’t overflow the description past two lines.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Table

`v1.0.0` · Stable · Cards & events

The web data table for rosters and reservations — sortable headers, row status and bulk selection. On mobile it collapses to stacked member cards. **Two uses were added to the Miqaat detail page on 2026-09-10/11**, both wearing this shell — radius 18, 2px `#EBE2D1` border, `#F8F4ED` tinted header, stacked-card fallback — so they read as the same kind of object: **1. Your Group, as a selection control.** A **Select** column of real `<input type="radio">` sharing one `name`, so the browser itself enforces single-select and arrow keys move between rows. The whole row selects on click but is deliberately **not** a button — no role, no raised treatment, just a pointer and a hover tint. A selected row takes a sand fill plus a 3px teal inset edge and a **Selected** tag; the gold avatar ring and **You** chip keep meaning identity, so fill means selection and ring means self — one channel per meaning. Columns: Select · Member · Registration Status · Pass Status. **2. Pass Listing**, for a multi-day pass: Day · Venue · Seat · Gate, one row per sitting, full width beneath the status. It is full width because four columns cannot fit the 40% Pass column without abbreviating all of them. Both hold back to **lg**, not **sm**. The sticky right column takes 380px, so at 768px the content column is ~440px — fixed columns of 62 + 178 + 200 consumed all of it and **collapsed the Member column to 0px**. Below lg the stacked cards carry the same facts.

_On mobile the table becomes a vertical list of member cards — tapping a row opens its detail sheet._

**Variants:** Grouped member table — web (guardian + dependent reserve together) · Grouped member table — web, with the status column · Grouped member card — mobile (the same group, stacked) · Grouped member card — mobile, with the status footer · Ungrouped — a member with no linked dependent

**Anatomy**

- **Grouped table — shell** — radius 14 · border #EBE2D1 · overflow-hidden · table-layout fixed · cols 58% / 20% / rest (72% / 28% without status)
- **Grouped table — header** — bg #F8F4ED · px-16 py-10 · 11px / 700 uppercase +0.6px · #6F6759 — the badge column’s header is deliberately **blank**
- **Linked band** — A full-width row: bg #E2EBF3 · px-16 py-8 · 15px link glyph + 12px / 700 #315777
- **Member cell** — px-16 py-9 · avatar 36 · gap-10 · name 14 / 18 / 700 #2c2721 · meta 12 / 16 #6F6759
- **Connector** — 2px · **#C28D3D** · absolute at left-33 (px-16 tables) / left-37 (px-20) / left-17 (mobile cards) — top 50% on the first row, bottom 50% on the last, so it spans avatar-centre to avatar-centre
- **Role badge** — Its own 20% column on web; inline beside the name on mobile
- **Status cell** — 6px dot + 13px / 700 — Pending #7C561D · #7C561D dot; not-valid #AE4737 · #BD5F28 dot
- **Grouped card — mobile** — radius 14 · border #EBE2D1 · band h-34 px-14 · rows px-14 py-6, each row py-8 · footer border-t #F0EAE0 px-14 py-12
- **1. Header** — Sticky, sortable, 10px uppercase labels on sand
- **2. Row** — 48–52px, bottom hairline, hover tint (web)
- **3. Status cell** — Role / status badge — never colour alone
- **4. Selection** — Leading checkbox for bulk actions

**States**

- **Default** — Resting rows
- **Hover** — Row tint (web)
- **Selected** — Checkbox + row highlight
- **Sorted** — Active column caret
- **Empty** — Empty-state row
- **Loading** — Skeleton rows

**Behaviour**

- **A guardian and their dependent are one row-group, never two rows.** The teal band spans every column, the gold connector joins the avatars, and any row action (reserve, remove) acts on the whole group — the group is the smallest allocatable unit.
- The band label is one base string — **“Guardian + dependent · registered together”** — that each screen rewrites for its own verb: **reserve together** (City Selection · Arrange Cities · Confirmed view), **reserved together** (City Allocation), **added together** (the ITS lookup). Same component, same colours, screen-specific verb.
- The connector’s left offset tracks the cell padding — 33px in a px-16 table, 37px in a px-20 table, 17px in a px-14 mobile card — so it always lands on the 36px avatar’s centre line.
- A group of one renders with **no band and no connector**; the linked treatment appears only when there is something to link.
- On a linked group the row borders are suppressed — the band is the separator, so the members read as one block rather than two independent rows.
- Sort by tapping a header; one active sort at a time.
- Bulk actions appear once rows are selected.
- On mobile the table reflows to cards — never a horizontally-scrolling grid.

**Responsive**

- **Grouped members are a table on web and cards on mobile.** The row-group becomes one card, the teal band becomes its 34px header, and the role badge leaves its column to sit inline beside the name.
- Web (≥640px): a real **<table>** with a fixed layout — Member 58% · badge 20% · status the rest (72% / 28% when there is no status column). Cells px-16 py-9.
- Mobile (<640px): one card per group — radius 14, band h-34 px-14, rows px-14 py-6 with each member row py-8, and an optional **Status : Pending** footer above a #F0EAE0 rule.
- The 36px avatar and the 2px #C28D3D connector are identical on both; only the connector’s left offset moves with the padding (33px table → 17px card).
- A dense table is never shrunk onto a phone — it is replaced by the card equivalent.

**Accessibility**

- Real **<table>** with th scope — screen-reader navigable.
- Status is a labelled badge, not colour only.
- Sort state announced via aria-sort.

**Tokens**

- `--surface-2` — #F8F4ED
- `--border-card` — #F0E6D2
- `--ok-bg` — #E4F2E9

**Do**

- Reflow to member cards on mobile.
- Keep the header sticky on long lists.
- Show status as a labelled badge.

**Don't**

- Don’t shrink the full grid to phone width.
- Don’t rely on row colour alone for status.
- Don’t hide the sort affordance.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Event Journey Calendar

`v1.0.0` · Stable · Cards & events

The month calendar on the Event Journey page. Day numbers are **Hijri**, computed through **Intl islamic-civil**; the grid container is the event’s Gregorian month, so every milestone of the journey is guaranteed to be visible together. Milestone days are painted in the milestone’s own colour — there is no day selection, no month navigation and no filtering.

**Anatomy**

- **Card — web** — radius 18 · border #F0E6D2 · bg #FFFFFF · p-20
- **Card — mobile** — radius 16 · border #F0E6D2 · bg #FFFFFF · p-14
- **Month title** — Marcellus — web 26px, mobile 19px · #163536 · year web 14px / mobile 12px · +1px tracking · #8C7252
- **Weekday row** — grid-cols-7 · Su Mo Tu We Th Fr Sa · web 13 / 600 pb-10 · mobile 12 / 600 pb-6 · #6F6759
- **Grid** — 42 cells (6 × 7) · web border-l + border-t #F0EAE0, radius 14 applied per corner cell (0 · 6 · 35 · 41) so tooltips can still escape · mobile row-gap 4, no borders
- **Day cell — web** — min-height 92px · border-b + border-r #F0EAE0 · p-9
- **Day cell — mobile** — h-40 · centred
- **Plain day** — web 14px / 700 · mobile 13px / 500 · #2c2721 — outside the month #B9B1A3
- **Milestone cell — web** — Whole cell filled with the milestone colour
- **Day badge — web** — 28px white circle · shadow 0 2px 6px −3px rgba(0,0,0,.4) · 13 / 700 in the milestone colour
- **Milestone label — web** — Only on the milestone’s labelDay · mt-7 · gap-5 · icon 14 white · title 12 / 15 / 600 white, wraps
- **Milestone day — mobile** — 30px circle in the milestone colour · 13 / 700 white
- **Legend — mobile** — border-t #F0EAE0 · pt-12 · column-gap 14 · row-gap 8 · 9px dot + 12px #5B5142 label
- **Hover tooltip — web** — w-224 · mt-10 · radius 12 · border #F0E6D2 · p-13 · shadow 0 16px 40px −14px rgba(22,53,54,.4) · 10px rotated arrow · 150ms opacity

**States**

- **Plain day** — Hijri number only, #2c2721
- **Outside the month** — Same number, muted to #B9B1A3 — never removed
- **Milestone day** — Filled cell (web) / filled circle (mobile) in the milestone colour
- **Label day** — The one day of a multi-day milestone that also carries the icon + title
- **Hover — web only** — Tooltip fades in over 150ms with the full Opens / Closes detail
- **Mobile** — No hover — the legend carries every milestone name instead

**Behaviour**

- Day numbers, the month name and the year are **Hijri**, produced by **Intl.DateTimeFormat('en-u-ca-islamic-civil')** — the tabular/arithmetic Hijri calendar, chosen because it is deterministic across browsers where **islamic** (Umm al-Qura) varies by ICU version.
- The **grid** is still built on the event’s Gregorian month. A Hijri month is only 29–30 days and the journey can straddle a lunar boundary, so anchoring the grid to the Gregorian month is what guarantees all seven milestones appear on one screen.
- Milestones are matched by **real date**, never by day number — Hijri day-of-month numbers repeat every ~29–30 days and cannot be compared directly.
- A milestone can span several days (**days[]**); only **labelDay** carries the icon and title, the other days are painted but bare.
- The month header name is the **dominant** Hijri month across the Gregorian month — purely cosmetic, since the grid never changes shape.
- There is **no** month navigation, no day selection and no filtering. The calendar is a read-only picture of one event’s journey.

**Content**

- Milestone titles come from the event seed and are short noun phrases — “Registration open”, “City selection”, “Seat Allocation”.
- Dates read “DD MonthName YYYY” in Hijri, e.g. “15 Dhuʻl-Hijjah 1447”.
- Times are appended after an en dash with the zone: “– 09:00 AM IST”.

**Responsive**

- Web (≥640px): a 680px-ish right column of the two-panel page. Cells are **92px tall** and carry the icon + title inside the coloured block.
- Mobile (<640px): the calendar moves **above** the timeline in a single stacked column, cells shrink to **40px**, and every title moves out of the grid into the legend.
- The month title steps down 26 → 19px and the year 14 → 12px; weekday labels 13 → 12px.
- The hover tooltip simply does not exist on mobile — it is not replaced by a tap sheet, because the legend already names every milestone.

**Accessibility**

- Every milestone day shows its number in white on its colour; the meaning is carried by the icon and the written title, never by the fill alone.
- Mobile replaces the unavailable hover with a permanent legend, so no information is hover-only.
- Days outside the month stay visible and muted rather than blank, so the grid never has ambiguous empty cells.
- The tooltip is **role="tooltip"** and **pointer-events-none**, so it never traps the cursor.
- The grid is a plain div grid — no **role="grid"**, no arrow-key navigation, and the cells are not focusable, so the tooltip content is **unreachable by keyboard** —.
- Milestone colours are decorative fills; several (#28623D, #315777, #AE4737) are not in the system ramps —.

**Tokens**

- `Registration` — #28623D
- `City selection` — #BD5F28
- `Zone selection` — #315777
- `Raza` — #C28D3D
- `Seat Allocation` — #315777
- `Pass Allocation` — #AE4737
- `Miqaat / --e800` — #163536
- `Icon tint` — milestone colour + hex alpha 1F (≈12%)
- `#F0E6D2` — Card border — close to --border-card #F0E6D2 but not equal
- `#F0EAE0` — Grid line — not in DESIGN.md
- `#8C7252` — Year label — not in the --g* ramp (same value as the member-checkbox gold, DESIGN.md §15)
- `#B9B1A3` — Out-of-month day — not in DESIGN.md

**Do**

- Keep the grid anchored to the event month so all seven milestones stay visible together.
- Match milestones by real date, not by Hijri day number.
- Keep the mobile legend — it is the only place mobile names a milestone.

**Don't**

- Don’t add month navigation or day selection — this calendar is read-only.
- Don’t hide days outside the month; mute them.
- Don’t put the milestone title inside a mobile cell — it will not fit at 40px.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Event Journey card

`v1.0.0` · Stable · Cards & events

One milestone of the journey — a left colour accent, a tinted icon square, the milestone title, and its Opens / Closes pair or its single date. Cards hang off a dashed vertical rail with a colour dot per milestone. It is one card component repeated, not a grouped block.

**Variants:** Duration milestone — Opens + Closes · Point milestone — one labelled date · All seven milestone colours and icons

**Anatomy**

- **Card** — radius 14 · border #F0E6D2 · bg #FFFFFF · shadow 0 2px 10px −7px rgba(22,53,54,.18) · overflow-hidden
- **Colour accent** — absolute inset-y-0 left-0 · w-4 · the milestone colour — anchored to the card edge, never inset
- **Inner padding** — py-14 · pl-18 · pr-16
- **Icon square** — 30 × 30 · radius 9 · background = milestone colour at hex alpha 1F · icon 17px in the milestone colour
- **Title** — 16 / 21 · 700 · #163536 · gap-10 from the icon, vertically centred with it
- **Date rows** — mt-11 · flex-col · gap-7
- **Date row — label** — Gold 15px calendar glyph + “{label} :” · 13 / 18 · #6F6759
- **Date row — value** — mt-2 · pl-23 (aligns under the label text, not the icon) · 13 / 18 · 600 · #2c2721
- **Rail column** — w-18 · centred · dot 16px in the milestone colour, z-1
- **Rail line** — 2px dashed #EBE2D1 · runs behind the dots · starts at 50% on the first row, ends at 50% on the last, and overshoots by the gap in between so the segments bridge into one line
- **Panel — web only** — w-420 · max-h-560 · radius 20 · border #F0E6D2 · bg #FCFBF7 · p-22 · shadow 0 8px 28px −18px rgba(22,53,54,.25)
- **Panel heading** — “Timeline” 12 / 700 uppercase +2px #8C7252 · “Event Journey” Marcellus 24 / 30 #163536 · stays fixed while the list scrolls

**States**

- **Duration milestone** — Two rows — Opens and Closes, each date + time
- **Point milestone** — One row with its own label — “Issue date”, “Allocation date”
- **First card** — The dashed line starts at the dot, not above it
- **Last card** — The dashed line stops at the dot, not below it
- **Overflowing list — web** — Only the card list scrolls; the Timeline heading stays put
- **Scroll hint — web** — Once per session the list eases to 72px and back (750ms / 1750ms) so the scroll is discoverable

**Behaviour**

- The card renders **Opens + Closes** when the milestone has a **range**, and a single labelled row when it has a **single** — the same component covers both, driven by seed data.
- Label and value sit on **separate lines** deliberately: Hijri month names run longer than the old Gregorian strings, and an inline label + value forced an ugly mid-string wrap.
- Colour is assigned by milestone **key**, not by order — reg green · city orange · zone purple · raza gold · seat teal · pass rose · miqaat dark green. The dot, the accent bar and the icon tint all read from that one value.
- On web only the list scrolls inside the panel; the heading is fixed, so the section title never scrolls away.
- The auto-scroll hint fires once per session, guarded by **sessionStorage**, and only when the list actually overflows.

**Content**

- Titles are short noun phrases from the seed — never sentences.
- Duration milestones always say “Opens” and “Closes”, in that order.
- Point milestones carry their own label: “Issue date” for Raza, “Allocation date” for Seat and Pass.
- The value line is always “{Hijri date}” or “{Hijri date} – {time} {zone}”.

**Responsive**

- The card is **identical** on both platforms — same radius 14, same 4px accent, same 30px icon square, same 16 / 21 title.
- Web: the rail sits in a **420px fixed-width cream panel** beside the calendar, gap **14px**, and the list scrolls at **max-height 560px**.
- Mobile: the rail is a plain stacked list **below** the calendar with gap **12px** and no panel, no scroll container — the page scrolls instead.
- The page heading also steps: 28 / 34 on mobile → 40 / 46 on web; the description 14 → 15px.

**Accessibility**

- Each milestone is named in text — the colour accent and dot are reinforcement, never the signal.
- Dates and times are literal text, including the timezone.
- The card is static content, not a control — nothing here is a click target that looks like one.
- The dashed rail is **aria-hidden** and **pointer-events-none**.
- Card body text is 13px, below the 15px reading floor of DESIGN.md §4 —.
- The web scroll hint animates the list without a **prefers-reduced-motion** guard —.

**Tokens**

- `Registration` — #28623D
- `City selection` — #BD5F28
- `Zone selection` — #315777
- `Raza` — #C28D3D
- `Seat Allocation` — #315777
- `Pass Allocation` — #AE4737
- `Miqaat / --e800` — #163536
- `--g500` — #C28D3D — the date-row calendar glyph
- `#F0E6D2` — Card + panel border
- `#FCFBF7` — Web panel fill — not in DESIGN.md
- `#EBE2D1` — Dashed rail — not in DESIGN.md
- `#163536 / #2c2721 / #6F6759` — Title / value / label inks — none are --ink #2c2721

**Do**

- Keep the accent bar flush to the card edge — inset, it reads as detached.
- Keep label and value on separate lines so long Hijri months never break mid-string.
- Let one card component serve both range and single milestones.

**Don't**

- Don’t merge the milestones into one grouped panel — they are separate cards on a rail.
- Don’t reassign colours by position; they belong to the milestone key.
- Don’t make the whole card tappable — it is not a control.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Phase badge

`v1.0.0` · Stable · Feedback & status

“PHASE 1 · LIVE” — the green pill that says booking is open for your Jamaat right now, plus the info tooltip that explains what happens after. When the window has closed the same slot carries a maroon “Slot Closed” card instead.

**Variants:** Badge — default (h-26) · Badge — compact (h-22, mobile) · Tooltip — Phase 1 live · Slot closed — the window has passed

**Anatomy**

- **Badge** — h-26 (compact 22) · radius-full · bg #216163 · px-11 (compact 9) · gap-5
- **Live dot** — 6px (compact 5) · radius-full · #CBE0C0
- **Badge label** — 11px (compact 10) · 700 · uppercase · +0.6px (compact +0.4px) · white · “Phase 1 · Live”
- **Info button** — 18px (compact 16) · #6F6759 · aria-label “Phase 1 info”
- **Tooltip** — w-272 → sm:w-300 · radius 16 · border #CBE0C0 · bg #E4F2E9 · shadow 0 16px 44px −12px rgba(22,53,54,.3) · top calc(100% + 10px) · z-60
- **Tooltip anchor** — right-0 by default · left-0 in compact mode, so the mobile badge’s tooltip opens inward
- **Tooltip badge** — radius-full · bg #1C494A · px-12 py-5 · 11px / 700 uppercase +0.7px white
- **Tooltip title** — mt-12 · 18 / 24 · 700 · #163536
- **Tooltip body** — mt-6 · 14 / 20 · #5B5142
- **Divider** — 1px · #CBE0C0
- **Tooltip footer** — px-18 py-13 · 14 / 20 · #5B5142 · the phase name in 700 #163536
- **Host variant** — PhaseBadge — h-28 · px-13 · 7px dot, with a dark w-220 radius-8 #2c2721 tooltip instead of the green card
- **Slot closed** — radius 16 · border #EFC9C6 · bg #F8E9E7 · badge #AE4737 · body #5B5142 · divider #EFC9C6 · footer #5B5142 with #2c2721 emphasis

**States**

- **Live** — Green pill with the mint pulse dot
- **Tooltip closed** — opacity 0, pointer-events-none — occupies no interaction space
- **Tooltip open** — Fades to opacity 1 over 200ms — hover on web, tap the (i) on mobile
- **Slot closed** — The whole badge is replaced by the maroon card; the LIVE pill is dropped, not restyled
- **Request mode** — No badge at all — the Slot Closed card explains the state instead

**Behaviour**

- The (i) is a real toggle, not hover-only decoration: tapping it flips the tooltip, which is the **only** way to open it on mobile. Desktop additionally opens it on hover.
- The tooltip anchors **right-0** at full size and **left-0** when compact, so the mobile badge opens its tooltip inward instead of off-screen.
- The closed state is a different component, not a variant — the LIVE badge is dropped entirely, because a closed slot is not live.
- The tooltip carries two facts in two blocks separated by a rule: what you can do now, and what happens after.
- The host self-allocation flow uses a plainer dark tooltip — one sentence, hover-only.

**Content**

- The badge is always “Phase 1 · Live” — a middot, not a dash.
- The tooltip title is an instruction: “Reserve your slot”.
- The footer names what comes next and when, in one sentence.
- Closed copy is plain and non-blaming: “You missed your turn”, then how to recover.

**Responsive**

- Web (≥640px): full size — h-26 badge, 18px (i), 300px tooltip, opens on hover _and_ tap.
- Mobile (<640px): compact — h-22 badge, 16px (i), 272px tooltip, and tap is the only way in.
- The tooltip flips its anchor with the size, so it never runs off the side of a phone.
- The Slot Closed card is full-width on both and does not shrink — it is the only thing explaining the state.

**Accessibility**

- The (i) is a real **<button>** with **aria-label="Phase 1 info"** and **stopPropagation**, so it never triggers the card behind it.
- Mobile has a tap path to the tooltip — the content is not hover-gated.
- “Phase 1 · Live” is a written label; the mint dot is reinforcement, not the signal.
- White on #216163 clears AA; the tooltip’s #163536 and #5B5142 on #E4F2E9 both clear AA.
- The tooltip is **pointer-events-none** and has no **role="tooltip"** or **aria-describedby** tying it to the button, so it is not announced —.
- The host variant’s tooltip is hover-only with no tap toggle —.

**Tokens**

- `--e600` — #216163 — badge fill
- `#CBE0C0` — Live dot — not in DESIGN.md
- `#E4F2E9 / #CBE0C0` — Tooltip fill and border
- `#1C494A` — Tooltip badge fill
- `--e800` — #163536 — tooltip title
- `--ink-2` — #5B5142 — tooltip body
- `#F8E9E7 / #EFC9C6 / #AE4737` — Slot-closed fill, border, badge
- `--ink-3` — #6F6759 — the (i) glyph

**Do**

- Keep the (i) tappable — hover alone strands mobile users.
- Drop the LIVE badge entirely when the window closes.
- Keep the two tooltip facts separated by the rule.

**Don't**

- Don’t rely on the mint dot to mean “live”.
- Don’t restyle the live badge into the closed state — they are different components.
- Don’t put the phase deadline only in the tooltip.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Allocation hint

`v1.0.0` · Stable · Feedback & status

The amber line that tells you what you just did and what to do next — “Selected host city Colombo — select members below”. It is the bridge between picking a city and allocating people to it.

**Variants:** Web — inline pill in the step row · Mobile — full-width banner · Nothing picked yet

**Anatomy**

- **Pill — web** — h-36 · radius-full · border 1px #EDD3BC · bg #F8EFDD · px-15 · gap-8
- **Banner — mobile** — radius 12 · same border and fill · px-14 py-12 · gap-8 · mx-16 · mt-12
- **Icon** — 16px map-pin, filled #7C561D
- **Text — web** — 14px · 600 · #7C561D
- **Text — mobile** — 13 / 18 · 600 · #7C561D
- **City name** — 700 · #216163 — the only teal in the line, so the city is what the eye lands on
- **Empty copy** — 700 throughout · #7C561D · no city name to emphasise

**States**

- **City picked** — “Selected {host|relay} city {name} — select members below”
- **Nothing picked** — “Select a city above to start allocating your members” — set in bold, since there is no name to emphasise
- **Request mode** — Every verb switches: “Requested … — request members below”, and the empty copy becomes “Choose a city above to start requesting your members”

**Behaviour**

- The kind word follows the city’s real type — “host city” or “relay city”, never a generic “city”.
- Only the city **name** is teal. The rest stays amber, so the sentence reads as guidance and the name reads as the answer.
- Request mode swaps the verbs rather than showing a different component — one line, two vocabularies.
- The hint is a status line, not a control — nothing in it is clickable.

**Content**

- One sentence, two halves, joined by an em dash: what happened — what to do next.
- Always name the city. “Selected a city” without the name is not the same message.
- Never end with a full stop — it is a prompt, not a statement.

**Responsive**

- Web (≥640px): an inline pill that sits _in_ the step-chip row, so progress and the next instruction read as one line.
- Mobile (<640px): a full-width banner pinned inside the sticky action bar, where it stays visible while the member list scrolls.
- Type steps 14 → 13px and gains an 18px line-height, because the mobile banner is allowed to wrap and the pill is not.
- Colours, icon and copy are identical — only the container shape changes.

**Accessibility**

- Amber #7C561D on #F8EFDD clears AA for 13–14px text.
- The pin icon is decorative; the sentence carries the whole message.
- The state is written out, never implied by the tint alone.
- Neither variant is wrapped in a live region, so a screen reader is not told when the hint changes after picking a city —.

**Tokens**

- `#F8EFDD` — Fill — not in DESIGN.md
- `#EDD3BC` — Border
- `#7C561D` — Pin fill
- `#7C561D` — Text — close to --g700 #71593d but not equal
- `--e600` — #216163 — the city name

**Do**

- Keep the city name teal and everything else amber.
- Keep both platforms on the same sentence.
- Keep it visible while the member list is being worked.

**Don't**

- Don’t make it a toast — it is persistent state, not a transient confirmation.
- Don’t drop the city name to save width.
- Don’t put an action inside it.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Members chip

`v1.0.0` · Stable · Feedback & status

A single amber pill showing how many people are in the party — sits opposite the page heading on the allocation screens so the size of the group is always in view while you allocate it.

**Anatomy**

- **Pill** — h-34 · radius-full · bg #F8EFDD · px-16 · gap-8
- **Icon** — 15px people glyph, stroked #7C561D at 1.4
- **Label** — 15px · 700 · #7C561D · “{n} members”

**States**

- **Default** — The party’s total member count — the only state
- **Singular** — Copy is not pluralised in code; “1 members” is possible —

**Behaviour**

- Shows the **total** members in the party, not the number allocated so far — the allocated count lives in the Step indicator’s “Members X/Y” chip beside it.
- It is static: not a filter, not a link, not a toggle.
- It sits opposite the page heading so the party size stays visible while the list below scrolls.

**Content**

- Always “{n} members” — the number first, the noun after.
- It counts people, not groups — the Step indicator counts allocation progress.

**Responsive**

- Renders on the **desktop panel heading only**; the mobile layout carries the count in the sticky action bar instead.
- One fixed size — h-34, 15px label — it never scales down.
- Because it is desktop-only, it has no touch-target obligation.

**Accessibility**

- The count and the word “members” are both real text; the glyph is decorative.
- Amber #7C561D on #F8EFDD clears AA at 15px / 700.
- Not a control, so it is correctly not focusable.

**Tokens**

- `#F8EFDD` — Fill — not in DESIGN.md
- `#7C561D` — Icon + label — not in the --g* ramp

**Do**

- Keep it beside the page heading.
- Keep it showing the total, not the progress.

**Don't**

- Don’t make it interactive.
- Don’t reuse it for the allocated count — that is the Step indicator’s job.
- Don’t shrink it into the mobile layout; mobile has its own treatment.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Notification card

`v1.0.0` · Stable · Feedback & status

One notification row — a category-tinted icon tile, an unread dot, a title, a two-line body, an optional PDF attachment, and a category + time footer. The same component appears in the web dropdown and on the mobile page. Read and unread are two complete visual treatments, not one dimmed colour.

**Variants:** Unread — the resting state · Read — dot collapsed, everything muted · With a PDF attachment · Category tints — Invitation · Raza · Zone / City selection · Registration · System

**Anatomy**

- **Row** — flex · items-start · gap-12 · px-16 py-13 · hover #FCFBF7 (web)
- **Icon tile** — 40 × 40 · radius 10 · icon 18 · background + colour from CATEGORY_STYLE · opacity .55 once read
- **Unread dot** — 7px circle · #AE4737 · mr-6 — animates to width 0 / opacity 0 over 300ms when marked read
- **Title** — 14 / 20 · 700 · #163536 · truncate — read: 600 · #6F6759
- **Chevron** — 14px · #B9B1A3 · ml-6 — only when the card leads somewhere
- **Body** — 13 / 18 · #5B5142 · line-clamp-2 — read: #6F6759
- **Attachment** — mt-6 · radius 10 · bg #F0EAE0 · px-12 py-9 · gap-10 · PDF tile 32 radius 6 #AE4737 with a 7.5 / 900 white label · name 12 / 16 / 600 · meta 11 / 15 #6F6759
- **Footer** — gap-4 · category 12 / 16 / 600 in its CATEGORY_STYLE label colour · “· {time}” 12 / 16 #6F6759

**States**

- **Unread** — Red dot · title 700 #163536 · body #5B5142 · icon at full opacity · category in its own colour
- **Read** — Dot collapses to width 0 · title 600 #6F6759 · body #6F6759 · icon opacity .55 · category #B9B1A3 · time #B9B1A3
- **Transition** — 300ms across width, margin, opacity and colour — the dot slides away rather than vanishing
- **Hover — web** — Row tint #FCFBF7
- **With attachment** — A parchment strip with a red PDF tile — adds 59px (mt-6 + py-9×2 + 32px tile, plus the row’s 3px gap)
- **Actionable** — A chevron appears; tapping routes or opens the invitation popup
- **Inert** — No actionRoute and no popup — no chevron, nothing happens on tap

**Behaviour**

- Read and unread are a complete restyle — every text colour, the icon opacity and the dot move together. The distinction survives grayscale.
- The title truncates to one line and the body clamps to two; neither ever pushes the row past those limits.
- Both the glyph and the tint come from the notification’s **category** — five glyphs (envelope · document · pin · person · calendar) across six categories.
- A card with neither an actionRoute nor a popup is inert and shows no chevron — the affordance never lies.
- Marking read is instant and local; there is no undo, which is why nothing is ever removed from the list.

**Content**

- The title names what happened, in the past tense, in three or four words.
- The body says what to do next — “Pick your zone before it closes on 21 Jun”, not “status changed”.
- Attachment meta is always “{TYPE} · {size}”.
- Category text matches the filter chip labels exactly, so the two read as one system.

**Responsive**

- The card itself does not change between platforms — same 40px tile, same 14 / 20 title, same px-16 py-13.
- What changes is the container: a flush row with a hover tint on web, its own 16px-radius card with an 8px gap on mobile.
- Hover exists only on web; the mobile row is tap-only.
- The row grows only downward — a longer body clamps at two lines, so a list of ten stays predictable in height.

**Accessibility**

- Unread is carried by the dot **and** the weight **and** the ink darkness — three signals, none of them colour alone.
- The category is a written word, not just a tint.
- The attachment name and size are real text beside the PDF tile.
- Category tints are decorative; the meaning always sits in the label.
- The row is clickable but is a **<div>** with an onClick — no button or link semantics, and no keyboard focus —.
- Body text is 13px, below the 15px reading floor in DESIGN.md §4 —.

**Tokens**

- `Invitation` — bg #E2EBF3 · icon + label #315777
- `Raza` — bg #F8EFDD · icon + label #7C561D
- `Zone selection` — bg #E2EBF3 · icon #315777 · label #216163
- `City selection` — bg #E2EBF3 · icon #315777 · label #216163
- `Registration` — bg #F2F8F8 · icon + label #216163
- `System` — bg #F2F8F8 · icon + label #6f6759
- `--e600` — #216163 — the only ramp token in the set
- `Divergence` — Every other value above sits outside the DESIGN.md ramps — the notification surfaces run a cooler, greyer palette than the rest of the product

**Do**

- Keep read and unread as full treatments, not just an opacity change.
- Keep the chevron tied to whether the card actually leads somewhere.
- Keep the category word next to its tint.

**Don't**

- Don’t let the title wrap — it truncates by design.
- Don’t change the padding or the tile size between web and mobile.
- Don’t remove a notification once it is read — it mutes, it does not disappear.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Role badges

`v1.0.0` · Stable · Feedback & status

Tinted pills that mark a person’s role — Registrant, Dependent, Caregiver, Guardian. Each has a fixed tint and text tone.

**States**

- **Registrant** — Teal tint
- **Dependent** — Gold tint
- **Caregiver** — Teal tint
- **Guardian** — Purple tint

**Accessibility**

- Always paired with the role word — never colour alone.
- Text clears AA on its tint.

**Tokens**

- `--ok-bg` — #E4F2E9
- `--warn-bg` — #F8EFDD
- `--info-bg` — #E2EBF3
- `--purple-bg` — #EEE7F3

**Do**

- Use the fixed tint per role.
- Keep the label short.

**Don't**

- Don’t invent new role colours.
- Don’t drop the text label.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Status indicators

`v1.0.0` · Stable · Feedback & status

Two forms, one rule: a status is never colour alone. **Registration status tag** — the chip on every Miqaat card and detail page (`RegistrationMeta` in MiqaatList). A neutral sand chip (`#FAF7F2` on `#EBE2D1`, radius 14) reading “Registration”, then a 7px dot, then the state word — the dot and the word in the state’s colour. The word is always written out. Red is never used — see Color → Registration status. **Status dot** — a coloured dot plus a label for live, upcoming, issued and pending. The dot never carries meaning on its own.

**States**

- **Open** — Tag · dot + word · #28623D (--ok-ink) — the window is open and the user can act
- **Done** — Tag · dot + word · #216163 (--e600) — the user has registered (also “Registered”)
- **Not open yet** — Tag · dot + word · #7C561D (--warn-ink) — a countdown to opening sits below
- **Closed** — Tag · dot + word · #6F6759 (--ink-3) — the window has passed; neutral, nothing is wrong
- **Not eligible** — Tag · dot + word · #7C561D (--warn-ink) — the reason is given in words
- **Live** — Dot · teal + halo
- **Upcoming** — Dot · teal
- **Pending** — Dot · amber
- **Issued** — Dot · teal

**Accessibility**

- Dot + word together on every tag; the dot is decorative, the word is the accessible name.
- Each state has its own colour and its own word, so the tag survives grayscale and colour-blindness.
- The halo adds a second cue for “live”.

**Tokens**

- `Done` — --e600 #216163
- `Open` — --ok-ink #28623D
- `Not open yet · Not eligible` — --warn-ink #7C561D
- `Closed` — --ink-3 #6F6759
- `Tag chip` — #FAF7F2 on #EBE2D1 · radius 14 · dot 7px · gap 8
- `--ok` — #3E5E5E
- `--info` — #315777

**Do**

- Use the tag for registration state on Miqaat cards and the detail page — one tag per card.
- Keep the chip neutral; only the dot and the word carry the state colour.
- Write the state word out in every state.

**Don't**

- Don’t add icons to the tag — the dot and the word are the whole signal.
- Don’t colour a status red — red is for errors and destructive actions only.
- Don’t use a bare dot without its word.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Alerts

`v1.0.0` · Stable · Feedback & status

Inline messages with a soft tint, an icon and a short message — info, success, warning and danger.

**Variants:** Info · Success · Warning · Danger

**Accessibility**

- Icon + tint + message — three cues, never colour alone.
- Danger alerts explain the fix.

**Tokens**

- `--info-bg` — #E2EBF3
- `--ok-bg` — #E4F2E9
- `--warn-bg` — #F8EFDD
- `--danger-bg` — #F8E9E7

**Do**

- Keep the message to one action.
- Explain how to resolve an error.

**Don't**

- Don’t stack many alerts.
- Don’t use danger for non-errors.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Toasts

`v1.0.0` · Stable · Feedback & status

**Card toast** (added 2026-10-14 from client review; live on the Login screen) — the one toast for the whole app. A white 330px card, radius 14, a 5px coloured left edge, a soft shadow and a thin cream ring; a 38px state icon whose ring draws itself, then its glyph; then the message. **No heading** — the message carries it. Four states, only the colour and icon change: success (tick), error (! in a circle), warning (! in a triangle), info (i). Two kinds: **closes itself** (no ×, ~3.8 s) for quick confirmations and nudges, and **stays until closed** (× in a 44px target) for messages the person must read — often not caused by their last tap. Fixed at the top-right under the app bar: top 68px on phones, 76px on web. The colours come from the V1.0 source and are not yet Mumin-facing tokens —. **Legacy pill** — still on six screens until they move to the card toast. The transient line that confirms what just happened, or explains why an action did nothing. One shape, one position, one timing across every screen — only the colour and the icon change with the tone. A second, separate pill (Reserve tip) names each member as they are reserved.

**Variants:** Login · session ended by the system — info, with × · Login · wrong ITS ID or password — error, with × · Select city · group reserved — success, no × · Select city · nothing selected yet — warning, no × · Add People · member already added — error, no × · Ask Help · reopen request sent — success, no × · Detail page · a window not open yet — info, no × · Legacy pill · Warn — the default tone (blocked action, precondition not met) · Success — something completed · Error — declared in code, not used by any screen yet · Reserve tip — a separate queued pill, one per member reserved

**Anatomy**

- **Card toast — card** — w-330 (max calc(100vw − 24px)) · radius 14 · border-left 5px state colour · bg #FFF · py-12 ps-12 pe-16 (pe-4 with ×) · gap-12 · shadow 0 16px 36px −12px rgba(22,53,54,.45) + 1px ring #E7DFC9
- **Card toast — icon** — 38px · ring (triangle for warning) draws 520ms from 120ms, glyph 300ms from 560ms, dot fades in at 640ms
- **Card toast — message** — Mulish 14 / 19 · 600 · #233030 · wraps
- **Card toast — heading (optional)** — Mulish 11 / 19 · 800 · uppercase · +0.9px · state title colour (success #1F7A4D · error #C53030 · warning #A9740F · info #2E6A7D). Defaults to the state name; can be overridden. Off by default — shipping toasts have no heading
- **Card toast — ×** — 16px cross #5B5142 in a 44 × 44 target · aria-label “Close” · hover #F8F4ED
- **Card toast — states** — success #1F7A4D / #EAF5EE · error #C53030 / #FDECEC · warning #C98A2E / #FDF0DB (glyph #8A5A1E) · info #2E6A7D / #E1EEF1
- **Card toast — placement** — fixed · z-140 · under the app bar: top-68 right-12 (phone) · top-76 right var(--content-px) (web). **Screens with no app bar** (Login): top-16 (phone) · top-24 (web), so it sits in the empty top-right corner instead of over the page heading
- **Card toast — motion** — slides in from the right 360ms cubic-bezier(0.16,1,0.3,1); out 240ms to the right; reduced motion: no animation, icon fully drawn
- **Card toast — roles** — error role=alert aria-live=assertive; the rest role=status aria-live=polite
- **Legacy pill** — radius-full · px-18 py-10 · gap-8 · max-width calc(100% − 20px)
- **Label** — 13.5px · 600 · **whitespace-nowrap** — the message never wraps, so it must stay short
- **Warn icon** — 15px info circle stroked #7C561D — the only tone that draws one
- **Warn** — bg #F8EFDD · ink #7C561D · shadow 0 12px 30px −8px rgba(120,80,20,.32)
- **Success** — bg #216163 · ink #FFFFFF · shadow 0 12px 30px −8px rgba(22,53,54,.5)
- **Error** — bg #AE4737 · ink #FFFFFF · shadow 0 12px 30px −8px rgba(165,42,42,.4)
- **Placement** — fixed · inset-x-0 · **bottom-118** · z-90 · px-16 — sits just above the sticky CTA
- **Alignment** — Centred by default; **align="right"** tucks it to sm:pr-var(--content-px) to clear a busy centre column
- **Reserve tip — pill** — radius-full · px-16 py-10 · gap-9 · bg #216163 · shadow 0 12px 30px −8px rgba(22,53,54,.5)
- **Reserve tip — icon** — 16px circle filled #3E5E5E with a white tick — a _filled_ badge, unlike the warn tone’s outline
- **Reserve tip — placement** — fixed · **bottom-128** · right-16 (sm:right-var(--content-px)) · z-95 — 10px above the toast lane and always right-aligned

**States**

- **In** — toast-in — 200ms, opacity + translateY(10px) + scale(.98), cubic-bezier(0.16, 1, 0.3, 1)
- **Hold** — **2800ms** default from useToast; Add People / Invite Mehmaan use 4500ms, the notification surfaces 2500ms, Manage Reservations 2200ms
- **Out** — Unmounted — the toast has no exit animation
- **Reserve tip in** — reserve-tip-in — 240ms, translateY(12px) + scale(.96)
- **Reserve tip out** — reserve-tip-out — 220ms, translateY(8px) + scale(.97), cubic-bezier(0.4, 0, 1, 1)
- **Replaced** — A new toast clears the previous timer and swaps the text — it never stacks

**Behaviour**

- One hook, **useToast(duration = 2800)**, owns the state and the timer, so auto-dismiss timing is identical wherever it is used.
- Toasts **never stack**. A new message clears the running timer and replaces the text; the **key={toast.text}** restarts the entrance animation so a repeat of the same action still reads as new.
- The **warn** tone is the default and carries the bulk of the messages — it is used for “you cannot do this yet”, not for failure. There is no destructive error path in the product that reaches the error tone.
- The **error** tone is defined in STYLE but no screen currently calls **showToast(…, 'error')** —.
- Reserve tip is a **queue**, not a toast: reserving four members plays four pills one after another (in → hold → out), each naming its own member, so the user can see exactly who was moved.
- Because the label is **whitespace-nowrap**, a long message will overflow rather than wrap — messages are written short for that reason.

**Content**

- One line, sentence case. It must fit on one line at 390px — the label does not wrap.
- Blocking messages say **what to do**, not what failed: “Please select a city first.”, not “No city selected”.
- Blocking messages end in a full stop; short confirmations (“Request cancelled”, “Guardian removed”) do not — an inconsistency in the current copy.
- Names are always first-name only: “{FirstName} added to the table.”
- Never put an action inside a toast — it disappears.

**Responsive**

- Identical geometry on both platforms — same radius, padding, type size and 2800ms hold.
- Placement is the same lane on both: **bottom-118**, just above the sticky footer CTA, so it never covers the primary action.
- Only the horizontal inset differs: right-aligned toasts sit at **16px** on mobile and at **var(--content-px)** on web, so they line up with the footer’s content inset.
- The Reserve tip is always right-aligned on both, 10px higher than the toast lane, so a queued tip and a toast can coexist without overlapping.

**Accessibility**

- Both are **role="status"** with **aria-live="polite"** — announced without stealing focus.
- Both are **pointer-events-none**, so they never block the CTA underneath.
- A toast is never the only place a result appears — the row status, the counter or the card state always changes too.
- Warn pairs its tint with an icon; success and error rely on the sentence, which always names the outcome.
- Neither entrance is **prefers-reduced-motion** gated —.

**Tokens**

- `--e600` — #216163 — success fill · Reserve tip fill
- `#F8EFDD / #7C561D / #7C561D` — Warn fill, ink and icon — none in DESIGN.md
- `#AE4737` — Error fill — not --danger #AE4737
- `#3E5E5E` — Reserve tip check badge
- `#CBE0C0 / #EFC9C6` — Declared ring colours — currently unused, since only warn draws an icon
- `Duration` — 2800ms default · 4500 / 2500 / 2200ms overrides

**Message inventory**

| Tone | Message | Where it fires |
| --- | --- | --- |
| Warn | Please select a city first. | City Selection · acting before a city is picked |
| Warn | Please select a relay city first. | City Selection · relay member row |
| Warn | Please select a zone first. | Zone Selection |
| Warn | Please choose a different city. | City Selection · member blocked for this city |
| Warn | This city is full — choose another. | City Selection · no seats for this group |
| Warn | This member can reserve once their city opens. | City Selection · phase not open yet |
| Warn | Reserve at least one group before confirming. | City Selection · host confirm |
| Warn | Allocate at least one member to a city before reserving. | City Selection |
| Warn | Allocate at least one member to a zone before reserving. | Zone Selection |
| Warn | Please allocate at least one member to a city before continuing. | City Selection · footer CTA |
| Warn | Please allocate the remaining members before continuing. | City Selection · footer CTA |
| Warn | Please select a zone for every reserved member before continuing. | City Selection · combined flow |
| Warn | No reservations to swap. | City Selection · Swap all |
| Warn | Held for 30s - tap confirm below to secure | City Selection · host hold timer |
| Warn | Host City preference quota reached. | Araz |
| Warn | Relay City preference quota reached. | Araz |
| Warn | Add a preferred city for at least one member first. | Araz |
| Success | Relay City preference: {city}. | Araz · preference set |
| Success | {FirstName} added to the table. | Araz |
| Success | Preferences updated. | Araz · re-submit |
| Success | Request submitted for approval | Host City Move |
| Success | Request cancelled | Host City Move |
| Success | Guardian updated to {FirstName} | Host City Move |
| Success | Guardian removed | Host City Move |
| Success | All notifications marked as read | Notification Panel + Notifications page |
| Success | Invitation accepted successfully | Notification Panel + Notifications page |
| Success | Invitation declined | Notification Panel + Notifications page |
| Success | Transfer request sent to {FirstName} | Manage Reservations |
| Success | Invitation sent. The member will appear here once they accept your request. | Add People · Invite Mehmaan (4500ms) |

**Do**

- Keep messages to one short line — they do not wrap.
- Say what to do next, not what failed.
- Use the Reserve tip queue when several members change at once, so each is named.

**Don't**

- Don’t stack toasts — replace instead.
- Don’t put a button or link in a toast.
- Don’t use a toast as the only record of a result.
- Don’t change the position per screen — the lane is fixed.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Allocation status

`v1.0.0` · Stable · Feedback & status

The per-member status shown on every allocation row — whether that member is reserved, waiting, blocked for this particular city, or has nothing to do yet. It is the one place the outcome of an allocation is written down, so a toast is never the only record.

**Variants:** Selected — reserved in the active city · Requested — staged, awaiting approval (closed-window flow) · Auto-allocated — a local event assigned it for you · Not Available · blocked for this city · Not Available · this city is full · Eligibility line — valid / not valid for allocation · Reserve action — appears only once a city is picked · No city picked yet — dashed placeholder, not a dead button · Covered by Select all — a muted dash, not a redundant button · Swap pending — teal action + the current allocation named

**Anatomy**

- **Selected pill** — radius-full · border 1px #CBE0C0 · bg #E4F2E9 · px-14 py-7 · 13 / 700 · #28623D · 15px outlined check
- **Requested pill** — Same geometry · border #E3C087 · bg #F8EFDD · #7C561D · 15px clock glyph
- **Not Available pill** — h-34 (mobile h-30) · radius-full · border #EFC9C6 · bg #F8E9E7 · px-16 (mobile 14) · 13px (mobile 12.5) / 700 · #AE4737 · **no icon**
- **Blocked hint** — Under the pill · right-aligned · 11.5px (mobile 11px) / 600 · #AE4737 — “Please choose a different city.” or “This city is full — choose another.”
- **Eligibility line** — 12.5px / 700 · gap-6 — valid #28623D with an outlined check · not valid #AE4737 with an info glyph
- **Reserve pill** — h-30 · radius-full · border 1.5px #216163 · bg #216163 · px-16 · 12.5 / 700 · white
- **Placeholder** — h-30 · radius-full · border **1.5px dashed** #B9B1A3 · px-14 · 12 / 600 · #71593D · transparent — “Select host or relay”
- **Covered dash** — 13px / 700 · #C6DCDB — a single em dash
- **Remove control** — 26px circle · 15px ✕ stroked #AE4737 · hover #F8E9E7 · active scale .90 · aria-label “Remove reservation”
- **Swap note** — 11.5 / 15 · #2c2721, with “You’re selected in {city}” in 700 #28623D

**States**

- **Selected** — Green outlined pill + a ✕ to remove
- **Requested** — Amber outlined pill with a clock — the closed-window flow stages rather than reserves
- **Auto-allocated** — Green pill, **no ✕** — a local event allocated it and the user cannot undo it
- **Locked** — Green pill, no ✕ — an approved request
- **Not Available · closed** — Admin closed this city for the member; the member’s own status stays valid
- **Not Available · full** — The city has no seats for this group
- **Opens later** — Neither pill — an “opens later” notice replaces the whole action
- **No city picked** — Dashed “Select host or relay” placeholder
- **Covered by Select all** — Muted em dash instead of a redundant per-row button
- **Swap pending** — Teal Swap-to action + a dashed gold card naming the target, with the current allocation still shown

**Behaviour**

- **Not Available never appears alone.** It is always paired with the reason underneath — “Please choose a different city.” or “This city is full — choose another.” — because the pill alone does not say _why_.
- The two red states are different facts: **closed** means the admin shut this city for that member (their own eligibility is still valid), **full** means the city is out of seats for the group. The pill is identical; the hint is what distinguishes them.
- Auto-allocated and locked rows deliberately drop the ✕ — there is nothing the user may undo.
- When no city is picked yet the row shows a **dashed placeholder** rather than a Reserve button that would only fire a toast. The affordance never lies.
- When “Select all” already covers everyone, the per-row button collapses to a muted dash instead of repeating an action that would do nothing.
- Rows are ordered so every still-reservable group is listed first and “Not Available” rows sink to the bottom — so the red reads as capacity, not as a per-member eligibility verdict.
- Every state here has a matching **Toast** message, and the toast fires only when the user tries the blocked action. The row is the persistent record; the toast is the nudge.

**Content**

- Status words are past-tense outcomes: Selected · Requested · Auto-allocated.
- A blocked hint is a full sentence with a stop and tells the user what to do instead.
- “This city is full — choose another.” uses an em dash; the wording matches its toast exactly, so the row and the nudge never disagree.
- The placeholder names both options — “Select host or relay” — rather than a vague “Select a city”.

**Responsive**

- Web (≥640px): pills are **h-34** with 16px padding and 13px labels, sitting in the table’s Status and Action columns.
- Mobile (<640px): the same pills render at **h-30** with 14px padding and 12.5px labels inside the member card, and the blocked hint drops from 11.5px to 11px.
- The eligibility line is mobile-card-only — on desktop that fact lives in its own Status column.
- The pill + hint pair always right-aligns as a column, so a two-line blocked state never pushes the row’s other content around.

**Accessibility**

- Every state is a written word — Selected · Requested · Auto-allocated · Not Available · Valid for allocation. Colour is reinforcement.
- The two green states pair their colour with an outlined check, the amber with a clock, the red eligibility line with an info glyph.
- **Not Available** is the one pill with **no icon** — it relies on the red tint plus the word plus the hint underneath.
- The remove control is a real button with **aria-label="Remove reservation"**.
- The status is never conveyed by a toast alone, which satisfies.
- The dashed placeholder is a **span**, not a disabled button — nothing focusable pretends to be actionable.

**Tokens**

- `#CBE0C0 / #E4F2E9 / #28623D` — Selected pill — border, fill, ink
- `#E3C087 / #F8EFDD / #7C561D` — Requested pill
- `#EFC9C6 / #F8E9E7` — Not-Available border and fill
- `--danger` — #AE4737 — Not-Available ink and the blocked hint
- `--e600` — #216163 — Reserve pill
- `#B9B1A3 / #71593D` — Dashed placeholder
- `#C6DCDB` — Covered-by-Select-all dash
- `#AE4737` — Remove ✕ — not --danger

**Do**

- Always pair Not Available with the reason underneath.
- Drop the ✕ when the user genuinely cannot undo the allocation.
- Show a dashed placeholder rather than a button that can only fail.

**Don't**

- Don’t use the same hint for “closed” and “full” — they are different facts.
- Don’t rely on the toast to carry the outcome; the row must hold it.
- Don’t show a Reserve button on a row that is Not Available.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Empty state

`v1.0.0` · Stable · Feedback & status

A calm placeholder when there’s nothing yet — a soft icon circle or dashed frame, a plain title and one guiding action. **The Miqaat list empty state (2026-09-11) is built from the page’s own vocabulary** rather than a grey box with a sentence in it: the same card shell and crimson→gold cap the Miqaat cards wear, a gold-ringed calendar medallion, and the **۞** rule from the login screen. Its copy says _why_ it is empty and what will change — "Nothing is open for registration right now. As soon as a Miqaat is announced it will appear here, and you will get a notification when its registration window opens" — not just that it is empty. The section heading stays above it; dropping the heading too would leave the mumin unsure whether the list failed to load or genuinely has nothing in it.

**Accessibility**

- States clearly what’s empty and what to do next.
- Not an error — calm tone.

**Tokens**

- `--surface-2` — #F8F4ED
- `--border-soft` — #EBE2D1

**Do**

- Offer one clear next step.
- Keep the tone reassuring.

**Don't**

- Don’t use error styling.
- Don’t leave a blank area with no explanation.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Notification badge

`v1.0.0` · Stable · Feedback & status

A small red count pill on the bell or unread items, signalling how many need attention.

**Accessibility**

- Count is read to screen readers (“3 unread”).
- Size stays legible; caps at 9+.

**Tokens**

- `--danger` — #AE4737

**Do**

- Show a precise count up to 9+.
- Clear it when items are read.

**Don't**

- Don’t use for non-urgent counts.
- Don’t rely on the dot with no number.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Status Tracker

`v1.0.0` · Stable · Feedback & status

The vertical journey timeline on the Miqaat detail page — Registration → City selection → Zone selection → Raza — with node states (done / current / pending) and status badges. **The section around it was rebuilt on 2026-09-10.** The order is now **Group table → Status + Pass → Pass listing**. The group table leads because it is the control that decides what everything below is about; picking a row drives both the timeline and the pass. The member-switcher dropdown that used to sit on top of this card is **gone** — 128 lines deleted — and the table is the single source of truth. Status and Pass sit **60 / 40** from **xl** (1280px) up and stack below it. Not at **lg**: the sticky right column already takes 380px, which would leave a 40% pass around 200px — under the pass card’s own proven 296px. The two columns **stretch to a common height** (`xl:items-stretch`), so the pass ends level with the timeline instead of a third of the way down it. The signed-in member is **selected by default**. An earlier build opened with nothing selected behind an empty state; landing blank and demanding a pick before showing anything was the wrong opening move.

**Anatomy**

- **Card** — radius 18 · border-2 #EBE2D1 · bg #FCFBF7 · padding 16
- **Node** — 42px circle · done = filled green + check · current/pending = #F8F4ED + ❖ #216163
- **Connector** — 2px line · #F8F4ED · 63px step gap
- **Badge** — h-20 · radius 50 · Done #E4F2E9/#3E5E5E
- **View Members** — h-26 · radius 14 · gold gradient · #216163

**States**

- **Done** — Filled green node + check + Done badge
- **Current** — ❖ node + accent #315777
- **Requested** — Amber node + clock + Requested badge
- **Pending** — Muted label + “Not yet opened”

**Accessibility**

- Each step’s state is a word + shape, not colour alone.
- Current step marked; done shows a check.

**Tokens**

- `--border-soft` — #EBE2D1
- `--e600` — #216163
- `--ok-bg` — #E4F2E9
- `--g300` — #E3C087

**Do**

- Show every step and its state.
- Keep the fixed 63px rhythm.

**Don't**

- Don’t hide upcoming steps.
- Don’t signal done by colour alone.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Important Notice

`v1.0.0` · Stable · Feedback & status

The numbered notice card — registration deadlines, guardian rules, capacity caveats — as a clean ivory list with circular number badges.

**Anatomy**

- **Card** — radius 18 · border-2 #EBE2D1 · bg #FCFBF7 · padding 14 · gap 16
- **Number badge** — 32px circle · bg #FCFBF7 · #163536 14px
- **Item text** — 14 / 24px · #2c2721

**States**

- **Default** — Static informational list

**Accessibility**

- Numbered list is a real ordered list.
- Body text ≥14px.

**Tokens**

- `--border-soft` — #EBE2D1
- `--ivory` — #FCFBF7

**Do**

- Keep numbers for ordered rules.
- Wrap long items, don’t shrink type.

**Don't**

- Don’t use for transient alerts — use an alert.
- Don’t drop below 14px.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## New Questions Card

`v1.0.0` · Stable · Feedback & status

The amber “new questions added” prompt on the registration card — flags newly-added questions that must be answered before City Selection opens.

**Anatomy**

- **Card** — radius 18 · border-2 #E3C087 · bg #F8EFDD · padding 18
- **Label** — 13px · +0.6 · #7C561D · dot #7C561D
- **Title** — 14 / 21 · #4B3C2A
- **Subtitle** — 13px · #71593D
- **Update Form** — h-46 · radius 12 · gold gradient · 15px #4B3C2A

**States**

- **New questions** — Amber card + count
- **None pending** — Card hidden

**Accessibility**

- Amber pairs with the “New Questions Added” label + icon.
- Count stated in words.

**Tokens**

- `--warn-bg` — #F8EFDD
- `--warn-ink` — #7C561D
- `--g300` — #E3C087

**Do**

- Show the count of pending questions.
- Route to the form via Update Form.

**Don't**

- Don’t use amber for success or neutral.
- Don’t hide the deadline context.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Loaders & skeletons

`v1.0.0` · Stable · Feedback & status

Spinners for in-progress actions and skeleton placeholders for loading content — calm, low-motion and reduced-motion aware.

_Buttons keep their label with an inline spinner; content areas show skeleton bars until data arrives._

**States**

- **Spinner** — Inline — action in progress
- **Skeleton** — Shimmer placeholder
- **Queue** — Full-screen waiting (allocation)

**Behaviour**

- Buttons disable and show a spinner while submitting, keeping their label.
- Skeletons match the shape of the content they replace.
- All motion respects **prefers-reduced-motion**.

**Accessibility**

- Loading announced via aria-busy.
- Reduced-motion slows or removes animation.
- Never leave the user without feedback during a wait.

**Tokens**

- `--surface-2` — #F8F4ED
- `--e600` — #216163

**Do**

- Keep the button label during loading.
- Match skeletons to real content shape.

**Don't**

- Don’t block the whole screen for a small action.
- Don’t animate aggressively.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Success modal

`v1.0.0` · Stable · Navigation & overlays

The end of registration — a fixed 440px modal on a solid deep-teal field, confirming what was registered and what happens next. It is the only full-screen blocking confirmation in the product, and the only surface that locks the page behind it.

**Variants:** Registration successful — the shipped state · Status pill — the fixed 101 × 32 “Registered” chip · Info banner — what happens next · Done — the gradient primary

**Anatomy**

- **Backdrop** — fixed inset-0 · z-40 · **solid** linear-gradient(160deg, #102223 0%, #163536 55%, #216163 100%) — the same LOADER_BG as the City Selection queue, not a black scrim and not a tint of the page beneath
- **Card** — fixed · centred by −50% translate · z-50 · **h-440 (fixed)** · w calc(100% − 32px) · max-w 400 · radius **30px** · bg white · overflow-clip
- **Header** — h-125 · bg **#1C494A** · overflow-clip
- **Ornament** — A masked PNG rotated 38.31° at **opacity .10** — decorative texture, drawn from a 4398 × 4270 stage so the pattern lands identically to Figma
- **Icon** — 50px white circle · radius 59.524px · at left-154 top-14 · 28.571px supervisor glyph
- **Title** — Marcellus **24 / 32** · +0.2px · white · centred at top-94
- **Rows** — left-14 right-14 · **h-48** each · tops 141 / 189 / 237 · border-b #EBE2D1
- **Row label** — 14px · **500** · #6F6759
- **Row value** — 12 / 18 · **800** · +0.6px · #2c2721 · right-aligned
- **Status pill** — right-0 top-8 · **101 × 32 (fixed)** · radius 60px · bg #E4F2E9 · 8px dot + 12 / 18 / 600 +0.6px #216163
- **Info banner** — left-14 right-14 top-296 · **h-52 (fixed)** · radius **13px** · bg #E2EBF3 · 16.245px filled info glyph at left-12 · text 12 / 18 / 400 #6F6759
- **Done** — left-14 right-14 top-375 · h-48 · radius-full · gradient 171.72° #216163 → #163536 · shadow-btn · label 16 / 24 · 700 · +0.4px · #F8F4ED

**States**

- **Open** — The only state — the modal has no closed rendering; the route _is_ the modal
- **Page locked** — overflow hidden on **documentElement and body**, restored on unmount
- **Done** — Navigates to Preferred City, carrying **fromModify** when the user arrived from Modify Reservation

**Behaviour**

- **The scroll lock is set on `documentElement`, not just `body`.** The viewport scroller on this screen is **<html>**, so locking body alone does not stop the page moving behind the modal. Both are set, and both are restored on unmount.
- The backdrop is a **solid** gradient, not a translucent scrim — the form underneath is deliberately hidden rather than dimmed, because registration is finished and there is nothing left to see.
- There is **no dismiss** — no ✕, no backdrop click, no Esc. “Done” is the only way out, and it moves the journey forward rather than closing anything.
- Members included is the live headcount from the store, falling back to 10.
- “Done” preserves the **fromModify** flag so an edit that started in Modify Reservation returns there instead of joining the first-run flow.

**Content**

- The title states the outcome, not the action: “Registration successful”.
- Rows are noun-phrase labels with hard values — status, the date the next step opens, and the headcount.
- The banner answers “what now?” and closes the loop: “No further action is needed for now”.
- “Done” is the label, never “Close” or “OK” — it ends a task rather than dismissing a box.

**Responsive**

- **One layout on both platforms.** Height stays 440px, the radius stays 30px, and every row stays 48px — nothing reflows.
- The only responsive behaviour is width: **calc(100% − 32px)**, so a 390px phone gets 358px and anything above 432px gets the 400px cap.
- That fixed height is a real constraint, not a choice: because the height is locked and the children are absolutely positioned, **the content cannot grow**. A longer date string, a translated banner or a fourth row would overlap or clip rather than push the card taller — against.
- The backdrop is full-viewport on both, so the modal never sits on a visible page.

**Accessibility**

- The title is real text, and every row is a label/value text pair — nothing is baked into an image.
- “Registered” pairs its green with a dot **and** the word.
- The Done label clears AA — cream #F8F4ED on the teal gradient.
- The ornament and all three glyphs carry **alt=""**, correctly, being decorative.
- **The card is not a dialog.** No **role="dialog"**, no **aria-modal**, no focus trap, no Esc handler, and focus is not moved into it on open — so a screen reader is never told the context changed, and a keyboard user can still tab into the locked page behind.
- **The info banner fails contrast.** #6F6759 on #E2EBF3 is roughly **2.5:1** — well under the 4.5:1 AA floor for 12px text. It is the one line explaining what happens next.
- The row label #6F6759 on white is ~4.4:1 — marginal at 14px.

**Tokens**

- `#1C494A` — Header green — between --e800 #163536 and --e600 #216163, in neither
- `--e900 → --e600` — #102223 → #163536 → #216163 — the backdrop (matches the queue loader)
- `#E4F2E9 / --e600` — Status pill fill and ink
- `--info-bg` — #E2EBF3 — info banner
- `--ink-3` — #6F6759 — banner text (see Accessibility)
- `#6F6759` — Row label — not --ink-2 #5B5142
- `--sand` — #F8F4ED — Done label
- `--shadow-btn` — 0 6px 18px −6px rgba(22,53,54,.18), 0 2px 6px 0 rgba(22,53,54,.06)
- `30px / 13px / 60px` — Radii — none is on the xs–full scale of DESIGN.md §7

**Do**

- Lock scroll on documentElement as well as body.
- Keep “Done” as the single exit — it advances the journey.
- Keep the backdrop solid so the finished form is hidden, not dimmed.

**Don't**

- Don’t add a ✕ or backdrop-dismiss — there is nothing to go back to.
- Don’t add a fourth row; the height is fixed and the content cannot grow.
- Don’t reuse this for a reversible confirmation — that is Modal / dialog.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Notification Panel

`v1.0.0` · Stable · Navigation & overlays

Where notifications live. On web the bell opens a floating dropdown anchored to the header gutter; on mobile the same list _is_ a page at /notifications. Both render the identical Notification card — only the surface around it changes.

**Anatomy**

- **Panel — web** — absolute · top calc(100% + 8px) · right var(--content-px) · width clamp(360px, 34vw, 460px) · max-height 78vh · radius 16 · border #F0EAE0 · bg #FFFFFF · shadow 0 12px 48px rgba(0,0,0,.14), 0 2px 12px rgba(0,0,0,.07) · z-60
- **Backdrop — web** — fixed inset-0 · z-55 · invisible — catches the outside click
- **Header** — border-b #F0EAE0 · px-20 · pt-18 pb-12 · title Marcellus 17 · #163536 · gap-8
- **Unread badge** — 20px circle · bg #AE4737 · 11 / 700 · #FFFFFF
- **Mark all read** — 13 / 600 · #216163 · hover opacity .7 · disabled #B9B1A3 at 0 unread
- **Filter row** — border-b #F0EAE0 · px-16 py-10 · gap-6 · overflow-x auto (no-scrollbar)
- **Filter chip** — h-28 · radius-full · px-12 · 12 / 600 — on: bg #216163 white · off: border #EBE2D1, bg #FCFBF7, #5B5142, hover #F8F4ED
- **Group header** — px-16 · pt-14 pb-4 · 11 / 700 · uppercase · +1px · #B9B1A3 — Today · Yesterday · Earlier
- **List** — flex-1 · overflow-y auto · flush divider-less rows · hover #FCFBF7
- **Empty state** — py-48 · circle 48 bg #F0EAE0 · bell icon 22 #C6DCDB · label 14 / 600 #5B5142
- **Page — mobile** — No panel chrome. px-16 pb-32 · h1 Marcellus 24 / 30 · Mark all read 14 / 600 · each card on its own radius-16 · border #F0EAE0 · shadow 0 1px 4px rgba(0,0,0,.04) surface · gap-8

**States**

- **Closed** — Web: nothing is rendered. Mobile: the route is simply not active.
- **Open — web** — notifPanelIn — 180ms, opacity + translateY(−8px) + scale(.98), cubic-bezier(0.16, 1, 0.3, 1)
- **Filtered** — All · Invitations · Raza · Slot · Requests — a group with no matches is not rendered at all
- **All read** — “Mark all read” disables to #B9B1A3 and the header count disappears
- **Empty** — Bell-in-a-circle + “No notifications” — never a blank list
- **Marked all read** — Toast: radius-full · bg #216163 · px-18 py-11 · 14 / 700 white · fixed bottom-40 · 2.5s

**Behaviour**

- The filter set is fixed: **All · Invitations · Raza · Slot · Requests**. Groups are **Today · Yesterday · Earlier**, always in that order.
- An empty group renders nothing — never a header with zero rows under it.
- A card either navigates to its **actionRoute** (closing the panel first, on web) or opens an inline popup — the invitation card opens InvitationPopup instead of routing.
- “Mark all read” is a no-op at 0 unread; it never fires a toast for nothing.
- The toast and the invitation popup are rendered by both surfaces — the panel and the page share behaviour, not just markup.

**Content**

- A title is a short factual event: “Invitation received”, “Raza issued”, “Zone selection active”.
- The body is one or two sentences and clamps at two lines — say the next action, not the mechanism.
- Time is relative and short: “2 min ago”, “1 hr ago”, “Just now”.

**Responsive**

- Web (≥640px): a dropdown, **clamp(360px, 34vw, 460px)** wide, capped at **78vh**, right-aligned to **var(--content-px)** so it tracks the gutter rather than the bell.
- Mobile (<640px): the bell navigates to **/notifications** — a full page with a breadcrumb and a 24px Marcellus title. This is the dropdown → page swap of.
- Rows are flush inside the web panel; on the mobile page each row becomes its own 16px-radius card with 8px between them.
- The empty state grows on mobile: circle 48 → 56, icon 22 → 24, label 14 → 16.

**Accessibility**

- The list is scrollable and keyboard-reachable; an outside click closes the panel.
- Unread is signalled by a red dot **and** heavier, darker title text — not colour alone.
- Filter chips are real buttons and keep a visible selected state.
- Group headers are real text, so the list reads in order for a screen reader.
- The web panel is a dropdown with no focus trap and no **role="dialog"** —.

**Tokens**

- `--e600` — #216163 — active chip · Mark all read · toast
- `--e800` — #163536 — panel title
- `--border-soft` — #EBE2D1 — inactive chip border
- `--ink-2` — #5B5142 — inactive chip label
- `#F0EAE0` — Panel + card border — not in DESIGN.md
- `#F0EAE0` — Header / filter divider — not in DESIGN.md
- `#AE4737` — Unread badge — differs from the --danger #AE4737 the bell badge uses
- `#B9B1A3` — Group header ink — not in DESIGN.md

**Do**

- Keep both surfaces sharing one Notification card.
- Hide a group entirely when it has no items.
- Keep “Mark all read” disabled at zero unread.

**Don't**

- Don’t shrink the web dropdown onto a phone — mobile gets the page.
- Don’t drop the group headers to save vertical space.
- Don’t signal unread with the dot alone.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Tour Coach Mark

`v1.0.0` · Stable · Navigation & overlays

The first-time walkthrough. A gold spotlight ring punches a window through a dimmed page and a tooltip card explains what is inside it. One component, one geometry — the only thing that changes between web and mobile is where the tooltip can fit.

**Variants:** Header entry point — “Take a tour” (36 × 36, radius 11) · Single-step tip — no Skip, one “Got it” · Multi-step with progress (City & Zone opt in)

**Anatomy**

- **Overlay** — Portal to document.body · fixed inset-0 · z-1000 · role="dialog" · aria-modal="true" · aria-label “Product walkthrough”
- **Spotlight** — Target rect + 6px pad · radius 14 · ring 0 0 0 3px rgba(201,164,92,.95) · dim 0 0 0 9999px rgba(22,53,54,.55)
- **Spotlight motion** — top / left / width / height over 400ms cubic-bezier(0.22, 0.68, 0.24, 1)
- **Tooltip** — width min(340px, 100vw − 32px) · radius 16 · border #EBE2D1 · bg #FFFFFF · p-18 · shadow 0 18px 48px −12px rgba(22,53,54,.4)
- **Tooltip motion** — top / left 320ms same ease · entrance tourTipIn 260ms cubic-bezier(0.16, 1, 0.3, 1)
- **Progress row — opt-in** — mb-12 · “Step n of N” 11 / 700 uppercase +0.8px #8C7252 · dots h-6 gap-5 — current w-18 #216163 · done #C28D3D · upcoming #F0E6D2 · 300ms
- **Title** — Marcellus 19 / 24 · #163536
- **Description** — mt-7 · 14 / 20 · #5B5142
- **Note — optional** — mt-12 · radius 10 · border-left 3px #C28D3D · bg #F8F4ED · px-12 py-9 · 13 / 18 · 600 · #216163
- **Controls** — mt-16 · Skip 13 / 600 #6F6759 on the left (only when N > 1) · Previous h-38 radius-full border #216163 px-16 · Next / Got it h-38 radius-full bg #216163 px-20, 13 / 700 white, shadow 0 6px 18px −6px rgba(22,53,54,.4)
- **Entry point** — TourHelpButton — 36 × 36 · radius 11 · icon 22 white · hover rgba(255,255,255,.12) · lives in both App Bar branches

**States**

- **Target not yet mounted** — Nothing renders — the page stays fully interactive until the anchor appears
- **Spotlit** — Overlay visible, wheel + touchmove blocked, the ring tracks the element
- **First step** — No Previous button
- **Last step** — Next becomes “Got it”
- **Single step** — Skip is hidden — the tip is one “Got it”
- **Reduced motion** — tourTipIn is disabled outright; the tip appears without animating

**Behaviour**

- Anchors are found by **[data-tour="…"]** and re-measured every **200ms** until one is actually laid out (width and height > 1) — this is how it survives the mobile/desktop dual-render, where both branches exist but only one has a box.
- The first time a step resolves, its anchor is scrolled to centre and the spotlight settles **360ms** later.
- Placement tries **bottom → top → right → left**, honouring a step’s own **placement** hint first, and clamps to a 16px viewport margin. If nothing fits it pins to whichever half has more room.
- Scrolling is locked only _while_ a target is spotlit — never while the tour is waiting for one to mount.
- Keyboard: **Esc** skips · **→** next or finish · **←** previous.
- The progress row is opt-in per screen (**showProgress**) — City & Zone use it; single-tip screens do not.
- TourHelpButton replays the current page’s tour, so the walkthrough is always re-openable after it was skipped.

**Content**

- The title is a noun phrase for the thing being pointed at, not an instruction.
- The description is one or two short sentences: what it is, and why it matters here.
- The note pins a rule or a consequence — it is not a place for extra prose.
- The final step reads “Got it”, never “Finish” or “Close”.

**Responsive**

- One component on both platforms. Width is **min(340px, 100vw − 32px)** — a 390px phone gets the full 340px, a 320px phone gets 288px.
- On web the tip usually lands beside the target, because right and left are available; on mobile the fallback order almost always resolves to bottom or top.
- When nothing fits — short viewports — the tip pins to the emptier half of the screen instead of overlapping the spotlight.
- The 16px viewport margin and the 14px gap to the target are identical on both, so the tip never touches an edge.

**Accessibility**

- Real dialog semantics — **role="dialog"**, **aria-modal="true"** and an accessible name.
- Fully keyboard-operable: Esc, arrow keys, and focusable controls.
- **prefers-reduced-motion** is honoured for the tooltip entrance — one of the few places in the product that does (DESIGN.md §13).
- Progress is written out as “Step n of N”; the dots never carry it alone.
- The gold ring is 3px at 95% opacity over a 55% teal dim, so the target stays readable underneath.
- The entry point is labelled “Show walkthrough for this page”.
- The 400ms spotlight motion is **not** reduced-motion gated —.

**Tokens**

- `--g500` — #C28D3D — spotlight ring · note rule · completed dots
- `--g600` — #8C7252 — “Step n of N” label
- `--e900` — #102223 — the dim, rgba(22,53,54,.55)
- `--e800` — #163536 — title
- `--e600` — #216163 — Next · Previous · note text · current dot
- `--border-soft` — #EBE2D1 — tooltip border
- `--sand` — #F8F4ED — note background
- `--ink-2` — #5B5142 — description
- `--ink-3` — #6F6759 — Skip
- `#F0E6D2` — Upcoming dot — not in DESIGN.md
- `#163536` — Next hover — not in DESIGN.md

**Do**

- Anchor with data-tour and let the overlay wait for the element.
- Keep “Step n of N” as text beside the dots.
- Use the note for the one rule the step must land.

**Don't**

- Don’t block scrolling while the tour is waiting for a target to mount.
- Don’t write instructions in the title — that is what the description is for.
- Don’t add a fourth control; Skip · Previous · Next is the full set.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Tabs

`v1.0.0` · Stable · Navigation & overlays

A segmented control for switching sections of a screen — the selected tab lifts onto an ivory surface.

**States**

- **Default** — Muted label
- **Selected** — Ivory surface + shadow
- **Focus-visible** — Gold ring

**Accessibility**

- Arrow-key navigation between tabs; selected has aria-selected.
- Labels are text, legible on mobile.

**Tokens**

- `--surface-2` — #F8F4ED
- `--e800` — #163536

**Do**

- Use for 2–4 peer sections.
- Keep labels short.

**Don't**

- Don’t use tabs for a sequence — use steps.
- Don’t overflow more than a few tabs on mobile — scroll.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Breadcrumb

`v1.0.0` · Stable · Navigation & overlays

The path back up the hierarchy — chevron-separated, with the current step in ink and links muted.

**Accessibility**

- Marked up as a nav landmark with an ordered list.
- Current page marked aria-current.

**Tokens**

- `--text-3` — #6F6759
- `--text-2` — #5B5142

**Do**

- Show the real path.
- Keep the current step un-linked.

**Don't**

- Don’t stack a second title bar under it.
- Don’t truncate the current step.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Chips

`v1.0.0` · Stable · Navigation & overlays

Compact pills for filtering and multi-select — cities, zones, tags. Selected fills teal.

**States**

- **Default** — Soft border
- **Hover** — Gold border
- **Selected** — Teal fill
- **Disabled** — Dimmed

**Accessibility**

- Each chip is a real toggle button with pressed state.
- Large enough to tap on mobile.

**Tokens**

- `--e600` — #216163
- `--border-soft` — #EBE2D1

**Do**

- Use for filters and multi-select.
- Show the selected state clearly.

**Don't**

- Don’t use a chip as a primary CTA.
- Don’t cram unscrollable chip rows on mobile.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Bottom sheet

`v1.0.0` · Stable · Navigation & overlays

The mobile-first overlay for contextual choices — a drag handle, a title, content and a safe-area footer. Replaces desktop dialogs on phones.

**Anatomy**

- **1. Scrim** — Teal-black 45%
- **2. Handle** — Drag affordance
- **3. Title** — Marcellus
- **4. Footer** — Safe-area padded actions

**Accessibility**

- Focus is trapped while open; Esc / backdrop closes.
- Scrolls within itself; the page behind is inert.

**Tokens**

- `--radius-lg` — 20px
- `--shadow-pop` — 0 -8px 32px -8px rgba(22,53,54,.25)

**Do**

- Use on mobile for contextual choices.
- Keep one primary action in the footer.

**Don't**

- Don’t use for a whole multi-step flow.
- Don’t hide the close affordance.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Modal / dialog

`v1.0.0` · Stable · Navigation & overlays

A centered dialog for blocking decisions on desktop — confirm, publish, close. On mobile it becomes a bottom sheet.

**Accessibility**

- Focus trapped; Esc closes; returns focus on close.
- Title tied to the dialog via aria-labelledby.

**Tokens**

- `--radius-md` — 18px
- `--shadow-pop` — 0 22px 50px -18px rgba(22,53,54,.3)

**Do**

- Use for blocking, must-answer decisions.
- Name the action on the confirm button.

**Don't**

- Don’t use for non-blocking info — use an alert.
- Don’t stack dialogs.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Tooltip

`v1.0.0` · Stable · Navigation & overlays

A small dark hint on hover or tap — supplementary only. Never the sole source of critical information.

**Accessibility**

- Reachable on focus, not hover-only.
- Content is supplementary; nothing critical is tooltip-only.

**Tokens**

- `--ink` — #2c2721

**Do**

- Use for short, optional hints.
- Make it keyboard-reachable.

**Don't**

- Don’t hide essential info in a tooltip.
- Don’t use on touch-only for critical content.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## AI Assistant

`v1.0.0` · Stable · Navigation & overlays

The “Ask Help” conversational assistant (src/chat) — a guided overlay that helps mumineen register, or request a change to their allocated city or zone. Launched from the gradient-ring Ask Help button.

_Launched by the Ask Help button; on mobile it docks as a full-height sheet, on desktop a floating panel._

**Anatomy**

- **1. Header** — Assistant title + scope line + close
- **2. Greeting** — Sparkle tile + “How can I help?”
- **3. Intent cards** — Four guided entry points, tinted
- **4. Thread** — Message bubbles + quick-reply chips (in-flow)

**States**

- **Launcher** — Ask Help gradient pill (idle)
- **Open** — Panel / sheet visible
- **Choosing** — Intent card selected
- **In chat** — Bubbles + quick replies
- **Empty** — No requests yet

**Behaviour**

- Opens from the Ask Help button; four intents route into a guided flow.
- Never performs an allocation itself — it routes to the real screen or files a request.
- Quick-reply chips keep input low-effort for older users.

**Accessibility**

- Focus moves into the panel on open; Esc / close returns it.
- Every intent card is a real button with a label.
- Icons are paired with text, never icon-only.

**Tokens**

- `--e600` — #216163
- `--e100` — #E2EEEE
- `--g500` — #C28D3D
- `--info` — #315777

**Do**

- Keep four clear intents; label each.
- Route to the real flow rather than acting inside chat.

**Don't**

- Don’t hide critical actions only inside chat.
- Don’t auto-submit a change without confirmation.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Capacity meter

`v1.0.0` · Stable · Allocation

Seats remaining shown as a labelled fill — green while available, danger when full. The at-a-glance signal for every city and zone.

**States**

- **Available** — Teal fill + count
- **Filling** — Amber near capacity
- **Full** — Danger fill + “Full”

**Accessibility**

- Number is stated as text, not colour only.
- role=progressbar with aria-valuenow.

**Tokens**

- `--e600` — #216163
- `--danger` — #AE4737

**Do**

- Always show the number left.
- Turn danger + label when full.

**Don't**

- Don’t rely on bar colour alone.
- Don’t hide the total.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Allocation countdown

`v1.0.0` · Stable · Allocation

Tiles counting down to a phase opening or closing — live (red) and upcoming (teal). Numbers use tabular figures so they don’t jump.

**States**

- **Live / closing** — Red tiles
- **Upcoming** — Teal tiles
- **Ended** — Grey

**Accessibility**

- Full time is available as text for screen readers.
- Colour is backed by the live/upcoming label.

**Tokens**

- `--live-bg` — #FCF6F3
- `--info-bg` — #E2EBF3

**Do**

- Use tabular numerals.
- Label what the countdown is to.

**Don't**

- Don’t rely on red alone for urgency.
- Don’t animate distractingly.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Queue position

`v1.0.0` · Stable · Allocation

The full-screen waiting state during high demand — your position, a progress bar and an estimated wait, on a calm forest gradient.

**States**

- **Waiting** — Position + estimate
- **Active** — Your turn — proceed
- **Expired** — Slot closed

**Accessibility**

- Position and estimate are read aloud on change.
- Reduced-motion honoured on the progress animation.

**Tokens**

- `--e900` — #102223
- `--g300` — #E3C087

**Do**

- Show position and an estimate.
- Reassure the user they’ll keep their place.

**Don't**

- Don’t leave the user with no feedback.
- Don’t drop them silently if the slot closes.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Step indicator

`v1.0.0` · Stable · Allocation

Progress through an allocation flow — City → Zone → Members — as a row of pills. There is no “active” step and no numbering: a step is either done or it is not.

**Variants:** City done · Members pending · Combined flow — City · Zone · Members · All done

**Anatomy**

- **Row** — flex · flex-wrap · items-center · gap-10
- **Chip** — h-36 · radius-full · px-15 · gap-8
- **Chip fill** — Done #E4F2E9 · pending #F0E6D2
- **Done marker** — 20px circle · bg #28623D · 11px white check stroked 1.9
- **Pending marker** — 20px circle · border 2px #B9B1A3 · bg #FFFFFF
- **Label** — 15px · 600 — done #216163 · pending #71593D
- **Live count** — A trailing “X/Y” is keyed separately so only the number re-animates on change

**States**

- **Pending** — Tan pill, hollow tan ring, muted label
- **Done** — Green pill, filled green circle, white check, green label
- **Completing** — step-pop scales the circle and step-check-in fades the check — one-shot, on the transition only
- **Count change** — step-count-in fades just the “X/Y”; the rest of the pill stays put

**Behaviour**

- Only two states exist. A step is **done** or **pending** — there is deliberately no “current step” treatment.
- The done marker mounts only when the step flips, so the pop-and-check plays **once** rather than on every render.
- Colours are applied **directly, with no CSS transition**. The allocation screens re-render every second from the countdown, which would leave a background-color transition permanently mid-flight, stuck on the “from” colour. Keyframe animations are unaffected — which is why the feedback is a keyframe, not a transition.
- A label ending in “X/Y” is split so only the count is keyed; the pill does not re-animate on every tick.
- The step list is composed per screen — the Zone chip is inserted only in the combined same-day flow.

**Content**

- Labels are one word where possible: “City”, “Zone”.
- The members step always carries its progress inline: “Members 0/3”.

**Responsive**

- **Desktop-only.** The component’s own contract says so, and it renders on the desktop panel heading row; mobile shows progress through the sticky action bar and the allocation hint instead.
- The row wraps (**flex-wrap**) rather than scrolling, so a third chip drops to a second line at narrow widths.
- Fixed 36px chips — they never scale down, because they never reach a touch context.

**Accessibility**

- Done is carried by the check glyph and the label colour together, not by fill alone.
- Each step is a written word; the count is literal text.
- The pills are static status, not controls — correctly not focusable.
- There is **no aria-current** and no list semantics — the row is a plain div of spans.
- The one-shot animations are not **prefers-reduced-motion** gated.

**Tokens**

- `#E4F2E9` — Done fill — not in DESIGN.md
- `--border-card` — #F0E6D2 — pending fill
- `#28623D` — Done marker — not --ok #3E5E5E
- `#B9B1A3` — Pending ring
- `#216163` — Done label
- `#71593D` — Pending label

**Do**

- Keep it to done and pending only.
- Keep the members count inside its own chip label.
- Use keyframes, not transitions, on screens that re-render every second.

**Don't**

- Don’t add step numbers or a current-step ring.
- Don’t use it on mobile — mobile has its own progress treatment.
- Don’t make the chips clickable.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Guardian transfer card

`v1.0.0` · Stable · Guardian & invites

The card that lets a guardian withdraw without stranding their dependent. It is one component with **four full-card states** — each replaces the previous entirely, so the user is never looking at two versions of the truth.

**Variants:** 1 · Linked — the resting state, with the transfer prompt · 2 · Pending acceptance — the transfer flow · 3 · Transferred — was linked to / now linked to · Transfer prompt — the amber section on its own

**Anatomy**

- **Card** — radius 14 · border #EBE2D1 · bg white · overflow-hidden — border becomes #EDD8B6 when pending, #CBE0C0 once transferred
- **Linked band** — h-34 · bg #E2EBF3 · px-14 · 15px link glyph + 12 / 700 #315777
- **Member rows** — px-14 py-6 · each row py-10 · gap-12 · avatar **44px** · name 16 / 20 / 700 · meta 13px #6F6759 · RoleBadge right
- **Connector** — 2px #C28D3D at **left-21** — centred on the 44px avatar
- **Transfer prompt** — border-t #EDD8B6 · px-16 py-14 · bg #F8EFDD · 28px shield circle #EDD8B6 · headline 14 / 19 / 800 #4B3C2A · body 13 / 19 #4B3C2A · button h-44 radius 12 border #216163
- **Pending header** — px-16 py-12 · bg #F8EFDD · 11px dot #7C561D · 15 / 800 +0.2px #7C561D
- **Reassurance strip** — px-16 py-11 · bg #E4F2E9 · 18px check · bold clause #28623D + rest #5B5142
- **Flow diagram** — px-18 pt-20 pb-18 · bg #FCFBF7 · three equal columns · 60px avatars — the middle one is #EDD8B6 with a 2px #DBA95B ring and #8C7252 initials
- **Flow connectors** — 2px dashed #E3C087 at top-30 (avatar centre) + a 16px #7C561D arrowhead
- **Flow captions** — 11px / 800 uppercase +1px — #6F6759, amber #7C561D for “Transfering” · name 15 / 19 / 700
- **Pending footer** — border-t #F5ECDB · px-16 py-12 · “Requested” 14 / 800 #7C561D · 26 × 2 bar #EDD8B6 · 15px ring #E2EEEE · “Approved” 14 / 700 #6F6759 · Cancel h-38 radius 12
- **Transferred header** — px-16 py-9 · bg #E4F2E9 · 18px check #28623D · 15 / 800 #28623D
- **Was / Now panels** — flex-1 · radius 14 · p-14 — **Was** border dashed #EBE2D1 on #F8F4ED with a #F0E6D2 avatar · **Now** border #C6DCDB on #F2F8F8 with an teal avatar
- **Arrow** — 36px #28623D circle · 17px white arrow
- **Secured row** — mt-12 · radius 14 · border #F0E6D2 · bg #FAF7EF · 46px #EDD8B6 avatar · “Place secured” pill 14 / 700 #28623D on #E4F2E9
- **Transferred footer** — px-16 py-11 · bg #F2F8F8 · 30px #E2EEEE shield circle · 15 / 800 #1C494A

**States**

- **1 · Linked** — Member rows + the amber prompt — the only state with an action to start
- **2 · Pending acceptance** — The whole card is replaced by the transfer flow; the member list is gone
- **3 · Transferred** — Replaced again by the was/now diagram and the “place secured” row
- **4 · Linked, no dependent** — Band and prompt both absent — nothing to transfer

**Behaviour**

- **Each state replaces the card completely.** Pending is not the linked card with a banner added — it is a different return. A transfer is a one-way sequence, so only the current step is ever on screen.
- The prompt exists because of: a dependent’s reservation is tied to their guardian’s, so a guardian cannot simply withdraw. The card offers the only safe exit — reassign first.
- The reassurance strip answers the question the amber header raises: the dependent’s place is held until the new guardian accepts _or the request expires_. Both outcomes are stated.
- “Cancel Transfer” reverts to state 1 — the request is undone, not archived.
- Copy is pronoun-aware: the headline, body and button all interpolate the dependent’s first name and the right possessive/object pronoun.
- The card’s border colour tracks the state — sand, amber, then green — so the stage reads before any text does.

**Content**

- The prompt leads with the consequence, not the mechanism: “Not attending? Reassign {name} to keep {their} place.”
- The body explains _why_ before _what_: the reservation is tied to yours, so link them to another attending adult first.
- Reassurance is unconditional and specific: “{Name}’s spot is safe.” then the condition beneath it.
- The closing line releases the user: “You’re no longer dependent for {name}.”
- Buttons name their object — “Transfer {name} to another guardian”, never just “Transfer”.

**Responsive**

- The card is one column at every width; the was/now panels stay **side by side** and shrink rather than stacking, so the before→after relationship is never broken.
- That pair is the only part that scales: panels p-9 → p-14, avatars 32 → 46, names 11 → 15px, meta 9.5 → 12px, the arrow 24 → 36px, radii 12 → 14px.
- The “Place secured” pill steps 11 → 14px with px-11 → px-14; the dependent avatar 38 → 46px.
- Everything else — the band, member rows, prompt, flow diagram and both footers — is identical on both platforms.
- The flow diagram’s three columns are **flex-1**, so the 60px avatars stay centred in their thirds at any width.

**Accessibility**

- Every stage is named in words — “Pending acceptance”, “Transferred · Accepted by {name}”, “Place secured” — never carried by the border colour alone.
- The flow diagram labels each avatar with an uppercase caption **and** the person’s full name; the dashed arrows are decorative.
- The Requested → Approved stepper pairs its colours with text and a filled-vs-hollow marker.
- The transfer button’s arrow animation is **motion-reduce:** gated — it stops under prefers-reduced-motion.
- Amber #4B3C2A on #F8EFDD and #7C561D on #F8EFDD both clear AA.
- The state change is not announced — the card swaps with no live region, so a screen-reader user who submits a transfer is not told the card became “Pending acceptance”.

**Tokens**

- `--border-soft` — #EBE2D1 — resting border
- `#EDD8B6 / #F8EFDD / #F8EFDD` — Pending borders and fills
- `#CBE0C0 / #E4F2E9 / #F2F8F8` — Transferred borders and fills
- `#C28D3D` — Group connector — shared with the grouped member table
- `#E3C087 / #7C561D` — Flow connector and arrowhead
- `#EDD8B6 / #DBA95B / #8C7252` — The transferring avatar
- `#E4F2E9 / #28623D` — “Place secured” pill
- `--info-bg / --info` — #E2EBF3 / #315777 — the linked band
- `--e600` — #216163 — buttons, Now-linked avatar

**Do**

- Replace the whole card on each state — never stack them.
- Say the dependent’s place is safe, and say what ends the hold.
- Keep the was/now panels side by side so the direction reads.

**Don't**

- Don’t let a guardian withdraw while a dependent is linked.
- Don’t stack the was/now panels — the before→after relationship is the point.
- Don’t use “Transfer” alone as a button label.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Invitation card

`v1.0.0` · Stable · Guardian & invites

The gold-gradient card for inviting a mehmaan — remaining-quota pill and the gold invite CTA. Also the surface for a received invitation.

**States**

- **Default** — Gold surface, quota pill
- **No quota left** — CTA disabled
- **Pending** — Awaiting acceptance

**Accessibility**

- Remaining quota is stated before the action.
- Gold surface still meets text contrast.

**Tokens**

- `--g300` — #E3C087
- `--border-gold` — #EDD8B6

**Do**

- Show remaining invites first.
- Reserve the gold CTA for invites.

**Don't**

- Don’t offer invite with zero quota.
- Don’t reuse gold CTA elsewhere.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Guardian pill

`v1.0.0` · Stable · Guardian & invites

Shows who a dependent is under the care of, with a clear change action — so no dependent is ever without a visible guardian.

**States**

- **Assigned** — Green pill + guardian name
- **Unassigned** — Prompt to assign
- **Changing** — Opens guardian sheet

**Accessibility**

- Guardian relationship is stated in text.
- “Change” is a labelled control.

**Tokens**

- `--ok` — #3E5E5E

**Do**

- Always show the guardian for a dependent.
- Make “Change” obvious.

**Don't**

- Don’t leave a dependent unassigned silently.
- Don’t hide the guardian’s name.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Guardian / caregiver badge

`v1.0.0` · Stable · Guardian & invites

Role markers for care relationships — purple guardian and teal caregiver — matching the role-badge family.

**Accessibility**

- Role word always present.
- Tints clear AA.

**Tokens**

- `--purple-bg` — #EEE7F3
- `--info-bg` — #E2EBF3

**Do**

- Use purple for guardian, teal for caregiver.
- Keep consistent with role badges.

**Don't**

- Don’t invent new colours.
- Don’t drop the label.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Pending acceptance

`v1.0.0` · Stable · Guardian & invites

Marks an invitation that’s been sent but not yet accepted — a quiet pill with a gold dot.

**States**

- **Pending** — Gold dot + label
- **Accepted** — Moves to member
- **Declined** — Removed / re-invitable

**Accessibility**

- Status stated in text.
- Dot is a secondary cue only.

**Tokens**

- `--g500` — #C28D3D

**Do**

- Show pending clearly until resolved.
- Allow re-invite on decline.

**Don't**

- Don’t treat pending as accepted.
- Don’t hide the status.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## App Bar

`v1.0.0` · Stable · Layout & Structure

The global teal identity header that sits on top of every screen. Web and mobile are two separate DOM branches, not one block that reflows: **sm:hidden** renders the mobile bar, **hidden sm:flex** renders the web bar — and they now carry **different content**, not just different geometry. **Both** now end in the same three utilities — the language switch, the Hijri date and time, and then identity: an avatar chip with the mumin’s ITS ID and name on web, a hamburger on mobile. **Neither bar carries a notification bell any more**; the Hijri date and time took its place, and the walkthrough (?) icon is hidden too. Mobile shows the crest, the language switch, the Hijri date and time, and a hamburger — **the ITS ID and name are not in the mobile bar at all**; they are the first block inside the hamburger panel.

**Anatomy**

- **Container — mobile** — h-64 · w-full · rounded-bl-20 rounded-br-20 · pl-16 pr-17 · z-20 · gradient to bottom #163536 0% → #216163 78%
- **Container — web** — h-60 · w-full · square · sm-full-bleed · padding-inline var(--content-px) · gradient 140° #102223 0% → #163536 50% → #216163 100% — dark left → light right
- **Crest → Home** — mobile 49 × 32 · web 24 × 38 · object-contain · aria-label “Home”
- **Language switch — mobile** — EN ⇄ LSD pill, globe glyph + code, mr-6 — switches English ⇄ LSD — text and page direction (see Spacing & Layout → Language direction)
- **Date + time — mobile** — Hijri date · hairline · clock, 11.5px, rgba(255,255,255,.82), mr-8
- **Hamburger — mobile** — 34 × 34 · radius 10 · three 2px bars that morph to an ✕ · opens the menu panel
- **Identity — in the menu, not the bar** — Panel header: 38px portrait + ITS ID (11px / 800 / uppercase / #8C7252) over the name (14 / 18 · 700 · #2c2721), on #FAF7F2 with a #F5ECDB bottom border
- **Identity — web** — Avatar chip: ITS ID 11 / 14 · 700 · uppercase · rgba(255,255,255,.65) over the name 14 / 18 · 600 · #FFFFFF · truncate
- **Spacer** — mobile flex-1 min-w-12 · web flex-1
- **Tour button** — 36 × 36 · radius 11 · icon 22 · hover rgba(255,255,255,.12) · mobile mr-2 · web mr-10
- **Language switch** — EN ⇄ LSD pill, globe glyph + code — web mr-12, mobile mr-6. Switches English ⇄ LSD — text and page direction (see Spacing & Layout → Language direction)
- **Date + time** — HeaderNow — Hijri date · hairline · clock, rgba(255,255,255,.82). Web mr-14, mobile mr-8. It occupies the slot the bell used to
- **Hamburger — mobile only** — 34 × 34 · ml-2 · MobileMenu — opens the panel that holds identity, Need Help and Logout
- **Avatar chip — web only** — gap-10 · radius 12 · px-8 py-4 · hover rgba(255,255,255,.07) · avatar 40px white circle, initials 14 / 700 #216163
- **Chevron — web only** — 28 × 28 · radius-full · icon 16 · rotate-180 when open over 200ms · hover rgba(255,255,255,.15)
- **Account menu — web only** — w-180 · mt-6 · radius 12 · border #EBE2D1 · bg #FFFFFF · shadow 0 8px 24px rgba(15,77,60,.12) · right var(--content-px) · row px-16 py-13 gap-10, 14 / 600 #AE4737, icon 16

**States**

- **Default** — Gradient bar — crest, language switch, Hijri date + time, then identity
- **Account menu open** — Chevron rotates 180° over 200ms; an outside mousedown closes it
- **Logout** — Opens LogoutConfirmSheet — never logs out on the first tap
- **Hover — web only** — The chip and language switch tint white (.ix-hdr, 160ms); suppressed under prefers-reduced-motion

**Behaviour**

- Mobile and web are separate branches (**sm:hidden** / **hidden sm:flex**) — the bar is re-laid-out, never reflowed. applied to the shell itself.
- **Need Help lives in a menu on both platforms** — the hamburger on mobile, the account dropdown on web. The header’s walkthrough icon is deliberately hidden, so the menu is the route to it.
- **Identity moves, it does not shrink.** On mobile the ITS ID and name are rendered inside the hamburger panel, not the bar. In the bar they truncated to “ITS ID…” / “Murt…”, which identifies nobody, and they pushed the date and time off the bar entirely under 400px. The menu has the full panel width, so both lines read whole.
- **notificationCount** and **onBellClick** are still accepted as props but nothing renders from them — vestigial from when the bar carried a bell.
- Logout always confirms through a sheet. There is no one-tap logout anywhere in the product.
- An outside **mousedown** closes the account menu and the notification panel together.

**Content**

- The ITS line is always “ITS ID {8 digits}”, uppercase, never abbreviated.
- The name is the stored account name; it truncates rather than wraps, because the bar height is fixed.
- Web initials are the first letters of the first two words, uppercased.

**Responsive**

- Mobile (<640px): 58px tall, 14px bottom corners, inside the page flow, ends with the logout icon.
- Web (≥640px): 60px tall, square, and breaks the content column with **sm-full-bleed** so the gradient reaches both viewport edges while its contents stay on the content grid.
- The account dropdown right-aligns to **var(--content-px)** — it tracks the gutter, not the button.
- The identity block sits immediately after the crest on mobile, and immediately before the chevron on web.

**Accessibility**

- Every icon-only control carries an **aria-label** — “Home”, “Notifications”, “Logout”, “Account menu”, “Menu”, “Show walkthrough for this page”.
- Moving identity into the menu costs one tap to read who is signed in, and buys a name that is actually legible. A truncated name in a bar is not an accessible label.
- The crest is a real **<button>**, not a decorative image with a click handler.
- Identity is real text and truncates — it is never baked into the crest image.
- White on the teal gradient clears AA at every stop; the 65%-white ITS line is a label, not body text.
- Mobile targets: the hamburger is 34px, **below the 44px floor** of —.

**Tokens**

- `--e900` — #102223 — gradient 0%
- `--e800` — #163536 — gradient 50%
- `--e600` — #216163 — gradient 100% · avatar initials
- `--danger` — #AE4737 — logout label
- `--border-soft` — #EBE2D1 — account menu border
- `--content-px` — clamp(1.25rem, 4vw, 2.5rem) — web gutter
- `#FAF7F2` — Account-menu row hover — not in DESIGN.md

**Do**

- Keep the two branches separate — re-lay-out, don’t shrink one into the other.
- Always confirm logout through the sheet.

**Don't**

- Don’t add a fourth gradient stop or a second angle — the 140° three-stop ramp is fixed. Note the page footer still runs 215°, so header and footer mirror each other; that is not yet reconciled.
- Don’t open the notification dropdown on mobile; mobile navigates to the page.
- Don’t put page-level actions in the bar — it carries identity and global utilities only.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Page Shell

`v1.0.0` · Stable · Layout & Structure

PhoneScreen — the wrapper every screen in the product renders inside. It is the single place that decides what “web” means structurally: below 640px the page is edge-to-edge white; at and above it the browser fills with warm #F8F4ED and the content sits in a gutter-padded column.

**Anatomy**

- **Page** — min-h-100dvh · w-full · bg #FFFFFF — sm: bg #F8F4ED
- **Content column** — mx-auto · flex-col · min-h-100dvh · w-full · overflow-x-clip · bg #FFFFFF (frameClassName) · data-name="AppScreen"
- **Content** — flex-1 · sm-content-px → padding-inline var(--content-px) at ≥640px
- **Gutter token** — --content-px: clamp(1.25rem, 4vw, 2.5rem) → 20px … 40px
- **Full-bleed escape** — sm-full-bleed → margin-inline −var(--content-px) · width calc(100% + 2 × var(--content-px))
- **Footer slot** — sticky · bottom-0 · z-20 · w-full — where StickyFooter renders

**States**

- **Mobile** — Plain white, zero side padding, full device width
- **Web** — Warm #F8F4ED behind an uncapped white column with clamp gutters
- **With footer** — A sticky footer region pinned to the bottom of the column
- **No footer** — The slot is not rendered at all — no reserved empty space

**Behaviour**

- The shell renders **no fake phone chrome**. The real OS supplies the status bar and home indicator; **statusTone** and **showHomeIndicator** are still accepted for call-site compatibility and render nothing.
- **overflow-x-clip** sits on the column, so a full-bleed child can escape the gutters without ever producing a horizontal page scrollbar.
- The footer is **sticky bottom-0**, not **fixed** — it stays in flow, so it can never cover the last item of a short page.
- Gutters come from one token. A screen that needs to break out uses **sm-full-bleed** rather than inventing its own negative margins.

**Content**

- The shell carries no content of its own — every string belongs to the screen inside it.

**Responsive**

- Mobile (<640px): full device width, no gutters, white page. The 390px frame is the design origin.
- Web (≥640px): the page turns **#F8F4ED** and the column takes **clamp(20px, 4vw, 40px)** of side padding.
- **The column is capped at 1920px** (22 Oct 2026; it used to keep stretching — zoom the browser out to 50% and the content spread across the whole window). Up to 1920px the page is fluid with the clamp(20px, 4vw, 40px) side padding; wider than that the column stops at `--content-max: 1920px` (side padding included, so the content is 1840px wide) and is centred, and the page background fills both sides. The App Bar and the page footer are the exception — they use `vw-bleed` (width 100vw) so they still run edge to edge, with their content inside the same capped column. Two-panel pages are bounded by the capped column.
- The page background is **#F8F4ED** here, where DESIGN.md §5.3 specifies **--page-bg #FAF7F2** —.

**Accessibility**

- A single scrolling document — no nested scroll container to trap a screen reader.
- No fake status bar means no decorative text in the reading order.
- Content never scrolls horizontally at supported widths.
- The sticky footer stays in flow, so the last row is always reachable.

**Tokens**

- `--content-px` — clamp(1.25rem, 4vw, 2.5rem)
- `Breakpoint` — 640px — the sm: web/mobile switch
- `#FFFFFF` — Content column · mobile page
- `#F8F4ED` — Web page background — DESIGN.md §5.3 specifies --page-bg #FAF7F2

**Do**

- Route all side padding through --content-px.
- Use sm-full-bleed to break out, never a bespoke negative margin.
- Pass the primary CTA through the footer slot so it stays in flow.

**Don't**

- Don’t add a max-width on a single screen — the cap is a shell decision.
- Don’t re-introduce fake status bars or home indicators.
- Don’t make the footer fixed; it would cover content on short pages.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Mobile CTA bar

`v1.0.0` · Stable · Layout & Structure

The detail page’s hero actions, mirrored into a fixed bar at the bottom of the screen once they scroll off the top — mobile only. On a phone the hero is most of the first screen, so the primary action leaves the viewport almost immediately and stays gone for the rest of a long page.

_It carries the hero’s labels, handlers **and treatment** unchanged — it is those buttons, not a second set, so it must not re-rank them. An IntersectionObserver on a zero-height sentinel at the foot of the hero’s CTA area drives it, keyed on the sentinel having passed _above_ the viewport rather than plain “not intersecting”, so the bar never appears before the user has scrolled._

**Anatomy**

- **Wrapper** — sticky-cta · px-16 · py-2 — sits in PhoneScreen’s footer slot, above the Event timeline footer where that exists
- **Card** — radius 18 · border #EBE2D1 · bg #FCFBF7 · p-8 · shadow 0 −6px 20px −10px
- **Buttons** — h-46 · flex-1 · radius-full · the hero’s gold gradient, label truncates

**States**

- **Hero CTAs visible** — Not rendered at all
- **Scrolled past them** — Rendered in the footer slot
- **Desktop** — Never — the wrapper is sm:hidden

**Accessibility**

- Same labels and same handlers as the hero, so nothing is reachable only from one of them.
- Not rendered while the real buttons are on screen, so the action is never duplicated in the tab order.

**Tokens**

- `Button height` — 46px
- `Card` — radius 18 · #EBE2D1 on #FCFBF7
- `Breakpoint` — sm — 640px, hidden above

**Do**

- Mirror the hero’s treatment exactly — same colours, same labels.
- Key the trigger on the sentinel passing above the viewport, not on plain intersection.

**Don't**

- Don’t re-rank the buttons for the bar; if the hero shows two golds, the bar shows two golds.
- Don’t render it on desktop — the hero stays in view there.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Sticky Footer

`v1.0.0` · Stable · Layout & Structure

The standardized sticky footer CTA used across every flow — a caption, a title and the fixed-size primary button. Its button dimensions are identical on web and mobile.

_The primary button is fixed everywhere: h-52 · min-w-120 · radius 14 · px-24 · text-15 bold. Do not resize it per screen._

**Anatomy**

- **Wrapper** — .sticky-cta fade · padding 16×8 mobile / var(--content-px) web
- **Card** — radius 18 · border 1 #EBE2D1 · bg #FCFBF7 · padding 16×10 · shadow-pop
- **Caption** — 11px · +0.5 · #6F6759
- **Title** — 15px · 800 · #163536
- **Primary** — h-52 · min-w-120 · radius 14 · px-24 · #216163 · 15px
- **Secondary** — h-52 · radius 14 · border #EBE2D1 · #5B5142

**States**

- **Default** — Title + primary
- **Disabled** — Primary 50% opacity
- **Secondary-only** — No primary; e.g. Skip footer

**Accessibility**

- Primary is a real button ≥44px.
- Title truncates rather than reflowing the bar.

**Tokens**

- `--e600` — #216163
- `--border-soft` — #EBE2D1
- `--shadow-pop` — 0 22px 50px -18px rgba(22,53,54,.3)

**Do**

- Keep the button’s fixed dimensions on every screen.
- Pin it to the bottom on mobile.

**Don't**

- Don’t resize the CTA per screen.
- Don’t place two primaries in the footer.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Split View

`v1.0.0` · Stable · Layout & Structure

The desktop-only two-panel layout behind most flows — Add People, Araz, Arrange Cities, City Selection, Host City Move, Invite Mehmaan, Join Group, Manage Reservations, Preferred City, Review and Zone Selection (11 screens). A fixed-width cream sidebar carries the breadcrumb, page title and context cards; a flexible white panel scrolls the actual task. Comment-labelled in the code as “two-panel (cream sidebar + white panel)”.

_Mobile is not a reflow of this markup — the whole two-panel wrapper is `hidden sm:block`; a completely separate single-column screen renders above it for mobile._

**Anatomy**

- **Wrapper** — flex · h-[calc(100dvh−60px)] · items-stretch · overflow-hidden — pins both panels below the 60px App Bar
- **Aside (left)** — w-37% · max-w-580px · shrink-0 · own scroll · bg #F0EAE0 · border-right #F0E6D2 · breadcrumb + page title + context/summary cards
- **Section (right)** — flex-1 · min-w-0 · own scroll · bg #FFFFFF · the task itself — form, list or table

**States**

- **Desktop (≥640px)** — Two-panel, side-by-side
- **Mobile** — A different single-column screen entirely — not this component

**Accessibility**

- Aside and panel scroll independently, so a long task list in the panel never pushes the breadcrumb/title context off-screen.
- Semantic `<aside>` + `<section>` landmarks.

**Tokens**

- `Sidebar bg` — --parchment #F0EAE0
- `Sidebar border` — #EDD8B6 — --g200, not --border-soft
- `Panel bg` — #FFFFFF
- `Height` — calc(100dvh − 60px) — 60px is the desktop App Bar
- `Sidebar width` — 37% · max 580px (Manage Reservations: 40% · max 600px)

**Do**

- Put context (breadcrumb, title, summary cards) in the cream sidebar; put the task in the white panel.
- Give each panel independent scroll.

**Don't**

- Don’t reflow this markup for mobile — build the mobile version as its own single-column screen.
- Don’t widen the sidebar without reason — Manage Reservations (:2207) is the one screen off the standard, at 40% / max 600px with py-28 pr-30.
- Don’t drop `min-h-0` from the panel scroller — without it the panel stretches past the viewport and the whole page scrolls instead.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Card Grid

`v1.0.0` · Stable · Layout & Structure

The responsive gallery behind the /miqaats list — single column on mobile, a 2-column grid at ≥640px (sm:grid-cols-2), grouped under “Requested” and “Miqaats Current & Upcoming” headings. One exception: a lone card left in a group spans the full width as a wide horizontal row instead of sitting alone in a half-width column.

_From MiqaatList: `grid grid-cols-1 sm:grid-cols-2 items-stretch gap-[16px] sm:gap-[20px]`. “A single registered reservation spans the full width on web as one horizontal row (image · details+countdown · stacked action buttons on the right). Two or more keep the side-by-side 2-column grid.”_

**Anatomy**

- **Section group** — A heading (e.g. “Miqaats Current & Upcoming”) above each grid
- **Grid** — 1 column mobile · 2 columns ≥640px · items-stretch
- **Card** — Event / Miqaat card — see Cards & events
- **Wide exception** — A lone card in a group renders full-width, image-left, actions stacked right — not the standard card shape

**States**

- **1 card in a group** — Wide full-width row, web only
- **2+ cards** — Standard 2-column grid
- **Mobile, any count** — Always single column

**Accessibility**

- items-stretch keeps every card’s footer/CTA aligned across a row, so button hit-targets land in a predictable spot regardless of content length.

**Tokens**

- `Gap` — 16px mobile · 20px web
- `Breakpoint` — sm — 640px

**Do**

- Use items-stretch so cards of differing content height keep their footers aligned.
- Give a lone card in a group the wide treatment rather than leaving half the row empty.

**Don't**

- Don’t mix the wide single-card layout with 2+ cards — it’s a real exception, not a reusable “featured card” pattern.
- Don’t add a 3rd column — the grid is only ever 1 or 2 columns.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Section Card

`v1.0.0` · Stable · Layout & Structure

The titled card that chunks a long form into scannable pieces — Personal Information, Accommodation, Food Arrangements, Travel Details and more. One `Section` component (in, reused 10–11 times per render across four screens: Registration Questionnaire, Preferred City, Add People and Edit Registration Form.

_Numbered by default (“3. Accommodation”). In “grid” mode — the stacked application-form layout on Preferred City’s Post Registration Details — the number is dropped and a soft drop-shadow is added instead._

**Anatomy**

- **Card** — radius 16 · border 1px #EBE2D1 · bg #FFFFFF · padding 18px mobile / 22px web
- **Title** — Marcellus 17 / 24 · #163536 · “N. Title” by default
- **Body** — mt-16 · flex-col · gap-16

**States**

- **Numbered (default)** — Title reads “3. Accommodation” — sections used stacked, e.g. the registration questionnaire
- **Grid mode** — Number dropped, drop-shadow added — used when Sections lay out as an application-form stack

**Accessibility**

- Each section carries a stable id (`section-N`) that the questionnaire validator scrolls to on the first unanswered field.

**Tokens**

- `--border-soft` — #EBE2D1
- `--e800` — #163536 — title
- `Padding` — 18px mobile · 22px web

**Do**

- Number sections top-to-bottom in a single form; drop numbers only in grid mode.
- Keep one topic per card — Accommodation, Food, Travel each get their own.

**Don't**

- Don’t invent a second card treatment for chunking a form — reuse Section.
- Don’t mix numbered and un-numbered sections on the same screen.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Form Grid

`v1.0.0` · Stable · Layout & Structure

The 2-column field-pair grid inside a Section Card — Number of people / Preferred type, Arrival Date / Departure Date, Number of meals / Dietary requirements. `grid grid-cols-2 gap-[12px]`, used 8 times across the registration questionnaire.

**Anatomy**

- **Grid** — grid-cols-2 · gap-12px
- **Cell** — A single field or answer row — label + value / control

**States**

- **Conditional pair** — Some pairs render only when a parent Yes/No answer is “yes” — e.g. accommodation count/type only appears once “Requires accommodation?” is answered yes

**Tokens**

- `Gap` — 12px
- `Columns` — 2 — fixed

**Do**

- Pair only genuinely related fields — Number + Type, Arrival + Departure.
- Keep both cells the same width, 1fr 1fr.

**Don't**

- Don’t add a 3rd column — every instance in the app is exactly 2.
- Don’t use Form Grid for unrelated fields — one field per row instead.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Accordion

`v1.0.0` · Stable · Layout & Structure

The per-country fold behind the Other Cities card on City Selection (`RelaySidebarCard`) — desktop-only, collapsed by default, one country open at a time. A flat grid of 39 cities was unscannable, so cities are grouped by country and folded.

_Desktop-only. Mobile replaces the whole accordion with an “Other Cities” label, a “View all ›” link and a scroll row of chips — see Other Cities card for the mobile treatment._

**Anatomy**

- **Country row** — radius 12 · border 1px #EBE2D1 · overflow-hidden
- **Header** — px-14 py-12 · name 14/700 #2c2721 · hover #FCFBF7
- **Count + chevron** — gap-8 · count 12px #6F6759 · chevron 13px rotates 180° when open
- **Expanded panel** — grid-cols-3 · gap-10 · border-t #EBE2D1 · p-10 of City tiles

**States**

- **Collapsed** — Every country closed — the resting state
- **One open** — Opening a country closes the previous one — never two at once
- **Searching** — Every country force-opens, pre-filtered to matches; countries with no match are removed entirely
- **Auto-expanded** — Picking a city expands its country, so a just-picked city is never hidden inside a collapsed group
- **No results** — A single centred “No cities found.” line

**Accessibility**

- The chevron rotation is decorative — the row’s expanded/collapsed state is also carried by the panel actually being present or absent, not by icon direction alone.

**Tokens**

- `--border-soft` — #EBE2D1
- `#C28D3D` — Crescent stroke

**Do**

- Auto-expand the group containing whatever the user just picked.
- Force every group open while searching, and drop empty ones entirely.

**Don't**

- Don’t allow two countries open at once — it defeats the point of folding 39 cities.
- Don’t ship this on mobile — mobile gets a chip row + “View all” sheet instead.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Divider

`v1.0.0` · Stable · Layout & Structure

The labelled section divider on Review — two gold gradient hairlines fading toward a centred uppercase label. `SectionDivider`, used 4 times: “YOUR FAMILY”, “Group”, “Invite Mehmaan”, “Other Details”.

**Anatomy**

- **Line** — 1px · linear-gradient from #E3C087 to transparent, mirrored on each side of the label
- **Label** — 16px uppercase · tracking 2.5px · weight 700 · #8C7252 · centred

**Accessibility**

- A visual section break only — the sections it separates each carry their own real heading in the surrounding content, so the divider is decorative, not a substitute for structure.

**Tokens**

- `--g300` — #E3C087 — hairline
- `--g600` — #8C7252 — label

**A fixed-offset quirk**

The two hairlines sit at a **fixed 261.5px offset** from centre regardless of label length — “Group” and “Invite Mehmaan” use the exact same gap. : a longer label than these four could crowd or overlap the lines, since nothing measures the label to reposition them.

**Do**

- Use it only between named content groups — never as a plain rule.
- Keep the label short and uppercase.

**Don't**

- Don’t use it as a generic ` ` — it’s a labelled group break, not a spacer.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Wizard

`v1.0.0` · Stable · Layout & Structure

How Step Indicator, the scrolling step body and Sticky Footer combine into the app’s multi-step flows — City Selection, Zone Selection, Host City Move and Araz. Each screen owns its own Step Indicator instance with context-specific steps (e.g. “City · Zone · Members 2/4”) — there is no single global tracker for the whole registration journey.

**Anatomy**

- **Top-stepper** — Step Indicator — steps + done state, scoped to this one screen
- **Scrolling step** — The screen’s own content — inside Split View’s white panel on desktop
- **Footer nav** — Sticky Footer — Back / Continue, fixed dimensions

**States**

- **Per-screen steps** — City Selection: “City · [Zone] · Members X/Y”. Steps differ by screen, not by a shared global list.

**Tokens**

- `--e600` — #216163
- `Done dot` — #28623D
- `Pending ring` — #B9B1A3

**Do**

- Scope each Step Indicator to what this one screen actually tracks.
- Pair it with Sticky Footer for Back/Continue, never a page-local button.

**Don't**

- Don’t build a single cross-screen step tracker — the app deliberately keeps steps local to each screen.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Detail Rail

`v1.0.0` · Stable · Layout & Structure

The Miqaat detail page’s own layout — a fluid content column that scrolls and a fixed **380px** rail beside it that follows. It is the only place in the app where content and a persistent rail sit side by side. Below 640px the rail is gone entirely: every card in it renders again inside the left column instead.

**Anatomy**

- **Row** — sm:flex · gap-32 · pb-24 / sm:pb-48 — and deliberately **no** items-start
- **Left column** — sm:flex-1 · sm:min-w-0 · flex-col gap-32 · px-16 on mobile, sm:px-0
- **Right column** — hidden sm:block · w-380 · shrink-0
- **Sticky child** — sticky top-24 · flex-col gap-14 — the rail itself

**States**

- **Desktop ≥640px** — Two columns; the rail follows the page scroll
- **Mobile** — Rail hidden. Quick Actions, Announcement, Hizb, Registration Form, Invite Mehmaan and Araz each render a second time in the left column, wrapped `sm:hidden`
- **Rail order** — Right card (CTA + Quick Actions) → Announcement → Hizb → Registration Form → Event timeline → Invite Mehmaan → Araz
- **Event timeline** — The mirror case — a Sticky Footer on mobile, a rail button on desktop

**Accessibility**

- The rail duplicates cards rather than moving them, so the mobile DOM order is the real reading order — nothing is only reachable on one breakpoint.

**Tokens**

- `Rail width` — 380px — fixed
- `Gap` — 32px
- `Sticky offset` — top 24px
- `Breakpoint` — sm — 640px

**The items-start trap**

The code carries a comment on this exact line: “no items-start so right column stretches for sticky” . It reads like a style choice and is actually load-bearing — position: sticky only travels inside its own containing block, so the moment the right column shrinks to fit its cards, there is no distance left to stick across.

**Do**

- Leave the row at its default `align-items: stretch` — the rail’s sticky needs a full-height containing block to travel inside.
- Duplicate a rail card into the left column behind `sm:hidden` rather than reordering one shared tree.

**Don't**

- Don’t add `items-start` to this row. It collapses the right column to its content height, and the sticky then has nothing to slide within — it silently stops working.
- Don’t put anything in the rail that has no mobile home.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Quick Actions grid

`v1.0.0` · Stable · Layout & Structure

The 2×3 tile grid of post-Raza destinations — Accommodation, Transport Details, Mawaid Details, Preferences, Visa Details, Pass Status. It appears on events whose journey is already complete, where these are the only things left to do. Rendered twice: in the left column on mobile, and inside the Detail Rail’s first card on desktop.

**Anatomy**

- **Grid** — grid-cols-2 · gap-12 — fixed at all widths
- **Tile** — radius 14 · border #EDD8B6 · bg #F8F4ED · px-10 py-18 · flex-col items-center gap-10
- **Icon circle** — size-40 · rounded-full · bg #F5ECDB
- **Glyph** — 22px · #216163 · from the ITS glyph set
- **Label** — 13 / 17 · Mulish 700 · #2c2721

**States**

- **Default** — As shown
- **Hover** — border #C28D3D · bg #F0EAE0
- **Active** — scale .99
- **Mobile** — Identical — only its position on the page changes

**Accessibility**

- Every tile carries a real text label under the glyph, so it survives an icon nobody recognises.
- Tiles are ~73px tall, comfortably past the 44px touch floor.

**Tokens**

- `Tile bg` — #F8F4ED
- `Tile border` — #EDD8B6
- `Icon circle` — #F5ECDB
- `Glyph` — --e600 #216163
- `Gap` — 12px

**Do**

- Keep two columns at every width — the tile’s label is what sets its size, not the viewport.
- Reuse the glyph the destination screen already uses in its own step tracker.

**Don't**

- Don’t expand to three columns on desktop; the grid lives inside a 380px rail there and would not fit.
- Don’t ship an icon-only tile.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Confirmed View

`v1.0.0` · Stable · Layout & Structure

Where an allocation lands when it succeeds — City Confirmed, Zone Confirmed, and Araz’s Preferences Submitted. One shared desktop component (`ConfirmedView`) behind **four** call sites; the mobile half is written separately in each screen.

**Anatomy**

- **Wrapper** — flex · h-[calc(100dvh−60px)] · items-stretch · overflow-hidden
- **Aside (left)** — w-37% · max-w-580 · bg #F0EAE0 — Go Home link, then a centred size-64 check circle, a 32/40 serif title, and a 3-row white info card (radius 16, rows px-18 py-15)
- **Section (right)** — flex-1 · min-w-0 · bg white — one section per city/zone, each a header + member table; then “Opening later” and the unallocated notice
- **Footer** — shrink-0 Sticky Footer — “Go home”
- **Member table** — radius 14 · fixed table-layout · a group row spanning 3 columns, with a 2px connector down the member cells

**States**

- **City Confirmed** — infoLabel “Zone selection open”, plus the opens-later list
- **Zone Confirmed** — infoLabel “Raza issues on”. Reached from two screens — City Selection’s same-day combined flow, and Zone Selection
- **Preferences Submitted** — Araz — overrides the status row, pill, count label and footer noun
- **Mobile** — Its own tree: size-56 circle, info rows px-16 py-14, sections mb-100 for footer clearance

**Accessibility**

- Confirmation is carried by the heading text, not the green circle alone.
- The sidebar and panel scroll independently, so the confirmation heading stays visible while a long member list is read.

**Tokens**

- `Sidebar bg` — #F0EAE0
- `Check circle` — bg --ok-bg #E4F2E9 · glyph --ok-ink #28623D
- `Title` — 32 / 40 Marcellus desktop · 26 / 32 mobile
- `Panel bg` — #FFFFFF

**One mobile half is not like the others**

Araz’s mobile confirmation is **not** the shared treatment — it is a single centred column ( max-w-[560px] items-center text-center ) with an **80px** check circle, against 56px on the other three. Desktop is identical across all four; only this mobile half diverges. whether that is intentional.

**Do**

- Reuse ConfirmedView for any new confirmation rather than restyling a page — four screens already share it.
- Keep the “what happens next” row (zone opens / Raza issues) in the sidebar info card.

**Don't**

- Don’t reflow the desktop tree for mobile — each screen writes its own, the same rule Split View follows.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Floating Pass panel

`v1.0.0` · Stable · Layout & Structure

The pass, parked off the right edge of post-Raza screens behind a 40px gold tab. It is the app’s only drawer — everything else that overlays is a modal or a bottom sheet.

**Anatomy**

- **Anchor** — fixed · right-0 · top-1/2 · -translate-y-1/2 · z-[80] · pointer-events-none
- **Tab** — w-40 · rounded-l-16 · gold gradient #E3C087→#C28D3D · a 17px glyph over “Pass” set vertical (writing-mode vertical-rl + rotate 180°)
- **Card** — width var(--ix-pass-w) · deep teal gradient #102223→#163536→#216163 · border-y and border-l only
- **Card body** — px-18 pt-16 pb-20 — title row, status pill, hairline divider, then three stacked label/value rows at gap-14

**States**

- **Closed** — translateX(var(--ix-pass-w)) — the card sits exactly its own width off-screen, so only the tab shows
- **Open** — translateX(0) over 340ms
- **Peek** — A separate transform layer nudges the whole thing 10px left — first at 2.2s, then every 7s, held 440ms. Stops for good once the panel has been opened
- **Reduced motion** — Slide transition removed and the peek travel zeroed

**Accessibility**

- Esc closes it, but only while open.
- The close × is `tabIndex -1` while closed, so keyboard focus never lands on a control sitting off-screen.
- The tab is a real button with a label, not a bare decorative edge.

**Tokens**

- `--ix-pass-w` — 296px · calc(100vw − 84px) below 400px
- `Tab` — 40px wide · gradient --g300 → --g500
- `z-index` — 80 — under confirm modal 90 and Ask Help 100
- `Open easing` — 340ms cubic-bezier(.22,1,.36,1)

**One variable, two jobs**

--ix-pass-w sets the card’s width and the closed transform. That is what keeps the closed state exactly flush at every viewport, including the calc(100vw − 84px) branch under 400px — the card cannot drift a few pixels on-screen because the number that hides it is the same number that sizes it.

**Do**

- Drive width and travel from the one variable, so “closed” is always exactly flush.
- Keep the peek as its own transform layer — it has to compose with the open/close transform, not fight it.

**Don't**

- Don’t raise its z-index above the confirm modal (90) or the Ask Help floater (100).
- Don’t keep peeking after the user has opened it once — the nudge is discovery, not decoration.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Sticky action bar

`v1.0.0` · Stable · Layout & Structure

The mobile bar that pins the member count and the Select-all / Swap-all control to the top of the screen while a long allocation list scrolls under it — City Selection, Zone Selection and Host City Move. It is sticky **only** when there is more than one group to scroll past.

**Anatomy**

- **Sticky state** — sticky · top-0 · z-20 · bg white · pb-12 · shadow-[0_8px_14px_-12px_rgba(22,53,54,0.4)]
- **Static state** — The same box with the sticky, z-index and shadow dropped
- **Row** — pt-14 px-16 · flex items-center justify-between — member count on the left, Select-all / Swap-all on the right
- **Banner** — The allocation hint below it — mx-16 mt-12 · radius 12 · px-14 py-12

**States**

- **More than one group** — Sticky, with the shadow as the “content is passing under this” cue
- **A single group** — Not sticky, no shadow — there is nothing to scroll past
- **Desktop** — Not used at all; the same controls sit in the Split View panel header

**Accessibility**

- The shadow is the only thing that changes between the two states, and it is decorative — the controls read identically either way.

**Tokens**

- `z-index` — 20 — the same layer as the Sticky Footer
- `Shadow` — 0 8px 14px -12px rgba(22,53,54,0.4)
- `Background` — #FFFFFF — opaque, so list rows do not show through

**Do**

- Keep the sticky conditional on there actually being more than one group.
- Pair the shadow with the sticky state, never with the static one.

**Don't**

- Don’t make it unconditionally sticky — with one group it pins a bar over content that never moves behind it.
- Don’t ship it on desktop; the panel header already carries these controls.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Sidebar allocation lists

`v1.0.0` · Stable · Layout & Structure

How cities and zones stack inside a Split View sidebar. Two grids do all the work: a **3-column** chip grid for cities, and a **2-column** zone grid that scrolls inside 42vh. On mobile both become horizontal scrollers rather than reflowing.

**Anatomy**

- **Card shell** — radius 16 · border #EBE2D1 · bg white · p-20 · shadow 0 4px 18px -10px
- **City grid** — grid-cols-3 · gap-10 — city tiles, the accordion’s expanded panel, and the city tabs above a zone list
- **Zone grid** — grid-cols-2 · gap-10 · max-h-[42vh] · overflow-y-auto · pr-4 — tiles are minHeight 64
- **Search** — mt-14 · h-48 · radius 12 · focus-within ring 3px
- **Empty state** — A single row spanning both zone columns (col-span-2)

**States**

- **Desktop** — Both grids as above, inside the cream sidebar
- **Mobile** — Both become horizontal scrollers — `overflow-x-auto` with `pl-16 pr-16` and an inner `flex gap-10 w-max`
- **Long zone list** — Scrolls inside 42vh rather than lengthening the sidebar
- **Searching** — The zone grid filters in place; the city accordion force-opens every country and drops the empty ones

**Accessibility**

- The zone grid’s own scroll keeps the city tabs above it in view, so switching city never means scrolling back up.
- Selection is a border and background change, not colour alone — the selected tile also carries its check.

**Tokens**

- `City columns` — 3 · gap 10
- `Zone columns` — 2 · gap 10 · max-h 42vh
- `Card` — radius 16 · #EBE2D1 · p-20
- `Selected` — --e600 #216163 border · --e50 #F2F8F8 fill

**Do**

- Cap the zone grid at 42vh and let it scroll — the sidebar is already a scroller and nesting a second unbounded list makes both unusable.
- Keep cities at 3 columns and zones at 2; the names are different lengths and the grids are tuned to them.

**Don't**

- Don’t reflow these grids for mobile — mobile uses horizontal scrollers, which is a different component shape.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Responsive swap

`v1.0.0` · Stable · Layout & Structure

The idiom behind every dual-layout screen in the app: **two complete trees in one file**, one for mobile and one for desktop, chosen by class rather than reflowed by breakpoint. Used verbatim in 11 screens — every Split View, plus Manage Reservations.

_Only one of the two is ever in the document’s layout. `contents` is the key on the mobile side: it removes the wrapper box entirely so its children join PhoneScreen’s flex column directly, instead of nesting an extra div that would break the column’s gaps._

**Anatomy**

- **Mobile tree** — <div class="contents sm:hidden"> — display:contents, so the wrapper itself generates no box
- **Desktop tree** — <div class="hidden sm:block sm-full-bleed"> — full-bleed cancels PhoneScreen’s clamp gutters so a split view can reach the viewport edges
- **sm-full-bleed** — margin-inline: calc(-1 × var(--content-px)) · width: calc(100% + 2 × var(--content-px))
- **--content-px** — clamp(1.25rem, 4vw, 2.5rem) — 20px at narrow, 40px at wide

**States**

- **<640px** — Mobile tree only; the desktop tree is display:none
- **≥640px** — Desktop tree only, breaking out of the page gutters

**Accessibility**

- Only one tree is in the accessibility tree at a time, so a screen reader never meets the same control twice.
- The cost is real: a card needed at both breakpoints is written twice, and the two copies have to be kept in step by hand.

**Tokens**

- `--content-px` — clamp(1.25rem, 4vw, 2.5rem)
- `Breakpoint` — sm — 640px

**Do**

- Use `contents`, not a plain div, on the mobile side — a wrapper box would sit inside PhoneScreen’s flex column and break its gap rhythm.
- Pair `hidden sm:block` with `sm-full-bleed` whenever the desktop layout needs the full viewport width.

**Don't**

- Don’t try to make one tree serve both — the app has settled on two, and half-converting a screen leaves the widest range broken.
- Don’t nest a second full-bleed inside a full-bleed; the negative margin compounds.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Single-column page

`v1.0.0` · Stable · Layout & Structure

The plainest page shape in the app — App Bar, breadcrumb, title, a stack of cards, and (usually) a Sticky Footer. Six screens: Roster, City Allocation, Zone Allocation, Raza View, Notifications and Raza Letter. No split, no rail, the same tree at every width.

**Anatomy**

- **Gutters** — mx-[16px] sm:mx-0 (or px-[16px] sm:px-0) — the page’s own 16px on mobile, PhoneScreen’s clamp gutters on desktop
- **Breadcrumb** — ml-[16px] sm:ml-0 · mt-[12px]
- **Content** — mt-[20px], then a flex-col stack — gap 26 on the allocation screens, 8 on Raza View
- **Footer clearance** — pb-[100px] wherever a Sticky Footer is present

**States**

- **With a footer** — Roster (“{n} Members / Go Home”), City Allocation, Zone Allocation, Raza View
- **Without** — Notifications and Raza Letter — nothing to confirm, so no footer and no 100px clearance

**Accessibility**

- The 100px bottom clearance is what keeps the last card reachable above the Sticky Footer — dropping it hides the final row behind the CTA.

**Tokens**

- `Mobile gutter` — 16px
- `Desktop gutter` — var(--content-px)
- `Footer clearance` — 100px

**Raza Letter swaps the image, not the size**

Raza Letter ships **two** <img> elements and switches them at sm — w-full object-contain sm:hidden and hidden max-h-[85vh] w-auto object-contain sm:block — rather than scaling one. A letter scaled to a phone would be unreadable, so the breakpoint changes which asset is shown.

**Do**

- Add pb-100 whenever the screen has a Sticky Footer.
- Keep the mx-16 / sm:mx-0 gutter pair rather than inventing a new page padding.

**Don't**

- Don’t reach for Split View here — these screens have no second region to fill.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Centred form page

`v1.0.0` · Stable · Layout & Structure

A single measured column for the two long question forms — Registration Questionnaire and Edit Registration Form. `mx-auto w-full max-w-[640px]` inside a bare PhoneScreen, with Section Cards stacked down it.

**Anatomy**

- **Column** — mx-auto · w-full · max-w-640
- **Padding** — px-16 pb-32 on mobile · sm:px-0 sm:py-10 on desktop
- **Body** — Section Cards stacked, each with its own Form Grid inside

**States**

- **Mobile** — Full width inside the 16px gutter
- **Desktop** — Capped at 640px and centred — the line length a long form needs, not the full page width

**Accessibility**

- Capping the measure is the accessibility feature here: a 1400px-wide form row is unreadable and unscannable.
- Each Section Card carries a stable id the validator scrolls to on the first unanswered field.

**Tokens**

- `Max width` — 640px
- `Desktop padding` — py-10 (40px)

**Do**

- Cap long forms at 640px rather than letting fields stretch the viewport.
- Chunk the form with Section Cards instead of one continuous list.

**Don't**

- Don’t use Split View for a form this long — there is no second region worth filling.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Full-bleed status page

`v1.0.0` · Stable · Layout & Structure

The queue screens — the two moments where the app takes over the whole viewport because there is genuinely nothing else to do. No PhoneScreen, no App Bar, no navigation: a deep field with one centred column on it.

**Anatomy**

- **Field** — min-h-100dvh · w-full · the loader background — no shell, no chrome
- **Column** — mx-auto · max-w-390 → sm:max-w-520 · items-center justify-center · px-24 py-36

**States**

- **Waiting** — Queue position, progress and an estimate
- **Active** — The user’s turn — the same frame, different content

**Accessibility**

- Removing the App Bar here is deliberate: there is no valid action while queued, so offering navigation would invite a dead end.

**Tokens**

- `Column` — 390px mobile · 520px ≥640px
- `Padding` — px-24 py-36

**Do**

- Reserve this shape for states where every other action is genuinely unavailable.
- Keep the column centred on both axes — the content is short and the field is the whole page.

**Don't**

- Don’t add navigation chrome to a blocking state.
- Don’t use it for ordinary loading — that is Loaders & skeletons.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Journey dashboard

`v1.0.0` · Stable · Layout & Structure

Event Journey’s two-column layout — a 420px timeline card beside a fluid calendar. It is the only screen in the app whose column **order inverts** between breakpoints: calendar first on mobile, timeline first on desktop.

**Anatomy**

- **Mobile** — mt-18 · flex-col · gap-18 · px-16 — calendar first, then timeline
- **Desktop** — mt-26 · hidden sm:flex · gap-28 · pb-40 — timeline first, then calendar
- **Timeline card** — w-420 · shrink-0 · radius 20 · p-22 · max-h-560, with an inner thin-scrollbar min-h-0 flex-1 overflow-y-auto
- **Calendar** — min-w-0 · flex-1 · grid-cols-7

**States**

- **Mobile** — Single column, calendar above the timeline
- **Desktop** — Two columns, timeline on the left — the order is reversed, not just rearranged

**Accessibility**

- The inverted order is a real reading-order change between breakpoints — it is done by rendering two trees, not by CSS order, so the DOM always matches what is seen.

**Tokens**

- `Timeline column` — 420px fixed
- `Gap` — 28px desktop · 18px mobile
- `Card cap` — max-h 560px

**Do**

- Cap the timeline card and scroll inside it, so the calendar beside it stays fully visible.
- Keep the calendar at 7 columns at every width.

**Don't**

- Don’t reproduce the inversion with CSS `order` — that would leave the DOM order contradicting the visual one.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |

## Login landing

`v1.0.0` · Stable · Layout & Structure

The sign-in screen — a brand panel beside the form. It is the only **55/45** split in the app; every other two-panel screen is 37/63, and this one is wider because the left side is a full-bleed brand surface rather than context cards. The left panel carries **one thing**: the **"Ahlan wa Sahlan" calligraphy** over the teal gradient, with the ۞ rule beneath it. It previously stacked a crest above a two-line "Welcome to / Miqaat Registration"; the greeting is now the artwork, so a logo above it and the words beside it were saying the same thing three times. The gold radial glow went with them — the calligraphy is the only thing on this panel meant to catch light, and a glow behind it competed.

**Anatomy**

- **Desktop** — hidden sm:flex · sm:min-h-[100dvh] · sm-full-bleed
- **Left** — flex-[0_0_55%] · relative · overflow-hidden · bg-gradient-to-b #102223 → #163536 50% → #216163 — the brand panel. No glow layer, no pattern
- **Welcome mark** — ahlan-wa-sahlan.png · w-400 max-w-[78%] desktop · w-230 mobile · object-contain, centred, ۞ rule below at gap-26 / gap-14
- **Right** — flex-1 · items-center justify-center · bg #FCFBF7 · px-48 py-48, with an inner w-full max-w-[420px]
- **Mobile** — flex min-h-[100dvh] flex-col — a h-240 gradient hero, then the panel pulled up 22px over it

**States**

- **Desktop ≥640px** — 55 / 45, full viewport height
- **Mobile** — Stacked — hero above, form panel overlapping its bottom edge

**Accessibility**

- The form column is capped at 420px even though its panel is far wider, so the fields keep a readable measure.

**Tokens**

- `Split` — 55% / 45% — the app’s only one
- `Form cap` — 420px
- `Mobile hero` — 240px
- `Panel bg` — --ivory #FCFBF7

**The one PhoneScreen override**

Login is the only screen that overrides PhoneScreen’s frameClassName , swapping the default white for bg-[#FCFBF7] . Everywhere else the shell’s background is taken as given.

**Do**

- Keep the form capped at 420px inside whatever width the right panel has.
- Let the calligraphy be the only lit element on the panel — it is the greeting, the logo and the headline at once.
- Keep the mark on a transparent background so it meets the gradient directly.

**Don't**

- Don’t treat 55/45 as a second standard split — it exists for a full-bleed brand panel, and every other split view is 37% / max 580px.
- Don’t put the crest back above the calligraphy, or re-add “Welcome to / Miqaat Registration” beneath it — the mark already says both.
- Don’t put a radial glow, plate or card behind the mark.

**Change log**

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 Dec 2026 | Imported into the brand book from DESIGN.md (26 Nov 2026), which follows design-system/index.html |
