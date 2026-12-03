# pg-query-diagnostician

A Claude skill for diagnosing PostgreSQL query problems.

## What's included

- `SKILL.md`: main instructions for the skill
- `explain-plan-cheatsheet.md`: reference for reading EXPLAIN plans
- `pgcron-supabase-gotchas.md`: pg_cron and Supabase pitfalls

## Structure

```
.claude-plugin/plugin.json
skills/pg-query-diagnostician/
├── SKILL.md
└── references/
```

## Installation

**Claude Code (personal skill):** copy `skills/pg-query-diagnostician` into `~/.claude/skills/`.

**Claude app:** ZIP the `pg-query-diagnostician` folder and upload it in the Skills settings.

## Example prompts

- "Why is this query slow?" (paste the query and its EXPLAIN output)
- "My pg_cron job isn't running. What should I check?"

## Note

Remove passwords, connection strings and client data before sharing queries or plans.
