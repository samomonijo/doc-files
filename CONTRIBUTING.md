# Contributing

doc-files is a public repository of starter documentation. There are no other collaborators yet; the owner is `samomonijo`.

## What a good change looks like

- It improves a template for **any** project. Project-specific wording belongs in that project's own repository, not here.
- Placeholders stay in `[BRACKETS]` so they are easy to search for.
- **One fact, one home.** If a rule already lives in one file, link to it from the others.
- Templates describe what is true now. No history; that is for `CHANGELOG.md`.
- Keep it short and concrete: names, paths and rules, not marketing.

## Making a change

1. Branch from `main`.
2. Edit the template under `documentation/`.
3. If the change adds, removes or renames a file, update the tree in the root [README.md](README.md) and the tables in `documentation/README.md` and `documentation/AGENTS.md`.
4. Add one line under `## [Unreleased]` in `documentation/CHANGELOG.md` only if the change affects projects that already copied the templates.
5. Check that every relative link still resolves (for example with `grep -rn "](" documentation`).

By contributing you agree your change is released under the repository's MIT License. Files here are templates, not legal or compliance advice.
