---
name: prepare-learning-materials
description: Find, verify, evaluate, and sequence free learning materials for a learner's current level and goal, especially for computer science and software topics. Use when Codex needs to research trustworthy sources, identify prerequisites, build a focused reading or viewing order, refresh outdated resource lists, or prepare a source brief for later lecture notes, exercises, or projects. Recommend only materials that can be accessed without payment, and do not download or copy full resources.
---

# Prepare Learning Materials

## Purpose

Produce a small, verified set of free materials that gives a later teaching stage a reliable foundation. Curate a route through the sources rather than returning a search-results dump.

Do not write the lecture, exercises, or project in this stage.

## Confirm the Research Target

Reuse any learner profile and objective supplied by `teaching`. Extract:

- topic and immediate learning outcome
- prior knowledge and prerequisite gaps
- conceptual, practical, or mixed emphasis
- desired depth and time budget
- relevant language, platform, version, or codebase constraints

Do not ask again for known information. If a missing detail would substantially change the source selection, ask one question and pause. Do not replace a material routing decision with an assumption merely to finish the brief. Otherwise, state the smallest reasonable assumption and continue.

Treat the intended use of a broad framework, platform, or protocol as material when it leads to different learning paths. For example, before researching "Java Spring," distinguish REST API development from a broad Spring ecosystem overview; before researching OAuth2, distinguish conceptual understanding from login or API protection. Ask only that one routing question, then stop until answered.

## Search Deliberately

Browse the web because source availability, access, versions, and URLs can change. Build queries around the learning objective and search the strongest source class available:

1. Official documentation, standards, specifications, RFCs, and primary research.
2. Maintainer-authored guides, repositories, examples, and version documentation.
3. Free university material, open textbooks, and established educational organizations.
4. High-quality community explanations only when they fill a clear beginner, visualization, or worked-example gap.

For technical questions, use primary sources for factual and version-specific claims. Use secondary teaching resources to improve accessibility, not to override authoritative sources.

Search beyond the first result page or a single publisher when needed, but stop once the selected set covers the objective without meaningful duplication.

## Verify Every Selected Resource

Open each candidate; never recommend it from a search snippet alone. Check:

- the link resolves to the claimed resource
- the relevant material is actually available without payment
- the author or publisher has credible subject expertise
- the material covers the promised topic and learner level
- version-sensitive instructions are current or clearly labelled historical
- important claims agree with authoritative sources
- the resource adds a distinct role to the learning sequence

Record the verification date. If a source requires a free account, state that beside it. Exclude:

- paid books, courses, articles, or videos
- free trials that later require payment
- previews, excerpts, or abstracts when the needed content is paywalled
- pirated or unauthorized copies
- unverifiable, broken, deceptive, or heavily outdated material
- affiliate-driven lists with no independent evaluation

"Free" means the learner can access the recommended content without paying. Do not imply that free access grants permission to copy or redistribute it.

## Match Materials to the Learner

Separate prerequisite knowledge from topics that the selected journey is meant to teach. A prerequisite is something the first selected material assumes but does not teach sufficiently. Do not label the target concept or the first topic in the planned sequence as a prerequisite.

Identify only prerequisites needed before the first selected material. Label each as:

- **Ready**: supported by the learner's stated or demonstrated knowledge
- **Refresh**: learned before but likely rusty
- **Learn first**: a genuine blocker that is not already taught by the planned core sequence

Prefer a short targeted refresher over sending a rusty learner through an entire beginner course.

Select three to six core resources by default. Add at most three optional resources when they provide a genuinely different explanation, modality, reference, or deeper path. Reduce the count for a narrow concept.

For each resource, specify the exact chapter, section, lesson, or page range to use when practical. Do not ask the learner to consume an entire long resource when only part is relevant.

## Build the Learning Order

Arrange materials by instructional role rather than prestige:

1. establish vocabulary and the central mental model
2. inspect a concrete or worked example
3. deepen the mechanism using an authoritative source
4. consolidate with a reference or alternative explanation

Adjust the order for experienced learners, who may benefit from beginning with authoritative reference material or a gap-focused refresher.

Explain dependencies between steps and give a rough time estimate only when the source scope supports one. Do not invent precise completion times.

## Return a Source Brief

Use this compact structure unless the user requests another format:

### Learning target

State the immediate outcome, assumed learner level, scope exclusions, and verification date.

### Prerequisite check

List only relevant items with `Ready`, `Refresh`, or `Learn first` labels.

### Core materials in order

For each item include:

1. linked title and source type
2. access note: `Free` or `Free account required`
3. exact portion to use
4. why it belongs at this point
5. learner-level or version caveat, if any

### Optional materials

Include only distinct alternatives or extensions, with a one-line reason.

### Research notes

Mention material uncertainties, conflicting guidance, excluded stale sources, or version boundaries that a later stage must preserve. Cite web evidence near the claims it supports.

### Recommended next stage

State whether the source brief is ready for `create-lecture-notes`, needs one learner decision, or should be narrowed further. Stop after this handoff; do not generate the next artifact.

## Quality Check

Before returning the brief, confirm:

- every recommended item is free and directly verified
- factual claims use authoritative support
- the set matches the learner rather than an imaginary generic beginner
- any unresolved choice that would change the resource set was asked before research
- target concepts are not misclassified as prerequisite knowledge
- resources have distinct roles and a clear order
- version and freshness boundaries are explicit
- citations link to the actual resources, not search-result pages
- the result does not quietly expand into lecture notes or exercises
