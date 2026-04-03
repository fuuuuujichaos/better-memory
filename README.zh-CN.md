# Better Memory（中文）

[English](README.en.md) | [**中文**](README.zh-CN.md)

## 项目概览

Better Memory 是面向 Claw 的原生记忆增强层。  
它不会替换 OpenClaw 原生记忆，而是在其基础上做结构化沉淀：
- **L1**：`memory/YYYY-MM-DD.md` 原生日志
- **L2**：sidecar 结构化摘要
- **L3**：写回 `MEMORY.md` 托管区块的周级长期记忆

## 适用前提

本项目面向 Claw/OpenClaw 工作区使用场景。

需要：
- `python3`
- 能运行 Claw/OpenClaw 记忆任务的工作区上下文

建议工作区具备：
- `memory/`
- `MEMORY.md`

## 核心架构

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

## 30 秒快速上手

最小启动流程：

```bash
python3 skills/better-memory/scripts/smart_install.py --workspace .
python3 skills/better-memory/scripts/emit_cron_template.py --workspace .
```

## 完整流程

推荐执行顺序：

```bash
python3 skills/better-memory/scripts/run_daily_review.py --workspace .
python3 skills/better-memory/scripts/run_weekly_rollup.py --workspace .
python3 skills/better-memory/scripts/run_monthly_review.py --workspace .
python3 skills/better-memory/scripts/apply_monthly_cleanup.py --workspace . --rerollup
```

需要时可显式写入 L1 结构化条目：

```bash
python3 skills/better-memory/scripts/capture_memory.py --workspace . \
  --kind value --axis good --topic tone --statement "keep responses concise"
```

## 推荐工作区目录结构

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

## 能力边界

- 分类体系固定为 `experience / value / standard`。
- 月度流程默认只生成报告与计划，不自动执行清理。
- 仅当你启用了计划动作，`apply_monthly_cleanup.py` 才会改写条目。
- 执行 apply 后会生成 `apply-summary-*.md` 摘要。
- 不引入外部数据库，继续以原生文件记忆为主。

## 许可证

本项目采用 MIT License，详见 [LICENSE](LICENSE)。
