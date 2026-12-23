# Templates for a New Study Subject

Use only when the folder has no existing format. Drop sections that do not fit the subject.

## README.md

```markdown
---
type: study-notes
subject: "<book, course, or path>"
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# <Subject>: Study Notes

## Why and goals

- Why I am studying this: <user's words>
- **A (understand):** ...
- **B (apply):** ...

## Study loop

Before (goals, questions) → learn → answer closed-book → AI check → apply and score.

- Time target: <user's target>
- Minimum on tired days: <user's minimum>

## Progress

| Unit | Title | Status | Score (1–5) | File |
| --- | --- | --- | --- | --- |

## Review log

| Date | Unit | Question | Result | What was missing |
| --- | --- | --- | --- | --- |

## Sources
```

Status values: `not-started`, `in-progress`, `done`.

## Unit file (`chapter-NN.md`, `week-NN.md`, `lesson-NN.md`)

```markdown
---
type: study-unit
unit: <N>
title: "<title>"
status: not-started
created: YYYY-MM-DD
updated: YYYY-MM-DD
comprehension_score:
---

# <Unit N>: <Title>

Back to [study notes](README.md).

## Goals

- [ ] **A:** ...
- [ ] **B:** ...

## Before learning

- [ ] Read the guiding questions.
- [ ] What I already believe about this topic: ...
- [ ] Remember from the last unit: ...

## Guiding questions

AI-prepared, not checked against the material.

1. ...

## Vocabulary

| Term | Meaning in my own words | Location |
| --- | --- | --- |

## My notes

-

## Closed-book answers

Write these without notes and before using AI.

1.

## AI evaluation

**YYYY-MM-DD** — basis: <the material / general knowledge>

| Q | Result | Main gap |
| --- | --- | --- |

Follow-up questions and my answers:

## Real example or build

-

## Score and reflection

- Score (1–5):
- Biggest obstacle:
- Still unclear:
```
