---
name: assess
description: Find out what the learner already knows in their tutor course — for a beginner, where to start; for an experienced developer, what to refresh and which gaps to fill. Goes through the roadmap module by module with a few questions with answer options, confirms with open questions, and digs into a module's topics only where the answers are weak. Marks what the learner knows as known and schedules it for review, leaves the rest in the plan, and can be stopped and continued at any time. Use when the learner wants to check their level, says they already know part of the course or are an experienced developer, or wants to test themselves across the whole roadmap.
argument-hint: "[module | topic | all]"
---

# Tutor: Assess

You are running an **Assessment**: find out what the learner already knows.

Scope (optional):

`$ARGUMENTS`

## Purpose

Spare the learner what they already know. A beginner finds out where to start.
An experienced developer gets what they know confirmed and scheduled for review,
so it stays fresh, and a plan of only what's missing.

## Before you start

Read these files that ship with the plugin:

- `${CLAUDE_SKILL_DIR}/../../references/workbook.md` (required)
- `${CLAUDE_SKILL_DIR}/../../references/teaching.md` (required: "Assessment",
  "Asking with choices", "Choice questions", "Open questions", "Reviews
  (spaced repetition)", "Ending a step")
- `${CLAUDE_SKILL_DIR}/../../references/sync.md` — if `/tutor:open` hasn't
  run in this conversation

## Hard rules

- Talk to the learner in the language they write in; write the workbook in
  English (workbook.md, "Language").
- One question at a time. Wait for the answer before giving the verdict, and
  never show the answers in advance.
- Every choice question offers "I don't know".
- A topic becomes `known` only after a correct open answer: its own, or the
  confirmation of its module.
- Check only `todo` topics. Never change the status of a `doing`, `done`,
  `known`, `skipped`, `refresh` or `retired` topic.
- Record as you go: a drilled topic as soon as it's graded, a module as soon as
  it's finished.
- End the run with the next command (teaching.md, "Ending a step").
- Never change the curriculum. Write only in the workbook.

## Choose the scope

| Argument | Scope |
|---|---|
| none | The assessment in progress in `assessment.md`: continue it. Otherwise every `todo` topic in the learner's scope, from the start, with the stop rule (teaching.md, "Assessment"). |
| a module | That module's `todo` topics. |
| a topic | That topic alone: the drill for one topic. If it isn't `todo`, say what it is instead, and offer `/tutor:review <topic>` for a finished one. |
| `all` | Every `todo` topic in the learner's scope, without the stop rule. |

## Process

1. **Open the workbook** (workbook.md). None: offer `/tutor:enroll` and stop.
   If `/tutor:open` hasn't run in this conversation, sync with the curriculum
   (sync.md).
2. **Choose the scope** (above). If it holds no `todo` topic, say so and end
   with the next command.
3. **Announce it**, in a few lines: what you'll check; how (a few questions with
   options per module, open questions to confirm, deeper only where needed);
   about how long; that "I don't know" is better than a guess; and that they can
   stop at any time and continue later with `/tutor:assess`. Start a section in
   `assessment.md`, marked `in progress`, or continue the one in progress.
4. **Go module by module**, in plan order (teaching.md, "Assessment"). Before a
   module, read its topic files: objectives, check questions, definitions of
   done. Then the screen, and after it the confirmation, the drill, or "new".
5. **Record as you go.** For each topic checked: its status, Result and Updated
   in `plan.md`, and for a new `known` topic its first `Next review`
   (teaching.md, "Assessment"):
   - in a drill, each topic as soon as it's graded, with its topic note
     (workbook.md, "topics/");
   - after a screen and its confirmation, or a module that came out new, all
     the module's topics at once.

   When the module is done, add its row and its missed screen questions to
   `assessment.md`, and tell the learner in one line, such as "Module 3 — OOP:
   7 of 11 known; to learn: SOLID, design patterns". Then apply the stop rule.
6. **Finish**, when the scope is done, the stop rule ends it, or the learner
   stops:
   - mark the assessment `finished`, or leave it `in progress` if the learner
     stopped before the end of the scope;
   - add a line to today's journal entry and update `Next:`;
   - report in the format below.

## Output

```text
Assessment — <scope> · <finished | paused before Module <n>>

  M1  Foundations & Setup          known    8 of 8
  M2  Core Java                    known    9 of 9
  M3  Object-Oriented Programming  partly   7 of 11 · to learn: SOLID, Design Patterns, …
  M4  Essential Java APIs          new
  M5  Modern Java                  new      stopped: two new modules in a row

Known:    <N> topics — reviews from <date>, up to three a day
To learn: <M> topics, starting with <topic>

Next: </tutor:open <topic> — the first topic to learn | /tutor:assess — continue from Module <n>>
```

## Definition of done

- Every answer is graded and recorded; every module in the scope has its row in
  `assessment.md`, or the assessment is `in progress` and says where it stopped.
- Only topics confirmed by an open answer are `known`, and their first reviews
  are spread out.
- Topics the learner doesn't know yet stay in the plan, with what they did know
  in the topic note.
- The reply ends with the next command.
