---
name: trace-requirements
description: Builds traceability from requirements to user stories, acceptance criteria and test scenarios, generates Mermaid diagrams, shows coverage gaps, and analyses the impact of a requirement change. Use when asked for a traceability matrix, test scenarios, a diagram of a flow, coverage, or "what's affected if this requirement changes".
argument-hint: "[requirements file] or [change: REQ-ID and the new wording]"
---

# Trace requirements

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

This skill has two modes. Use **Change impact** when the user describes a change to a requirement; otherwise use **Build the trace**.

## Mode 1: Build the trace

1. Read the requirements file and the related stories in `requirements/stories/`.
2. **Test scenarios.** For each acceptance criterion with no test, write a test scenario (`TC-###`) with:
   - preconditions
   - steps
   - expected result
   - the AC and REQ IDs it covers

   Include negative tests for every Unwanted behaviour (If… then…) requirement.
3. **Diagram.** Draw the main user flow as a Mermaid `flowchart` or `sequenceDiagram` in a fenced `mermaid` block. Label the nodes with requirement IDs where they apply.
4. **Traceability matrix** using `requirements/templates/traceability-matrix-template.md`:

   | Requirement | Label | Story | Acceptance criteria | Tests | Coverage |
   |---|---|---|---|---|---|

   Coverage is `Covered`, `Partial` or `Not covered`. Leave a cell empty when nothing links to it; never invent a link.
5. **Write the files**:
   - `requirements/traceability.md` (matrix and coverage summary)
   - `requirements/tests/<area>-tests.md` (test scenarios)
   - `requirements/diagrams/<area>-flow.md` (Mermaid diagram)

   Update the change logs.
6. **Summarise** coverage in chat: the percentage of requirements with at least one test, and the list of gaps.

## Mode 2: Change impact

1. Identify the changed requirement and the proposed new wording. If either is unclear, ask.
2. Find every artefact that depends on it (stories, acceptance criteria, tests, diagrams and other requirements that reference it or conflict with the new wording) by searching `requirements/` for the ID and related terms.
3. Report an impact table:

   | Artefact | ID | Current text | Proposed update | Reason |
   |---|---|---|---|---|

4. Flag new conflicts or open questions the change creates.
5. **Don't apply any change until the user confirms.** After confirmation, make the edits, update change logs and remind the user to raise a pull request for review. If the requirement is `Approved`, changes must go through that review.

## Rules

- Never create a trace link that isn't supported by the files.
- Keep IDs stable.
