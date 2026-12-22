# Development Workflow

How a change goes from idea to production: how to make it, check it, ship it and record it. Code rules and the "update the docs" checklist live in [AGENTS.md](../AGENTS.md); this file does not repeat them.

## 1. Making a change

1. **Say exactly what you want**, as one outcome: *what* should change, *who* it affects, and *what must not break*.
2. Work on a branch, not `main`: `feature/<short-name>` or `fix/<short-name>`.
3. The assistant reads the relevant docs first, then inspects the code, and makes the smallest change.
4. The change includes its **doc updates and a `CHANGELOG.md` line** ([AGENTS.md](../AGENTS.md) section 4). Review them in the same pull request.
5. Run the checks (section 2) and the manual flows for what you touched (section 3).
6. Open a pull request, read the diff yourself, merge to `main`. The host deploys `main`.
7. Run any database steps (section 4) and smoke-test production (section 5).

Commit rules: small focused commits with clear messages; never commit secrets, `.env*` or build artifacts; do not commit or push unless asked; do not delete files without a reason; do not mix unrelated work in one change.

## 2. Checks

| Check | Command | Status |
|---|---|---|
| Type check | `[command]` | [available / none] |
| Lint and format | `[command]` | [available / none] |
| Automated tests | `[command]` | [available / none]. See [TESTING.md](TESTING.md) |
| Production build | `[command]` | Packaging check; never a substitute for type checking |

Report the real command and result for each check. Never say a check passed unless it ran and passed; if it could not run, say why. If a check does not exist, adding it needs the owner's approval.

When there are no automated tests, manual flows carry the weight: whenever you touch authentication, ownership, uploads, payments or other risky logic, run the matching flow and also try the case that must be denied.

## 3. Manual flows

List the flows worth re-testing, one short paragraph per area, always including the denied case.

**Accounts.** Sign-up and sign-in work; signed-out users cannot open protected pages or call protected operations.

**[Core feature].** [Steps and the expected result, plus the case that must fail.]

## 4. Database changes

1. Change the schema files.
2. Review the change. Anything destructive (drop, rename, retype, truncate) needs the owner's approval and a backup first. If applying a change would lose data, stop and report; never apply it.
3. Apply with `[command]` against the target database.
4. Update [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md). Never edit production structure by hand without matching the schema files.

**Reuse check.** Before opening a pull request, search for existing code that does what the change adds, and look at the diff for repeated blocks. Merge duplicates into one shared piece.

## 5. Releasing

Before merging to `main`:
- [ ] Type check (and lint/tests, if they exist) pass
- [ ] Manual flows for what you touched pass, including denied cases
- [ ] Docs and `CHANGELOG.md` updated in the same pull request
- [ ] Any new environment variable is in the host settings, `README.md` and `.env.example`
- [ ] Database steps are ready to run and are data-safe

After deploy:
- [ ] Run the database steps if there were any
- [ ] Smoke test the main flow on production
- [ ] Check third-party settings if auth or integrations changed (redirect URLs, webhooks, cron)

To cut a version, rename `## [Unreleased]` in the changelog to the version and date and add a new empty `## [Unreleased]` above it.

## 6. Done means

The change matches the product requirements; server-side validation and permission checks exist; loading, empty and error states are handled; important success and failure cases were tried; checks that could run were run and honestly reported; no unrelated code or unneeded dependency came along; the docs and changelog are updated; and, if a known security gap was fixed, its row in [SECURITY_GUIDELINES.md](SECURITY_GUIDELINES.md) is removed.
