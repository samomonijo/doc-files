# Database Schema

What each table is for, the rules the database enforces, and how data is protected. The schema files are the source of truth for exact columns and types; this document does not copy them, so it cannot go out of date when a column is added.

## 1. Principles

- [Database engine], accessed only through [ORM / data layer] at [path].
- [Id strategy]. [Who owns accounts: auth provider table or own users table].
- Every table that holds user data has an owner column and, where the database supports it, access policies.
- No derived or summary tables unless approved; compute numbers from source tables.

## 2. Tables

| Table | Purpose | Schema file |
|---|---|---|
| `[table]` | [What a row means; key constraints] | `[path]` |

Enums and shared constants: [list and where they live].

## 3. Relationships

```text
[user] ─┬─ [table A] ── [table B]
        └─ [table C]
```

State delete behaviour (cascade, set null, restrict) for each relationship that matters.

## 4. Access control

For each table: who may read, insert, update and delete, and where it is enforced (code checks, row-level policies, or both).

## 5. Applying schema changes

1. Edit the schema files.
2. Review the generated change. Anything that drops, renames or retypes a column, or could delete rows, needs the owner's approval and a backup first.
3. Apply it with `[command]`. Never use an option that wipes data.
4. Update this document.
5. Say in your report that the change must be applied to the live database, and whether it is data-safe.
