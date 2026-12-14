# K-Meds – reference board

> **Example** for the [reference board template](reference-board-template.md). Converted from the live board: <https://claude.ai/artifact/JF7bfuTJ5njLY5EJDfCwbV> (it has the screenshots). Wording is unchanged; reference numbers (R1…) and screen numbers (D1…) were added so the parts link up. Screenshot names are the files on the live board.

Screens from other products that solve a problem we also have, for our booking and order cards and our lab test list. We don't copy their look. We take the idea and build it in our own K-Meds design.

Each card says: **What this is** (what the screen shows) · **Why we chose it** · **How we'll use it** (where it fits in K-Meds) · **What we leave out** (parts we saw but will **not** build).

| | |
|---|---|
| **Project** | K-Meds |
| **Covers** | Booking and order cards, lab test list |
| **Our design** | <https://claude.ai/artifact/2Bb6tBEy4z6ceFvF3uZgCo> |
| **Live board** | <https://claude.ai/artifact/JF7bfuTJ5njLY5EJDfCwbV> |

---

## Part 1 – Reference

### Card layout · Who, when and what is happening

#### R1 · Photo, details and an arrow in one card
- **Source:** Dribbble · strangehelix · <https://dribbble.com/shots/26071901-nightingale-v2-Upcoming-Consultation-Appointment-Card-UI>
- **Screenshot:** `screens/ref/card-doctor-availability.png`
- **What this is:** A doctor card with a photo on the left, the name in bold, small icon rows, an arrow on the right and a green "Available Remotely" line.
- **Why we chose it:** It reads top to bottom, and the arrow shows the whole card can be opened.
- **How we'll use it:** The same shape on every card: a tile on the left, a bold headline, icon rows for doctor and patient, and an arrow.
- **What we leave out:** The photo, star rating and date slots. They help with choosing a doctor, not with following a booking.
- **Used in our design:** D1

#### R2 · Today, the time and "Video", easy to spot
- **Source:** Design reference
- **Screenshot:** `screens/ref/card-date-video.png`
- **What this is:** A doctor card with a date tile, a divider, and small tags for "Today · 4:30 PM" and "Video".
- **Why we chose it:** When it is, and whether it is a video call, are the two things to catch first.
- **How we'll use it:** The date moves into the headline ("Today · 4:30 PM"), and the left tile says Visit, Video, Pharmacy or Lab test.
- **What we leave out:** The date tile and the tags. A date tile does not say what kind of card it is.
- **Used in our design:** D2

#### R3 · Live status in its own strip
- **Source:** Design reference
- **Screenshot:** `screens/ref/card-token-status.png`
- **What this is:** Department, time and hospital, with a tinted strip at the bottom showing the live token number.
- **Why we chose it:** Details that stay the same sit above, and what changes sits below.
- **How we'll use it:** Every card has a bottom strip with the status in colour, a short note, and the link or button.
- **What we leave out:** The token number. Our cards have no queue number.
- **Used in our design:** D3

### Video consult · Joining the call

#### R4 · The next video consult, with Join call
- **Source:** Design reference
- **Screenshot:** `screens/ref/card-next-appointment.png`
- **What this is:** A blue card marked "Video consult" with the doctor, date, time and a "Join call" button.
- **Why we chose it:** On the day of a call, joining is the main thing the patient needs.
- **How we'll use it:** A "Doctor is ready" card gets one filled "Join now" button.
- **What we leave out:** The solid colour card. We tint only the bottom strip, so the other cards stay easy to read.
- **Used in our design:** D4

#### R5 · Join Now with a video icon
- **Source:** Design reference
- **Screenshot:** `screens/ref/card-join-reschedule.png`
- **What this is:** Doctor, date and time, a "View Details" link, and two buttons: Reschedule and Join Now.
- **Why we chose it:** The video icon on the button makes the action clear.
- **How we'll use it:** Our "Join now" carries the same video icon. The arrow on the card replaces "View Details".
- **What we leave out:** The second button. We keep one action on a card.
- **Used in our design:** D4

### After the visit · Completed and cancelled

#### R6 · A completed consultation
- **Source:** Design reference
- **Screenshot:** `screens/ref/card-consult-completed.png`
- **What this is:** A "Completed" label with the doctor and the date of the consultation.
- **Why we chose it:** A finished visit must look different from one that is still coming.
- **How we'll use it:** The strip says "Appointment completed", then what the doctor suggested, with an "Order now" link.
- **What we leave out:** The filled label at the top. We keep status in the bottom strip.
- **Used in our design:** D5

#### R7 · A cancelled hospital visit
- **Source:** Hospital app screen
- **Screenshot:** `screens/ref/card-hospital-cancelled.webp`
- **What this is:** "Hospital visit" and "Cancelled" at the top, then doctor, patient, time and place, and a full-width Rebook button.
- **Why we chose it:** It carries everything a booking card needs, so it shows what to keep and what to shorten.
- **How we'll use it:** We keep the type, the patient name and a way to book again, as a "Visit" tile and a "Book again" link.
- **What we leave out:** The booking date, photo, long address and full-width button.
- **Used in our design:** D6

### Lab test list · Find a test and add it

#### R8 · One list, price and Add on the right
- **Source:** Lab test app screen
- **Screenshot:** `screens/ref/lab-top-profiles.webp`
- **What this is:** A single list split by thin lines, each test with its price on the right and an Add button.
- **Why we chose it:** One continuous list is quicker to scan than separate boxes.
- **How we'll use it:** Plain rows split by lines, with the add button always on the right.
- **What we leave out:** Icons, discounts, "Includes tests", report time and the large buttons.
- **Used in our design:** D7

#### R9 · A result count, then tests with + Add
- **Source:** Orange Health app screen
- **Screenshot:** `screens/ref/lab-tests-results.webp`
- **What this is:** A "Tests" screen with category icons, "105 Results", and test cards with price, discount and a "+ Add" button.
- **Why we chose it:** The count tells how long the list is, and a plus is quick to understand.
- **How we'll use it:** "All tests · 27 tests" above the list, and a + on every test.
- **What we leave out:** Category icons, discounts, parameter and report-time details, and big cards.
- **Used in our design:** D7

#### R10 · Sort and cart within reach
- **Source:** Apollo app screen
- **Screenshot:** `screens/ref/lab-package-list.webp`
- **What this is:** A package list with search and cart in the header, "Sort by" and filter chips, and cards with price and Add.
- **Why we chose it:** Sorting and the cart should be at hand while browsing.
- **How we'll use it:** An "A to Z" sort button above the list, and a cart with a count in the header.
- **What we leave out:** Filter chips, package artwork, struck-through prices and report lines.
- **Used in our design:** D7

---

## Part 2 – Design: where each reference went

Left is a reference, right is ours. **Same idea** means the two do the same job; **Partly alike** means one part is alike.

### Booking and order cards

#### D1 · Card layout: tile, headline, details, arrow
- **Our screen:** `screens/ours/types.png`
- **R1 · Photo, details and an arrow in one card** — *Same idea* — A picture on the left, a bold headline, icon rows and an arrow.

#### D2 · Date and time come first
- **Our screen:** `screens/ours/today.png`
- **R2 · Today, the time and "Video", easy to spot** — *Partly alike* — Say "Today" with the time, and name the video call.

#### D3 · Status in a strip at the bottom
- **Our screen:** `screens/ours/appointment.png`
- **R3 · Live status in its own strip** — *Same idea* — A separate strip for what is happening now.

#### D4 · One button when you need to act
- **Our screen:** `screens/ours/action.png`
- **R5 · Join Now with a video icon** — *Same idea* — A filled button with a video icon.
- **R4 · The next video consult, with Join call** — *Same idea* — One button to join, and the card says it is a video consult.

#### D5 · Completed visit
- **Our screen:** `screens/ours/suggestion.png`
- **R6 · A completed consultation** — *Partly alike* — Say plainly that the visit is completed.

#### D6 · Cancelled visit
- **Our screen:** `screens/ours/cancelled.png`
- **R7 · A cancelled hospital visit** — *Same idea* — Name the type and the patient, and offer to book again.

### Lab test list

#### D7 · Lab test list
- **Our screen:** `screens/ours/lab-list.png`
- **R8 · One list, price and Add on the right** — *Same idea* — Tests in one list, add on the right.
- **R9 · A result count, then tests with + Add** — *Partly alike* — A result count, and a plus to add.
- **R10 · Sort and cart within reach** — *Partly alike* — A sort control and the cart in view.
- **Gap:** No reference yet for the round add and remove buttons or the "To pay at collection" bar at the bottom.

---

## Part 3 – Not used

None — every reference on this board is matched to one of our screens.
