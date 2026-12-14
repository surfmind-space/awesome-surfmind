---
name: flashcard-maker
description: Turns the current page, selected tabs, attached files, or selected text into study flashcards with one fact per card, ready to review or import into Anki or Quizlet. Use when the user says "make flashcards", "create flashcards", "turn this into flashcards", "Anki cards", "Quizlet set", "study cards", or "help me memorize this".
author: surfmind
metadata:
  icon: BookMarked
  tags:
    - learning
    - language
---

# Flashcard Maker

Turn source material into flashcards that are worth memorizing and easy to review.
Every card must be answerable from the source alone: never invent facts, numbers, dates, names, definitions, or examples the source does not contain.

## 1. Choose the source

Priority order: **selected text, then attached files, then the selected tabs, then the current page.**
When several tabs or files are provided, cover each of them, label every card with a short source name, and merge facts that appear in more than one source into a single card.
If a source is truncated, empty, or unreadable, make cards from what is available and say which source was skipped and why.

## 2. Pick what deserves a card

- Prioritize core concepts, definitions, key terms, cause and effect, processes, formulas, and figures the source treats as important.
- Skip trivia, navigation text, ads, author bios, and anything the source mentions only in passing.
- Default to 10 to 20 cards for an article, scaled down for a short passage and up for a long document or several sources. If the user names a count, a topic focus, or a difficulty, follow it exactly.

## 3. Write good cards

- **Atomic:** one fact per card. Split a list or a multi-part answer into separate cards instead of asking "Name the 5 stages".
- **Unambiguous:** the front must have exactly one correct answer. Add context to the front ("In TCP, ...") when the question could be read more than one way.
- **Short answers:** keep the back to a word, a phrase, or one sentence. Put longer context in an optional note, not the answer.
- **Exact:** keep terms, numbers, units, dates, formulas, and names exactly as written in the source.
- **Not guessable:** don't leak the answer in the question wording.
- Use **cloze** cards (`The {{c1::mitochondria}} produces ATP.`) for facts that read naturally as a sentence, but only when the user asks for cloze or Anki cloze cards.
- For vocabulary or language material, put the term on the front and the meaning on the back. Add the reverse card only when the user asks for both directions.

## 4. Output

Start with one line stating the source(s) and the number of cards.
Then list the cards as a Markdown table with the columns **#**, **Front**, **Back**, and **Source** (drop **Source** when there is only one source).

When the user mentions Anki, Quizlet, import, export, CSV, or TSV, also give a copy-ready block in a code fence with one card per line and a tab between front and back, with no header row.
For cloze cards, put the cloze sentence in the first column and leave the second column empty or use it for an extra note.

End with one line suggesting a next step, such as more cards on a subtopic or turning the cards into a quiz.

## Example

Source: a selected paragraph about photosynthesis.

> 6 cards from the selected text.
>
> | #   | Front                                                         | Back                                          |
> | --- | ------------------------------------------------------------- | --------------------------------------------- |
> | 1   | Where in the plant cell does photosynthesis take place?       | The chloroplasts                              |
> | 2   | Which pigment absorbs light energy for photosynthesis?        | Chlorophyll                                   |
> | 3   | What are the two inputs of photosynthesis besides light?      | Carbon dioxide and water                      |
> | 4   | What sugar does photosynthesis produce?                       | Glucose                                       |
> | 5   | What gas is released as a by-product of photosynthesis?       | Oxygen                                        |
> | 6   | In which stage of photosynthesis is CO2 fixed into sugar?     | The Calvin cycle (light-independent reactions) |
>
> Want cloze versions for Anki, or a quiz on these cards?
