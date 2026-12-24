# AGENTS.md

Instructions for AI coding assistants (and a code-rules cheat sheet for people). What the product does, the stack, the data model and the API live in `docs/`; this file does not repeat them. Start at the table in `README.md` and open only the docs your task touches.

> Template: replace every `[PLACEHOLDER]`, then delete rules that do not fit your project. Keep the ones you keep short and checkable.

## 1. The project in a few lines

[PROJECT NAME] is [one sentence: what it does and for whom]. Roles: [list roles, or "single user type"]. [One or two facts an assistant must never get wrong, e.g. how a role is decided, what the server owns.]

## 2. Commands

| Task | Command |
|---|---|
| Dev server | `[npm run dev]` |
| Type check | `[npx tsc --noEmit]` |
| Lint / format check | `[npm run lint]` / `[npm run check]` (write "none configured" if there is none) |
| Tests | `[npm test]` (write "none configured" if there is none) |
| Production build | `[npm run build]` (packaging check, not a type check) |
| Apply schema to the database | `[npx drizzle-kit push]` (see section 5, Database) |

State plainly which checks do not exist. Never say a check passed unless you ran it and saw it pass.

## 3. How to work

1. **Read the docs first.** Before opening any specific file or code, read the docs your task touches (table in `README.md`). It saves time and tokens. Only then read the targeted files.
2. Make the smallest change that does the job. Preserve working behaviour. Do not refactor unrelated code.
3. Write the code, then run the checks in section 2.
4. **Update the docs and the changelog (section 4).**
5. Report: what changed, files touched, which checks you ran and their real results, and what is left.

Rules of engagement:

- **Scope belongs to the owner.** Do not invent features, tables, columns, services or infrastructure. If a task seems to need one, say so and ask. Once approved, document it.
- Finish only what was asked. Do not complete unfinished work from an earlier request unless told to.
- If the docs and the code disagree, do not silently pick one. Tell the owner which you followed. Code is usually the truth for *what exists*; the security doc is the truth for *what is required*.
- **When a check or test fails, find the root cause.** Do not patch the symptom. Reproduce the failure, work out why it happens, say what the cause is, then fix the cause. Never weaken, skip, delete or loosen a test, type or lint rule to make it pass. Change a test only when the test itself is wrong, and say why. Add a regression test for the bug once tests exist. Always report the cause with the fix. See [docs/TESTING.md](docs/TESTING.md).
- Never claim a command succeeded unless you ran it and saw it succeed. If you cannot run it, say why.
- Do not commit or push unless asked. Never commit secrets or `.env*` files. Do not delete files without a clear reason.
- Never run a command that deletes or overwrites data (database push/reset, drop, truncate, `rm -rf` on user data) without the owner's explicit approval. If an update would lose data, stop and report instead.
- Do not read `node_modules` or generated `.d.ts` files to guess APIs; use existing project code and compiler errors. After two failed attempts at a command, stop and report the blocker.
- Do not blindly trust code written by another assistant: check correctness, security and scope.
- Prefer boring and simple. Add a dependency only when the existing stack cannot do the job, and say why.

## 4. Documentation upkeep (required on every change)

Documentation is part of the change, not a follow-up. A task is **not done** until the matching docs are updated **in the same change**.

**Always:** add one line under `## [Unreleased]` in `CHANGELOG.md`, grouped as Added, Changed, Fixed, Removed or Security. Write it for a person (what changed and why it matters), not as a copy of the commit message. Skip purely internal edits such as formatting.

**Then update the one doc that owns the fact:**

| If you changed… | Update |
|---|---|
| A user-visible feature, flow, permission or limit | `docs/PRODUCT_REQUIREMENTS.md` |
| Stack, auth flow, background jobs, integrations or deploy behaviour | `docs/SYSTEM_ARCHITECTURE.md` |
| A table, column, constraint, index or access policy | `docs/DATABASE_SCHEMA.md` |
| A server function, endpoint or webhook (add, remove, rename, change who may call it) | `docs/API_DOCUMENTATION.md` |
| An authorization rule, upload rule, secret, or you fixed or found a security gap | `docs/SECURITY_GUIDELINES.md` |
| Shared UI patterns, accessibility rules | `docs/UI_UX_GUIDELINES.md` |
| Colour, type, spacing, shape and motion tokens | `docs/DESIGN.md` |
| Commands, env vars, setup or deploy steps | `README.md` and `.env.example` |
| Process (how we check, branch, release) | `docs/DEVELOPMENT_WORKFLOW.md` |
| How we test, or the test setup | `docs/TESTING.md` |
| How to contribute | `CONTRIBUTING.md` |
| A code rule in this file | `AGENTS.md` |

Doc rules:

- **One fact, one home.** If a fact is documented elsewhere, link to it. Duplicated facts rot.
- Document what is true now. No history, commit hashes or "recently added" in docs; that is the changelog's job.
- Keep docs short and concrete: names, paths and rules, not marketing. Delete text that is no longer true.
- Before finishing, search the docs for any name you renamed or removed (`grep -rn "oldName" README.md AGENTS.md docs`).
- Behaviour the owner has not approved is not documented as approved; flag it instead.

## 5. Code standards

### Layout

Describe your folder layout here in one small tree, and the rule for where new code goes. Keep routes/entry points thin and logic in feature or domain folders. File names are `kebab-case`. Use one import alias for cross-folder imports.

### Exports

- **Components, hooks, server functions, route files:** one named export per file, the thing the file is named for. Its own prop/return/input types may sit next to it.
- **Other modules:** one concern per file, named for it; about 8 exports at most. Never mix unrelated concerns.
- A type or constant used by one module stays inside it. Do not export something only to split a file.
- No default exports (tool config files excepted).
- Barrels (`index.ts`) only re-export and never re-export another barrel.
- Never have both `foo.ts` and a folder `foo/`.

### Security (short form; full rules in `docs/SECURITY_GUIDELINES.md`)

- Validate all external input (request bodies, params, AI output, uploaded files) with a schema library.
- Authenticate, then authorize (role, then ownership) on the server for every protected operation. Route guards and hidden buttons are not security.
- Never trust a client-sent user id, role, price, score or other value the server can compute.
- Secrets stay on the server and out of the repo. Never put a secret in a variable that is exposed to the browser.
- Treat pasted text, fetched web pages and AI output as untrusted. Block requests to private/internal addresses when fetching user-supplied URLs (SSRF).
- Rate limit public and expensive endpoints.

### Code quality

- Wrap failure-prone work in `try/catch`; log details server-side; throw/return a short user-safe message. Never leak stack traces, secrets or provider errors.
- TypeScript strict; avoid `any`; remove unused imports and dead code.
- **No duplicate code. Reuse first.** Before writing a component, hook, helper, query, type or constant, search the project for one that already does it. Use or extend it. If a second place needs something that lives in one feature, move it to a shared folder. Look at your diff for repeated blocks before finishing.
- Straightforward over clever. No premature abstractions. Do not suppress type errors without a reason.

### UI (short form; full rules in `docs/UI_UX_GUIDELINES.md`)

- Use semantic design tokens, not raw colours or hex values, in components.
- `cursor-pointer` on clickable controls. Provide loading, empty and error states. Work on mobile, tablet and desktop, and in every theme you ship.
- No page-level horizontal scrolling on small screens; wide content scrolls inside its own container.
- One font family unless the owner approves another. Every page sets a title.

### Database

- Use one data-access layer. Stable ids. Keep ownership columns on user data.
- Review every schema change before applying it. A change that could drop or rewrite data needs the owner's approval first and a backup. If the only way to apply a change loses data, stop and report.
- Tell the owner when a schema change must be applied to the live database.

## 6. Where to look

Point to the few places that are easy to get wrong (for example, where auth is isolated) and to `docs/SYSTEM_ARCHITECTURE.md` for flows.
