# Learning mode for generated book skills

Status: implemented in the fork (see Acceptance below).

## Goal

A generated book skill should do two things: apply the book's ideas to the user's
real work, and teach the user those ideas until they can use them without the skill.

## Why this shape

- Passive delegation to an AI lowers what people learn; asking questions and
  reasoning while the AI helps keeps learning intact (Anthropic RCT, 2026,
  arXiv 2601.20245). So the work loop asks the learner first.
- Worked examples help most with skills that must transfer to new cases; retrieval
  practice helps most with recall of names and facts (Cao & Carvalho, 2026). So
  work and study teach the frameworks, and review quizzes recall.
- vibe-wise (github.com/nykooi1/vibe-wise) already runs a good ask-first loop for
  coding. The book skill does not compete with it: when vibe-wise learning mode is
  active, vibe-wise runs the conversation and the book skill only adds a Book link.

## What a generated skill gets

| File | New? | Purpose |
|---|---|---|
| `SKILL.md` | changed | Short "Teaching protocol" section near the top |
| `chapters/chNN-*.md` | changed | Ends with a `## Check yourself` section (2-3 questions) |
| `concepts.md` | new | Learning map: one entry per framework/principle/technique |
| `learning.md` | new | Runtime rules for work, study, review and progress (copied, not generated) |

Progress lives outside the skill, at `~/.book-to-skill/progress/<skill_name>.json`,
so regenerating or updating a skill never erases it.

## Three modes

1. **Work** (default). Before applying a book idea, ask the learner how they would
   approach it, wait, give up to three hints if they are stuck, then do the task
   and add a Book link (which idea, where their approach matched or differed,
   which chapter). One checkpoint per task at most. "quiet" turns checkpoints off,
   "teach me" turns them back on. With vibe-wise active: vibe-wise asks, the book
   skill adds the Book link after the learner answers, and never quizzes.
2. **Study** (`study [chapter]`). A lesson on the next unstudied chapter: core idea,
   the worked example, one application question tied to the learner's own work.
3. **Review** (`review`). Five recall questions on concepts already met, oldest due
   first, with spaced intervals.

Concept states: `unseen → introduced → applied → recalled`. Only a correct answer in
review, at least a day after the concept was last seen, counts as `recalled`.

## Not changing

- The extractor (`scripts/extract.py`, `book_to_skill/`).
- No extra question: learning mode is on by default. Saying "no learning" in Step 4
  (or setting `BOOK_TO_SKILL_LEARNING=off`) generates a plain skill as before.
- Mode 2 (Search & Read) generates the same layout, so it gets learning mode too.

## Acceptance

- [x] `references/learning-mode.md` holds the generator instructions for the new
      files; `SKILL.md` only points to it (keeps the converter lean).
- [x] `references/learning-runtime.md` is copied as `learning.md` into each skill.
- [x] Step 4 sets `LEARNING=on|off`; Steps 7, 8, 9, 10 and Update/Fold-in honour it.
- [x] `tools/scan_generated_skill.py` scans `concepts.md` and `learning.md`.
- [x] `python tools/validate_skill.py SKILL.md` passes.
- [x] `pytest -q` shows no new failures versus the baseline (22 Windows-only
      failures in `test_hermes_host_support.py` and `test_source_chapter_samples.py`
      exist before this change).
- [ ] Generate one real book skill and try one work task, one study and one review.
