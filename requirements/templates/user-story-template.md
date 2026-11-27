# <Area name> user stories

| Field | Value |
|---|---|
| Area | <area> |
| Last changed | <YYYY-MM-DD> |

## US-### <short title>

**As a** <actor>, **I want** <capability>, **so that** <benefit>.

| Field | Value |
|---|---|
| Traces to | REQ-###, REQ-### |
| Labels carried | <for example: REQ-005 is an Assumption, still to be confirmed> |
| Priority | <Must / Should / Could / Won't (this time)> |

**INVEST check**

| I | N | V | E | S | T |
|---|---|---|---|---|---|
| ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

<Notes on any letter that fails, and how to fix it.>

### Acceptance criteria

**AC-###.1: <main scenario>**

```gherkin
Given <context>
And <more context>
When <action>
Then <outcome>
And <more outcome>
```

**AC-###.2: <negative or edge scenario>**

```gherkin
Given <context>
When <action>
Then <outcome>
```

## Change log

| Date | IDs | Change | Reason |
|---|---|---|---|
