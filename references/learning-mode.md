# Learning mode — generator instructions

Read this file only when `LEARNING=on` (Step 4), at Steps 7, 8 and 9, and during
Update/Fold-in. It adds what a generated skill needs to teach the user, not only to
apply the book. Runtime behaviour lives in `references/learning-runtime.md`, which is
copied into the skill unchanged apart from two placeholders.

## Step 7 addition — `## Check yourself` in every chapter file

Append this section as the last section of each chapter file:

```markdown
## Check yourself
1. <Recall: name or define one framework from this chapter>
2. <Apply: a short scenario where the learner must pick or use a framework>
3. <Optional, contrast: when would you NOT use it, or how it differs from a related idea>
```

Rules: questions only, no answers (the chapter body holds them). Each question must be
answerable from this chapter file alone. Scenarios are short and concrete; prefer the
kind of situation the book's readers face at work. Budget: about 100 tokens, outside
the Step 7 per-chapter budget.

## Step 8 addition — `concepts.md`

Create `$SKILLS_HOME/<skill_name>/concepts.md`: the learning map. One entry per named
framework, principle, technique or key concept a learner should be able to use. Take
them from the chapter files' "Frameworks Introduced", "Mental Models" and
"Key Concepts"; do not invent concepts the chapters do not contain.

```markdown
# Concepts — <Full Title>

Ids are stable: never rename an id once generated (progress files refer to them).

## <concept-id>
- **Name**: <exact name as the author uses it>
- **Kind**: framework | principle | technique | concept
- **Chapter**: ch<NN>
- **Builds on**: <concept-id>, <concept-id> (or "none")
- **In one line**: <what it is and when to use it>
- **Use-it question**: <a short real-world scenario that needs this idea; no answer>
```

- `<concept-id>`: lowercase, hyphens, unique, derived from the name
  (e.g. `leader-based-replication`).
- Order entries by chapter, then by order of appearance.
- 20–60 entries; prefer the ideas a practitioner would actually apply. Max ~3,500
  tokens (the file is loaded on demand).
- "Builds on" lists only concepts in this file; it is what lets study mode teach in a
  sensible order.

## Step 8 addition — `learning.md`

Copy `references/learning-runtime.md` (next to this file in the converter) to
`$SKILLS_HOME/<skill_name>/learning.md`, replacing every `<skill_name>` with the skill
slug and every `<Full Title>` with the book title. Make no other edits.

## Step 9 addition — teaching section in the generated SKILL.md

1. Extend the frontmatter description by appending:
   ` Also teaches the book: asks before applying its ideas, plus study, review and progress.`
2. Insert this block directly after the `**Author**:` line, before `## How to Use This Skill`
   (it must sit near the top so compaction keeps it):

```markdown
## Teaching protocol

This skill teaches as well as applies. Before the first Book checkpoint of a session,
and for `study`, `review` or `progress`, read [learning.md](learning.md) and follow it.

- **Work**: before applying an idea from this book, ask the learner how they would
  approach it and wait; hint before telling; then do the task and add a Book link
  (idea name, match or difference, chapter). One checkpoint per task. If
  `.vibe-wise/profile.md` says `Learning mode: active`, let vibe-wise ask and only add
  the Book link.
- **`study [chapter]`**: a short lesson on the next chapter.
- **`review`**: up to 5 spaced recall questions on ideas already met.
- **`progress`**: what has been learned so far.
- "quiet" pauses checkpoints; "teach me" resumes them.

Progress: `~/.book-to-skill/progress/<skill_name>.json`.
```

3. Add to `## Supporting Files`:
   - `- [concepts.md](concepts.md) — learning map: every idea with a question to practise it`
   - `- [learning.md](learning.md) — teaching rules for work, study and review`

## Step 10 addition — report lines

Add to the "Files generated" list:
```
  concepts.md      — learning map              (~X tokens)
  learning.md      — teaching rules            (copied)
```
And to "Usage":
```
  Ask <skill_name> to study                → lesson on the next chapter
  Ask <skill_name> to review               → spaced recall questions
  Ask <skill_name> for progress            → what you have learned so far
  Progress is kept in ~/.book-to-skill/progress/<skill_name>.json
```

## Update / Fold-in

- Existing skill without `concepts.md` (generated before learning mode): treat as
  `LEARNING=on` unless the user said "no learning"; create `concepts.md`,
  `learning.md`, the teaching section and the Check yourself sections for all chapters.
- Existing `concepts.md`: keep every existing id and entry; append entries for new
  concepts; update a "Chapter" line only to add chapters. Never rename or delete ids.
- Re-copy `learning.md` from `references/learning-runtime.md` (it may have improved).
- Never touch `~/.book-to-skill/progress/`.
