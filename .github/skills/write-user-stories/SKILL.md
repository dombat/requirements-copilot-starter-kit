---
name: write-user-stories
description: Turns approved or draft requirements into user stories with INVEST checks and testable Given/When/Then acceptance criteria, keeping traceability back to requirement IDs. Use when asked to write, refine or split user stories, or to add acceptance criteria.
argument-hint: "[requirement IDs or requirements file, for example REQ-004 REQ-005]"
---

# Write user stories and acceptance criteria

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

## Steps

1. **Read the requirements** the user names (IDs or a file). Also read `requirements/glossary.md` and `requirements/templates/user-story-template.md`. If the user names nothing, ask which requirements to use.
2. **Group requirements into stories.** One story delivers one piece of user value. A story may trace to several requirements; a requirement may need several stories.
3. **Write each story** in the form: *As a <actor>, I want <capability>, so that <benefit>.* Use actors from the requirements file. Don't invent new ones without flagging them.
4. **Check INVEST** and record the result for each letter (Independent, Negotiable, Valuable, Estimable, Small, Testable). If a story fails Small or Testable, propose how to split or sharpen it.
5. **Write acceptance criteria** as Given/When/Then scenarios, numbered `AC-<story>.<n>`:
   - at least one main (happy path) scenario
   - at least one negative or edge scenario (failure, limit, concurrency or invalid input)
   - concrete, realistic example values, never real personal data
   - one behaviour per scenario
6. **Keep the trace.** Every story lists its requirement IDs. Every acceptance criterion belongs to one story.
7. **Find the next free IDs** for `US-` by searching `requirements/`.
8. **Write the stories** to `requirements/stories/<area>-stories.md` using the template. If the file exists, add to it and update the change log.
9. **Summarise in chat**: stories created, any requirement that couldn't become a testable story (and why), and new open questions.

## Rules

- Don't change requirement wording. If a requirement is unclear, raise an open question instead.
- Carry each requirement's label (Stated, Inferred or Assumption) into the story notes, so reviewers can see what is still unconfirmed.
