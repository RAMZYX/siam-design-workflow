# 02 · Voice and writing

Calm, plain and respectful. Say what happened and what to do next, in short sentences that an elderly reader can follow. English is the source of truth; Lisan ud-Dawat is translated from it. Match what the product already says.

_RMS-Mumin Brand Book v1.0 · generated from index.html_

## Our voice

| Trait | What it means |
| --- | --- |
| Clear | Say what is happening and what the person can do next. |
| Forgiving | Closed windows and full cities are never the person’s fault. Good news is never red; bad news is never blaming. |
| Respectful | Use the product’s own words: Miqaat, mehmaan, Raza, Araz, ITS ID, host city, zone. |

## Tone by situation

The voice stays the same. The tone changes with what the reader is doing.

| Situation | How it sounds | Example | Why it works |
| --- | --- | --- | --- |
| Guiding | Names the next step | Pick your zone before it closes on 21 Jun | Tells the person exactly what to do and by when. |
| Confirming | Outcome, past tense | Registration successful | States the outcome, not the action. |
| Blocking | What to do, not what failed | Please select a city first. | Gives a way forward instead of naming the failure. |
| Closed window | Plain and non-blaming | You missed your turn | Then explains how to recover. |
| Informing | Short and factual | Raza issued | A short event title; the body says what to do next. |
| Reassuring | Specific, unconditional | {Name}’s spot is safe. | Names the person and removes the worry first. |
| Empty | A full sentence | No cities found. | Explains the blank. |

## Writing principles

**Do**

- Write buttons verb first, object second: “Confirm registration”, “Invite mehmaan”, “Remove member”.
- Use sentence case and no ending punctuation on buttons and short labels.
- Name what changes on a destructive action: “Leave city”, never “Are you sure?”.
- Name the city, the member or the date in a hint or a toast.
- Say the next action in a notification body, not the mechanism: “Pick your zone before it closes on 21 Jun”, not “status changed”.
- State the type and the size cap before a person uploads a file, not after.
- Use “Done” to end a finished flow, “Got it” to end a tour.

**Don't**

- Write “Are you sure?”, “OK”, “Invalid file” or “Error”.
- Use red for good news or for time remaining.
- End a prompt-style hint with a full stop (blocking messages and full sentences keep theirs).
- Use “Close” or “Finish” for a button that moves the journey forward.
- Show a dash or a blank for an empty city: the fixed copy is “Not allocated”.
- Wrap a button label onto two lines. Shorten the text, never the button.

## Writing for people and groups

- A group is the smallest allocatable unit: “Select all” means every group, not every member.
- A members count is always “{n} members”, the number first and the noun after.
- A reservation is tied to the registrant’s: reassure first (“{Name}’s spot is safe.”), then give the condition.
- Roles are Registrant, Dependent, Caregiver and Guardian. Do not invent others.
- Meta lines run “{Gender} · Age {n} · ITS {id}”, middot-separated, in that order.
- The ITS line in the app bar is always “ITS ID {8 digits}”, uppercase, never abbreviated.

## UI writing patterns

| Element | Pattern | Write | Not | Why it works |
| --- | --- | --- | --- | --- |
| Button | Verb first, sentence case | Confirm registration | Submit | Says exactly what happens. |
| Field label | Uppercase noun phrase | TRAVEL MODE | Enter your travel mode: | Short labels scan faster. |
| Field description | One sentence that explains why | A valid visa copy (PDF) is required to confirm eligibility for this Miqaat. | Required | Explains why the field exists. |
| Error | What to do | Please upload a PDF file. | Invalid file | Tells people how to fix it. |
| Toast | One line, fits at 390 px | Please select a city first. | No city selected | Says what to do, not what failed. |
| Empty state | A full sentence | No cities found. | — | Explains the blank. |
| Success title | The outcome | Registration successful | Submitted | States the outcome. |
| Success banner | Answers “what now?” | No further action is needed for now | Thank you | Closes the loop. |
| Notification title | A short factual event, past tense | Invitation received | You have a new notification | Three or four words. |
| Allocation status | Past-tense outcome | Auto-allocated | Allocating | Status words are outcomes. |

## Formats

| Thing | Write it as |
| --- | --- |
| Dates | “Fri, 26 Jun 2026” and “05:00 AM IST” for events; Hijri as “15 Dhuʻl-Hijjah 1447”, with the time after an en dash: “– 09:00 AM IST” |
| ITS ID | 8 digits. Placeholder: “Enter 8-digit ITS ID” |
| Counts | “{n} members”, “Members 0/3”, “Other Cities (39)” |
| Time ago | Relative and short: “2 min ago”, “1 hr ago”, “Just now” |
| Attachments | “{TYPE} · {size}” |
| Phase | “Phase 1 · Live” with a middot, not a dash |
| Required field | “This field is required.” It never names the field, because it sits directly beneath it |
| Case | Sentence case for buttons and titles; field labels are uppercase noun phrases (“UPLOAD YOUR VISA”) |

## Word list

| Use | Avoid | Why |
| --- | --- | --- |
| Miqaat | Event, trip | The product word for the event. |
| Mehmaan | Guest, visitor | Keep the community word: “Invite mehmaan”. |
| Modify Reservation | Edit booking, Change booking | Fixed label, always a secondary action. |
| Host city / Relay city | Slot 1, Primary city | The label is the city kind, never the slot position. |
| Remove | Delete | “Remove” is the destructive label for a file or a member. |
| Done | Close, OK | Ends a finished flow. |
| Not allocated | —, blank, N/A | The fixed copy for an empty city. |

## Length guide

| Element | Aim for | Limit |
| --- | --- | --- |
| Button | 2–3 words | 25 characters |
| Field label | 1–3 words | 30 characters |
| Helper text | One sentence | 90 characters |
| Validation message | One sentence | 110 characters |
| Toast | Title and one line | 40 and 80 characters |
| Dialog title | A question or an action | 8 words |
| Empty state | Title and one line | 40 and 100 characters |

## Before you publish

- Accessibility: write link and button text that makes sense on its own; don’t refer to colour or position (“the red button”); give meaningful images alt text.
- Readability: use familiar words and sentences under 20 words. Read it aloud once.
- Length: stay within the length guide. Text can grow by up to 40% when translated.
- Localisation: write whole sentences instead of joining fragments; avoid idioms and puns; keep text out of images; format dates, times and numbers by locale.
