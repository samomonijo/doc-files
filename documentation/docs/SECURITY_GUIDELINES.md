# Security Guidelines

The rules the code must follow, who may do what, and the known gaps. Gaps in section 8 are defects to fix, not behaviour to copy.

## 1. Core rules

1. **The server is the security boundary.** Hidden buttons, route redirects and layout guards are convenience only. Every protected operation authenticates, checks the role, then checks ownership.
2. Take the user id and role from the verified session, never from request input. Never trust a client-sent user id, role, price, score or other computed value.
3. If the database offers row-level security, treat it as a second layer; code checks come first. Use the least-privileged database role that works.
4. Secrets stay on the server. Nothing secret goes in a browser-exposed variable, a log line or a response. Rotate any secret that leaks.
5. Do not write custom password or session handling; use the auth provider.
6. Every error shown to a user is safe: no SQL, stack trace, path, credential or provider response. Log details server-side.
7. Browser requests to server operations pass an origin/CSRF check. Routes not called by the app (cron, webhooks) use a bearer secret or signature instead and fail closed when it is unset.

## 2. Authentication and sessions

- How roles are decided and where. A user with no role has no access.
- Password rules and what re-authentication is needed for sensitive changes.
- Whether sign-up and sign-in errors may reveal that an account exists, and the rate limit that goes with it.
- How privileged accounts (admin) are created. There should be no public sign-up for them.

## 3. Who may do what

| Resource | [Role A] | [Role B] | Signed out |
|---|---|---|---|
| [Resource] | read/update own | read all | none |

Every operation must enforce its row. On denial return a short safe message and do not reveal whether someone else's record exists.

## 4. Uploads and stored content

- Allowed types, maximum size, and how the real type is checked (from the bytes, not the browser-provided type).
- Where files are stored, whether the bucket is private, and how links are signed and how long they last.
- Path rules that stop one user writing into another's folder.
- Render user content as text or sanitized Markdown. Never use raw HTML injection for stored content.

## 5. Fetching URLs and calling AI

- When the server fetches a user-supplied URL: allow only http/https, resolve the host and refuse private, loopback and link-local addresses (SSRF), re-check after redirects, and cap size and time.
- AI calls happen only on the server; keys never reach the browser. Treat prompts built from user text as untrusted. Ask for structured output, validate it with a schema, reject malformed output, and never show provider errors.
- Rate limit anything that calls a paid or quota-limited API.
- No additional AI provider or paid fallback without approval.

## 6. Validation, secrets and abuse limits

**Validation.** A schema on every operation input: required fields, lengths, formats, pagination (positive and capped), and any client-supplied id.

**Secrets.** Variables are listed in [README.md](../README.md#environment-variables). Never commit real values; `.env.example` holds placeholders only.

**Abuse.** Rate limit public and expensive operations by user and IP. Prevent repeated requests from creating duplicate records. Cap pagination. Do not load whole tables on request paths.

## 7. Dependencies

Add a dependency only when needed. Review new packages before installing. Keep the lockfile committed. Run the ecosystem's audit command before a release and record anything unfixed in section 8.

## 8. Known gaps

| ID | Gap | Risk | Planned fix |
|---|---|---|---|
| G1 | [Describe] | [Impact] | [Fix] |

Remove a row in the same change that fixes it.

## 9. Check before release

- [ ] Signed-out users cannot call any protected operation.
- [ ] A user of one role cannot call another role's operations.
- [ ] A user cannot read or change another user's data.
- [ ] No secret appears in the browser bundle; cron/webhook routes reject calls without the secret.
- [ ] Row-level security (if used) is enabled on every table and matches section 3.
- [ ] Errors and logs show no secrets or internals.
- [ ] Rate limits are in place on public and AI-backed operations.
