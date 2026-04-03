# Better Memory (English)

[**English**](README.en.md) | [中文](README.zh-CN.md)

## What It Is

Better Memory is a Claw-oriented native memory enhancement layer.
It does not replace OpenClaw memory; it structures and distills it:
- **L1**: native daily logs in `memory/YYYY-MM-DD.md`
- **L2**: sidecar structured summaries
- **L3**: weekly distilled long-term memory in managed block of `MEMORY.md`

## Prerequisites

This project is designed for Claw/OpenClaw workspace usage.

Required:
- `python3`
- A workspace context where Claw/OpenClaw runs memory tasks

Expected workspace memory files:
- `memory/`
- `MEMORY.md`

## Core Architecture

```mermaid
flowchart LR
  L1["L1: Native Daily Logs\nmemory/YYYY-MM-DD.md"] --> D["Daily Review\nrun_daily_review.py"]
  D --> L2["L2: Sidecar Summaries\n.openclaw-memory-os/l2/*.md"]
  L2 --> W["Weekly Rollup\nrun_weekly_rollup.py"]
  W --> L3["L3: Managed Block in MEMORY.md"]
  L2 --> M["Monthly Review\nrun_monthly_review.py"]
  M --> R["Report: monthly-YYYY-MM.md"]
  M --> P["Plan: monthly-YYYY-MM-plan.json"]
  P --> A["Confirmed Apply\napply_monthly_cleanup.py"]
  A --> S["apply-summary-*.md"]
  A --> W
```

## 30-second Quick Start

Minimal bootstrap:

```bash
python3 skills/better-memory/scripts/smart_install.py --workspace .
python3 skills/better-memory/scripts/emit_cron_template.py --workspace .
```

## Full Workflow

Recommended operation sequence:

```bash
python3 skills/better-memory/scripts/run_daily_review.py --workspace .
python3 skills/better-memory/scripts/run_weekly_rollup.py --workspace .
python3 skills/better-memory/scripts/run_monthly_review.py --workspace .
python3 skills/better-memory/scripts/apply_monthly_cleanup.py --workspace . --rerollup
```

Capture typed L1 entries when needed:

```bash
python3 skills/better-memory/scripts/capture_memory.py --workspace . \
  --kind value --axis good --topic tone --statement "keep responses concise"
```

## Recommended Workspace Layout

```text
<workspace>/
├── memory/
│   └── YYYY-MM-DD.md
├── MEMORY.md
├── AGENTS.md
├── HEARTBEAT.md
└── .openclaw-memory-os/
    ├── config.json
    ├── state.json
    ├── cron-template.txt
    ├── l2/
    │   ├── experience.md
    │   ├── value.md
    │   ├── standard.md
    │   └── summary.json
    └── reviews/
        ├── YYYY-MM-DD.md
        ├── monthly-YYYY-MM.md
        ├── monthly-YYYY-MM-plan.json
        └── apply-summary-YYYYMMDD-HHMMSS.md
```

## Current Scope

- Taxonomy is `experience / value / standard`.
- Monthly process is advisory by default (report + plan generation).
- No automatic cleanup runs unless plan actions are explicitly enabled.
- `apply_monthly_cleanup.py` writes an execution summary in `apply-summary-*.md`.
- No external memory database is introduced; file-based native memory stays primary.

## License

MIT License. See [LICENSE](LICENSE).
