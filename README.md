# lantern-skills

Agent skills that light the way.

This repository collects reusable agent skills. Each skill is a folder under `skills/` with a `SKILL.md` file that tells an AI agent when to use the skill and how to work. Longer references and usage examples sit beside it.

## Skills

### critical-thinking-partner

Independent, evidence-based critique of ideas, decisions, technical designs, troubleshooting hypotheses, and plans. It states the strongest version of the proposal first, separates facts from assumptions, and ends with a clear recommendation: **KEEP**, **MODIFY**, **REPLACE**, or **VALIDATE_FIRST**, plus what would change that recommendation.

- **Use it for:** critiques, sanity checks, pressure tests, devil's-advocate analysis, counterexamples, and assumption audits.
- **Modes:** direct review by default. On request, it can also run a one-question-at-a-time Socratic dialogue or guided discovery, where you learn by deriving the answer yourself.
- **Depth:** LIGHT, STANDARD, or DEEP. The skill picks one from the decision's impact unless you ask for a specific depth.
- **Limits:** this is a reasoning and review skill. It does not approve designs, change code, or replace the person who owns the decision.
- **Examples:** [skills/critical-thinking-partner/references/usage-examples.md](skills/critical-thinking-partner/references/usage-examples.md)

### novel-worksheet-builder

Builds a printable, multi-level worksheet pack, like a homeschool "book unit", from a novel that a child or class has finished. Every activity page is tied to the story and split into difficulty levels, so siblings or mixed-age groups can share one set.

- **Use it for:** a worksheet pack for a book your child or class has just read.
- **What you get:** about 10 printable pages by default (A4 or Letter) covering subjects such as reading comprehension, language, maths, science, geography, values, and creative work. The pack ends with an answer key and tips for parents or teachers.
- **Languages:** instructions in your main language, with words from a learning language mixed in and translated where younger readers need them.
- **Repeat sets:** a later variant avoids the activities used in earlier sets.
- **Copyright:** the pack does not quote the book, copy its illustrations, or imply that it is official or endorsed.
- **What to give it:** the book's title and author, and each reader's grade or age. Everything else has a default.
- **Examples and prompt template:** [skills/novel-worksheet-builder/references/usage-examples.md](skills/novel-worksheet-builder/references/usage-examples.md)

### study-coach

Coaches guided self-study of a book, course, or learning path using Markdown study notes. You attempt each question closed-book first. The agent then checks your answers, teaches only the gaps, and re-tests older units.

- **Use it for:** setting up the next chapter, week, or lesson; having your answers checked; being quizzed; reviewing earlier units; and seeing your progress.
- **Modes:** Set up, Assess, Teach, Review, and Progress. Teach comes after an attempt, or when you are stuck.
- **Scoring:** proposes a 1–5 comprehension score with the evidence behind it, using a rubric. You make the final call, and both scores are recorded if they differ.
- **Where it writes:** only inside study folders, and only after showing proposed changes and getting your approval. It never writes your answers or ticks your checkboxes.
- **Limits:** not for journaling, daily logs, or one-off questions unrelated to a study subject.
- **Examples, templates, and rubric:** [usage examples](skills/study-coach/references/usage-examples.md), [templates for a new subject](skills/study-coach/references/templates.md), [scoring rubric](skills/study-coach/references/scoring-rubric.md)

## Using a skill

Copy the skill's folder into your agent's skills directory. For Claude Code, a personal skill goes in `~/.claude/skills/<skill-name>/`. Then describe the task in plain words. The agent chooses a skill by matching your request to its `description`.

## Adding a skill

Give each skill its own folder under `skills/`:

- `SKILL.md` (required): YAML frontmatter with `name` and `description`, followed by the instructions. Write the description to say when to use the skill, including the words people are likely to use.
- `references/` (optional): longer material that `SKILL.md` links to, such as frameworks, checklists, or examples. Keep `SKILL.md` focused and move detail here.
- `assets/` (optional): icons or templates.

When you add a skill, also add a section for it under [Skills](#skills).

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
