# Better Memory
### for Claw / OpenClaw Workspace Memory

## 项目简介 / What It Is
**中文**  
Better Memory 是一个面向 Claw 的原生记忆增强项目。它不替换 OpenClaw 的原生记忆机制，而是在其基础上增加结构化蒸馏流程：  
- L1：原生 `memory/YYYY-MM-DD.md` 日志  
- L2：独立 sidecar 结构化总结  
- L3：写回 `MEMORY.md` 的高层长期记忆

**English**  
Better Memory is a Claw-oriented native memory enhancement project. It does not replace OpenClaw native memory; it layers a structured distillation workflow on top of it:  
- L1: native daily logs in `memory/YYYY-MM-DD.md`  
- L2: structured sidecar summaries  
- L3: high-level long-term memory written back to `MEMORY.md`

## 适用前提 / Prerequisites
**中文**  
本项目适用于 Claw / OpenClaw 工作区场景，默认在含 `memory/` 与 `MEMORY.md` 的 workspace 内运行。  
需要：
- `python3`
- Claw/OpenClaw 运行环境（用于触发日/周/月任务）

**English**  
This project is intended for Claw/OpenClaw workspace usage, typically where `memory/` and `MEMORY.md` exist in the workspace.  
Requires:
- `python3`
- Claw/OpenClaw runtime context (for daily/weekly/monthly task execution)

## 核心架构 / Core Architecture
**中文**  
核心流程是 `L1 -> L2 -> L3`，并通过日/周/月任务维护质量与规模。

**English**  
The core flow is `L1 -> L2 -> L3`, maintained by daily/weekly/monthly routines for quality and scale control.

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

## 30 秒快速上手 / 30-second Quick Start
**中文（最小路径）**  
1. 智能安装  
2. 生成调度模板

**English (minimal path)**  
1. Smart install  
2. Generate scheduling template

```bash
python3 skills/better-memory/scripts/smart_install.py --workspace .
python3 skills/better-memory/scripts/emit_cron_template.py --workspace .
```

## 进阶工作流 / Full Workflow
**中文**  
日常推荐顺序：
1. L1 -> L2 每日回顾  
2. L2 -> L3 每周抽象  
3. 每月生成冲突/膨胀审阅报告  
4. 启用计划中已确认动作后执行清理并重新汇总

**English**  
Recommended operational sequence:
1. Daily L1 -> L2 review  
2. Weekly L2 -> L3 rollup  
3. Monthly conflict/bloat advisory review  
4. Apply only confirmed cleanup actions and re-roll up

```bash
python3 skills/better-memory/scripts/run_daily_review.py --workspace .
python3 skills/better-memory/scripts/run_weekly_rollup.py --workspace .
python3 skills/better-memory/scripts/run_monthly_review.py --workspace .
python3 skills/better-memory/scripts/apply_monthly_cleanup.py --workspace . --rerollup
```

## 输出文件说明 / Generated Artifacts
**中文**  
关键输出目录：

**English**  
Primary generated artifacts:

```text
memory/
  YYYY-MM-DD.md                    # L1 native entries
MEMORY.md                          # L3 managed long-term memory block
.openclaw-memory-os/
  config.json                      # runtime configuration
  state.json                       # cursors and last-run metadata
  l2/
    experience.md
    value.md
    standard.md
    summary.json
  reviews/
    YYYY-MM-DD.md
    monthly-YYYY-MM.md
    monthly-YYYY-MM-plan.json
    apply-summary-YYYYMMDD-HHMMSS.md
  cron-template.txt
```

## 能力边界 / Current Scope
**中文**  
- 使用 `experience / value / standard` 三类结构化记忆。  
- 每月流程默认只产出报告与计划，不自动改写记忆。  
- 只有启用的计划动作才会被 `apply_monthly_cleanup.py` 执行。  
- 不引入外部数据库，保持原生文件体系。

**English**  
- Structured memory taxonomy is `experience / value / standard`.  
- Monthly flow is advisory by default; no automatic memory rewrites.  
- Only enabled plan actions are executed by `apply_monthly_cleanup.py`.  
- No external database is introduced; native file-based memory remains primary.

## 许可证 / License
**中文**  
本项目采用 MIT License，详见 [LICENSE](LICENSE)。

**English**  
This project is licensed under the MIT License. See [LICENSE](LICENSE).
