# Proposal

## Why

A review of the Milk Problem case study (`case_studies/the_milk_problem/`) found that it gives the answer away on page one ("Communication is the Key"), tells a story about strangers instead of the learner, uses emojis in place of pictures, hides its main button below the fold, and asks the same questions with the same answers every time. Nothing the learner writes is kept, and there is no way to finish the study. A load-time bug (a listener on a `btn-cases-home` button that doesn't exist) also stops the chapter 2 story text from ever showing on the live site.

## What Changes

- **Reorder the learning flow**: (1) where this happens in real life and what goes wrong there, (2) your own Sunday-morning story, (3) the morning simulation and how the flat fixes it, (4) reflection, (5) the concept named, (6) an interactive quiz. Synchronization is not named, and no hint of the fix is given, before chapter 5. **BREAKING** for anyone who links to the old chapter text; the URL stays the same.
- **Make the learner the main character**: the story is in the second person and opens with a question ("You want tea. You open the fridge. What do you do?"). The learner enters their own name and names their three flatmates, or rolls random names. Names change between attempts.
- **Draw pictures instead of using emojis**: coloured inline SVG pictures of the four flatmates (with sleepy, worried and happy faces), the fridge, a milk packet that looks like one, the shop and the whiteboard.
- **Simplify the morning screen**: **Start Morning** is the only main control, and it sits above the fold. Counters appear only once the morning starts. The speed and pause controls are removed. The morning log becomes a collapsible "What happened" panel. Each next step appears only after the one before it is finished.
- **Make the reflection dynamic and visual**: "Who made the mistake?" becomes a blame game. Tap a flatmate (you included) to see what they were thinking. Questions are drawn from a pool and shown as thought bubbles over the characters. The learner's rule idea gets a reply that fits what they wrote, not one fixed message.
- **Make the quiz interactive**: the six open questions become choice, sorting and tap-on-the-timeline activities with feedback, in the same visual style as the story. The page ends with two buttons: **Restart from beginning** and **Done**.
- **Save progress in the browser**: names, ideas, reflection answers, quiz answers and score, the current chapter and completion are saved on the learner's device. A returning learner can continue or start over. **Done** marks the case study as completed, and the home page shows a "Completed" badge on its card.
- Fix the missing `btn-cases-home` crash. It goes away with the rewrite.

## Capabilities

### New Capabilities
- `milk-problem-case-study`: the Milk Problem learning experience. Covers chapter order, the learner-centred story, illustrations, the morning simulation, reflection, the concept explanation and the interactive quiz.
- `case-study-progress`: saving a learner's answers and completion for a case study in the browser, resuming, restarting, and showing completion on the home page. Other case studies can use it later.

### Modified Capabilities
- None. The project has no existing specs.

## Impact

- `case_studies/the_milk_problem/index.html`: rewritten. It stays a single self-contained file, keeps the site's colour theme and fonts, and keeps the Google Analytics tag.
- `index.html` (home page): a small script reads saved progress and adds a "Completed" badge to the Milk Problem card.
- No new dependencies, no backend, and no build step. The site is still plain GitHub Pages.
- Answers are visible only on the learner's own browser. The case study's author can't collect them (this was agreed with the user).
