---
name: holy-grail-of-writing
description: Rules for paragraphs that read well and do not sound AI-written. Use when writing or rewriting prose someone will read, such as lessons, docs, explanations, READMEs and UI copy, or when asked to "make this readable", "make it sound human" or "remove the AI stuff".
---

# The holy grail of writing

A reader should get the point on the first read, without rereading a sentence. Every rule here serves that. These rules come from rewriting a whole course and from comparing the same paragraph written by two models side by side.

## The paragraph that won

The question was: "Explain what an Effect is to a TypeScript developer who has never used it." This answer was easier to read than a denser one that covered more ground:

> An Effect is a value that describes some work, such as reading a file or calling an API, without doing it yet. A Promise starts running the moment you create it, but an Effect only runs when you hand it to a runtime, so you can build it, pass it around, retry it or add a timeout before anything happens. [...] With async/await, a function that throws gives you `Promise<User>` and no hint of what can go wrong. The same function as an Effect might be `Effect<User, UserNotFound | DbDown, Database>`, and the compiler makes you handle each error and provide the database before the code runs. You pay for this with a new way of writing code and a lot of new names to learn. In return, the failures and dependencies that async/await hides become part of the type, where you and your tests can see them.

It worked for five reasons, and these are the rules:

1. **The first sentence answers the question.** It says what the thing is in plain words, before any comparison or context.
2. **A concrete example carries the idea.** The two type signatures side by side said more than any description of "tracking errors in the type" could.
3. **One idea per sentence.** Each sentence adds one fact. Long sentences joined with "while", "whereas" or "by doing X, Y lets you Z" make the reader hold too much at once.
4. **Every term suits the reader.** A newcomer gets "the services it needs", not "structured concurrency" or "at the edge of your application". Define a term the first time, in a few words, or don't use it.
5. **It states the cost.** Saying what you give up makes the benefit believable.

## Patterns to remove

These make text sound machine-written. Remove them on sight.

- **Contrast framing.** "It's not X, it's Y", "X, not Y.", "not just X but Y", "Unlike X, Y…" as an opener. Say the positive thing.
  - Before: "You will not copy Hub. You will grow minihub one step at a time."
  - After: "You grow minihub one small tested step at a time."
- **Slogans and fragments for rhythm.** "Same tests, better shape." "No magic." "That's it." "A recipe, not a result."
- **A rhetorical question answered in the next sentence.** Make the statement instead.
- **Filler and hype.** "simply", "just", "really", "clearly", "on purpose", "the key idea", "here's the thing", "in other words", "powerful", "elegant", "seamless", "beats".
- **Fancy verbs.** "leverage", "encode", "enlist", "harness", "empower", "conceal". Use "use", "show", "make", "hide".
- **Triplets for rhythm.** Lists of three that exist for the beat, not because there are three things.
- **Dramatic punctuation.** Em dashes, and colons or semicolons used for a reveal. Split into two plain sentences.
- **Saying it twice.** Restating, recapping, or ending with a summary of the paragraph.
- **Moralising asides.** "Struggling a little is how ideas move into your head." Cut it.

Before: "There is no AI in the app on purpose. Struggling a little is how the ideas move into your head. When you are really stuck, go down this ladder one rung at a time:"
After: "The app has no AI helper. When you are stuck, try these in order:"

## Sentences

- Aim for 25 words or fewer. Over 35, split it.
- Keep the small words ("that", "the", "of") that make a sentence parse on first read. Cutting them makes text shorter on the page and slower to read.
- Use the active voice and name who does what: "the course writes these files", not "these files are written".
- Talk to the reader as "you".
- Use sentence case. No exclamation marks, no emojis.

## Paragraphs and pieces

- Put the point first, then the details, and only the details the reader needs.
- Give an example before the rule. Show the code, the value or the input, then name the idea.
- Write short paragraphs of one to three sentences for explanations. A single answer paragraph can run longer if every sentence adds a fact.
- Use bullets only for three or more parallel items. A bulleted wall is still a wall.
- Stop when the point is made. Don't end with a list of offers or a recap.

## Rewriting someone else's text

- Keep every fact, number and link. Add none.
- Change only the prose. Leave code, ids and data alone.
- A rewrite should come out shorter or the same length, never longer. If it grew, you added filler.
- Don't swap plain words for fancier ones. That was the main failure when a model rewrote the winning paragraph "in its own style": it added "simply", em dashes, an "Unlike a Promise…" opener and verbs like "enlisting the compiler", and the result was harder to read.

## Before you send

- Does the first sentence answer the question?
- Is there one concrete example?
- Would the reader know every term?
- Does any sentence run past 35 words?
- Search for these: `not `, `—`, `simply`, `just`, `really`, `?` followed by an answer, a closing recap.
- Can you delete a sentence without losing a fact? Delete it.
