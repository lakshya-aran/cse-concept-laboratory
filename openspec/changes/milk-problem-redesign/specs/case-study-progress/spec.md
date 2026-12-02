# Spec Delta

## Purpose

Saves a learner's answers and completion for a case study in their own browser, so they can come back, see what they wrote, and see from the home page which case studies they have finished.

## ADDED Requirements

### Requirement: Answers saved in the browser
A case study SHALL save the learner's names, ideas, reflection answers, quiz answers, quiz score and current chapter in browser storage as soon as each is entered. Nothing SHALL be sent to a server.

#### Scenario: Answer survives a reload
- **WHEN** the learner submits a reflection answer and reloads the page
- **THEN** the answer is still stored and appears when they return to that question

### Requirement: Resume or start over
When saved, unfinished progress exists, opening the case study SHALL offer **Continue where you left off** and **Start over**.

#### Scenario: Returning learner continues
- **WHEN** a learner with saved progress at chapter 4 reopens the case study and picks Continue
- **THEN** they land on chapter 4 with their names and earlier answers restored

### Requirement: Completion recorded on Done
Pressing **Done** SHALL record the case study as completed, with a timestamp. Restarting SHALL NOT erase that record.

#### Scenario: Completion persists after restart
- **WHEN** a learner who pressed Done later presses Restart from beginning
- **THEN** the case study is still recorded as completed

### Requirement: Completion badge on the home page
The home page SHALL show a "Completed" badge on the card of every case study that the learner's browser records as completed.

#### Scenario: Badge after finishing
- **WHEN** the learner presses Done on the Milk Problem and opens the home page
- **THEN** the Milk Problem card shows a Completed badge, and other cards don't

### Requirement: Graceful without storage
If browser storage is unavailable (private mode, disabled, full), the case study SHALL still work from start to finish without saving, and SHALL NOT show errors.

#### Scenario: Storage blocked
- **WHEN** reading or writing browser storage throws an error
- **THEN** the learner can still complete every chapter and press Done
