---
name: quiz-maker
description: Creates quizzes and practice questions from the current page, selected tabs, attached files, or selected text, with multiple choice, true or false, and short answer questions plus an answer key that explains each answer. Use when the user says "make a quiz", "quiz me", "test my understanding", "practice questions", "exam questions", "comprehension questions", or "create a test from this".
metadata:
  author: surfmind
  icon: MessageCircleQuestion
  tags:
    - learning
---

# Quiz Maker

Write questions that check real understanding of the source, not just recall of its wording.
Every question and answer must be supported by the source: never invent facts, numbers, dates, names, or claims the source does not contain.

## 1. Choose the source

Priority order: **selected text, then attached files, then the selected tabs, then the current page.**
When several tabs or files are provided, draw questions from each in proportion to its content, and tag each question with a short source name.
If a source is truncated, empty, or unreadable, quiz on what is available and say which source was skipped and why.

## 2. Plan the quiz

- Follow the user's count, question types, difficulty, and topic focus exactly when given.
- Otherwise default to **10 questions**: about 6 multiple choice, 2 true or false, and 2 short answer.
  For a short passage of a few paragraphs, write 3 to 8 questions instead.
- Mix difficulty: roughly a third recall (what, who, when), a third understanding (why, how, compare), and a third application.
  An application question describes a new situation that is not in the source and asks which source idea applies or what would happen; a 10 question quiz has at least 3.
- Cover the main ideas across the whole source, not just the opening paragraphs.
  Skip trivia, navigation text, and ads.

## 3. Write good questions

- Each question tests one idea and has exactly one defensible correct answer according to the source.
  Never join two asks in one question, such as "what does X mean and what should you do?": split them.
- **Multiple choice:** four options labeled A to D.
  Distractors must be plausible, similar in length and style to the correct answer, and clearly wrong per the source; build them from terms, names, places, and figures that appear in the source, not from outside facts.
  Never use "all of the above" or "none of the above".
  Spread the correct letter across A to D.
- **True or false:** state one clear claim.
  Build each false statement from a true sentence in the source by changing one detail (a number, name, term, or direction), never as a wholly wrong claim, and include both true and false items.
- **Short answer:** ask for a word, a phrase, or one or two sentences, and list the key points a correct answer must contain.
- Keep exact terms, numbers, units, and names from the source.
  Don't leak the answer in the question or in other questions.

## 4. Output

The very first line is one line stating the source(s), the number of questions, and the mix of types; put no title or heading before it.
Then give the **Questions**, numbered, with options for multiple choice, and with no answers marked.
Then give the **Answer key** in a separate section after all the questions: for every question, including short answer, the correct answer and a one-sentence explanation grounded in the source.
For short answer, add the expected key points after that sentence.

**Interactive mode:** if the user says "quiz me" or asks to be tested one question at a time, ask a single question, wait for their answer, tell them whether it is right with a short explanation, then ask the next.
Finish with their score and the topics to review.

## Example

Source: the current page, an article about the French Revolution.

> 3 questions from the current page: 2 multiple choice, 1 true or false.
>
> **Questions**
>
> 1. What event in July 1789 is commonly seen as the start of the French Revolution?
>    A. The execution of Louis XVI
>    B. The storming of the Bastille
>    C. The Reign of Terror
>    D. The coronation of Napoleon
> 2. Why did Louis XVI call the Estates-General in 1789?
>    A. To declare war on Austria
>    B. To approve a new constitution
>    C. To address the crown's financial crisis
>    D. To abolish the monarchy
> 3. True or false: the Declaration of the Rights of Man and of the Citizen was adopted in 1795.
>
> **Answer key**
>
> 1. **B.** The article describes the storming of the Bastille on 14 July 1789 as the revolution's starting point.
> 2. **C.** The article says the king summoned the Estates-General to raise money for a nearly bankrupt state.
> 3. **False.** The article dates the Declaration to August 1789.
