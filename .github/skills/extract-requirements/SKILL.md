---
name: extract-requirements
description: Turns raw stakeholder input (workshop notes, interview notes, transcripts, emails or documents) into structured, labelled requirements in EARS format, with goals, actors, constraints, assumptions and open questions. Use when asked to extract, capture, draft or structure requirements from notes or source material.
argument-hint: "[notes file, for example notes/workshop-notes.md]"
---

# Extract requirements

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

Turn raw input into a structured requirements file that follows the house rules in `.github/copilot-instructions.md` and the file rules in `.github/instructions/requirements.instructions.md`.

## Steps

1. **Read the input.** Use the file(s) the user names. If none are named, list the files in `notes/` and ask which to use. Also read `requirements/glossary.md` and `requirements/templates/requirement-template.md`.
2. **Check for sensitive data.** If the input contains personal data, warn the user and use roles instead of names in everything you write.
3. **Ask before you write.** If something critical is unclear (scope, the system's name, which area this belongs to, or a conflict that changes the requirements), ask up to five short clarifying questions and wait for answers. If nothing critical is unclear, say so and continue.
4. **Extract**, keeping each item tied to its source:
   - **Goals**: the outcomes stakeholders want.
   - **Actors**: people and systems that interact with the solution.
   - **Requirements**: functional and non-functional, one need per row, in EARS form.
   - **Constraints**: fixed limits (legal, technical, budget, time).
   - **Assumptions**: anything taken for granted.
   - **Open questions**: every ambiguity, conflict or missing fact.
5. **Label every item** Stated, Inferred or Assumption. For Stated items, cite the source section or quote it. Replace vague words with a measurable proposal, label it Assumption and raise a question.
6. **Find the next free IDs** by searching `requirements/` for the highest existing `REQ-` and `Q-` numbers.
7. **Write the file** to `requirements/<area>.md` using the template, for example `requirements/booking.md`. If the file already exists, don't overwrite it. Add new rows and record the change in the change log.
8. **Summarise in chat**: the number of requirements by label (Stated, Inferred, Assumption), the open questions with who to ask, and anything you weren't sure about.

## Quality checks before you finish

- Every requirement uses "shall" and an EARS pattern.
- No vague words remain in requirement text.
- No Inferred or Assumption item is labelled Stated.
- Every conflict in the source appears as an open question, not a silent choice.
