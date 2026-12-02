# Design

## Context

The site is static HTML on GitHub Pages: no build step, no shared JS or CSS. Each case study is one self-contained `index.html` with inline CSS and JS and the site-wide Google Analytics tag. The current Milk Problem page (about 1,285 lines) uses the site's blue and orange theme variables and a six-step stepper. Nothing on the site uses browser storage yet. The home page lists case studies as `<a class="case-row" href="case_studies/<folder>/">` links.

## Goals / Non-Goals

**Goals:**
- Rewrite the Milk Problem page to meet `specs/milk-problem-case-study`, keeping the site's theme, fonts, stepper look and analytics tag.
- Set up a small progress pattern (`specs/case-study-progress`) that other case studies can copy later.

**Non-Goals:**
- Collecting answers centrally. The user chose browser-only storage.
- Restyling the other 22 case studies or adding a shared JS library or build step.
- Matching the illustration style of the "Apple" case study the user mentioned. It hasn't been found yet, so the style can be lined up later.
- Translations.

## Decisions

1. **Keep a single self-contained file.** The site's convention is one `index.html` per case study, and contributors copy `case-study-template.html`. A separate JS module would break that convention for no gain. *Alternative:* split out `milk.js` and `art.js`. Rejected for consistency with the rest of the site.

2. **Inline SVG illustrations drawn by small JS factory functions.** `person(opts)` returns an SVG string from options for skin, hair style and colour, shirt colour and mood (`sleepy | worried | happy | neutral`). Fridge, milk packet (a blue and white pouch labelled "MILK"), shop, whiteboard and kitchen scene are fixed SVG snippets. Mood changes swap the face group, so the picture stays crisp at any size, weighs a few KB and needs no image hosting. *Alternatives:* PNG or WebP images (they need to be drawn and hosted and can't change expression cheaply), or Canva/AI-generated images (inconsistent and heavy). If the Apple study's art style turns up later, only the factory functions change.

3. **Scripted, state-driven simulation, without speed or pause.** The morning is a list of timed steps run by an async runner that can be cancelled (a run token, as the current page does). The speed and pause controls are removed, as asked. The kitchen scene is one horizontal stage with Bedroom → Fridge → Shop. Each character walks along it as an absolutely positioned SVG with CSS transitions. Wake-up order is shuffled each attempt, and the learner's own character acts on their chapter 2 choice:
   - "Go buy milk": you behave like everyone else.
   - "Wait for someone else": you wait, see the empty fridge again later and still go, which shows that waiting without a shared signal doesn't help.
   - "Leave it": you skip tea, and the other three still overbuy.
   In every case run 1 ends with more than one packet bought, so the lesson holds.

4. **Layout for "Start Morning above the fold".** The morning chapter header is compressed: the eyebrow, the title and **Start Morning** sit in one row above the stage, and the stage height is capped at about 55vh. Counters (packets in the fridge, trips to the shop) slide in on start. The log is a `<details>` element under the stage. After each step, the page scrolls to the newly revealed panel. The stepper stays at the top, matching the other case studies, but the stage, the blame row and the quiz activities use the full viewport width instead of the old 960px column. On wide screens, panels sit side by side, for example the stage and the revealed step, instead of stacking.

5. **Idea feedback uses keyword buckets.** The submitted idea is lower-cased and matched against buckets: note/board/sticky, chat/message/whatsapp/text, call/phone/ask, assign/one person/turn/roster, and anything else. Each bucket has 2–3 reply lines, one picked at random. All replies end with "the flat tried a whiteboard by the fridge". This gives variety without an AI call. *Alternative:* call an LLM. Rejected because there's no backend and it needs a key.

6. **Question pools.**
   - Blame bubbles: reasoning lines are generated per character from that run's events.
   - Reflection: a pool of 7 prompts. Each attempt shuffles them and shows 3, each with 3 suggested answer bubbles plus "write my own".
   - Quiz: 6 fixed activities. Option order is shuffled. Kinds: MCQ ×3, sort-into-buckets ×1 ("needs a lock" vs "fine without", tap to toggle, which works on phones without drag and drop), tap-the-timeline ×1, forgotten-note mini-animation followed by an MCQ ×1.

7. **Storage shape.** Key `cse-lab:progress:the_milk_problem`, value JSON `{v:1, chapter, names:{you, mates[3]}, choice, idea, blame[], reflections:{qid:answer}, quiz:{qid:{answer,correct}}, score, updatedAt}`. Completion lives under a separate key, `cse-lab:completed:the_milk_problem` = ISO timestamp, so that **Restart** can wipe progress without wiping completion. Every access goes through `store.get/set/remove` wrapped in try/catch. The key's folder slug matches the home-page href, so the badge script can be generic: for each `a.case-row`, take the slug from the href and check `cse-lab:completed:<slug>`.

8. **Home page badge.** About 15 lines of JS plus a CSS rule added to `index.html`, inserting `<span class="done-badge">✓ Completed</span>` into the matching row. It works for any future case study that writes the same key.

## Risks / Trade-offs

- [Answers exist only on one device, so the author can't read them] → Agreed with the user. The storage module is isolated, so a backend (for example Supabase) can be added later.
- [Hand-drawn SVG people may look simplistic] → Keep a flat, friendly style with distinct silhouettes (hair shape, colours). The factory can be swapped once the Apple study's style is known.
- [Rewriting about 1,300 lines could drop existing content] → The concept table, takeaways and all six exercise prompts carry over (reworded into activities). The task list checks for each one.
- [Mixed-content links] → Card hrefs are relative, and the badge script matches on the folder slug, so it works on GitHub Pages and on a local `file://` preview.

## Migration Plan

Build on branch `milk-problem-redesign` in the user's fork `lakshya-aran/cse-concept-laboratory`. Preview locally, have the user review, then open a PR to `vicharanashala/cse-concept-laboratory` `master` once the user asks. To roll back, revert the PR. There is no stored data to migrate, because the old page stored nothing.
