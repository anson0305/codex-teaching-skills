---
name: create-lecture-notes
description: Create or update reusable, self-contained Markdown lecture notes with cited free sources and purposeful visuals for a defined learning goal, especially computer science and software topics. Use when Codex needs to turn an approved source brief into one focused lecture, map a broad topic into clearly separated lectures, explain concepts with mental models, worked examples, Mermaid diagrams, or generated teaching images, or prepare notes for later exercises and projects. Split distinct important concepts into separate files, create only the course map before drafting a broad series, and pause for review between substantial lectures.
---

# Create Lecture Notes

## Purpose

Produce durable Markdown teaching artifacts that a learner can reread without the original conversation. Keep each lecture conceptually focused and preserve stage boundaries with research, exercises, and projects.

Use `assets/lecture-note-template.md` for a lecture and `assets/course-index-template.md` for a multi-lecture course. Adapt headings to the learner's language and omit sections that add no value.

## Establish the Note Contract

Reuse the learner profile, objective, constraints, and approved source brief supplied by `teaching` or `prepare-learning-materials`. Confirm:

- the exact learning outcome
- the learner's current level and relevant prerequisites
- the included and excluded scope
- whether the request is one lecture or a broad topic
- the destination path
- applicable language, framework, platform, and version
- the target Markdown renderer and any supplied visual or accessibility constraints

Do not ask again for known information. Ask one question and pause only when a missing answer would materially change the outline or content.

Base prerequisite status on supplied or demonstrated evidence. Do not mark an unstated skill as `Ready`. Mark a path-changing unknown as `Check` and ask about it at the point it becomes relevant; omit harmless unknowns instead of inventing a learner profile.

Match the learner's language. For Cantonese notes, write natural Cantonese while preserving standard English technical terms and defining them on first use.

Default to portable GitHub-compatible Markdown as the editable source and use relative asset paths when the learner does not specify a renderer. Markdown supports images, but a viewer may not render local relative assets when the note is separated from its `images/` folder. Keep the note and assets together as a course folder or repository.

Offer a PDF reading export when the learner needs a portable, printable, image-stable copy, or when their chosen viewer cannot render the Markdown assets. Keep Markdown as the source of truth: do not replace it with PDF. Create the PDF only after the lecture content and visuals are approved, unless the learner explicitly asks for it earlier. When creating a PDF, load and follow the `pdf` skill, embed the selected images, and visually inspect the rendered pages before delivery.

Use the approved free sources. If the request lacks reliable materials and depends on current versions, standards, security guidance, or APIs, route to `prepare-learning-materials` instead of performing a full research stage here. Perform only narrow verification needed to keep an already scoped note accurate.

## Decide Whether to Split the Topic

Treat a topic as broad when it contains multiple important concepts with distinct learning outcomes or prerequisite relationships. Split concepts into separate lectures when one or more of these are true:

- each concept can be meaningfully explained or assessed on its own
- each concept needs a different mental model or worked example
- understanding one concept is a prerequisite for the next
- combining them would create several major execution flows or mechanisms
- the resulting title would become vague, such as `core-concepts` or `advanced-topics`
- the title joins independently teachable concepts with repeated `and`, slashes, or a list of nouns

Keep concepts together only when separating them would make either explanation misleading or incomplete. Even then, name the combined relationship precisely and give each concept a clearly labelled section.

Do not combine concepts merely because the same code example uses all of them. For example, keep class construction with constructors, but normally split records from classes and split generic types from interfaces. A named end-to-end flow such as request mapping through JSON serialization may remain one lecture when tracing that whole flow is the single learning outcome.

Use specific filenames such as `02-inversion-of-control.md` and `03-dependency-injection.md`. Do not use catch-all filenames such as `02-core-concepts.md`.

## Handle a Broad Topic

For a broad topic:

1. Create a topic folder using a clear kebab-case name.
2. Create only `index.md` from `assets/course-index-template.md`.
3. Define one primary learning outcome per proposed lecture.
4. Show prerequisite relationships and a deliberate sequence.
5. Link the proposed filenames from the course map.
6. Record only the visual that would materially support each lecture, or `None`.
7. Mark uncreated lectures as `Planned`.
8. Stop and ask the learner to approve or revise the map.

Do not generate lecture files or image assets in the same pass as the first course map. After approval, create one substantial lecture per pass by default, update `index.md`, and pause for review. Create a larger batch only when the learner explicitly requests it.

For a narrow request, create one descriptively named Markdown file without an unnecessary `index.md`.

## Build a Lecture

Start from `assets/lecture-note-template.md` and maintain one primary learning outcome. Make the note self-contained:

1. State the level, prerequisites, outcome, scope, version boundary, and verification date.
2. Explain why the concept matters in the learner's intended context.
3. Give a compact mental model before detailed terminology.
4. Define roles and relationships before implementation details.
5. Explain the mechanism or execution flow step by step.
6. Include one focused worked example when the topic supports one.
7. Connect the concept to adjacent lectures without teaching those lectures in full.
8. Identify common misconceptions, failure modes, or boundaries.
9. End with a compact summary and three to five retrieval questions.
10. Cite the approved free sources near version-sensitive or non-obvious claims and list them at the end.

Skip a template section when it is irrelevant. Never add filler to satisfy the template.

## Explain Core Concepts in Depth

Use `關鍵術語` only as a compact orientation aid. It is not a substitute for teaching a concept. For every term or mechanism essential to the primary learning outcome, create a clearly named subsection in the concept breakdown and explain the applicable parts of:

- an accurate definition in the lecture's context
- the problem it solves and why it exists
- its role and relationship to the other components
- the mechanism, causally and step by step
- one concrete code, request, or system-flow example
- a misconception, trade-off, limit, or failure boundary

Explain cause and effect, not just labels or syntax. A reader should be able to answer what would change or fail if the concept were absent or used incorrectly. Use a small retrieval or near-transfer question when it helps confirm the explanation.

Do not use a single descriptive paragraph as the complete explanation of a core concept. Do not add artificial word-count targets: depth comes from explaining the mechanism, reason, and boundary. If several concepts each need this level of explanation and do not share one learning outcome, split them into separate lectures.

## Use Visuals Deliberately

Add a visual only when it makes a relationship, mechanism, spatial structure, or scenario materially easier to understand than prose and code alone. Do not add decorative images. Use this order:

1. Use prose, code, or a compact table when they already explain the idea clearly.
2. Use Mermaid for exact sequences, state changes, flows, dependencies, hierarchies, and architecture when the target renderer supports it.
3. Use a code-native diagram or existing editable vector asset when deterministic geometry and labels matter and Mermaid is unsuitable.
4. Use the built-in image-generation capability for a bitmap teaching illustration, physical analogy, scenario, or other visual that benefits from an original raster image. Do not substitute ImageGen for a simple deterministic technical diagram.
5. Use an external image only when its licence or terms clearly permit reuse. Free-to-view does not mean reusable; record the title, creator, source link, and licence.

Generate at most one bitmap image per lecture by default. Add more only when each image has a distinct teaching purpose or the learner explicitly requests them. If the learner requests text-only notes, do not generate images.

For a generated teaching image:

1. Load and follow the `imagegen` skill when it is available; treat it as a focused supporting capability within the approved lecture, not as permission to generate unrelated assets.
2. Define the visual's audience, one lesson objective, required elements, accuracy constraints, composition, and avoid list. Use the `scientific-educational` or `infographic-diagram` prompt mode as appropriate.
3. Prefer the built-in image-generation path. Do not use a CLI or request an API key unless the learner explicitly chooses the fallback.
4. Avoid relying on generated text for labels or facts that must be exact; keep precise technical labels in Markdown or Mermaid when practical.
5. Generate the image, inspect it visually, and verify the subject, teaching purpose, technical accuracy, composition, text, and constraints. Iterate with one targeted change at a time. Exclude an image that cannot be verified as accurate.
6. Copy the selected image from the generation location into an `images/` folder beside the course notes. Use a descriptive kebab-case filename and do not overwrite an existing asset without explicit permission.
7. Embed it with a relative path such as `![Alt text that explains the teaching point](./images/descriptive-name.png)`. Do not use an absolute local path, temporary path, or data URL in reusable notes.
8. Add a concise caption stating what to notice. Mark an original generated asset as `AI-generated teaching illustration`; for an external asset, include its attribution and licence.

Use alt text that communicates the learning purpose rather than merely saying `image` or repeating the filename. Ensure the surrounding prose still communicates the core idea when the visual cannot be rendered.

## Write Technical Examples

Ground abstract software concepts in concrete code, requests, system flows, or the learner's codebase when available.

Use the smallest complete example that demonstrates the concept. Include setup, expected result, and the role of each important part when execution depends on them. Prefer a focused snippet only when it is genuinely self-contained and cannot be mistaken for a runnable program.

Run or otherwise verify code when the environment makes that practical. If verification is unavailable, state the unverified assumption instead of claiming the example was tested.

Explain why each step works. Do not merely annotate syntax line by line. Distinguish logical components from physical machines or processes when architecture is involved.

Do not expand a worked example into the real-world project stage.

## Add Understanding Checks

End each lecture with three to five short questions that require the learner to retrieve or explain material covered in that note. Mix these where appropriate:

- define a concept in the learner's own words
- predict a step or output
- explain why a mechanism behaves that way
- identify a misconception
- make a small near-transfer judgment

Do not include full answers in the lecture note. Do not create a full exercise set, grading rubric, or project task here.

## Maintain a Course

When adding or updating a lecture:

- read `index.md` and the directly adjacent lectures first
- preserve agreed terminology, versions, examples, and scope
- update the lecture status and link in `index.md`
- avoid duplicating detailed explanations from another lecture
- add a short prerequisite or forward link instead
- record unresolved questions for later notes or exercises

Do not rewrite unrelated learner-authored material without permission.

## Handoff

After creating a lecture, report:

- the file created or updated
- its primary learning outcome
- any code or links verified and any remaining assumptions
- any visual files created, their final prompts or sources, generation mode, inspection status, and attribution or licence
- the next planned lecture, if applicable
- whether the material is ready for `create-learning-exercises`
- whether a PDF reading export was requested or is a useful next step; if created, report its path and visual inspection status

Pause for review. Do not automatically create exercises or a project.

## Quality Check

Before returning, confirm:

- the note can be understood outside the original chat
- the lecture has one primary learning outcome
- distinct important concepts were not hidden inside a catch-all file
- a conjunction-heavy title was examined and justified or split
- prerequisite labels reflect evidence rather than assumptions
- the mental model precedes unnecessary detail
- every core concept has a substantive explanation beyond its glossary entry, including its purpose and mechanism where applicable
- core concepts use a concrete example and meaningful boundary or misconception where applicable
- a PDF, when requested, was generated from the approved Markdown and visually inspected with all intended images embedded
- examples match the learner's level and stated context
- version-sensitive claims and source links are current and explicit
- every visual has a distinct teaching purpose and uses the simplest suitable format
- generated images were visually inspected and do not contradict the note
- image links resolve through portable relative paths, with useful alt text and captions
- external images have verified reuse permission, attribution, and licence details
- every understanding question is answerable from the note
- no complete answers, full exercise set, or project leaked into this stage
- course links, filenames, numbering, and statuses are consistent
