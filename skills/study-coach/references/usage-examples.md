# Usage Examples

The subjects and answers below are invented. Plain requests are enough; no special syntax is needed.

## Quick reference

| You want to... | Say something like | Mode |
| --- | --- | --- |
| Start a subject | "Set up study notes for an introductory statistics course" | Set up |
| Start the next unit | "Set up chapter 5" | Set up |
| Get answers checked | "Check my chapter 4 answers" | Assess |
| Be asked the questions | "Quiz me on week 2, one question at a time" | Assess |
| Get unstuck | "I'm stuck on question 3, give me a hint" | Teach |
| Get an explanation first | "Teach me question 3 first" | Teach |
| Check what lasted | "Test me on earlier chapters" | Review |
| See where you are | "How is my statistics study going?" | Progress |

## Typical cycle

1. "Set up lesson 3."
2. Study the material. Add vocabulary and notes to the lesson file.
3. Close the material and your notes, then write your answers.
4. "Check my lesson 3 answers."
5. Every few lessons: "Test me on earlier lessons."

## Example 1: New subject

> **User:** Set up study notes for an introductory statistics course. I have 30 minutes a day.
>
> **Coach:** Two questions first. What do you want to be able to do at the end? And is the course split into lessons or weeks?
>
> **User:** Read A/B test results at work without being fooled. It has 12 lessons.
>
> **Coach:** I suggest `study/intro-statistics/` with one file per lesson. Here are the README and lesson 1 drafts. The guiding questions are AI-prepared and not checked against your course. Shall I create them?

The coach asks only for what it needs, confirms the location, and shows drafts before writing.

## Example 2: Checking answers

> **User:** Check my lesson 3 answers.
>
> **Coach:** This feedback is based on general knowledge, not your course material.
>
> | Q | Result | Main gap |
> | --- | --- | --- |
> | 1. What is a p-value? | Incorrect | You wrote "the chance that the null hypothesis is true". It is the chance of a result at least this extreme *if* the null hypothesis is true. |
> | 2. Why does sample size matter? | Mostly correct | Missing the link to standard error. That point is in your own notes, so this is a recall gap. |
>
> First follow-up: a test gives p = 0.03. Your colleague says, "There is a 97% chance our change works." What would you tell them?

The coach waits for the reply before asking the next question. After the discussion:

> **Coach:** I propose a score of 3. You explained sample size well and corrected your colleague's claim, but the p-value definition was wrong in your closed-book answer. For a 4, explain it correctly without help. Shall I write this evaluation and update the progress table?

## Example 3: Blank answers

> **User:** Check my lesson 4.
>
> **Coach:** Your notes are filled in, but the closed-book answers are blank. If I explain now, we won't know what you remember. Would you like to write them first, or shall I ask the questions one at a time?

## Example 4: Stuck on a question

> **User:** I'm stuck on question 2: why use a control group?
>
> **Coach:** Hint: suppose sales rise 10% after your change. What else happened that week that could also raise sales?
>
> **User:** Maybe a holiday. So without the group I can't tell which one caused it?
>
> **Coach:** Yes. Now explain in one sentence what the control group gives you.

If the user says "just teach me", the coach explains, and records the question as `taught first`.

## Example 5: Reviewing earlier units

> **User:** Test me on earlier lessons.
>
> **Coach:** Three questions from lessons 1 to 3, without notes. First: a report says "average salary" and one person earns 50 times more than the others. What would you ask for, and why?

Afterwards the coach proposes `Review log` rows. Original scores do not change.

| Date | Unit | Question | Result | What was missing |
| --- | --- | --- | --- | --- |
| 2026-01-20 | 1 | Mean and outliers | kept | |
| 2026-01-20 | 3 | Meaning of a p-value | partial | "If the null hypothesis is true" |

## Example 6: Short on energy

> **User:** I'm tired today. What is the minimum?
>
> **Coach:** Your README sets it at one section and one question. Read section 2, close it, and answer question 1 in two sentences. We can check it tomorrow.

## Example 7: Existing notes with another format

> **User:** Set up week 6. My week files already have their own layout.
>
> **Coach:** I'll follow the structure of `week-05.md`, not my template. I also added one question on last week's weak point.

## Using it with other skills

No setup is needed when the skill works alone. If a workspace has several skills that write notes, state who owns what in its agent instructions, for example:

```markdown
### study-coach

- May write only in study folders: `study/<subject>/`.
- Must not modify journals, daily logs, or knowledge notes.
- Other skills may read study folders as evidence, but not edit them.
- After writing, run: <validation command, if any>
```
