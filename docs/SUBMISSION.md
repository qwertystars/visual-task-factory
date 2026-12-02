# Submission: Visual Task Factory

Innodata AI Hackathon, Visual Task Factory track. Prepared 2026-12-01.

## Problem

Vision-language models read charts, clocks, tables and receipts, but a hand-built test set is slow to make, can leak into training data, and can carry wrong labels. We need visual questions whose answers are certainly right, in unlimited supply, and a bench that shows which visual factors break a model.

## What was built

Visual Task Factory generates synthetic images from a seeded spec and computes the answer from that same spec. No model writes an answer. Each item passes three checks before it enters a dataset: an independent re-derivation, pixel probes on the saved PNG, and ambiguity guards. The bench then runs any OpenAI-compatible vision endpoint, grades typed answers (label, number, time, order, yes or no), and reports accuracy by family, difficulty, question type and visual knob.

The current build has 9 task families and 3 difficulty levels, with a 405-item main set and a 195-item controlled sweep set over 6 families. All numbers are in `docs/RESULTS.md`.

## How it works in one pass

1. **Generate.** A master seed is hashed per item into a spec (bar values, clock time, shape positions, receipt lines, chart and table data). The image is rendered from the spec and the answer is computed from the spec.
2. **Verify.** A separate verifier recomputes the answer with different code. Pixel probes confirm the image shows the spec. Ambiguity guards drop items that a careful person could misread (near-tied bars, overlapping hands, tied maxima). Rejected candidates are counted in `generation.json`.
3. **Run.** `vtf run` sends each image and question to any OpenAI-compatible endpoint and stores the reply. Runs resume after a crash.
4. **Grade.** Typed checkers turn a free-text reply into a value and tag each miss as correct, near miss, wrong or unparseable.
5. **Report.** `vtf report` writes `REPORT.md` and `index.html` with accuracy by family, difficulty, question type and knob, plus heatmaps and failure samples.

`vtf validate` repeats steps 1 and 2 on a finished dataset, including byte-identical regeneration and a grader self-test: the true answer must pass and a corrupted answer must fail.

## Requirement to file map

| Requirement | Where it lives |
|---|---|
| Source code | `src/vtf/`: `generate.py`, `families/` (9 families), `verify.py`, `check.py`, `run.py`, `report.py`, `validate.py`, `sweep.py` |
| Setup | `README.md` (Setup and Docker sections), `pyproject.toml`, `uv.lock`, `Dockerfile` |
| Docker | `Dockerfile`, `docs/DOCKER-EVIDENCE.md` (real build and test run) |
| Sample outputs | `samples/main/` and `samples/sweep/`: `items.jsonl`, `images/`, `preds/`, `graded/`, `report/REPORT.md`, `report/index.html` |
| Run output layout | `runs/` is created by the commands and is not committed; each run holds `items.jsonl`, `generation.json`, `images/`, `preds/`, `graded/` and `report/` |
| Validation evidence | `docs/RESULTS.md` (full tables), `docs/VERIFY-REPORT.md` (independent re-check), `docs/WRITEUP.md` (what was checked) |
| Technical explanation | `docs/WRITEUP.md` |
| Demo video | `docs/media/vtf-demo-v2.mp4`, with poster at `docs/img/video-poster.png` |

## How the judging criteria are addressed

| Criterion | How it is met | File pointer | One real number |
|---|---|---|---|
| Working Implementation (25%) | One command builds a dataset, validates it, runs the oracle and random baselines, and writes a report. The full benchmark path is the same code. | `src/vtf/generate.py`, `scripts/demo.sh` | 405 items generated and validated end to end |
| Accuracy & Validation (25%) | Every answer is re-derived by a separate verifier and checked by pixel probes. `vtf validate` regenerates and re-checks the whole set. | `docs/RESULTS.md`, `src/vtf/validate.py` | 405/405 on every validation check |
| Meaningful Variation (20%) | 9 families x 3 difficulties, plus a sweep that holds content fixed and changes one visual knob at a time. | `src/vtf/families/`, `src/vtf/sweep.py` | Chart plus table together: chart_table scores 24%, 33% and 7% |
| Originality & Engineering (15%) | Answers come from the spec, never from a model. Two independent check layers run before grading, and determinism is tested byte for byte. | `src/vtf/verify.py`, `scripts/determinism.sh` | 270/270 items and 273 files SHA-256 identical across two generations |
| Practical Impact & Clarity (15%) | Any OpenAI-compatible endpoint plugs in; the README has a three-command quick start; the demo shows the full pass in 84 seconds. | `src/vtf/run.py`, `README.md` | Oracle 100%, random 10% on the 405-item set |

## Quick start

```bash
uv sync
scripts/demo.sh
scripts/determinism.sh runs/det 7 10
```

The first command installs the locked environment. The second builds 81 items, validates them, runs the oracle and random baselines, and writes a report. The third generates the same data twice, validates both copies, and compares every PNG and JSON file byte for byte.

## Limits and next steps

- Only small open models were run, on CPU with llama.cpp: Qwen2.5-VL 3B, Gemma 3 4B and SmolVLM2 2.2B. The bench accepts hosted models but no cloud model was tested.
- Photographed realism is simulated (paper, skew, perspective, light, grain, fade, dropout). It is not collected from a real camera.
- Tolerances for estimated values on unlabelled axes are set by hand per question type.
- Clocks and tables sit near the floor for all three models: clock 2% each, table/col_sum 0% each. That says what these models cannot do at this size; it does not yet say why.
- Next: more families (maps, flowcharts, floor plans), multi-image questions, a human baseline, and per-model difficulty calibration so a set can sit near a target accuracy.

## Repository hygiene

Checked on 2026-12-01 before hand-off. Four scans over every tracked text file returned no matches:

- Unicode dashes: no en dash or em dash character.
- Absolute paths: no home directory path.
- Internal working words: none from the development process (no planning notes, process files or internal tooling names).
- Secrets: no environment, secret, credential, token or key files are tracked, and no token values are present.

The scans skip binary files, so PNG and MP4 bytes are not read as text. `runs/` and local run state are in `.gitignore`. No planning notes, process files, tool logs or checkout state are tracked. The only binary assets added for submission are the demo video and its poster.
