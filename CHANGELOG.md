# Changelog

All notable changes to the plugins in this repository are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
the versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html):

- **Major:** a change that breaks a habit — a skill renamed or removed, a
  workbook format that older workbooks don't fit.
- **Minor:** a new skill or a new capability.
- **Patch:** wording, examples, fixes.

To see which version you have installed, run `claude plugin list`.

## [Unreleased]

### Added

- `assess` — finds what the learner already knows: for a beginner, where to
  start; for an experienced developer, what to refresh and which gaps to fill.
  It goes through the roadmap module by module: three questions with answer
  options (each with "I don't know"), two open questions to confirm a module,
  and topic by topic only where the answers are weak; it stops after two new
  modules in a row unless the learner is experienced or asks to go on. What the
  learner knows becomes `known`, with first reviews spread out at up to three
  topics a day; the rest stays in the plan, and topics found missing behind the
  learner become gaps the tutor leads them through. It can be stopped and
  continued; results go to a new `assessment.md` in the workbook.

### Changed

- `enroll` no longer runs its own placement check: when the learner knows part
  of the course, it leads them on to `/tutor:assess` once the workbook exists.
- `review`: a topic an assessment's module screen marked `known` that fails
  its first review goes back to the plan, so the tutor teaches it.
- `teach` no longer asks what to learn or how. It takes the current topic,
  explains it right away, and lists what to read or watch to understand it
  better: the roadmap's own sources first, then one or two checked articles or
  videos from the web. When the learner is back, it checks each concept with a
  question and leads on to the practice.
- Every step ends with the command for the next one (`Next: /tutor:…`), in
  `enroll`, `open`, `teach`, `practice` (also after giving the task), `quiz`,
  `review` and `progress`.
- The list of materials holds only links the tutor opened and checked, and the
  tutor no longer describes its search.

## [1.0.0] - 2026-10-22

First release.

### Added

- `tutor` plugin:
  - `enroll` — picks the roadmap and a workbook folder outside it (in a dialog
    or from the arguments), gets to know the learner, optionally checks what
    they already know, and creates the workbook with the plan. The workbook's
    settings give access to the roadmap and block edits to it.
  - `open` — syncs with the roadmap and shows the current (or a named) topic or
    module: what it's about, its concepts, the practice, the plan.
  - `teach` — teaches a topic or concept: explains briefly, or offers resources
    from the roadmap and the web, then checks each concept with a question.
  - `practice` — gives the topic's task, helps with hints instead of answers,
    and reviews the learner's work.
  - `quiz` — a round with answer options or a round of open questions on a
    topic, or a module checkpoint; an open round finishes a topic.
  - `review` — brings finished topics back by a spaced-repetition schedule, or
    on request: questions first, mixed across topics, then a recap of what was
    missed; a recap first when the learner just wants a reminder.
  - `progress` — an overview of the course: topics by module, gaps, refreshes,
    reviews due, weak spots.
  - The tutor talks in the language the learner writes in; the workbook is
    always kept in English.

[Unreleased]: https://github.com/vnovakovskyi/claude-learn-skills/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/vnovakovskyi/claude-learn-skills/releases/tag/v1.0.0
