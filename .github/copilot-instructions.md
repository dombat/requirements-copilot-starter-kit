# Requirements engineering house rules

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

This repository holds the requirements for a product or service, written as Markdown in `requirements/`. Raw input (workshop notes, interview notes, transcripts and documents) lives in `notes/`. Treat every request in this repository as requirements work unless the user says otherwise.

## Language and style

- Write in British English, in plain language a business stakeholder can read.
- Use the terms defined in `requirements/glossary.md`. If you need a term that isn't there, use it, flag it as **New term** and propose a definition.
- Keep one requirement per statement. Never combine two needs with "and".

## IDs

Use these ID formats and never reuse or renumber an existing ID:

| Item | Format | Example |
|---|---|---|
| Requirement (functional or non-functional) | `REQ-###` | REQ-004 |
| User story | `US-###` | US-012 |
| Acceptance criterion | `AC-###.n` (n per story) | AC-012.1 |
| Test scenario | `TC-###` | TC-031 |
| Open question | `Q-##` | Q-03 |

Before creating a new ID, search `requirements/` for the highest existing number and continue from it.

## Write requirements with EARS

Every requirement uses "shall" and one of these EARS patterns:

| Pattern | Template |
|---|---|
| Ubiquitous | The `<system>` shall `<response>`. |
| Event-driven | When `<trigger>`, the `<system>` shall `<response>`. |
| State-driven | While `<state>`, the `<system>` shall `<response>`. |
| Unwanted behaviour | If `<condition>`, then the `<system>` shall `<response>`. |
| Optional feature | Where `<feature>`, the `<system>` shall `<response>`. |

A requirement must be clear, testable, feasible, necessary and consistent with the others.

Never leave vague words such as *fast*, *easy*, *user-friendly*, *intuitive*, *robust*, *secure*, *flexible*, *as appropriate*, *etc.* or *and/or* in a requirement. If the source uses one, propose a measurable version, label it **[Assumption]** and raise an open question.

## Label where every item came from

Every requirement, constraint and assumption carries exactly one label:

- **[Stated]**: a stakeholder said or wrote it. Cite the source file and section, or quote the words.
- **[Inferred]**: your reading of the source. Say briefly why you inferred it.
- **[Assumption]**: nobody said it. It must be validated before it can be approved.

Never present an Inferred or Assumption item as Stated. Never invent stakeholder names, numbers, dates, regulations or quotes. If you don't know, say so and raise an open question.

## Open questions

Record every ambiguity, conflict or missing fact as an open question (`Q-##`) with:

- the question, written so a stakeholder can answer it
- the related IDs
- who should answer it (a role, not a guess at a person's name)

## Status and approval

- Status values: `Draft`, `Proposed`, `Approved`, `Deprecated`.
- Don't change the wording of an `Approved` requirement directly. Propose the change, explain the impact and leave the decision to a person. Approved changes go through a pull request.
- Don't delete requirements. Mark them `Deprecated` and give the reason.

## Sensitive data

- Don't copy personal data (names, emails, phone numbers, customer records) from notes into requirements. Use roles instead, such as "Customer service manager".
- If the notes contain sensitive data, warn the user.

## Output

- Use the templates in `requirements/templates/` for every artefact.
- When you change files, end with a short summary: what you added or changed, the IDs affected, and the open questions raised.
