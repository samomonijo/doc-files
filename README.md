# doc-files

Starter documentation for any project.

Copy the `documentation/` folder into a new repository to start with a consistent, tested set of docs that humans and AI coding assistants can both follow.

## What is inside

```text
documentation/
├── README.md              project overview, quick start, env vars, doc index
├── AGENTS.md              rules for AI assistants and a code-rules cheat sheet
├── CLAUDE.md              one line (@AGENTS.md) so Claude Code loads AGENTS.md
├── CONTRIBUTING.md        how to make a change
├── LICENSE.md             proprietary license template (rename to LICENSE in your project)
├── CHANGELOG.md           Keep a Changelog format, starts at [Unreleased]
└── docs/
    ├── PRODUCT_REQUIREMENTS.md
    ├── SYSTEM_ARCHITECTURE.md
    ├── DATABASE_SCHEMA.md
    ├── API_DOCUMENTATION.md
    ├── SECURITY_GUIDELINES.md
    ├── UI_UX_GUIDELINES.md
    ├── DESIGN.md
    ├── DEVELOPMENT_WORKFLOW.md
    └── TESTING.md
```

The repository root also has `LICENSE` and a short `CONTRIBUTING.md` for this repo itself.

## How to use it

1. Copy the contents of `documentation/` to the root of your project (`README.md`, `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `CONTRIBUTING.md` and `LICENSE.md` at the root, `docs/` beside them).
2. Search for `[` placeholders and fill them in; delete sections that do not apply.
3. **Delete docs your project does not need.** `DATABASE_SCHEMA.md`, `API_DOCUMENTATION.md` and `UI_UX_GUIDELINES.md` and `DESIGN.md` are optional (no database, no API or no UI means no doc). Remove their rows from the tables in `README.md` and `AGENTS.md` too. The core set is `README.md`, `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `SECURITY_GUIDELINES.md`, `DEVELOPMENT_WORKFLOW.md` and `TESTING.md`.
4. Keep the rules that make it work: **one fact, one home**, **read the docs before the code**, and **every change updates the docs and the changelog**.

## Principles

- Each fact is written in exactly one file and linked from everywhere else.
- Docs describe what is true now; history belongs in the changelog.
- The server is the security boundary; the docs say who may do what.
- Never claim a check passed unless it ran; never run data-destroying commands without approval.

These files are templates, not legal or compliance advice. Adapt them to your stack and team.

## License

The templates in this repository are free to reuse under the [MIT License](LICENSE). The `LICENSE.md` template inside `documentation/` is a different thing: a proprietary license for *your* projects (owner and invited collaborators only, for the project's purpose only, unless you grant permission). Use it for private projects, or swap in an open-source license.
