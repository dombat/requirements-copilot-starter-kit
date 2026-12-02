# Requirements engineering with GitHub Copilot: starter kit

<!--
This material is provided for illustrative and educational purposes only.
It is supplied "as is", without warranty of any kind, express or implied,
including warranties of merchantability, fitness for a particular purpose or non-infringement.
-->

Everything from the webinar, ready to copy into a repository. It turns GitHub Copilot into a requirements partner that drafts, challenges and traces requirements, while people stay in charge of every decision.

**No MCP servers or Copilot Spaces needed.** Everything here is plain files in your repository.

## What's inside

```text
.github/
├─ copilot-instructions.md            House rules: EARS, IDs, Stated / Inferred / Assumption labels
├─ instructions/
│  └─ requirements.instructions.md    Extra rules for files in requirements/
├─ agents/
│  └─ requirements-reviewer.agent.md  Read-only Requirements Reviewer agent
├─ skills/
│  ├─ extract-requirements/SKILL.md   /extract-requirements
│  ├─ write-user-stories/SKILL.md     /write-user-stories
│  ├─ gap-analysis/SKILL.md           /gap-analysis
│  └─ trace-requirements/SKILL.md     /trace-requirements
├─ ISSUE_TEMPLATE/
│  └─ stakeholder-question.yml        Issue form for open questions
└─ pull_request_template.md           Review checklist for requirement changes
requirements/
├─ glossary.md                        Shared terms (BookIt examples to replace)
└─ templates/                         Requirement, user story and traceability templates
notes/
└─ workshop-notes.md                  Sample BookIt workshop notes for practice
```

## Set up (10 minutes)

1. **Update VS Code** and the GitHub Copilot extensions. VS Code 1.121 or later shows Mermaid diagrams in the Markdown preview without an extension.
2. **Choose a home for requirements**: a new repository, or a `requirements/` folder in an existing one.
3. **Copy the folders** `.github/`, `requirements/` and `notes/` into the root of that repository. If you already have a `.github/copilot-instructions.md`, merge the two files.
4. **Replace the sample content**: put your own terms in `requirements/glossary.md`, and swap `notes/workshop-notes.md` for real (anonymised) notes.
5. **Check it works.** Open the repository in VS Code, open Copilot Chat and:
   - type `/`. You should see the four skills.
   - open the agents dropdown. You should see **Requirements Reviewer**.
   - if either is missing, start a new chat, check your VS Code version and check your organisation's Copilot settings.

## The five-step workflow

| Step | Do this | Result |
|---|---|---|
| 1. Capture | Put raw notes, transcripts and documents in `notes/` | One place for source material |
| 2. Extract | `/extract-requirements notes/workshop-notes.md` | `requirements/<area>.md` with labelled EARS requirements and open questions |
| 3. Specify | `/write-user-stories REQ-004 REQ-005` | Stories with INVEST checks and Given/When/Then criteria |
| 4. Challenge | Switch to **Requirements Reviewer** and ask it to review `requirements/booking.md`, or run `/gap-analysis` | Findings by severity, plus draft issues for stakeholders |
| 5. Trace | `/trace-requirements requirements/booking.md` | Test scenarios, a Mermaid diagram and a traceability matrix |

When a requirement changes, run `/trace-requirements change: REQ-007 reminders move from 24 to 48 hours`. Copilot lists everything affected and waits for your go-ahead before editing.

**At every step, you review, decide and commit.** Review each change Copilot proposes before you keep it, and approve requirement changes through pull requests.

## Using it with other Copilot tools

The files live in your repository, so they go wherever the repository goes:

- **VS Code**: everything in this kit (the webinar demos use VS Code).
- **GitHub Copilot app and Copilot CLI**: use repository instructions and skills from `.github/skills/`.
- **GitHub.com**: repository custom instructions apply to Copilot Chat. Support for skills and custom agents varies by surface, so check GitHub's documentation for yours.

Which tools you can use depends on your organisation's GitHub Copilot settings.

## Why skills and not prompt files?

VS Code prompt files (`.prompt.md`) only run in the Local agent harness, which VS Code is retiring by February 2027. Skills are an open standard that works across Copilot in VS Code, Copilot CLI and the Copilot app, so this kit uses skills.

## Governance tips

- Treat **[Inferred]** and **[Assumption]** items as unconfirmed until a stakeholder agrees.
- Keep personal and customer data out of `notes/`. Summarise or anonymise first.
- AI output varies: the same prompt can give different wording. Human review is the control, not the prompt.
- Chat history isn't a record. The repository, issues and pull requests are.

## Customising

- **IDs or labels**: edit the tables in `.github/copilot-instructions.md`.
- **File layout**: edit `.github/instructions/requirements.instructions.md` and the templates.
- **Review lenses**: edit `.github/agents/requirements-reviewer.agent.md` and `.github/skills/gap-analysis/SKILL.md` together, so they stay consistent.
- **New skill**: add a folder under `.github/skills/` with a `SKILL.md`. The folder name must match the `name` field (lowercase letters, numbers and hyphens).
