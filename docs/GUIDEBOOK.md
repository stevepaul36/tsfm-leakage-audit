# Guidebook — Auditing Data Leakage in Time-Series Foundation Model Benchmarks

_Living design doc. Update it as each milestone lands._

## 1. Problem
Time-series foundation models (Chronos, Moirai, TimesFM, Lag-Llama) are pretrained on huge public collections and then evaluated zero-shot on benchmarks that often overlap that data. Naively comparing 'leaked' vs 'clean' series is confounded, because truly clean data only exists after release and differs in other ways.

## 2. Goal and success criteria
Put an upper bound on leakage inflation with two designs: (1) a natural experiment — series known to be in pretraining vs near-identical neighbours that aren't, with models that never saw either as a control; (2) a planting experiment — inject series at known repetition counts while fine-tuning small checkpoints and measure when memorisation appears.

**Done means:** every milestone below is merged, results in `results/` are reproducible from one command, and the project page shows real numbers with confidence intervals.

## 3. Architecture
```mermaid
flowchart LR
  A[(Pretraining corpora<br/>e.g. Chronos training mix)] --> B[Overlap finder<br/>hashing + metadata]
  B --> C[Leaked set]
  B --> D[Matched neighbours<br/>same region/frequency]
  C --> E[Zero-shot forecasts<br/>Chronos · Moirai · TimesFM]
  D --> E
  E --> F[Difference-in-differences<br/>vs unexposed control models]
  G[Planting runs<br/>1, 10, 100, 1000 copies] --> H[Memorisation curve]
  F --> R[Upper bound on inflation]
  H --> R
```

## 4. Components
| Component | Responsibility |
|---|---|
| Overlap finder | Locate benchmark series inside public pretraining mixes; match neighbours by geography/frequency/stats. |
| Forecast runner | Unified wrapper over several TSFM families, fixed context and horizon. |
| DiD analysis | Exposed-vs-neighbour gap for the exposed model minus the same gap for control models. |
| Planting | Continue pretraining small checkpoints with planted series at controlled counts. |
| Reporting | Loss (MASE/CRPS) with bootstrap CIs, memorisation curves. |

## 5. Data (public only)
- Public pretraining mixes and benchmarks: Chronos datasets (HF autogluon/chronos_datasets), GIFT-Eval, Monash archive, LOTSA.
- Weather/rain-gauge or electricity series with geographic neighbours (NOAA GHCN, UCI electricity).

## 6. Evaluation
- MASE and weighted quantile loss (CRPS)
- Difference-in-differences gap with 95% CI
- Exposure count at which planted series become detectable

Conventions shared across all my projects:
- Repeat each run (≥3 seeds or resamples) and report 95% confidence intervals.
- Log tokens, dollars and latency for every LLM call.
- Any LLM judge gets a human-labelled calibration sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 7. Milestones
1. **M1** – Overlap finder + matched dataset
2. **M2** – Zero-shot runs on 3–4 model families
3. **M3** – DiD analysis and CIs
4. **M4** – Planting experiment on small checkpoints
5. **M5** – Write-up with practical guidance for benchmark users

## 8. Tech stack
Python, PyTorch, GluonTS, chronos-forecasting, uni2ts (Moirai), TimesFM, pandas, statsmodels

## 9. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Public data is easier than the real enterprise setting | Say so plainly; design the pipeline so data swaps in through one loader |
| LLM API cost grows with sweeps | Cache every call by hash; small pilot before full runs; local models where possible |
| Unfair baselines | Change one component at a time; give the baseline the same reranker/budget |

## 10. How this connects to my background
Uses the same repeated-run, confidence-interval discipline as my benchmark suite and my forecasting work on the gubernatorial model.

## 11. Interview talking points
- What the bottleneck is and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability numbers alongside accuracy.

## 12. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1446-2 (partner: Unilever Horizon3 AI Labs). This is an independent re-implementation on public data; it is not affiliated with or endorsed by Unilever Horizon3 AI Labs.
