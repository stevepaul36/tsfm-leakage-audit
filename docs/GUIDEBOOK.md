# Guidebook — Auditing Data Leakage in Time-Series Foundation Model Benchmarks

_Living design doc. Update it as each milestone lands._

## 1. The project in plain words
Time-series foundation models (Chronos, Moirai, TimesFM) are pretrained on huge public collections of time series and then 'tested' on benchmarks that may overlap that training data. If a test series was in training, the score may be inflated, like a student who saw the exam. This project measures how much that inflation actually is. It compares forecasts on series the model saw against near-identical neighbours it didn't, uses models that saw neither as a control, and plants copies of series into a small fine-tune to see how many exposures memorisation needs.

## 2. What I'm building
Put an upper bound on leakage inflation with two designs: (1) a natural experiment — series known to be in pretraining vs near-identical neighbours that aren't, with models that never saw either as a control; (2) a planting experiment — inject series at known repetition counts while fine-tuning small checkpoints and measure when memorisation appears.

## 3. How my version differs from the original
The original used rain-gauge records with Chronos. Mine uses a different domain (electricity/energy demand or road traffic, whichever has verified overlap with a model's published training list), and the smallest open checkpoints so everything runs on a laptop GPU.

The original project (University of Toronto MScAC, partner Unilever Horizon3 AI Labs) is the inspiration only. **Datasets, domain and implementation here are my own choices**, and no results from the original are reused or claimed.

## 4. Approach options
| Option | What it is |
|---|---|
| **Natural experiment (recommended core)** | Forecast exposed series and matched neighbours with Chronos-Bolt (tiny/small), Moirai-small and a model trained on other data. Difference-in-differences gives the leakage effect with a control. |
| **Planting experiment** | Fine-tune Chronos-Bolt-tiny on a mix with chosen series repeated 1, 10, 100 or 1000 times; measure when the planted series' error drops sharply. |
| **Metrics** | MASE and weighted quantile loss, bootstrap 95% CIs over series. |

**Recommended path:** Do the natural experiment first: it's a full result on its own. Add planting with the tiny model as the second figure.

## 5. Architecture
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

| Component | Responsibility |
|---|---|
| Overlap finder | Locate benchmark series inside public pretraining mixes; match neighbours by geography/frequency/stats. |
| Forecast runner | Unified wrapper over several TSFM families, fixed context and horizon. |
| DiD analysis | Exposed-vs-neighbour gap for the exposed model minus the same gap for control models. |
| Planting | Continue pretraining small checkpoints with planted series at controlled counts. |
| Reporting | Loss (MASE/CRPS) with bootstrap CIs, memorisation curves. |

## 6. Open data
- The training-data lists published with Chronos (autogluon/chronos_datasets) and Moirai (LOTSA). Use them to find benchmark series that are certainly in pretraining.
- Matched 'unseen' neighbours from the same source, for example other meters or sensors from the same public dataset (Monash archive / UCI electricity / PeMS traffic) that are not in the training list. Verify this by hashing.

Check each dataset's licence before redistributing anything. Keep raw data out of git (`data/raw/` is ignored) and commit only download scripts.

## 7. Zero-cost plan
Free: open checkpoints run on the RTX 3060 (install the CUDA build of torch); datasets are open; no API calls.

Shared rules across my projects:
- **Local first.** Ollama with Qwen3-4B / Llama-3.2-3B (Q4) fits the 6 GB RTX 3060. Install the CUDA build of torch for GPU work.
- **Free tiers second.** Gemini API free tier or OpenRouter `:free` models, with a hard cap on calls in code. Check current free-tier limits before a run.
- **Cache every LLM call** (hash of model + prompt → response on disk), so reruns cost nothing.
- **Pilot first**: 20 questions end to end before any full run.

## 8. How it's measured
- MASE and weighted quantile loss (CRPS)
- Difference-in-differences gap with 95% CI
- Exposure count at which planted series become detectable

Conventions:
- Repeat runs (≥3 seeds or bootstrap resamples) and report 95% confidence intervals.
- Log tokens and latency for every model call.
- Any LLM judge gets a human-checked sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 9. Scope and timeline (about 5 working days)
**MVP, the version I show companies:** The DiD estimate with CIs for 2 model families and a clear 'how much does leakage inflate the score' sentence.

**Stretch, only if time remains:** The planting curve; a third model family.

Full milestone list:
1. **M1** – Overlap finder + matched dataset
2. **M2** – Zero-shot runs on 3–4 model families
3. **M3** – DiD analysis and CIs
4. **M4** – Planting experiment on small checkpoints
5. **M5** – Write-up with practical guidance for benchmark users

## 10. Tech stack
Python, PyTorch (CUDA), chronos-forecasting, uni2ts (Moirai), GluonTS, pandas, statsmodels

## 11. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Open data is easier than a real enterprise setting | Say so plainly; one loader interface so other data swaps in |
| Free-tier limits or rate limits | Cache, pilot small, local model as fallback |
| Unfair baselines | Change one component at a time; give baselines the same reranker/budget |
| Running out of time | Ship the MVP first; stretch goals are optional |

## 12. How this connects to my background
Uses the same repeated-run, confidence-interval discipline as my benchmark suite and my forecasting work on the gubernatorial model.

## 13. Interview talking points
- What the bottleneck was and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability alongside accuracy.
- What I'd do with the company's real data, and why my open-data result is still informative.

## 14. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1446-2 (partner: Unilever Horizon3 AI Labs). This is an independent implementation on different open data; it is not affiliated with or endorsed by Unilever Horizon3 AI Labs.
