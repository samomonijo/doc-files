# System Architecture

How the app is built and how its parts fit together. This is the only place that lists the technology stack. Product behaviour is in [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md); code rules are in [AGENTS.md](../AGENTS.md).

## 1. Shape of the system

[One or two sentences: monolith or services, where it runs, what it talks to. State that nothing should be added (queues, extra databases, services) without the owner's approval.]

```text
Browser ──▶ [App server / framework] ──▶ [Database]
                    ├─▶ [Auth provider]
                    ├─▶ [Storage]
                    └─▶ [AI / third-party APIs]
[Scheduler] ──secret──▶ [job endpoints]
```

## 2. Technology stack

| Area | Choice |
|---|---|
| App framework | [..] |
| UI | [..] |
| Database / ORM | [..] |
| Auth | [..] |
| Validation | [..] |
| AI | [..] |
| Hosting | [..] |
| Scheduled work | [..] |

Do not replace any of these without approval.

## 3. Authentication and roles

Where auth code lives, how a request gets its verified user, and how a role is decided. State which part is the security boundary (the server) and which parts are convenience (route guards, layouts).

## 4. Data access

How the app connects to the database, which credentials it uses, whether row-level security applies to that connection, and where the checks therefore have to live.

## 5. Core flows

One subsection per important flow (for example: sign-up, the main create action, checkout). For each: the steps in order, which function does each step, and what is checked at each step.

## 6. Request protection

CSRF/origin checks, rate limiting, CORS, and how non-browser callers (cron, webhooks) authenticate.

## 7. Error handling

| Area | Behaviour |
|---|---|
| [Area] | [What the user sees; what is logged] |

A failure must never silently produce wrong data, a duplicate record or a half-created account.

## 8. Scheduled work

| Endpoint | Schedule | Purpose |
|---|---|---|
| [path] | [cron, timezone] | [what it does] |

Say how each is authenticated (it should fail closed when its secret is unset) and any plan or platform limits on frequency.

## 9. Configuration

Environment variables are listed once, in [README.md](../README.md#environment-variables).
