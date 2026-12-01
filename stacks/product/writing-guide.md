# Product writing guide

**Status:** Active
**Last updated:** 2026-12-01

Product specifications are read by humans who skim and by AI agents that interpret rules literally. Write for both.

## Shape of every document

1. **Title** — `# ID — Name` for numbered docs, `# Name` otherwise.
2. **Metadata table** — `Status`, `Owner`, `Updated` (plus `Delivery` for features/scenarios/catalog).
3. **One-paragraph summary** — what the document decides or specifies.
4. **Body** — sections matching the template order. Keep headings that do not apply and write `None` so readers know the topic was checked.
5. **Related** — relative links to upstream and downstream dependencies.

Always start from the matching template in [`templates/`](templates/README.md) and remove template hint comments before review.

## Language rules

- **Plain English.** Short sentences, one idea per paragraph.
- **Glossary discipline.** Every domain concept has one canonical term in `foundation/GLOSSARY.md`. Never introduce synonyms.
- **Active voice.** Name the actor ("A team admin approves the request", not "The request is approved").
- **Precise requirement verbs:**
  - **must** / **must not**: mandatory; testable failure if violated.
  - **should**: expected unless an approved exception exists.
  - **may**: optional behavior.
- **Never guess gaps.** Write `**Open question:**`, record it in `planning/OPEN_QUESTIONS.md`, quote relevant source context, and ask the decision owner.
- **No commercial promises outside Business.** Pricing, packaging, and partner claims appear only when backed by an approved Business document.

## Structure & linking rules

- Prefer tables for rules, permissions, and states; numbered lists for steps; Mermaid diagrams for flows.
- Write acceptance criteria in **Given / When / Then** format.
- Assign stable rule IDs (`R1`, `R2`, …) inside documents so downstream specs and tests can cite `<DOC-ID> R4`.
- Keep documents focused (roughly under 400 lines); split large specs and index them in the folder `README.md`.
- Always use relative Markdown links; never copy content that belongs in another owning doc.

## Writing for AI readers

- Put the most important constraint first in each section.
- State negative rules explicitly ("Members must not administer billing").
- Repeat nouns rather than relying on ambiguous pronouns across paragraphs.
- Never hide normative rules inside images; diagrams illustrate, prose/tables decide.

## Navigation

- Up: [Product](README.md)
- Related: [Document lifecycle](document-lifecycle.md) · [Diagrams and exports](diagrams-and-exports.md) · [Working with AI](working-with-ai.md)
