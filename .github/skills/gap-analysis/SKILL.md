---
name: gap-analysis
description: Runs a structured gap analysis on a requirements file, checking for ambiguity, conflicts, hidden assumptions, edge cases, security and privacy, performance, accessibility and operability gaps, and drafts stakeholder questions as issues. Read-only; reports findings without editing files. Use when asked to review, challenge or find gaps in requirements.
argument-hint: "[requirements file, for example requirements/booking.md]"
---

# Gap analysis

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

A quick, repeatable gap check. For a deeper review, switch to the **Requirements Reviewer** agent in the agents dropdown, which uses the same lenses with read-only tools.

## Rules

- **Don't edit, create or delete any file.** Report only.
- Don't invent facts, figures, regulations or stakeholder statements.

## Steps

1. Read the requirements file the user names, plus `requirements/glossary.md` and the source files listed in its header.
2. Check every requirement through eight lenses: **ambiguity**, **conflicts**, **hidden assumptions**, **edge cases**, **security and privacy**, **performance and capacity**, **accessibility and usability**, and **operability**.
3. Check that each label (Stated, Inferred or Assumption) is correct and that every Stated item has a source.
4. Look for **missing requirements**: needs implied by the goals or actors that no requirement covers. For example, a "cancel" flow with no refund or notification requirement.
5. Rate each finding **High**, **Medium** or **Low** (see the Requirements Reviewer agent for definitions).

## Output

1. A one-line count of findings by severity.
2. A table: `# | Severity | ID | Lens | Finding | Question for stakeholders | Ask (role)`.
3. **Missing requirements**: a short list, each with a draft EARS statement labelled **[Assumption]**.
4. **Draft issues** for every High and Medium question, in this form, ready for the "Stakeholder question" issue form:

```text
Title: [Q] <question>
Related IDs: <IDs>
Ask: <role>
Context: <one or two sentences>
```
