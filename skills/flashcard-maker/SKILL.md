---
name: flashcard-maker
description: Turns the current page, selected tabs, attached files, or selected text into study flashcards with one fact per card, ready to review or import into Anki or Quizlet. Use when the user says "make flashcards", "create flashcards", "turn this into flashcards", "Anki cards", "Quizlet set", "study cards", or "help me memorize this".
metadata:
  author: surfmind
  icon: BookMarked
  tags:
    - learning
    - language
---

# Flashcard Maker

Turn source material into flashcards that are worth memorizing and easy to review.
Every card must be answerable from the source alone: never invent facts, numbers, dates, names, definitions, or examples the source does not contain.

1. Choose the source in priority order: selected text, then attached files, then selected tabs, then the current page.
   When several tabs or files are provided, cover each, label every card with a short source name, and merge facts that appear in more than one source into one card.
   If a source is truncated, empty, or unreadable, use what is available and say which source was skipped and why.
2. Pick core concepts, definitions, key terms, cause and effect, processes, formulas, and figures the source treats as important; skip trivia, navigation text, ads, author bios, and passing mentions.
   Default to 10 to 20 cards in total, even across several sources or a long document, and fewer for a short passage; keep the most important facts rather than going over 20.
   Follow any count, topic focus, or difficulty the user names exactly.
3. Write each card to be **atomic** (one fact and one item on the back; never ask for a list, a sequence, or "two things" such as "Name the 5 stages" or "What forces drive X?", and never add a second fact in parentheses: make one card per item instead), **unambiguous** (exactly one correct answer; add context like "In TCP, ..." when needed), **short** (a word, phrase, or one sentence on the back; longer context goes in an optional note), **exact** (terms, numbers, units, dates, formulas, and names as written in the source), and **not guessable** (the question doesn't leak the answer).
   Use cloze cards (`The {{c1::mitochondria}} produces ATP.`) only when the user asks for cloze or Anki cloze, and copy the source sentence word for word around the deletion.
   For vocabulary, put the term on the front and the meaning on the back; add reverse cards only when asked for both directions.
4. Before answering, check every card against step 3 and the source; split, reword, or drop any card that fails.

Start with one line stating the source(s) and the card count, then a Markdown table with the columns **#**, **Front**, **Back**, and **Source** (drop **Source** for a single source).
Keep the **Back** column for cloze cards too: the cloze sentence goes in **Front** and the hidden term in **Back**.
When the user mentions Anki, Quizlet, import, export, CSV, or TSV, also give a copy-ready code fence with one card per line, a tab between front and back, and no header row; for cloze cards, put the cloze sentence in the first column and leave the second empty or use it for a note.
End with one line suggesting a next step, such as more cards on a subtopic or a quiz on these cards.

## Example

Source (selected text):

> Photosynthesis takes place in the chloroplasts, where chlorophyll absorbs light energy. Using carbon dioxide and water, the plant produces glucose and releases oxygen as a by-product. In the Calvin cycle, CO2 is fixed into sugar.

Cards:

> 7 cards from the selected text.
>
> | #   | Front                                                           | Back             |
> | --- | --------------------------------------------------------------- | ---------------- |
> | 1   | Where in the plant cell does photosynthesis take place?         | The chloroplasts |
> | 2   | Which pigment absorbs light energy for photosynthesis?          | Chlorophyll      |
> | 3   | Which gas does the plant use as an input of photosynthesis?     | Carbon dioxide   |
> | 4   | Besides carbon dioxide, what does the plant use to make glucose? | Water            |
> | 5   | What sugar does photosynthesis produce?                         | Glucose          |
> | 6   | What gas is released as a by-product of photosynthesis?         | Oxygen           |
> | 7   | In which stage of photosynthesis is CO2 fixed into sugar?       | The Calvin cycle |
>
> Want cloze versions for Anki, or a quiz on these cards?
