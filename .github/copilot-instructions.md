# Interview Questions Workspace Instructions

## Repository Purpose

This workspace stores technical interview materials for web application development roles.

Primary focus areas:
- Node.js and server-side JavaScript/TypeScript
- React and the wider frontend ecosystem
- Web platform fundamentals
- Tooling commonly used in modern web application development

## Expected Repository Structure

- `questions/` stores interview questions grouped by domain
- `rubrics/` stores evaluation guides and scoring criteria
- `templates/` stores reusable markdown templates for new content
- `sessions/` stores interview session plans or curated question sets

Preferred topic directories under `questions/`:
- `javascript/`
- `typescript/`
- `node/`
- `react/`
- `frontend-system-design/`
- `tooling/`

## Content Rules

When adding or editing interview content:
- Use markdown files only unless a task explicitly requires code samples or assets
- Prefer one file per topic or question set instead of one file per single question when questions are tightly related
- Keep questions practical and interview-ready
- Include expected signals of strong, acceptable, and weak answers
- Include follow-up prompts that increase depth without changing the topic completely
- Keep wording precise and avoid trivia unless it measures real job readiness

## Question Format

Use the template in `templates/interview-question-template.md` for new question sets.

Each question should usually include:
- Title
- Target stack or domain
- Difficulty
- Estimated discussion time
- Question prompt
- What to listen for
- Follow-up questions
- Red flags or weak signals
- Optional coding or system design exercise

## Difficulty Guidance

- `Foundational`: measures baseline understanding expected from junior to mid-level candidates
- `Intermediate`: measures applied experience and tradeoff reasoning
- `Advanced`: measures architecture judgment, debugging depth, and production experience

Do not label a question as advanced unless the answer requires tradeoffs, constraints, or production lessons.

## Writing Style

- Prefer concrete wording over abstract theory
- Favor questions that reveal reasoning, tradeoffs, and debugging habits
- Keep prompts vendor-neutral unless the topic is explicitly framework-specific
- Avoid duplicating the same concept across multiple files without a clear reason
- Use bullet lists for answer signals and follow-ups so interviewers can scan quickly

## Good Additions

Examples of useful additions:
- React rendering, state, effects, and performance tradeoff questions
- Node event loop, async patterns, API design, and observability questions
- Build tooling, testing, CI, bundling, linting, and deployment questions
- Frontend architecture and cross-team collaboration scenarios

## Avoid

- Brain-teaser questions with weak job relevance
- Questions that only test memorization of syntax
- Overly broad prompts with no evaluation criteria
- Repeating near-identical questions across multiple folders

## How Copilot Should Help

When asked to add content in this workspace:
- Place new material in the closest matching domain folder
- Reuse templates instead of inventing new formats
- Keep changes focused and minimal
- Update `README.md` if the repository structure or usage guidance changes
- If a new domain emerges, create the folder only when content is actually added

## Example Prompts For This Workspace

- Create 15 intermediate React interview questions focused on rendering, state, and effects.
- Add a Node.js question set about event loop behavior, streams, and backpressure.
- Draft a senior frontend system design interview session for a 60-minute panel.
- Create a rubric for evaluating debugging depth during live coding interviews.