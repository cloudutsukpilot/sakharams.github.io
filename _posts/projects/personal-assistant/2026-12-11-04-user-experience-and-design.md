---
layout: post
title: "Personal Assistant: User Experience and Design"
date: 2026-12-11 00:04:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, UX, Design]
description: "Personal Assistant's screens inside the flashy phone app: Ask with citation chips, timeline, family view, entity page, and an eye on every hidden value."
project: personal-assistant
project_step: 4
image:
  path: /assets/img/projects/personal-assistant/04-user-experience-and-design.webp
  alt: "Personal Assistant: User Experience and Design - Projects hero image"
---

The hardest UX problem in Personal Assistant isn't the chat box. It's that every screen is masked by default and
still has to be useful: "You spent `₹•••` on groceries" has to read as a real answer, and the person has to be able
to see the figure in one tap without the next person over their shoulder seeing it too. The front end lives inside
flashy, my phone-first study app, behind a build flag that is off until the hub is deployed.

<!-- more -->

{% include project-nav.html %}

## Information architecture
{: #information-architecture }

Flashy already had a row of bottom tiles (cards, brief, goals, to-do, events). The hub adds one tile, **💬 Ask**, and
everything else sits inside it, so the study app doesn't turn into a different app (ADR 0004).

```text
💬 Ask (bottom tile, only in a build with the flag on)
├── 💬 Ask        question box, streamed answer, citation chips → record sheet
├── 🕒 Timeline   every app's records, newest first, grouped by day; filters; search by name
├── 👪 Family     members, shared spending (30 days), calendars (14 days), each child's tasks and classes
├── Record        one record, its fields (masked), and "About": the things it names → entity page
├── Entity        profile, a 1–2 link drawing, records grouped by kind
└── Account       who am I, workspaces and roles, masking settings, sign out
```

Every screen on top of a section (a record, an entity, the account) is a history entry, so the phone's back gesture
closes it: an installed web app has no browser back button, so the gesture has to work.

### My Hub's navigation
{: #my-hubs-navigation }

Managing the hub moved out of flashy into My Hub, one installed app for each person (phase 92). Its UI redesign
(2026-12-26, My Hub's phase 40) settled the navigation in two shapes, one per screen width:

```text
Phone (bottom bar)                      Wide screen, 768 px and up (side bar)
Home · Inbox · Trackers · Me · More     Home, Inbox
                              │         Trackers: All trackers, then each module
                              └ sheet:  You: Family, Me
                                Family and every module           (collapses to icons; the choice is kept on the device)
```

Trackers stays lit on a module's screens and More stays lit on Family, so the bar always says where you are. Inbox
became a top screen with no Back button, and the header appears only below the top screens, to hold Back.

## User flows
{: #user-flows }

The core flow is ask, read, check, reveal:

1. **Ask.** The question goes to `POST /v1/ask`; the screen shows "Looking at spending summary…" from the tool's
   name while the assistant works, then the text as it streams.
2. **Read.** `[n]` markers become citation chips; `{hidden:kind:id}` placeholders become masked pills.
3. **Check.** A chip opens the record it cites (`GET /v1/records/…`), and the record's "About" list opens the
   entity page for any company, person or place it names.
4. **Reveal.** Tapping a pill (or **Reveal all on this screen**) calls `POST /v1/reveal`. If the sign-in isn't
   recent enough, the hub answers `401 step_up_required`; the app goes to the identity provider for a passkey and
   comes back to the same question, the same open record and the same tapped eyes.

The step-up round trip deliberately does **not** save the answer: only the question, the open record's key and
which eyes were tapped survive the redirect, because the answer can hold personal values.

Two smaller flows in My Hub's inbox changed on 2026-12-25:

- **Read again on an undone suggestion.** Uploading the same file again finds the earlier document by its hash and
  goes no further, so a document undone before the statement reader existed had no way to be read again. An undone
  suggestion now has Read again: the hub keeps the undone one and queues a new reading, and the card says so.
- **A bill's total on its items.** An item read from a bill showed the whole bill's total on its own card, where it
  read as the item's price ([L050](/posts/projects/personal-assistant/lessons-learned/#lesson-l050)). An item with a
  price of its own now shows only that price, which is also what goes into Inventory.

## Wireframes and prototypes
{: #wireframes-and-prototypes }

There were no separate wireframes: the prototype is the real code behind the flag, tested against a mock family in
the front end's tests. Building it straight in code was the right call here because the hard parts (stream states,
masked pills, the step-up redirect) can't be judged on a static drawing.

What a masked answer looks like in text form:

```text
You spent [₹•••] on groceries in November 2026, across 9 payments. [1–9]
         └ eye: tap to reveal (passkey if needed), hides again after 30 s
```

> **TODO:** Add screenshots of the Ask, Timeline, Family and entity screens with the demo family once the flag is
> on in a test build. None are published yet.
{: .prompt-warning }

## Visual design and design system
{: #visual-design-and-design-system }

The hub uses flashy's own look: its tiles, cards and type, with two style sheets of its own for the shell and the
hub's parts. Three hub-specific components carry most of the design:

| Component | Shows | Rule |
|---|---|---|
| Masked pill | The mask's `display` (a placeholder or a stable pseudonym such as `Merchant KQTM`) with an eye | Never a first letter or last digits of the real value |
| Citation chip | `[n]`, opening the cited record | Drawn from the server's citations, never from model text |
| Status line | "Values masked, 2 revealed" | On top of every hub screen |

The answer text is drawn as **plain text**, never HTML or markdown, so a record can't inject a link or an image into
the page.

My Hub has its own design system since its redesign: Tailwind CSS v4 and shadcn/ui, coloured with flashy's dark
palette (a near-black background, slightly lighter cards, a soft violet primary, and flashy's danger, warn, ok and
info colours), so the two apps look like one family. A small page kit on top (page header, panel, tile grid, notice,
field, list and row, sub-navigation pills, empty state) makes every page look the same. It was rolled out one group
of pages at a time with the old stylesheet in a lower cascade layer, recoloured, so pages not yet moved still looked
right, and the old stylesheet was deleted last.

## Interaction patterns
{: #interaction-patterns }

- **Stream states** are explicit: empty, working, not found, could not answer, rate limited (counting down from
  `Retry-After`), busy, signed out, offline, and an error with its request id.
- **Reveal is temporary.** A revealed value lives in component state only and hides again after 30 seconds
  (configurable from 5 to 900), when the app goes to the background or loses focus, and when the screen changes.
- **Load more, not infinite scroll.** The timeline loads 30 records at a time on the hub's cursor.
- **Pick lists hold no eye.** A filter by person lists members by role and their name's stand-in, because a
  dropdown option can't hold a reveal button.
- **Corrections on the page.** Each link has a small "Wrong link" and a thing joined from several names has "Split",
  listing the names it was joined from (each masked, with its eye). Both ask to confirm inline, not in a browser
  dialog, because a dialog can't show a masked name. The page loads again after, and a link that's already gone says
  so. A wrong link is personal: it disappears for me, the links my own notes gave go for everyone, and nobody else
  loses a link of theirs.

## Responsive behavior
{: #responsive-behavior }

Flashy is phone-first and installed as an app, so the hub's screens are designed for a narrow portrait screen and
widen on a laptop. The entity page's link drawing is a fixed radial layout in SVG (no library), which scales with
the screen; the same links are listed under it for small screens, the keyboard and screen readers.

> **TODO:** Check the hub's screens on the phone once the flag is on (the plan's *Done when* for the Ask tab is
> "an answer streams with citations on the phone"). Which phone widths are the target?
{: .prompt-warning }

My Hub was redesigned phone first and checked in a headless browser at 390×844 and 1280×800 on the production
build: 102 screens compared against the build before, nothing scrolling sideways except filter pills meant to, and
the bottom bar's height (73 px, 56 px items) always kept free at the bottom of the page. Safe-area insets keep the
header, both bars and the More sheet clear of the notch and the home indicator.

## Accessibility design
{: #accessibility-design }

- The entity drawing has a list twin with the same links, so the graph is usable without seeing it.
- Masked values should read as what they are ("hidden amount") and the eye should say what it reveals; that's the
  design intent, still to be checked with a screen reader.
- Citation chips are real buttons that open the record, not hover tooltips.
- No information is carried by colour alone in the masked/revealed state: the status line says how many values are
  revealed.

> **TODO:** No accessibility audit (axe or a screen reader pass) has been run on the hub's screens yet. Add it to
> the Playwright leak check when that's built (task 034)?
{: .prompt-warning }

In My Hub, buttons, inputs and selects are 44 px tall; the eye on a masked value is a 36 px pill with its touch
area stretched to 44 px. The collapsed side bar keeps each item's label for screen readers and as a tooltip, keyboard
focus is always visible, and every label, heading level and accessible name stayed the same through the redesign:
the existing UI tests changed only where the design did (the new tab list, a selector) and no behaviour check was
weakened.

## Usability testing
{: #usability-testing }

Usability so far is measured through the assistant, not the screens: the masked golden run counts how many answers
**read poorly** even when they're right after a reveal, because an answer that says "a task due 15 November" for
a hidden title is technically correct and useless on screen. That measure drove two prompt and tool rounds that
took poor reads from 17 to 3 on the tuned set ([lesson L001](/posts/projects/personal-assistant/lessons-learned/#lesson-l001)).

The real screens haven't been in front of anyone yet. The plan is to put them in front of the family on the demo
workspace first, then on real data.

## Content and messaging
{: #content-and-messaging }

The words matter because they set expectations about privacy:

- When the assistant can't support an answer, it says **"I could not find that in your data"**, never the model's
  own guess.
- A hidden value in an answer is shown as a pill, and the assistant is told never to write "the amount is hidden"
  instead of the placeholder; an answer that does is sent back once.
- Errors say what to do next (sign in again, wait for the countdown) and carry a request id, never a value.
- Demo mode (designed in the architecture, part of task 033) is always strict, hides avatars and renames the
  workspace, so a screen recording shows nothing real.

## Checklist
{: #checklist }

- [x] The hub sits inside one flashy tile, behind a build flag that is off
- [x] Masked pills, citation chips and the status line are designed and tested with a mock family
- [x] Answers render as plain text, never HTML
- [x] The entity drawing has a list twin for screen readers
- [ ] Screenshots of every hub screen with the demo family
- [ ] A phone check of the Ask tab against the deployed hub
- [ ] An accessibility pass on the real screens
- [x] "Wrong link" and "Split" on the entity page, with an inline confirm
- [ ] A phone check of "Wrong link" and "Split" on the demo workspace

{% include project-nav.html %}
