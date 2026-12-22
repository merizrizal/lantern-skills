---
name: novel-worksheet-builder
description: Create printable, multi-level children's worksheet packs based on a novel they've read, with activities across subjects, mixed languages, and an answer key.
---

# Novel Worksheet Builder

Build a printable worksheet pack (like a homeschool "book unit") from a novel that a child or class has finished reading. Every activity page is tied to the story and split into difficulty levels, so siblings or mixed-age groups can share the same pages.

For example prompts and how to read them (short requests, full requests, later variants, extra subjects, follow-up edits), see `references/usage-examples.md`.

## 1. Gather inputs

Ask only for what the user hasn't already given. Use the defaults when they don't say.

| Input | Notes | Default |
|---|---|---|
| Book title and author | Required | — |
| Readers' grades or ages | One level per reader or group, e.g. Level 1 = Grade 2, Level 2 = Grade 4 | Ask |
| Languages | Main language for instructions, plus a learning language mixed in (e.g. Indonesian + English) | User's language only |
| Page count | Total pages including the cover, certificate and answer key | About 10 |
| Variant number | If this isn't the first set, ask for (or look up) the activities used before so nothing repeats | 1 |
| Extra subjects | Anything beyond the default menu: religion or values, art, music, coding, local history or culture, sports, etc. | None |
| Paper and printing | A4 or Letter; colour or black-and-white | A4, colour that still reads in grayscale |
| Answer key | For the parent or teacher | Yes |

If someone uploads an example worksheet, take its tone, how much it mixes subjects, and its page density as a style reference. Never copy its text or images.

## 2. Research the book (before writing any question)

1. Search reliable sources (publisher pages, encyclopedias, reputable reviews or summaries) and write a private fact sheet: main characters and how they're related, settings, key events in order, the ending, the publication year, and real-world connections (for example, a real place that inspired the setting).
2. Only use facts you've confirmed. Editions, translations and adaptations can differ (names, details). If a detail isn't certain, leave it out or keep the question general.
3. Look up anything about the current world that a page will state, such as capitals, currencies or populations. Facts like these change.
4. Anything you make up for practice (a timetable, prices, a sample map) must be labelled on the page as practice material, not from the book.

## 3. Plan the pages

Make a page plan: page number → subject → activity → what each level does. Spread the pages across subjects. Pick activities from the bank below, plus pages for the user's extra subjects, each tied to the story. For variant 2 and later, choose activities that weren't used in earlier sets.

### Activity bank

- **Reading comprehension:** character cards; character web; "Who am I?" riddles; putting events in order; true or false; multiple choice; inference "why" questions; comparing two characters (Venn diagram); how characters felt at key moments; retelling with sequence words.
- **Language (main or learning language):** matching words to meanings; fill in the blanks from a word bank; word search; unscrambling words; a grammar point drawn from the story (e.g. past tense verbs); secret-code messages.
- **Maths:** shopping and money using story items; telling the time and working out durations; sharing equally and fractions; coordinates and compass directions on a story map; counting, patterns, measuring.
- **Science:** one safe, hands-on experiment linked to the plot, with a prediction-vs-result table and a safety note. Examples: sink or float, making a compass, weather, plants.
- **Geography and social studies:** a map of the setting with a grid and compass; comparing the book's country with the reader's own; where real places that inspired the story are.
- **Values and feelings:** courage, honesty, friendship, and "when have you felt like this character?"
- **Creative:** draw your own map or setting, a comic strip, a new ending, a book review or star rating.
- **Wrap-up:** a completion certificate, the answer key, tips for parents.

### Level rules

- Every activity page has a labelled section for each level, with badges in different colours (e.g. "LEVEL 1 · Grade 2"). A shared section can be marked for all levels.
- **Younger levels:** circling, matching, drawing, counting, one-word answers. Instructions can be read aloud to them. Give a translation next to each learning-language word.
- **Older levels:** full sentences, multi-step problems, inference, writing in the learning language, fewer hints.

### Mixing languages

Write instructions in the main language. Show learning-language words in one consistent style (e.g. coloured italic), with short translations where the younger level needs them. Keep learning-language sentences short and natural.

## 4. Copyright and trademarks (always)

- Don't quote passages from the book. Character names, the title and very short phrases needed for a question are fine.
- Don't reproduce or imitate the book's illustrations, cover art, film or TV stills, logos, series branding or the publisher's trade dress.
- Don't draw the characters as they look in official art. Use simple original drawings of objects and places, or leave empty boxes for the children to draw in.
- All questions, drawings and layouts are original. Name the title and author only to say which book the pack is based on, and never imply the pack is official or endorsed.
- Don't use photos of real people.
- Treat any uploaded example as style inspiration only.

## 5. Build

- **Format:** if a Design canvas artifact type is available, make one artboard per page at A4 portrait (794×1123 px) or Letter (816×1056). The user can export the whole set as one PDF. Otherwise build a PDF.
- **Page structure:** a header strip (pack name, variant, page number) → title → a subtitle in both languages → the level sections. Use cards, writing lines about 30 px apart, and answer boxes big enough for a child's handwriting.
- **Type:** body text at least 15 px (instructions 15–17 px); titles in a friendly rounded display font. Pick one colour scheme per variant so different sets are easy to tell apart. Use light backgrounds, no big dark areas, and make sure text has enough contrast for print.
- **Drawings:** simple inline SVG (maps, clocks, compasses, shapes). No emoji and no stock photos.
- **Fit:** every page must fit on one sheet. Work out heights before writing; if something overflows, cut words or spacing, not the text size.
- **Repeated elements:** for long sets, generate pages from a script with shared helpers (header, badges, writing lines) so the styling stays consistent.
- **Answer key:** cover every question that has a right answer. For open questions, write "answers will vary" plus an example. Add a few practical tips for the parent or teacher.

## 6. Check before delivering

1. Look at every page as it will print: text cut off, overlapping, too small or faint, awkward line breaks, empty gaps. Fix what you find and look again.
2. Check the answer key by solving every item again: redo the arithmetic, check each word-search word's position, check unscrambled words letter by letter, follow each map path cell by cell.
3. Confirm that every story fact matches your fact sheet, and every current-world fact matches what you looked up.

## 7. Deliver

In a short reply, give:
- the page list (one line each);
- the assumptions you made and anything the adult should double-check;
- how to print or export the set;
- the list of activities used, so a later variant can avoid repeating them.
