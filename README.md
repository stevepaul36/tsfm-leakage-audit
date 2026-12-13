# Auditing Data Leakage in Time-Series Foundation Model Benchmarks

> How much does a forecasting model's benchmark score improve just because the test series was in its pretraining data?

**Live page:** https://tsfm-leakage-audit.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## What this project is
Time-series foundation models (Chronos, Moirai, TimesFM) are pretrained on huge public collections of time series and then 'tested' on benchmarks that may overlap that training data. If a test series was in training, the score may be inflated, like a student who saw the exam. This project measures how much that inflation actually is. It compares forecasts on series the model saw against near-identical neighbours it didn't, uses models that saw neither as a control, and plants copies of series into a small fine-tune to see how many exposures memorisation needs.

## How my version differs from the original
The original used rain-gauge records with Chronos. Mine uses a different domain (electricity/energy demand or road traffic, whichever has verified overlap with a model's published training list), and the smallest open checkpoints so everything runs on a laptop GPU.

## Plan
Do the natural experiment first: it's a full result on its own. Add planting with the tiny model as the second figure.

**First deliverable (MVP):** The DiD estimate with CIs for 2 model families and a clear 'how much does leakage inflate the score' sentence.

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
Independent project by Allwin Steve Paul J on different open data. Inspired by the public abstract of University of Toronto MScAC project 1446-2 (partner: Unilever Horizon3 AI Labs). Not affiliated with or endorsed by Unilever Horizon3 AI Labs or the original project team.
