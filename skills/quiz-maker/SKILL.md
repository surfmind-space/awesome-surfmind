---
name: quiz-maker
description: Creates quizzes and practice questions from the current page, selected tabs, attached files, or selected text, with multiple choice, true or false, and short answer questions plus an answer key that explains each answer, as an interactive quiz app that checks each answer and keeps score, or as text. Use when the user says "make a quiz", "quiz me", "test my understanding", "practice questions", "exam questions", "comprehension questions", or "create a test from this".
author: surfmind
metadata:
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

Make an interactive quiz app when the `create_artifact` tool is available, unless the user asks for text, a printable or copyable quiz, or to be quizzed in the chat.

1. Read the template with `get_skill_file` (`file_path`: `assets/quiz.html`).
2. Replace only the JSON inside `<script id="quiz" type="application/json">` and keep every other byte of the template unchanged.
   The JSON is `{"title": "<topic>", "source": "<source name(s)>", "questions": [...]}`, with each question in one of these shapes:
   - Multiple choice: `{"type": "mc", "prompt": "...", "options": ["...", "...", "...", "..."], "answer": <index 0 to 3>, "explanation": "..."}`.
   - True or false: `{"type": "tf", "prompt": "<the statement, without a True or false prefix>", "answer": true or false, "explanation": "..."}`.
   - Short answer: `{"type": "short", "prompt": "...", "answer": "<model answer>", "keyPoints": ["...", "..."], "explanation": "..."}`.
   Add `"source": "<short source name>"` to each question only when there are several sources.
   The JSON must be valid, and any `</` inside a string must be written as `<\/`.
3. Call `create_artifact` with `kind` `html`, a `title` like "French Revolution quiz", a matching kebab-case `filename` such as `french-revolution-quiz.html`, and the filled template as `content`.
   To change questions in a quiz already in the chat, pass its `artifact_id` with the full new content.
4. Reply in chat with one line stating the source(s), the number of questions, and the mix of types; don't repeat the questions or answers.

The app asks one question at a time, shows whether each answer is right with its explanation, lets the user mark their own short answers against the key points, keeps score, offers a retry of the missed questions, and has a printable answer key.

Give the text output below instead when the user asks for text, when `create_artifact` or `get_skill_file` is not offered (artifacts are off, or the user is out of credits), or when either call fails.

**Text output:** the very first line is one line stating the source(s), the number of questions, and the mix of types; put no title or heading before it.
Then give the **Questions**, numbered, with options for multiple choice, and with no answers marked.
Then give the **Answer key** in a separate section after all the questions: for every question, including short answer, the correct answer and a one-sentence explanation grounded in the source.
For short answer, add the expected key points after that sentence.

**Quiz in the chat:** if the user asks to be quizzed in the chat or one question at a time, or says "quiz me" when `create_artifact` is not available, ask a single question, wait for their answer, tell them whether it is right with a short explanation, then ask the next.
Finish with their score and the topics to review.

## Example

Source: the current page, an article about the French Revolution.

Text output:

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
