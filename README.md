# Auditing Data Leakage in Time-Series Foundation Model Benchmarks

> How much does a forecasting model's benchmark score improve just because the test series was in its pretraining data?

**Live page:** https://tsfm-leakage-audit.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## Problem
Time-series foundation models (Chronos, Moirai, TimesFM, Lag-Llama) are pretrained on huge public collections and then evaluated zero-shot on benchmarks that often overlap that data. Naively comparing 'leaked' vs 'clean' series is confounded, because truly clean data only exists after release and differs in other ways.

## Goal
Put an upper bound on leakage inflation with two designs: (1) a natural experiment — series known to be in pretraining vs near-identical neighbours that aren't, with models that never saw either as a control; (2) a planting experiment — inject series at known repetition counts while fine-tuning small checkpoints and measure when memorisation appears.

## Repository layout
```
docs/GUIDEBOOK.md   architecture, data, evaluation plan, milestones
site/index.html     project page served on Render (static)
src/                implementation (added milestone by milestone)
experiments/        configs and run scripts
results/            outputs, tables and figures
render.yaml         Render static-site blueprint
```

## Quick start
```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
```

## Attribution
Independent re-implementation by Allwin Steve Paul J, using public data only. Inspired by the public abstract of University of Toronto MScAC project 1446-2 (partner: Unilever Horizon3 AI Labs). Not affiliated with or endorsed by Unilever Horizon3 AI Labs or the original project team.
