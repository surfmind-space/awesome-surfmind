---
name: write-simply
description: Rewrites selected or provided text in ordinary words and simple sentences, so the ideas reach the reader without the prose getting in the way, following Paul Graham's essay "Write Simply". Use when the user says "write simply", "make this simpler", "plain English", "less jargon", "make it easier to read", "simplify the wording", or wants a draft readable by non-native speakers.
author: surfmind
metadata:
  icon: PencilLine
  tags:
    - writing
---

# Write Simply

Rewrite the selected or provided text so a reader takes in the ideas and barely notices the words that carried them. This follows Paul Graham's essay [Write Simply](https://paulgraham.com/simply.html): use ordinary words and simple sentences, because the less effort the prose costs, the more the reader has left for the ideas.

## How to rewrite

1. **Find the ideas first.** Work out what each sentence actually claims. Keep every idea, fact, name, number, link, and caveat.
2. **Use ordinary words.** Swap fancy or "intellectual" words for the common one (use, not utilize; help, not facilitate; show, not demonstrate). A hard topic is no excuse for hard words: many readers are not native speakers, and their grasp of ideas may be well ahead of their English.
3. **Use simple sentences.** One main point per sentence. Split long sentences, cut nested clauses, prefer active voice and concrete subjects.
4. **Cut.** Remove filler, hedges, throat-clearing, repetition, and phrases that exist to sound clever. Cutting is most of the work.
5. **Keep deliberate effects.** A long sentence or unusual word is fine when it is clearly on purpose, such as a technical term the reader needs or a rhythm the author chose. Never keep complexity by accident.
6. **Check for empty sentences.** Plain words expose sentences that say nothing. Delete them, or, if a sentence seemed to say something only because of its wording, flag it instead of inventing a meaning.

Preserve the author's meaning, stance, language, markdown, links, code, and line-break intent. Do not add new claims, examples, or conclusions. Keep necessary domain terms, but explain one in a few plain words if the audience likely won't know it.

## Output

Respond with the rewritten text. If you removed a sentence because it had no real content, or a point was unclear enough that you had to guess, add one short note after the text saying so. Otherwise add nothing.

## Example

**Before:**

> In order to facilitate the optimization of cross-functional synergies, it is imperative that stakeholders proactively leverage the aforementioned framework with a view to ensuring alignment going forward.

**After:**

> To help teams work together better, everyone should use this framework so we stay aligned.
