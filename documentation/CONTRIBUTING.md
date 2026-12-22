# Contributing

[PROJECT] is [private / open]. [Who may contribute. If there are no collaborators yet, say so.]

## Before you start

1. Read [AGENTS.md](AGENTS.md). It has the code rules, and it applies to people and AI assistants alike.
2. Read the docs your change touches (index in [README.md](README.md)) before opening any code.
3. If the change needs a new feature, table, column or service, ask the owner first.

## Making a change

1. Branch from `main`: `git switch -c short-description`.
2. Make the smallest change that does the job. Do not refactor unrelated code.
3. Run the checks and fix what they find: `[type check]`, `[lint]`, `[tests]`.
4. Update the docs and add one line under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md) (AGENTS.md section 4 says which doc owns which fact).
5. Open a pull request. Say what changed, why, which checks you ran and their real results.

## When a check or test fails

Find the root cause and fix that. Do not weaken, skip or delete the check to get a green result. Details: [docs/TESTING.md](docs/TESTING.md).

## Never

- Commit secrets or `.env*` files.
- Run a database command that deletes or overwrites data. If a change would lose data, stop and report it.
- Say a check passed unless you ran it and saw it pass.
