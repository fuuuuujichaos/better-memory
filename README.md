# Better Memory V2

Better Memory V2 is an OpenClaw-native memory skill with a layered lifecycle:

- L1: native daily logs in `memory/YYYY-MM-DD.md`
- L2: structured sidecar summaries in `.openclaw-memory-os/l2/*.md`
- L3: weekly distilled block in `MEMORY.md`

It provides one-shot smart install, legacy migration planning, daily/weekly/monthly maintenance, and advisory monthly cleanup planning with optional confirmed apply.

## Skill Location

- `skills/better-memory/SKILL.md`

## Core Commands

```bash
python3 skills/better-memory/scripts/smart_install.py --workspace .
python3 skills/better-memory/scripts/run_daily_review.py --workspace .
python3 skills/better-memory/scripts/run_weekly_rollup.py --workspace .
python3 skills/better-memory/scripts/run_monthly_review.py --workspace .
python3 skills/better-memory/scripts/apply_monthly_cleanup.py --workspace . --rerollup
```

## Scheduling

Generate cron guidance:

```bash
python3 skills/better-memory/scripts/emit_cron_template.py --workspace .
```
