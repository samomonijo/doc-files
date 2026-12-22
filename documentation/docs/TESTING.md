# Testing

How [PROJECT] is checked, and what to do when a check fails. For the full change process see [DEVELOPMENT_WORKFLOW.md](DEVELOPMENT_WORKFLOW.md).

## 1. Status

[State the test runner and whether any tests exist yet. Example: "Vitest is installed. No tests are written yet." A passing run with zero tests proves nothing; say so.]

| Check | Command |
|---|---|
| Type check | `[command]` |
| Lint | `[command]` |
| Tests | `[command]` |
| Production build | `[command]` (packaging only, never a substitute for the type check) |

## 2. When a check or test fails: root cause first

A failing check is information about a real problem. The goal is correct software, not a green result.

1. **Reproduce** the failure and read the whole error.
2. **Find the cause.** Ask why it fails until the answer is a fact about the code, data or environment, not a guess.
3. **Say what the cause is** in the report, in plain words.
4. **Fix the cause**, not the symptom.
5. **Add a regression test** that fails without the fix.
6. **Run the full set of checks** again and report real results.

Never do any of these to make a check pass:

- Skip, delete, comment out or `.only` a test.
- Loosen an assertion, widen a type to `any`, add `@ts-ignore` or turn off a lint rule.
- Add a retry, a sleep or a try/catch that hides the failure.
- Mock away the code that is actually failing.

Change a test only when the test itself is wrong, and say why. If the cause cannot be found after two honest attempts, stop and report what was tried.

## 3. Where tests live and how they are named

- [Next to the code they cover, or in a `tests/` folder.]
- One behaviour per test, named for the behaviour: `rejects an expired token`, not `test 1`.
- Tests never call real paid APIs, the production database or the network. Pass fakes in, or test pure functions.

## 4. What to cover first

Highest risk and cheapest to test, in order:

1. [Input validation and parsing of untrusted data.]
2. [Authorization: a user can only touch their own data.]
3. [Money, scoring or other calculations.]
4. [Anything that has broken before.]

## 5. Not covered by automated checks

[List the flows that must be tried by hand after a change: sign-in, payments, uploads, the main user journey.]
