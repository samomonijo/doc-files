# API Reference

[Say what the interface is: server functions, REST, GraphQL.] This file is an index: what each operation is for and who may call it. For inputs and return types, open the file named in the table. The code is the contract, so types are not copied here.

Do not add public APIs, webhooks or WebSockets without the owner's approval.

## 1. Conventions

- How success and failure are returned (for example: return data directly, throw `Error` with a user-safe message).
- Validate all input with a schema. Authenticate, check the role, then check ownership. See [SECURITY_GUIDELINES.md](SECURITY_GUIDELINES.md).
- Errors must be safe to show: no SQL, stack traces, credentials or provider responses. Log details server-side.
- Path prefix in the tables below is `[src/...]`. "Own" means the operation only reads or changes the caller's own rows.

## 2. Operations

### [Area] (`[folder]`)
| Operation | File | Method | Who | Purpose |
|---|---|---|---|---|
| `[name]` | `[file]` | GET/POST | [public / signed-in / role], [rate limited?] | [One line] |

## 3. Non-browser routes

| Route | Caller | Auth | Purpose |
|---|---|---|---|
| `[path]` | [cron / webhook] | [bearer secret / signature] | [what] |
