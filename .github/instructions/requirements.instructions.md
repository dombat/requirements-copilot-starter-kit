---
applyTo: "requirements/**"
---

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

# Rules for files in requirements/

These rules add to `.github/copilot-instructions.md` for any file under `requirements/`.

## File structure

Every requirements file starts with this header, then the sections in this order:

```markdown
# <Area name> requirements

| Field | Value |
|---|---|
| Area | <for example, Booking> |
| Owner | <role> |
| Status | Draft / Proposed / Approved |
| Last changed | <YYYY-MM-DD> |
| Sources | <files in notes/ this was drawn from> |

## Goals
## Actors
## Requirements
## Constraints
## Assumptions
## Open questions
## Change log
```

## Requirements table

Use one table per file, with these columns in this order:

| ID | Type | Requirement (EARS) | Label | Source / reasoning | Priority | Status |
|---|---|---|---|---|---|---|

- **Type** is `Functional` or a non-functional category: `Performance`, `Security`, `Privacy`, `Accessibility`, `Availability`, `Usability`, `Compliance` or `Operability`.
- **Priority** uses MoSCoW: `Must`, `Should`, `Could`, `Won't (this time)`. If the source doesn't say, leave it blank. Don't guess it.
- **Status** starts as `Draft`.

## Editing

- Keep IDs stable. Add new rows at the end of the table; don't re-sort existing rows.
- Update **Last changed**, and add a line to **Change log** for every edit: date, IDs, what changed and why.
- Keep diagrams in fenced `mermaid` code blocks so they show in the Markdown preview and on GitHub.
