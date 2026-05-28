# Agent Instructions

## Project Boundary

The project root is `/Volumes/AgentSSD/NovasProjects/mifir-emir-research`.

This is a research project, not a software-only project. Project-level knowledge belongs in the top-level docs. Scratch work should stay out of durable docs unless it has been checked and summarized.

## Working Rules

- Preserve a clear distinction between source text, interpretation, and open questions.
- Use primary sources first: EUR-Lex, ESMA, European Commission, EBA, NCAs, and official consultation or Q&A material.
- For every regulatory claim, capture the source URL, source date, access date, and the exact instrument or guidance section.
- Do not present unverified notes as final conclusions.
- Do not store credentials, private client material, or paid database exports in the repo.
- Update LIora's `projects.yaml` only for project status, path, primary repo links, docs status, and next steps.

## Validation Expectations

For research edits, validation means checking that:

- Claims are source-backed.
- Dates are explicit.
- MiFIR and EMIR are discussed separately before interaction points are synthesized.
- Open questions remain visible instead of being papered over.

For repo changes, run `git status --short` before handoff and keep generated/private files out of version control.

