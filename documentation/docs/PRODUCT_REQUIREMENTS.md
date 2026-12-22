# Product Requirements

What the product does, for whom, and the limits it enforces. This is the only place that states product behaviour. How it is built is in [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md).

## 1. Purpose and users

[One paragraph: the problem, the audience, the outcome.]

| Role | Who they are | How a role is decided |
|---|---|---|
| [Role] | [Description] | [e.g. which table holds the user] |

## 2. Scope

**In scope:** [bulleted list of what the product does now].

**Out of scope (needs owner approval before building):** [list, e.g. payments, public API, mobile app].

## 3. Features

For each feature: who uses it, the flow in plain steps, and the rules or limits. Keep each short and testable.

### 3.1 [Feature name]

- **Who:** [role]
- **Flow:** 1. … 2. … 3. …
- **Rules and limits:** [e.g. max length, rate limit, who may see the result]
- **Empty / error states:** [what the user sees]

## 4. Permissions summary

| Action | [Role A] | [Role B] | Signed out |
|---|---|---|---|
| [Action] | yes | no | no |

The authoritative, detailed table lives in [SECURITY_GUIDELINES.md](SECURITY_GUIDELINES.md).

## 5. Non-functional requirements

- **Performance:** [e.g. first page loads fast on a mid-range phone and mobile data].
- **Availability:** [what must keep working when a dependency fails].
- **Privacy:** [what data is stored, retention, deletion].
- **Accessibility:** see [UI_UX_GUIDELINES.md](UI_UX_GUIDELINES.md).

## 6. Open questions

Decisions the owner has not made yet. Remove each line once decided and document the answer above.
