# Compliance Plus – reference board

> **Example** for the [reference board template](reference-board-template.md). Converted from the live board: <https://claude.ai/artifact/T7uoFPtLmxKWDciqAyhJN2> (it has the screenshots). Wording is unchanged; reference numbers (R1…) and screen numbers (D1…) were added so the parts link up. Screenshot names are the files on the live board.

Screens from other products that solve a problem we also have. We don't copy their look. We take the idea and build it in our own QCS design.

Each card says: **What this is** (what the screen shows) · **How we'll use it** (where it fits in Compliance Plus) · **What we leave out** (parts of that screen that we saw but will not build, and the reason). Some cards also say **Why we chose it**.

| | |
|---|---|
| **Project** | Compliance Plus |
| **Covers** | Dashboard, areas and statements, AI evidence, actions, Mock Inspection, Auditor Mode and sharing |
| **Our design** | Variations 1–3 and an earlier design (screenshots on the live board) |
| **Live board** | <https://claude.ai/artifact/T7uoFPtLmxKWDciqAyhJN2> |

---

## Part 1 – Reference

### Design direction · Look, layout and feel

#### R1 · A calm care dashboard with an AI helper
- **Source:** Shared by you · a nursing dashboard in green · Full screen
- **Screenshot:** `screens/new-look-1-nursing-dashboard.webp`
- **What this is:** Soft cards with a progress bar, ring tiles and an AI helper card.
- **Why we chose it:** It shows how we are doing at a glance, without looking busy.
- **How we'll use it:** First screen and care home page: progress bar, ring tiles, AI inspector card.
- **What we leave out:** The nursing content. We keep QCS teal.
- **Used in our design:** Not matched (see Part 3)

#### R2 · Cards in the middle, picture and facts at the side
- **Source:** Shared by you · a property management dashboard · Full screen
- **Screenshot:** `screens/new-look-2-home-desk.webp`
- **What this is:** Cards in the middle, a picture and key facts at the side.
- **Why we chose it:** A care home is like a building: a name, a picture, a few counts, and lists of late and new items.
- **How we'll use it:** Care home page: details panel fixed at the side, lists in the middle.
- **What we leave out:** Property words, the purple colour and the room photos.
- **Used in our design:** D24

#### R3 · Cards you can scan, with a progress bar on each
- **Source:** Shared by you · a medication tracker · Full screen
- **Screenshot:** `screens/new-look-3-medication-cards.png`
- **What this is:** Cards with a status, a progress bar, an owner and a next step.
- **Why we chose it:** Each of our 34 statements needs those same facts at a glance.
- **How we'll use it:** Quality statements page: cards, with a switch to a table.
- **What we leave out:** Medicine words and very small grey text.
- **Used in our design:** D25

#### R4 · One big next step, then small numbers
- **Source:** Shared by you · a personal health dashboard · Full screen
- **Screenshot:** `screens/new-look-4-vitahealth.webp`
- **What this is:** One banner with the next step and one button, then small number cards.
- **Why we chose it:** The user sees what to do first without reading anything else.
- **How we'll use it:** Care home page: a "next step" banner such as "Review 10 findings".
- **What we leave out:** The photos and the bright gradient colours.
- **Used in our design:** D11

### AI chat · Starting, trusting and checking AI

#### R5 · A chat that starts with suggestions
- **Source:** Shared by you · an AI writing tool · Full screen
- **Screenshot:** `screens/new-look-5-ai-chat-start.webp`
- **What this is:** A chat that starts with suggestion cards, one input box and past chats on the side.
- **Why we chose it:** An empty box is hard to start with. Suggestions show what the AI can do.
- **How we'll use it:** Mock inspection chat: starter cards and a list of past chats.
- **What we leave out:** Templates, Community, Upgrade and the dark mode switch.
- **Used in our design:** D22

#### R6 · Show where the answer came from
- **Source:** Shared by you · an AI chat with sources · Full screen
- **Screenshot:** `screens/new-look-6-ai-sources.webp`
- **What this is:** An answer with a side panel listing numbered sources.
- **Why we chose it:** People trust an AI when they can see what it read.
- **How we'll use it:** AI result and mock feedback: "Based on Medicines policy v6" as a sources panel.
- **What we leave out:** Code blocks, the model picker and website logos.
- **Used in our design:** D19

#### R7 · An AI draft that a person must accept
- **Source:** Shared by you · an inbox with an AI draft · Full screen
- **Screenshot:** `screens/new-look-7-ai-draft-inbox.png`
- **What this is:** A green "AI Draft" box with Regenerate, Make shorter and Insert draft.
- **Why we chose it:** The AI only proposes. A person decides.
- **How we'll use it:** AI result page: the suggested rating and reason in a green box, Done pressed by the person.
- **What we leave out:** Sales wording and the LinkedIn buttons.
- **Used in our design:** D21

### Dashboard · Scoring and status

#### R8 · Readiness steps
- **Source:** Vanta · <https://www.vanta.com/products/automated-compliance>
- **Screenshot:** `vendor/01-vanta-readiness-stepper.webp`
- **What this is:** A row of stages (Setup, Evidence ready, Audit ready, Report ready), each with a target date, and a checklist underneath.
- **How we'll use it:** On our dashboard, show where a care home is on the road to being inspection-ready, for example "Step 2 of 4: collect evidence for 3 topics". The owner sees what to do next, not just a percentage.
- **What we leave out:** The security-specific tasks in the checklist.
- **Used in our design:** Not matched (see Part 3)

#### R9 · One status bar
- **Source:** Vanta · <https://www.vanta.com/products/audit-experience>
- **Screenshot:** `vendor/02-vanta-evidence-tracker.webp`
- **What this is:** One long bar split into five colours, with a key in plain words: Not ready, Ready, Flagged, Accepted, Not applicable.
- **How we'll use it:** Show the state of a care home's evidence in a single bar. The words describe the evidence, not a rating, so nobody mixes them up with CQC's own ratings (Outstanding, Good, Requires improvement, Inadequate).
- **What we leave out:** Red for the biggest group. We keep red for things that are truly urgent.
- **Used in our design:** Not matched (see Part 3)

#### R10 · Progress per area
- **Source:** Vanta · <https://www.vanta.com/products/automated-compliance>
- **Screenshot:** `vendor/03-vanta-completion-by-area.webp`
- **What this is:** Four areas, each with a large percentage and a thin progress bar beside it.
- **How we'll use it:** Do the same for the five CQC key questions (Safe, Effective, Caring, Responsive, Well-led). It reads in two seconds and replaces the grid of 34 coloured boxes.
- **What we leave out:** Showing the percentage on its own. We add a count like "3 of 7 topics" so the number makes sense.
- **Used in our design:** D12

#### R11 · Key question with its topics
- **Source:** Access Group (a UK care product) · <https://www.theaccessgroup.com/en-gb/care/care-compliance/>
- **Screenshot:** `vendor/04-access-care-compliance-key-question-summary.png`
- **What this is:** A page for one key question (Safe) with a short summary, then one row for each topic under it showing "6/6 complete".
- **How we'll use it:** It confirms our structure is how care providers already think: key question first, then its topics. We use the same order.
- **What we leave out:** Three different ratings on every row and very small text. It is hard to read.
- **Used in our design:** Not matched (see Part 3)

#### R12 · Ticks over time
- **Source:** GoAudits · <https://goaudits.com/care-homes/>
- **Screenshot:** `vendor/05-goaudits-reporting-widgets.jpg`
- **What this is:** A calendar of ticks and crosses showing whether a check passed on each date, next to a score.
- **How we'll use it:** Show whether something is done consistently, which CQC looks for. For example, a row of ticks by month for "complaints answered within 28 days".
- **What we leave out:** The harsh "AUTO-FAIL" label and the risk grid.
- **Used in our design:** Not matched (see Part 3)

### AI evidence · Collecting and checking

#### R13 · "Suggested" tab with an Add button
- **Source:** Secureframe · <https://secureframe.com/features/ai>
- **Screenshot:** `vendor/06-secureframe-suggested-control-mapping.png`
- **What this is:** A "Suggested" tab where the AI offers matches, each with a single Add button.
- **How we'll use it:** When the AI finds a document that fits a topic, it waits in "Suggested" until a person clicks Add. The AI proposes and the person decides.
- **What we leave out:** It gives no reason for the suggestion. We add one line saying why it matched.
- **Used in our design:** Not matched (see Part 3)

#### R14 · AI check with plain findings
- **Source:** Secureframe · <https://secureframe.com/features/ai>
- **Screenshot:** `vendor/07-secureframe-evidence-validation.png`
- **What this is:** A "Validate" button that checks an uploaded file and lists problems in plain words, such as "no date, so we can't confirm it's recent".
- **How we'll use it:** After a file is uploaded, the AI checks that it is recent, dated and relevant, and tells the user exactly what to fix.
- **What we leave out:** The heavy yellow and red warning boxes.
- **Used in our design:** D18

#### R15 · One activity timeline
- **Source:** Drata · <https://drata.com/product/audit-hub>
- **Screenshot:** `vendor/08-drata-evidence-message-thread.svg`
- **What this is:** One list that mixes automatic messages ("New evidence attached") with comments from people, each with a name and a time.
- **How we'll use it:** Keep a record of what the AI did and what people did: who accepted an AI result, who changed it, and why. It also lets owners and auditors ask each other questions.
- **What we leave out:** The large, empty message box.
- **Used in our design:** D19

### Actions · Gaps and next steps

#### R16 · A problem plus "how to fix it"
- **Source:** Vanta · <https://www.vanta.com/products/automated-compliance>
- **Screenshot:** `vendor/09-vanta-how-to-remediate.webp`
- **What this is:** A one-line problem, followed by "How to fix" steps that open when you click them.
- **How we'll use it:** When a topic falls short, show a short problem such as "No evidence of large-print complaints leaflet", then AI-written steps to fix it, hidden until needed so the page stays tidy.
- **What we leave out:** The technical options (code, command line).
- **Used in our design:** D19

#### R17 · Tabs with counts
- **Source:** Vanta · <https://www.vanta.com/products/audit-experience>
- **Screenshot:** `vendor/10-vanta-issues-list-with-filter-tabs.webp`
- **What this is:** Tabs along the top with a number on each: All 32, Open 20, Closed 1, Owned by me 2.
- **How we'll use it:** For the action list, use tabs like Overdue, Due soon, Done and Mine. The owner sees priorities with one click.
- **What we leave out:** Nothing major. We also add a "Needs my review" tab for AI items.
- **Used in our design:** D16

### Auditor Mode · Access and sharing

#### R18 · Visible / Not visible
- **Source:** Vanta · <https://www.vanta.com/products/audit-experience>
- **Screenshot:** `vendor/11-vanta-auditor-visibility-control.webp`
- **What this is:** A small dropdown on an item that sets it to Visible or Not visible to the auditor.
- **How we'll use it:** The owner chooses exactly what the inspector can see, so private material stays private.
- **What we leave out:** Setting it one item at a time. We also let the owner share a whole key question in one go.
- **Used in our design:** D23

#### R19 · A card for each inspection
- **Source:** Drata · <https://drata.com/product/audit-hub>
- **Screenshot:** `vendor/12-drata-audits-page-with-cards.svg`
- **What this is:** Each audit is a card showing its dates, the auditors who can open it, and their access level.
- **How we'll use it:** This becomes the home page of Auditor Mode: one card for each inspection or share, showing who can see it and for which dates.
- **What we leave out:** The framework logos and the filter column on the left.
- **Used in our design:** Not matched (see Part 3)

### Mock Inspection · No screen found in this part

#### R20 · Practice tools: Google Interview Warmup and Yoodli
- **Source:** Google Interview Warmup · <https://9to5google.com/2022/05/17/google-interview-warmup/> · Yoodli · <https://yoodli.ai/use-cases/interview-preparation>
- **Screenshot:** N/A (no screenshot on the board)
- **What this is:** Tools that ask a question, let you answer, show what you said, and give feedback. You can try again as often as you like.
- **How we'll use it:** The Mock Inspection asks one inspector-style question at a time, shows the staff member's answer, gives feedback, and lets them try again.
- **What we leave out:** Job-interview wording and coaching on speaking style.
- **Used in our design:** D10

### Dashboard · Overview and inspection pages

#### R21 · An overview page with a status label per row
- **Source:** Hyperproof · <https://hyperproof.io/product/> · Full screen
- **Screenshot:** `screens/hyperproof-overview.png`
- **What this is:** A full overview page split into sections. Each row has one health label and small dots for separate checks, including how recent the evidence is.
- **How we'll use it:** List the five key questions the same way: one status label each, plus small markers such as "evidence is up to date". Out-of-date evidence becomes visible at a glance.
- **What we leave out:** The repeated donut charts and the red-and-orange heat map. They add noise.
- **Used in our design:** D15

#### R22 · One page for one inspection
- **Source:** Drata · <https://help.drata.com/en/articles/13774474-audits-page-overview-new-experience> · Full screen
- **Screenshot:** `screens/drata-audits-page-full.png`
- **What this is:** A whole page for a single audit: its name and dates at the top, a "Package downloads" button, a progress summary, then the list of items to prove.
- **How we'll use it:** Give each CQC inspection its own page with its dates, a button to download the inspection pack, and the list of topics with their status.
- **What we leave out:** The large empty yellow ring at 0%. A big empty circle is not helpful.
- **Used in our design:** Not matched (see Part 3)

### AI evidence · Checking and trust

#### R23 · AI check that shows its steps
- **Source:** Secureframe · <https://support.secureframe.com/en/articles/15111072-overview-of-ai-capabilities-in-secureframe> · Panel
- **Screenshot:** `screens/secureframe-evidence-validation.png`
- **What this is:** After you press Validate, the AI shows the steps it is running, then results that open when clicked.
- **How we'll use it:** Show how the AI judged a file, for example "Reading document, checking the date, matching to topic". Your doc asks us to make AI decisions visible, and this does that.
- **What we leave out:** The solid red banner. We use a small marker and a plain sentence.
- **Used in our design:** D6

#### R24 · AI-filled rows you can review together
- **Source:** Secureframe · <https://support.secureframe.com/en/articles/15111072-overview-of-ai-capabilities-in-secureframe> · Panel
- **Screenshot:** `screens/secureframe-questionnaire-autoanswer.png`
- **What this is:** A list where the AI has filled in each answer. Every row has a small "AI" label and a tick box.
- **How we'll use it:** Staff can tick several AI-filled items and confirm them in one go, which keeps the human check quick.
- **What we leave out:** The AI label sits next to a green "Complete", so it looks final. We show "AI draft – needs your review" until a person confirms it.
- **Used in our design:** Not matched (see Part 3)

#### R25 · Clear settings for what the AI can use
- **Source:** Secureframe · <https://support.secureframe.com/en/articles/15111072-overview-of-ai-capabilities-in-secureframe> · Panel
- **Screenshot:** `screens/secureframe-ai-consent-toggles.png`
- **What this is:** Two on/off switches, each with a sentence explaining what information the AI may use.
- **How we'll use it:** Before the AI reads complaints or staff records, the owner sees exactly what it will use and can switch it off. Care records are sensitive, so owners need that control.
- **What we leave out:** Naming the AI company in the setting.
- **Used in our design:** Not matched (see Part 3)

### Auditor Mode · Inspector views and downloads

#### R26 · A list of audits as cards
- **Source:** Drata · <https://help.drata.com/en/articles/13774474-audits-page-overview-new-experience> · Full screen
- **Screenshot:** `screens/drata-audits-list-page.png`
- **What this is:** A page listing every audit as a card with its status, dates, auditor initials and an access label such as "Download only".
- **How we'll use it:** The home of Auditor Mode: see every share, who has it, and what they are allowed to do.
- **What we leave out:** The framework badges.
- **Used in our design:** Not matched (see Part 3)

#### R27 · A download-pack menu
- **Source:** Drata · <https://help.drata.com/en/articles/13774474-audits-page-overview-new-experience> · Panel
- **Screenshot:** `screens/drata-audit-package-downloads.png`
- **What this is:** A "Package downloads" button with a few choices and a "View past downloads" option.
- **How we'll use it:** The owner picks an inspection pack to download or send, and can see what was sent before. This answers the open question about report formats.
- **What we leave out:** The long technical list. Our pack holds key question summaries, the evidence list and the action plan.
- **Used in our design:** Not matched (see Part 3)

#### R28 · The auditor's own view, read-only
- **Source:** Drata · <https://help.drata.com/en/articles/15266741-what-auditors-can-see-in-audit-portal> · Full screen
- **Screenshot:** `screens/drata-auditor-client-audits.png`
- **What this is:** What the inspector sees: only the audits shared with them, and a link called "View in read-only mode".
- **How we'll use it:** Auditor Mode is a separate, simpler, view-only version of the same information, with no extra menus to get lost in.
- **What we leave out:** The filter sidebar. It is too much for a list of two items.
- **Used in our design:** Not matched (see Part 3)

#### R29 · Requirements with their evidence
- **Source:** Drata · <https://help.drata.com/en/articles/15266741-what-auditors-can-see-in-audit-portal> · Full screen
- **Screenshot:** `screens/drata-auditor-request-view.png`
- **What this is:** A list where each row has a code, the requirement, its status, and small tags for the evidence linked to it.
- **How we'll use it:** The inspector sees each topic with its status and linked evidence on one row, so there is no searching across sections.
- **What we leave out:** The checkbox column and the empty columns. The table is too wide.
- **Used in our design:** Not matched (see Part 3)

#### R30 · A list with short hints
- **Source:** Drata · <https://help.drata.com/en/articles/15266741-what-auditors-can-see-in-audit-portal> · Panel
- **Screenshot:** `screens/drata-auditor-client-list.png`
- **What this is:** A list screen with short explanation bubbles pointing at its main parts.
- **How we'll use it:** A first-visit hint for inspectors and group managers who see many homes, so they need no training.
- **What we leave out:** The yellow documentation-style bubbles. Ours is a gentle "Show guide" button.
- **Used in our design:** Not matched (see Part 3)

### Mock Inspection · Chatbot

#### R31 · A chat that shows its thinking and sources
- **Source:** Voiceflow · <https://www.saasframe.io/examples/voiceflow-agent-test-run> · Full screen
- **Screenshot:** `vendor/13-voiceflow-agent-test-conversation.webp`
- **What this is:** A practice chat. Under each answer, the assistant shows a small "Thought for 3s" line and a card naming the source it used.
- **How we'll use it:** In the Mock Inspection, the inspector asks a question, the staff member answers, and the result shows the reason and what it was based on. A list of past practice sessions sits beside it.
- **What we leave out:** The developer sidebar. We add a question counter (for example 3 of 10) and a Pass/Fail summary at the end.
- **Used in our design:** D21

### Auditor Mode · Sharing as a small, clear dialog

#### R32 · Invite by email
- **Source:** Clay · <https://www.saasframe.io/blog/saas-sharing-permissions-ux-examples> · Full screen · dark theme
- **Screenshot:** `vendor/14-clay-share-dialog.webp`
- **What this is:** A small share box: type an email, press Invite. A line underneath says "Only people invited can view".
- **How we'll use it:** The owner types the inspector's email and presses Invite. Access is limited to that person, which is exactly what the recording describes.
- **What we leave out:** The public link, because inspection evidence should only go to named people, and the dark colours.
- **Used in our design:** D23

#### R33 · An access level for each person
- **Source:** Pitch · <https://www.saasframe.io/blog/saas-sharing-permissions-ux-examples> · Full screen
- **Screenshot:** `vendor/15-pitch-invite-with-access-levels.webp`
- **What this is:** A share box with tabs (Invite, Share externally, Export) and a list of people, each with an access dropdown.
- **How we'll use it:** Each auditor gets an access level the owner can change or remove later. The Export tab shows where "download inspection pack" can sit.
- **What we leave out:** The wording "No access". We say "View only".
- **Used in our design:** D23

#### R34 · Choose what to share
- **Source:** Livestorm · <https://www.saasframe.io/blog/saas-sharing-permissions-ux-examples> · Full screen
- **Screenshot:** `vendor/16-livestorm-share-event-dialog.webp`
- **What this is:** A share box where you pick the item to share (here, an event) and set the access for different groups of people.
- **How we'll use it:** The owner picks which key questions or topics to share, and the dates, so the inspector only sees those parts.
- **What we leave out:** The "everyone in the workspace" row. It isn't relevant to inspectors.
- **Used in our design:** D23

### Added · More screens from other products
These were found while designing. Each one lists what we took; see the matching screen in Part 2.

| # | Reference | Source | Screenshot | Used in |
|---|---|---|---|---|
| R35 | A health score, problem counts and what to fix first | Semrush Site Audit · <https://www.semrush.com/kb/540-site-audit-overview> | `screens/added/sem-overview.jpg` | D1 |
| R36 | Top problems, then a score for each group | Semrush Site Audit · <https://www.semrush.com/kb/540-site-audit-overview> | `screens/added/sem-issues.jpg` | D1 |
| R37 | Group counts, filters, then a table with status | Vanta · <https://help.vanta.com/en/articles/11345374-the-tests-page> | `screens/added/vtests-1.jpg` | D2 |
| R38 | Summary ring on the left, items to fix on the right | Semrush Site Audit · <https://www.semrush.com/kb/959-site-audit-thematic-reports> | `screens/added/sem-intl.jpg` | D3 |
| R39 | A queue on the left, one decision on the right | Sleekplan · <https://sleekplan.com/help/sleek-intelligence/review> | `screens/added/sleek-open.jpg` | D4 |
| R40 | The same queue, with tabs for each kind of item | Sleekplan · <https://sleekplan.com/help/sleek-intelligence/review> | `screens/added/sleek-list.jpg` | D5 |
| R41 | One question on its own, then answer | Google Interview Warmup, via 9to5Google · <https://9to5google.com/2022/05/17/google-interview-warmup/> | `screens/added/warm-1.jpg` | D10 |
| R42 | Your answer, with feedback tags above it | Google Interview Warmup, via 9to5Google · <https://9to5google.com/2022/05/17/google-interview-warmup/> | `screens/added/warm-2.jpg` | D10 |
| R43 | Set up a practice interview | Huru, interview practice · <https://huru.ai/> | `screens/added/huru-paste.jpg` | D9 |
| R44 | Feedback on one answer | Huru, interview practice · <https://huru.ai/> | `screens/added/huru-answer.jpg` | D10 |
| R45 | Readiness cards side by side | Drata · <https://help.drata.com/en/articles/13259515-dashboard-overview> | `screens/added/drata-readiness.jpg` | D12 |
| R46 | Groups on the left, a table with status on the right | Vanta · <https://help.vanta.com/en/articles/16894224-managing-common-controls> | `screens/added/vcommon-1.jpg` | D7, D13 |
| R47 | One item: status, coverage, then its requirements | Vanta · <https://help.vanta.com/en/articles/16894224-managing-common-controls> | `screens/added/vcommon-2.jpg` | D14 |
| R48 | AI report: what it read and the gaps it found | Atlas ComplyScore · <https://www.atlassystems.com/complyscore/features/ai-control-review> | `screens/added/atlas-review.jpg` | D17 |
| R49 | One page for one action | Vanta · <https://help.vanta.com/en/articles/11585211-issue-management-in-vanta> | `screens/added/vanta-issue.jpg` | D20 |

---

## Part 2 – Design: where each reference went

Left is a screen from another product, right is ours. **Built from this** means we worked from it. **Same idea** means the two do the same job. **Partly used** means one part is alike. **Similar, found later** means we found it after designing ours.

### Variation 1

#### D1 · Care home dashboard
- **Our screen:** `screens/ours/v1-home.jpg`
- **R35 · A health score, problem counts and what to fix first** — *Similar, found later* — Score at the top, counts for what is wrong, then the first things to fix.
- **R36 · Top problems, then a score for each group** — *Similar, found later* — A short priority list and one score for each group, like our key questions.

#### D2 · Areas list
- **Our screen:** `screens/ours/v1-areas.jpg`
- **R37 · Group counts, filters, then a table with status** — *Similar, found later* — Counts for each group above, filters, then one row for each item with its status.

#### D3 · One area
- **Our screen:** `screens/ours/v1-area.jpg`
- **R38 · Summary ring on the left, items to fix on the right** — *Similar, found later* — A ring and counts on the left, each item with how to fix it on the right.

#### D4 · To check
- **Our screen:** `screens/ours/v1-check.jpg`
- **R39 · A queue on the left, one decision on the right** — *Similar, found later* — Pick from the list, read the detail, then approve or reject.

#### D5 · Matched automatically
- **Our screen:** `screens/ours/v1-matched.jpg`
- **R40 · The same queue, with tabs for each kind of item** — *Similar, found later* — Same two columns for items that are already decided.

#### D6 · Add evidence: the AI reading
- **Our screen:** `screens/ours/v1-reading.jpg`
- **R23 · AI check that shows its steps** — *Same idea* — The steps tick off while the AI reads the file.

#### D7 · Evidence
- **Our screen:** `screens/ours/v1-evidence.jpg`
- **R46 · Groups on the left, a table with status on the right** — *Similar, found later* — Pick a source on the left, see its records in the table.

#### D8 · How it works
- **Our screen:** `screens/ours/v1-how.jpg`
- **Gap:** No screen found yet that matches this layout.

#### D9 · Practise for inspection: set up
- **Our screen:** `screens/ours/v1-mock.jpg`
- **R43 · Set up a practice interview** — *Similar, found later* — Say who you are, add context, then one button to start.

#### D10 · Practise for inspection: session
- **Our screen:** `screens/ours/v1-session.jpg`
- **R41 · One question on its own, then answer** — *Similar, found later* — One question at a time with a clear way to answer.
- **R42 · Your answer, with feedback tags above it** — *Similar, found later* — Your answer stays on screen with feedback on it.
- **R44 · Feedback on one answer** — *Similar, found later* — What worked, what to add and a better way to say it.
- **R20 · Practice tools: Google Interview Warmup and Yoodli** — the practice-tools note on the board has no picture; its idea is in this practice session.

### Variation 2

#### D11 · Care home dashboard
- **Our screen:** `screens/ours/v2-home.jpg`
- **R4 · One big next step, then small numbers** — *Same idea* — One "Start here" card, then the rest in order.

#### D12 · Five key questions
- **Our screen:** `screens/ours/v2-kq.jpg`
- **R45 · Readiness cards side by side** — *Similar, found later* — One card for each group with its percentage and a bar.
- **R10 · Progress per area** — *Same idea* — A large percentage and a bar for each key question, with counts under it.

#### D13 · Areas list
- **Our screen:** `screens/ours/v2-areas.jpg`
- **R46 · Groups on the left, a table with status on the right** — *Similar, found later* — Groups at the side and a status on every row.

#### D14 · One area
- **Our screen:** `screens/ours/v2-area.jpg`
- **R47 · One item: status, coverage, then its requirements** — *Similar, found later* — Status and coverage at the top, then each requirement with its own status.

### Variation 3

#### D15 · Dashboard
- **Our screen:** `screens/ours/v3-dash.jpg`
- **R21 · An overview page with a status label per row** — *Same idea* — One verdict label for each key question, with every status counted.

#### D16 · Improvement plan
- **Our screen:** `screens/ours/v3-plan.jpg`
- **R17 · Tabs with counts** — *Same idea* — Open, Overdue, Due in 30 days and Completed, each with its number.

#### D17 · Statement: header and AI report
- **Our screen:** `screens/ours/v3-statement.jpg`
- **R48 · AI report: what it read and the gaps it found** — *Similar, found later* — The AI says what it read and lists the gaps with a suggested fix.

#### D18 · Statement: AI assessment
- **Our screen:** `screens/ours/v3-assess.jpg`
- **R14 · AI check with plain findings** — *Same idea* — Plain findings: what is in place and what is missing.

#### D19 · Statement: records, next action, activity
- **Our screen:** `screens/ours/v3-records.jpg`
- **R6 · Show where the answer came from** — *Same idea* — Every rating lists the records behind it.
- **R16 · A problem plus "how to fix it"** — *Same idea* — "To reach Met" gives the fix in one sentence.
- **R15 · One activity timeline** — *Same idea* — What the AI did and who sent what, in one short list.

#### D20 · Improvement action
- **Our screen:** `screens/ours/v3-action.jpg`
- **R49 · One page for one action** — *Similar, found later* — Details, the evidence that closes it and one Close button. Our page has the same three parts, plus why the AI suggested it.

#### D21 · Mock inspection chat
- **Our screen:** `screens/ours/v3-mockchat.jpg`
- **R7 · An AI draft that a person must accept** — *Built from this* — AI feedback box with Regenerate, Make shorter and Copy suggestion.
- **R31 · A chat that shows its thinking and sources** — *Same idea* — "Thought for 2s" and "Based on" with the policy name.

#### D22 · Mock inspection: before the first question
- **Our screen:** `screens/ours/v3-chat-empty.jpg`
- **R5 · A chat that starts with suggestions** — *Built from this* — Starter cards before the first question, past sessions at the side.

#### D23 · Share with an inspector
- **Our screen:** `screens/ours/v3-share.jpg`
- **R32 · Invite by email** — *Same idea* — Type an email and add the person.
- **R33 · An access level for each person** — *Same idea* — What they can do: view, or view and download.
- **R34 · Choose what to share** — *Same idea* — Pick which key questions they see, and until when.
- **R18 · Visible / Not visible** — *Partly used* — Chosen by key question, not item by item.

### Earlier design

#### D24 · Care home page
- **Our screen:** `screens/ours/old-home.jpg`
- **R2 · Cards in the middle, picture and facts at the side** — *Built from this* — Facts about the home at the side, working lists beside them.

#### D25 · Quality statements as cards
- **Our screen:** `screens/ours/old-qs.jpg`
- **R3 · Cards you can scan, with a progress bar on each** — *Built from this* — Each statement as a card: status, progress bar, owner and next step.

---

## Part 3 – Not used
On the board, but not matched to any of our screens.

| Reference | Why it isn't in our screens |
|---|---|
| R1 · A calm care dashboard with an AI helper | Used on an early first screen that was later removed. |
| R9 · One status bar | Only one detail is alike. A closer match replaced it. |
| R29 · Requirements with their evidence | Layout is too different from our area page. |
| R13 · "Suggested" tab with an Add button | Layout is too different from our To check pages. |
| R24 · AI-filled rows you can review together | Layout is too different from our To check pages. |
| R22 · One page for one inspection | Not matched to any screen shown here. |
| R11 · Key question with its topics | Not matched to any screen shown here. |
| R27 · A download-pack menu | Not matched to any screen shown here. |
| R30 · A list with short hints | Bubbles over a page. Ours is one small panel. |
| R8 · Readiness steps | No stage-by-stage stepper in any variation. |
| R12 · Ticks over time | No history of checks by date. |
| R25 · Clear settings for what the AI can use | No AI data settings screen. |
| R19 · A card for each inspection | No list of shares or inspections. |
| R26 · A list of audits as cards | No list of shares or inspections. |
| R28 · The auditor's own view, read-only | The first build had an inspector view. It is hidden now. |
