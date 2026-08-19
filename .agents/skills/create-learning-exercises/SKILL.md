---
name: create-learning-exercises
description: Create or update focused learning exercise sets with separate Markdown solutions, progressive scaffolding, corrective feedback, and optional runnable starter code and behavior-based tests. Use when Codex needs to turn reviewed lecture content into retrieval, tracing, explanation, guided-completion, application, debugging, or near-transfer practice; assess a learner without exposing answers; or prepare verified coding exercises. Keep answers and hints out of the exercise file, match every task to taught objectives, and stop before expanding a transfer task into a real-world project.
---

# Create Learning Exercises

## Purpose

Turn taught material into deliberate practice that reveals understanding, provides staged help, and supports corrective feedback. Produce reusable artifacts rather than an improvised quiz in chat.

Use `assets/exercise-set-template.md` for learner-facing tasks and `assets/solutions-template.md` for hints, criteria, and solutions. Keep these as separate files.

## Establish the Exercise Contract

Reuse the learner profile, reviewed lecture notes, demonstrated mistakes, environment, and constraints supplied by `teaching` or `create-lecture-notes`. Confirm:

- the lecture or concepts being practised
- the observable learning outcomes
- the learner's current level
- the desired practice emphasis
- the language, platform, framework, and version
- the output location
- whether runnable starter code and automated tests are appropriate

Do not ask again for known information. Ask one question and pause only when a missing answer would materially change the exercise design or runtime setup.

Match the learner's language. Preserve standard English technical terms where they are normally used.

Read the relevant reviewed lecture before designing exercises. Do not test knowledge that the note has not taught unless the task is explicitly diagnostic and labelled as such. If the requested practice depends on missing instruction, route back to `create-lecture-notes`.

## Define Coverage Before Writing Questions

Map every exercise to one or more stated learning outcomes. Prefer one exercise set per lecture or per tightly integrated group of reviewed concepts.

Create five to eight exercises by default. Reduce the count for a narrow concept and increase it only when the learner requests a larger set. Select exercise types deliberately; do not fill a quota mechanically.

Use this progression where it fits:

1. **Recall**: Retrieve a definition, role, invariant, or core sequence.
2. **Trace / Explain**: Predict output or follow a request, state, or execution flow and explain why.
3. **Guided Completion**: Complete a partially worked example with only the necessary gaps.
4. **Independent Application / Debugging**: Implement, modify, diagnose, or repair a bounded problem without step-by-step prompting.
5. **Transfer Challenge**: Apply the concept to a slightly different context; include at most one by default.

Move from recognition to generation and from near examples to bounded transfer. Fade support as difficulty rises. Do not make early tasks trivial restatements or late tasks depend on untaught technology.

## Write the Exercise File

Create `{number}-{topic}-exercises.md` from `assets/exercise-set-template.md`. Include:

- source lecture links and covered outcomes
- required environment and provided files
- a short coverage map
- exercise type and learner-relative difficulty
- a precise prompt and constraints
- expected submission or observable result
- any permitted commands, inputs, or data
- a pointer to the separate solutions file without exposing its contents

Do not include hints, criteria that reveal the implementation, answers, or solution code in the exercise file. Do not make success depend on guessing unstated requirements.

## Write the Solutions File

Create the matching `{number}-{topic}-solutions.md` from `assets/solutions-template.md`. For each exercise include:

1. acceptance criteria or essential answer features
2. Hint 1 that points toward a useful principle
3. Hint 2 that narrows the remaining gap without giving the final response immediately
4. a complete reference answer or implementation
5. an explanation of why it works
6. common errors and the misconception each error suggests
7. alternative valid answers when the task allows them

Use separate collapsed `<details>` blocks for each hint and the full solution so the learner can reveal help progressively. Do not pretend one implementation is uniquely correct when the observable behavior permits alternatives.

## Create Coding Artifacts Only When Useful

For conceptual, tracing, and small explanation tasks, the two Markdown files are sufficient.

For coding tasks, use this structure when starter code or automated checks materially improve practice:

```text
{number}-{topic}/
├── {number}-{topic}-exercises.md
├── {number}-{topic}-solutions.md
├── starter/
└── tests/
```

Make `starter/` the smallest runnable environment that exposes the intended gap. Include only necessary setup and TODO markers. Do not leak the solution through names, comments, fixtures, snapshots, or test descriptions.

Make tests assess observable behavior and the stated contract rather than one internal implementation. Include edge cases only when the learner has enough information to reason about them.

Keep learner-facing deliverables limited to the documented exercise structure. Do not leave reference implementations, compiled classes, dependency caches, verification logs, or temporary build directories inside the delivered exercise folder. Put any verification-only copy or build output in a separately identified temporary location.

Do not modify the learner's existing project unless explicitly requested. If using an existing codebase, inspect its instructions, package manager, versions, test conventions, and current changes before editing.

## Verify Coding Exercises

Before claiming a coding exercise is runnable:

1. install or restore dependencies only with appropriate authorization
2. run the documented setup command
3. run the starter baseline and record the expected state
4. run the exercise tests against the starter and confirm that intended failures are informative
5. test a reference implementation in an isolated or temporary copy
6. confirm the reference implementation passes all intended checks
7. record exact commands, versions, and verification results in the solutions file

Use the smallest verification setup that proves the stated contract. Prefer one shared behavior-based harness for a tightly integrated exercise set; do not create a separate test fixture for every coding task. A temporary reference copy may be assembled from the solutions when needed, but it is verification infrastructure rather than a learner artifact.

Keep verification bounded. After two unsuccessful repair attempts caused by the exercise artifacts or harness, stop expanding the setup, preserve the useful error evidence, and either simplify the exercise or label the remaining check unverified. Do not add frameworks, build systems, fixtures, or helper layers merely to make verification more elaborate.

After verification, remove only the temporary files and build outputs created for that verification pass, after resolving their exact paths. Never remove learner work or pre-existing project files. If cleanup is unavailable, report the leftover path explicitly and do not present it as part of the deliverable.

Do not treat an intentional failing starter test as a broken artifact. Distinguish expected exercise failures from setup or test-suite failures.

If verification is unavailable, label the artifact unverified and explain the exact missing check. Never claim it passed.

Do not require external paid services, secrets, production systems, or destructive operations for a learning exercise.

## Keep the Transfer Task Bounded

A transfer challenge may combine already taught concepts but must remain solvable within a short exercise session. Limit new files, actors, requirements, and infrastructure.

If the task requires product requirements, multiple milestones, broad architecture choices, deployment, or sustained implementation, route it to `create-real-world-project` instead.

## Handoff

After creating an exercise set, report:

- the learner-facing and solution file paths
- covered learning outcomes and exercise types
- any starter and test directories
- verification commands and results
- any verification-only leftovers that could not be cleaned up
- assumptions or unverified elements
- whether performance evidence suggests review, more practice, or readiness for a project

Pause for review or learner submission. Do not generate the next exercise set or a project automatically.

## Quality Check

Before returning, confirm:

- every task maps to taught material and a stated outcome
- difficulty and scaffolding progress deliberately
- the exercise file contains no answer leakage
- hints are meaningfully staged rather than restating the answer
- complete solutions explain reasoning and accept valid alternatives
- the set fits the learner rather than a generic audience
- coding setup, baseline, tests, and reference behavior were verified or clearly marked unverified
- tests judge behavior rather than arbitrary implementation details
- the delivered exercise folder contains no verification-only reference source, compiled output, cache, or temporary build files
- the transfer task remains an exercise rather than a disguised project
