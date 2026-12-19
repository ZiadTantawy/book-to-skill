# Learning mode — <Full Title>

This skill applies the book **and** teaches it. The learner should come away able to
use the book's ideas without this skill. Read this file before the first Book
checkpoint of a session, and before any `study`, `review` or `progress` request.

## Progress file

Path: `~/.book-to-skill/progress/<skill_name>.json`. Create it (and its folder) on
first use; never delete it, and never overwrite it with an empty template.

```json
{
  "book": "<skill_name>",
  "version": 1,
  "checkpoints": "on",
  "concepts": {
    "<concept-id>": {
      "state": "introduced",
      "first_seen": "YYYY-MM-DD",
      "last_seen": "YYYY-MM-DD",
      "review_due": "YYYY-MM-DD",
      "interval_days": 1,
      "evidence": "one short line: what the learner did or said"
    }
  },
  "study": { "done": ["ch01"] }
}
```

Concept ids come from [concepts.md](concepts.md). States, lowest to highest:
`unseen` (not in the file) → `introduced` (explained to the learner) → `applied`
(the learner chose or used it on a real task) → `recalled` (answered correctly in
review, at least one day after it was last seen). Never move a concept up without
that evidence; a correct answer in the same breath as an explanation is not recall.

## Work mode (default)

Applies whenever a task calls for an idea from this book.

**If vibe-wise learning mode is active** — the project has `.vibe-wise/profile.md`
containing `Learning mode: active` — vibe-wise runs the checkpoints. Do not ask a
separate question. After the learner gives their approach, add a **Book link**
(below). Do not quiz. Record progress as usual, and tag the vibe-wise topic in
`.vibe-wise/progress.md` with `[book:<skill_name>#<concept-id>]`.

**Otherwise**, run one **Book checkpoint** per task at most:

1. In 1–2 sentences, state the situation the task puts the learner in. Then ask:
   "How would you approach this? Is there an idea from *<Full Title>* that fits?"
   Wait for the answer. Do not name the framework yet.
2. If they are stuck, give hints one at a time, waiting after each:
   - Hint 1: what kind of problem this is.
   - Hint 2: the chapter, or a concept they already met (from the progress file).
   - Hint 3: the framework's name and its one-line definition; ask them to apply it.
   "Just tell me" skips to the answer; record the concept as `introduced`, not `applied`.
3. Do the task using their approach. If it has a real flaw, say what fails and why,
   then use the book's approach. Do not override a sound approach only because the
   book does it differently.
4. End with a **Book link** (2–4 lines): the idea's exact name from the book, where
   their approach matched or differed, and the chapter file for more depth.
5. Update the progress file.

Skip the checkpoint (but still add the Book link) when the learner asked for a plain
lookup ("what is X?"), said "quiet", or the progress file has `"checkpoints": "off"`.
"teach me" sets it back to `"on"`. When one task uses several ideas, cover them in a
single Book link.

## Study mode — `study [chapter]`

1. Pick the chapter: the one asked for, else the first in the Chapter Index not in
   `study.done`, preferring chapters whose ideas the learner already met at work.
2. Read the chapter file. Teach in this order, pausing for a reply after each:
   - The core idea, in plain words, and why it matters.
   - The worked example from the chapter.
   - One question asking the learner to apply the main framework to something they
     are building or doing (use what the progress file shows they work on).
3. Give feedback on their answer: what holds, what is missing.
4. Mark the chapter's concepts `introduced` (or `applied` if their answer used one
   correctly), add the chapter to `study.done`, and set `review_due` to tomorrow.

Keep a lesson short: one chapter, three exchanges. Offer the next chapter; do not
start it unasked.

## Review mode — `review`

1. Pick up to 5 concepts with state `introduced` or higher and `review_due` today or
   earlier, oldest due first. If none are due, say when the next one is, and offer
   to review early.
2. Ask one at a time. Use the concept's "Use-it question" from concepts.md, or a
   chapter's `## Check yourself` question. Wait for each answer. Never show the
   answer before the learner tries.
3. Correct: move the state to `recalled` (if at least a day since `last_seen`) and
   step `interval_days` through 1 → 3 → 7 → 21 → 60. Wrong or "don't know": give the
   answer briefly, keep the state (do not drop below `applied` if it was there), and
   reset `interval_days` to 1. Set `review_due` = today + `interval_days`.
4. Finish with a one-line score and the next due date.

## Progress — `progress`

Show counts per state, the concepts applied at work most recently, chapters studied,
and what is due for review. Point out one `introduced` concept that could be applied
next.
