# Spec Delta

## Purpose

The Milk Problem case study teaches synchronization (shared resources, race conditions, locks) through a story the learner lives in themselves, moving from real-world applications, to the problem, to the fix, and only then to the concept.

## ADDED Requirements

### Requirement: Application-first chapter order
The case study SHALL present six chapters in this order: Where It Happens, Your Sunday, The Morning, Reflection, The Concept, Quiz. A stepper SHALL show the current chapter.

#### Scenario: First screen shows real-world situations
- **WHEN** a learner opens the case study for the first time
- **THEN** the first chapter shows everyday shared situations (for example a shared document, a joint bank account, the last seat on a train) and asks what could go wrong in each

### Requirement: Solution withheld until the concept chapter
The words "synchronization", "lock", "mutex" and "communication is the key" SHALL NOT appear, and the whiteboard fix SHALL NOT be hinted at, before the learner has seen the first (uncoordinated) morning.

#### Scenario: Opening chapter does not give the answer
- **WHEN** a learner reads chapter 1 or chapter 2
- **THEN** no text names or describes the fix; the chapters only pose the problem as questions

### Requirement: Learner is the main character
The story SHALL be told in the second person. The learner SHALL be one of the four flatmates, and the story SHALL open with a question about what the learner would do.

#### Scenario: Story opens with the learner's choice
- **WHEN** the learner reaches chapter 2
- **THEN** they are asked what they would do on finding no milk, and the morning that follows includes their own character acting on that choice

### Requirement: Learner-chosen or random names
The learner SHALL be able to enter their own name and the names of three flatmates, or roll random names from a pool. Names SHALL NOT be fixed across attempts.

#### Scenario: Random names differ between attempts
- **WHEN** the learner rolls random names, or restarts and does not type names
- **THEN** the flatmates' names come from the pool and are not always the same set

#### Scenario: Typed names are used throughout
- **WHEN** the learner types names
- **THEN** those names appear in the story, the simulation, the reflection and the concept text

### Requirement: Illustrated characters and props
Flatmates, the fridge, the milk packet, the shop and the whiteboard SHALL be coloured illustrations, not emojis. Each flatmate SHALL look different, and their face SHALL show their state (sleepy, worried, happy).

#### Scenario: Characters change expression during the morning
- **WHEN** a flatmate finds the fridge empty
- **THEN** their illustration shows a worried face, and it changes to happy when they get milk or tea

### Requirement: Start Morning control above the fold
On the morning screen, **Start Morning** SHALL be the only main control, and it SHALL be visible without scrolling on a 1366×768 desktop and a 390×844 phone. Counters SHALL appear only after the morning starts.

#### Scenario: Learner starts without scrolling
- **WHEN** the morning chapter opens
- **THEN** the Start Morning button is in view, and no zero-value counters are shown

### Requirement: Progressive reveal in the morning chapter
Each next step (who's to blame, your rule idea, the whiteboard morning, comparing both mornings) SHALL appear only after the step before it is complete. The morning log SHALL be in a collapsible panel that starts closed.

#### Scenario: Whiteboard morning locked until idea is submitted
- **WHEN** the learner has not yet submitted a rule idea
- **THEN** the whiteboard morning cannot be started

### Requirement: Interactive blame reflection
After the first morning, the learner SHALL be asked who made the mistake, with every flatmate (the learner included) as a tappable character. Tapping one SHALL show that character's reasoning in a thought bubble. The page SHALL reach the conclusion that nobody acted unreasonably only after the learner has tapped at least two characters or picked "Nobody".

#### Scenario: Blaming a flatmate shows their reasoning
- **WHEN** the learner taps a flatmate
- **THEN** a thought bubble explains what that flatmate saw and why their choice made sense

### Requirement: Responsive feedback on the learner's idea
When the learner submits a rule idea, the reply SHALL depend on what they wrote (for example a note, a group chat, calling first, assigning one person, or something else) and SHALL lead into the whiteboard morning.

#### Scenario: Group chat idea gets a specific reply
- **WHEN** the learner submits an idea mentioning a chat or a message
- **THEN** the reply talks about a chat specifically, not a generic "good idea"

### Requirement: Visual and varied reflection chapter
Reflection questions SHALL be shown as thought bubbles over illustrated characters. Each attempt SHALL draw three questions from a pool of at least six. The learner SHALL answer each one by picking a bubble or writing their own.

#### Scenario: Different questions on a new attempt
- **WHEN** the learner restarts and reaches the reflection again
- **THEN** the set or order of questions can differ from the last attempt

### Requirement: Concept chapter maps the story to computing
The concept chapter SHALL name synchronization, show the story-to-computing mapping using the learner's names, and list where it is used in real systems, linking back to the chapter 1 situations.

#### Scenario: Mapping uses the learner's names
- **WHEN** the learner reaches the concept chapter
- **THEN** the mapping and takeaways mention the flatmate names used in their morning

### Requirement: Interactive quiz
The quiz SHALL turn the six exercise questions into activities: multiple choice, sorting, and tapping a spot on the bank-balance timeline. Each SHALL give right/wrong feedback with an explanation, and the quiz SHALL show a score at the end.

#### Scenario: Placing the lock on the timeline
- **WHEN** the learner taps where the lock should go on the two-person balance timeline
- **THEN** a correct tap shows both deposits counted; a wrong tap explains why one deposit is still lost

### Requirement: Restart and Done at the end
The last screen SHALL offer exactly two actions: **Restart from beginning** and **Done**.

#### Scenario: Learner finishes
- **WHEN** the learner presses Done
- **THEN** the case study is marked completed and a completion screen links back to the CSE Concept Laboratory home page

#### Scenario: Learner restarts
- **WHEN** the learner presses Restart from beginning
- **THEN** they return to chapter 1 with fresh names and answers, and any earlier completion stays recorded
