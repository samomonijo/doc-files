# [PROJECT NAME]

[One or two sentences: what it is and who it is for.]

Live app: [URL, or "not deployed yet"]

## What it does

| Who | Can do |
|---|---|
| **[Role]** | [Main capabilities] |

Full detail: [docs/PRODUCT_REQUIREMENTS.md](docs/PRODUCT_REQUIREMENTS.md).

## Quick start

You need [runtime and version], [package manager], and [external services].

```bash
git clone [REPO URL]
cd [PROJECT]
npm install
cp .env.example .env   # fill in the values (table below)
[apply the database schema]
npm run dev
```

### Environment variables

Put these in `.env` (git-ignored). Never put a secret in a variable that is exposed to the browser.

| Variable | Needed for | Secret? |
|---|---|---|
| `DATABASE_URL` | Database connection | Yes |
| `[NAME]` | [Purpose] | [Yes/No] |

Every variable here must also be in `.env.example` (placeholders only) and in your hosting settings.

## Scripts

| Command | What it does |
|---|---|
| `[npm run dev]` | Dev server |
| `[npm run build]` | Production build |

State which checks (type check, lint, tests) exist and which do not. See [docs/TESTING.md](docs/TESTING.md) and [docs/DEVELOPMENT_WORKFLOW.md](docs/DEVELOPMENT_WORKFLOW.md).

## Deploying

[Where it deploys from, the steps, and any scheduled jobs or plan limits.]

## Documentation

Each fact lives in one place. Start here:

| If you want to know… | Read |
|---|---|
| What the product does and for whom | [docs/PRODUCT_REQUIREMENTS.md](docs/PRODUCT_REQUIREMENTS.md) |
| How the system fits together | [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md) |
| What each table holds and how data is protected | [docs/DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md) |
| Which function/endpoint does what, and who may call it | [docs/API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md) |
| Who may do what, and known security gaps | [docs/SECURITY_GUIDELINES.md](docs/SECURITY_GUIDELINES.md) |
| Look and feel, accessibility, UI states | [docs/UI_UX_GUIDELINES.md](docs/UI_UX_GUIDELINES.md) |
| Colour, type, spacing and motion tokens | [docs/DESIGN.md](docs/DESIGN.md) |
| How to make, check, ship and release a change | [docs/DEVELOPMENT_WORKFLOW.md](docs/DEVELOPMENT_WORKFLOW.md) |
| How we test, and what to do when a test fails | [docs/TESTING.md](docs/TESTING.md) |
| Code rules and instructions for AI assistants | [AGENTS.md](AGENTS.md) |
| What changed and when | [CHANGELOG.md](CHANGELOG.md) |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Read [AGENTS.md](AGENTS.md) first: every change must update the docs and the changelog.

## License

See [LICENSE.md](LICENSE.md) (rename it to `LICENSE`), or replace it with the license you choose.
