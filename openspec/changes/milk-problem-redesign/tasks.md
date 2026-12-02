# Tasks

## 1. Page shell and progress storage

- [x] 1.1 Replace `case_studies/the_milk_problem/index.html` with a new shell that keeps the GA tag, fonts, theme variables, stepper (Where It Happens, Your Sunday, The Morning, Reflection, The Concept, Quiz) and the back link to the lab. Verify the page loads with no console errors and that the stepper switches between six sections.
- [x] 1.2 Add a `store` helper (get/set/remove in try/catch) and the progress and completion keys from design.md, and save on every answer. Verify by answering something, reloading, and checking that localStorage holds the value. Then block storage (throw in the console) and verify the page still runs.
- [x] 1.3 Add a resume prompt (Continue / Start over) when unfinished progress exists. Verify that reloading mid-way offers it and that Continue restores the chapter and names.

## 2. Illustrations

- [x] 2.1 Build an SVG `person()` factory (skin, hair, shirt, mood: sleepy/worried/happy/neutral) and four distinct flatmate presets. Verify by rendering all four in all moods on a scratch row.
- [x] 2.2 Build the fridge (open/closed, shows packets inside), the milk pouch, the shop, the whiteboard (with text) and the kitchen stage. Verify that the milk packet reads as a milk packet at 40px and at 120px.

## 3. Chapters 1–2: application and the learner's story

- [x] 3.1 Chapter 1, "Where It Happens": tappable cards for a shared doc, a joint account at two ATMs, the last train seat and a shared fridge. Each shows a two-person mini-scene and asks "What could go wrong?" with a reveal. Verify the chapter never mentions the fix (search the text for sync/lock/mutex/communication).
- [x] 3.2 Chapter 2, "Your Sunday": a second-person story with your name and three flatmates, a 🎲 random-names button (pool of 20 or more), the rules shown as illustrated "can / can't" chips, and the "No milk. What do you do?" choice. Verify that names carry into later chapters and that a restart gives different random names.

## 4. Chapter 3: the morning

- [x] 4.1 Lay out the stage with Start Morning above the fold and counters hidden until start. Verify with browser screenshots at 1366×768 and 390×844.
- [x] 4.2 Build the cancellable step runner. Run 1 is uncoordinated, with shuffled wake-up order and your character following your choice: moods change, packets pile up in the fridge, trips are counted, and the log goes into a collapsed `<details>`. Verify the run ends with more than one packet bought for each of the three choices.
- [x] 4.3 Build the blame step: tappable characters (you included) plus "Nobody", thought bubbles generated from the run's events, and the conclusion unlocked after two taps or "Nobody". Verify the bubbles mention the right names and events.
- [x] 4.4 Build the idea step: hint chips, free text, a keyword-bucket reply, and saving. Verify that each bucket gives its own kind of reply and that "Try it with the whiteboard" stays locked until the idea is submitted.
- [x] 4.5 Build run 2 with the whiteboard: the first riser writes their name, the others read it and stay home, and the note is erased on return. Then add the visual comparison of both mornings, side by side with packet and trip counts. Verify run 2 buys exactly one packet.

## 5. Chapters 4–5: reflection and concept

- [x] 5.1 Reflection: a pool of 7 prompts with 3 shown per attempt as thought bubbles over two characters, answer bubbles or your own text, saved and shown back as the character "thinking" your answer. Verify that two restarts give different question sets and that answers persist.
- [x] 5.2 Concept: name synchronization, show the story-to-computing mapping with the learner's names, link back to the chapter 1 situations, and keep all the existing takeaways. Verify every row of the old concept table is present.

## 6. Chapter 6: quiz and finish

- [x] 6.1 Build the six activities (coordination-level MCQ, spreadsheet pattern MCQ, misconception MCQ, ATM sort-into-buckets, a forgotten-note mini-animation followed by an MCQ, tap-to-place-the-lock on the balance timeline) with feedback and shuffled options. Verify each one's right and wrong paths and that the score is saved.
- [x] 6.2 Build the end screen with exactly two buttons, Restart from beginning and Done. Done records completion and shows a completion card with a link back to the lab. Restart clears progress but keeps completion. Verify both through localStorage.

## 7. Home page badge and integration

- [x] 7.1 Add the generic completion-badge script and its CSS to the root `index.html`. Verify that after Done the Milk Problem card shows ✓ Completed and the other cards don't.
- [x] 7.2 Do a full walkthrough in Chrome on desktop and mobile widths, from chapter 1 to Done and then the home page, with no console errors. Capture screenshots for the user's review.

## Workflow follow-up

- Show the user the local preview. Commit and push to the fork, and open a PR to `vicharanashala/cse-concept-laboratory`, only when the user asks.
- Archive the change after the PR is merged.
