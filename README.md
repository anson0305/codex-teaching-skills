# Codex Teaching Skills (Beta)

A personal collection of reusable Codex skills for learning computer science and software topics through focused, reviewable stages.

## What this project demonstrates

- Design of a multi-skill workflow with clear responsibilities and approval boundaries.
- Curation of free, verifiable learning materials.
- Creation of reusable Markdown lecture notes, optional PDF reading exports, exercises, and learner-led portfolio-project coaching.
- Purposeful visual teaching aids: Mermaid for exact technical flows and ImageGen only when a bitmap illustration materially improves understanding.
- Practical validation through structural checks and selected forward tests.

## Included skills

| Skill | Responsibility |
| --- | --- |
| `teaching` | Establish learner context and outcome, then route one focused learning stage. |
| `prepare-learning-materials` | Find and verify free learning resources, prerequisites, and a reading order. |
| `create-lecture-notes` | Create self-contained Markdown lessons with cited sources, purposeful visuals, and optional visually checked PDF reading exports. |
| `create-learning-exercises` | Create scaffolded practice with separate hints and solutions. |
| `create-real-world-project` | Coach practical, learner-led portfolio projects without taking over implementation. |

## Use locally

The skills are stored under `.agents/skills/`. Start Codex from this repository, then invoke a skill explicitly, for example:

```text
$teaching Help me learn Docker from the beginning.
```

For other installation and discovery options, see the [OpenAI Build skills documentation](https://learn.chatgpt.com/docs/build-skills).

## Status and validation

This is a Beta project.

- Manual structure checks and selected forward tests have been completed.

### Lecture-note format and depth

Lecture notes use GitHub-compatible Markdown as the editable, version-controlled source. Image assets live in a sibling `images/` folder and are linked with portable relative paths. When a learner needs reliable image display, printing, or sharing, the lecture-notes skill can create a PDF only after the Markdown content and visuals are approved; the PDF embeds the selected images and receives visual QA.

The keyword list is intentionally only a quick orientation aid. Every concept central to a lecture outcome must receive a separate explanation of its purpose, role, mechanism, concrete example, and meaningful boundary or misconception. Broad topics are split when several concepts need that depth independently.
- The full router integration test and revised lean project-brief test are still pending.
- The bundled validator could not run in the original workspace because its Python environment did not include PyYAML; manual checks are not equivalent to official validation.

## Privacy and content policy

- This repository contains no intended personal data, absolute local paths, credentials, private project data, or forward-test artifacts.
- Do not commit secrets, tokens, passwords, API keys, private datasets, or generated files that contain personal information.
- Use only sources and images that may be reused. Free-to-view content is not automatically reusable.
- Label original generated visuals as AI-generated teaching illustrations.

## AI assistance

This project was developed iteratively with AI assistance. The repository owner reviewed the workflow design, constraints, and published scope.

## License

[MIT](LICENSE)
