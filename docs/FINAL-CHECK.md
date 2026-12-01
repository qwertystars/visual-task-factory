# Final check: vtf-final

- Date: 2026-12-01 (UTC)
- Branch: `vtf-final`, created from `v2-cpu-eval` at `5ea1743`
- Merged in order: `vtf-verify`, `vtf-docker`, `vtf-submit`
- Tree state at the end: `git status` empty, `runs/` is ignored
- Logs and stills: `/data/projects/hackathons/innodata-wt-final-out/`

## Commits on vtf-final since origin/main

```
33a8e23 Gitignore: keep .omo state out of the tree
fb61202 Docs: mark the submission note as prepared, add evidence pointers
762da30 README: point at Docker and verification evidence, name the six checks
853c9e5 Merge vtf-submit: v2 README, SUBMISSION.md, PLAN cleanup, demo video and poster
17135a7 Merge vtf-docker: Dockerfile RESULTS.md copy and real build evidence
69450b7 Merge vtf-verify: independent verification report
0893bc6 Verify: independent re-check of v2 claims, evidence report
91efcb4 Docs: Docker evidence, real build and container run for vtf:submit
b3ec054 Docker: copy docs/RESULTS.md so the demo video test passes in the image
f1d517c Docs: say the sweep covers 6 families
2241929 Docs: label the demo video benchmark numbers as v1
f58a4e6 Docs: mark the old plan superseded and correct stale facts
e354835 Docs: judge-facing submission note
94e1296 Docs: v2 results and demo video in the README
5ea1743 Write-up: v2 eval results, all 9 families, determinism, demo video
133b965 Results: v2 9-family CPU eval, 405-item main set and 195-item sweep
```

## What changed against origin/main

`origin/main` is at `ae48512`. This branch adds the v2 results and write-up (two commits already on the base), the three lane merges, and three small doc and ignore fixes.

```
 .dockerignore                 |   2 +-
 .gitignore                    |   2 +
 Dockerfile                    |   1 +
 README.md                     |  35 ++++-
 docs/DOCKER-EVIDENCE.md       | 140 +++++++++++++++++
 docs/PLAN.md                  |   7 +-
 docs/RESULTS.md               | 344 +++++++++++++++++++++++++-----------------
 docs/SUBMISSION.md            |  75 +++++++++
 docs/VERIFY-REPORT.md         | 247 ++++++++++++++++++++++++++++++
 docs/WRITEUP.md               |  93 +++++-----
 docs/img/heatmap-v2-main.png  | Bin 0 -> 95457 bytes
 docs/img/heatmap-v2-sweep.png | Bin 0 -> 50120 bytes
 docs/img/video-poster.png     | Bin 0 -> 438330 bytes
 docs/media/vtf-demo-v2.mp4    | Bin 0 -> 3398500 bytes
 14 files changed, 759 insertions(+), 187 deletions(-)
```

Product code, grader, verifier, probes and tests are unchanged against `origin/main`. The only non-doc edits are `.dockerignore` (keep `docs/img` out instead of all of `docs`), the Dockerfile line that copies `docs/RESULTS.md` into the image so the demo video test can read it, and `.gitignore`.

## Fresh proof on this tree

All commands below were run in `/data/projects/hackathons/innodata-wt-final` on this tree.

### 1. Install from the lock file

```
$ uv sync --frozen
Using CPython 3.12.3 interpreter at: /usr/bin/python3.12
Creating virtual environment at: .venv
   Building vtf @ file:///data/projects/hackathons/innodata-wt-final
      Built vtf @ file:///data/projects/hackathons/innodata-wt-final
Prepared 1 package in 15ms
Installed 16 packages in 40.51s
EXIT=0
```

Log: `/data/projects/hackathons/innodata-wt-final-out/01-uv-sync.log`

### 2. Test suite

```
$ uv run --frozen pytest -q
...........................................                              [100%]
43 passed in 117.31s (0:01:57)
WALL=118.45s
EXIT=0
```

Log: `/data/projects/hackathons/innodata-wt-final-out/02-pytest.log`

### 3. Generate the main set

```
$ uv run --frozen vtf generate runs/final-main --per-cell 15 --seed 7
{
 "master_seed": 7,
 "items": 405,
 "families": [
  "bar_chart",
  "chart_table",
  "clock",
  "grid_path",
  "line_chart",
  "pie_chart",
  "receipt",
  "shapes",
  "table"
 ],
 "per_cell": 15,
 "attempts_total": 523,
 "probe_reject": {
  "bar_chart": 2,
  "clock": 1,
  "line_chart": 17,
  "pie_chart": 18,
  "receipt": 12,
  "shapes": 1,
  "table": 17
 },
 "ambiguity_reject": {
  "bar_chart": 5,
  "chart_table": 7,
  "clock": 6,
  "grid_path": 7,
  "line_chart": 8,
  "pie_chart": 10,
  "receipt": 1,
  "shapes": 5,
  "table": 1
 },
 "top_reject_reasons": [
  [
   "pie_chart: probe: wedges #,# colours too similar",
   18
  ],
  [
   "table: probe: cell #,# contrast #",
   17
  ],
  [
   "line_chart: probe: series # point under the legend",
   12
  ],
  [
   "receipt: probe: row # drifts # across",
   10
  ],
  [
   "pie_chart: near tie smallest",
   8
  ],
  [
   "chart_table: revenue leader not robust to chart reading error",
   5
  ],
  [
   "line_chart: near tie peak",
   5
  ],
  [
   "line_chart: probe: series # point under the band label",
   5
  ],
  [
   "shapes: largest shape not clearly largest",
   5
  ],
  [
   "bar_chart: top-3 ordering within 3px",
   4
  ],
  [
   "grid_path: goal unreachable for a path-length question",
   4
  ],
  [
   "clock: hour and minute hands overlap",
   3
  ],
  [
   "clock: second hand covers another hand",
   3
  ],
  [
   "grid_path: too many walls to count fairly",
   3
  ],
  [
   "bar_chart: probe: tick labels overlap",
   2
  ],
  [
   "chart_table: top two bars within 4px",
   2
  ],
  [
   "line_chart: series too close at some x",
   2
  ],
  [
   "pie_chart: near tie largest",
   2
  ],
  [
   "receipt: probe: token # keeps #% of its ink",
   2
  ],
  [
   "bar_chart: top two bars within 3px",
   1
  ],
  [
   "clock: probe: minute hand hidden by another hand",
   1
  ],
  [
   "line_chart: near tie at x",
   1
  ],
  [
   "receipt: top two line totals within 1.00",
   1
  ],
  [
   "shapes: probe: object # only #% visible",
   1
  ],
  [
   "table: threshold equals a value",
   1
  ]
 ]
}
WALL=152.59s
EXIT=0
405 runs/final-main/items.jsonl
405
```

405 items, 405 PNGs, 523 candidates drawn and 118 rejected (68 probe rejects plus 50 ambiguity rejects), matching `docs/RESULTS.md`.

Log: `/data/projects/hackathons/innodata-wt-final-out/03-generate.log`

### 4. Validate the main set

```
$ uv run --frozen vtf validate runs/final-main --seed 7
{
 "items_checked": 405,
 "identical_spec": 405,
 "identical_images": 405,
 "rederive_agree": 405,
 "probe_pass": 405,
 "grader_accepts_truth": 405,
 "grader_rejects_corrupt": 405
}
WALL=325.05s
EXIT=0
```

The persisted record adds the empty problems list:

```
$ python3 -c "import json;print(json.dumps(json.load(open('runs/final-main/validation.json')),indent=1))"
{
 "items_checked": 405,
 "identical_spec": 405,
 "identical_images": 405,
 "rederive_agree": 405,
 "probe_pass": 405,
 "grader_accepts_truth": 405,
 "grader_rejects_corrupt": 405,
 "problems": []
}
```

405/405 on all six checks, `problems: []`.

Log: `/data/projects/hackathons/innodata-wt-final-out/04-validate.log`

### 5. Docker build

```
$ sudo -n docker build -t vtf:final .
Step 13/13 : CMD ["uv", "run", "--frozen", "pytest", "-q"]
 ---> Using cache
 ---> 55c567d7d734
Successfully built 55c567d7d734
Successfully tagged vtf:final
WALL=3.91s
EXIT=0

$ sudo -n docker images vtf:final --format '{{.Repository}}:{{.Tag}} {{.ID}} {{.Size}}'
vtf:final 55c567d7d734 643MB

$ sudo -n docker image inspect vtf:final --format 'SizeBytes={{.Size}}'
SizeBytes=152660914
```

The build reused cached layers from the docker lane, so it reproduced the same image ID `55c567d7d734` and the same size. Image size: 643 MB (152,660,914 bytes).

Log: `/data/projects/hackathons/innodata-wt-final-out/05-docker-build.log`

### 6. Docker run

```
$ sudo -n docker run --rm vtf:final
...........................................                              [100%]
43 passed in 167.77s (0:02:47)
WALL=189.08s
EXIT=0
```

The full 43-test suite passes inside the image.

Log: `/data/projects/hackathons/innodata-wt-final-out/06-docker-run.log`

## Demo video decision

Kept the existing `docs/media/vtf-demo-v2.mp4`. It is not regenerated, and its README and on-screen benchmark label stay at v1.

Technical facts from ffprobe on the committed file:

```
codec_name=h264
width=1920
height=1080
r_frame_rate=30/1
nb_frames=2520
duration=84.000000
size=3398500
```

Stills were extracted at 10 s, 30 s, 55 s and 75 s into `/data/projects/hackathons/innodata-wt-final-out/stills/`. The 75 s results slide is titled `Accuracy by family, v1 renderers`, and its table matches the v1 historical table in `docs/RESULTS.md` exactly: 8 families, no chart_table, and for example bar_chart qwen 78%, gemma 62%, smolvlm 56%. That is the v1 table, not the v2 table (v2 bar_chart is 89%, 53%, 53%).

Why the script cannot render a correct v2 slide without changing test logic:

1. `read_results` in `scripts/render_demo_video.py` splits the file on the literal `## Sweep set`. The v2 file now says `## v2 sweep set`, so the split does not match and the script scans the whole document.
2. The first `^Dataset:` line is the v2 main set (405 items), but the first plain `^Validation:` line is inside the v1 historical section (360 items), because the v2 line is written `Validation (`vtf validate ...`):`. A render would put a 405-item dataset line next to a 360-item v1 validation line under a hardcoded v1 title.
3. Changing the two hardcoded v1 labels to v2 would fail `tests/test_demo_video.py::test_benchmark_labelled_v1`, which asserts the text `measured on v1 renderers` is on screen. The lane rules forbid changing test logic.

Decision: keep the existing video, keep the v1 label on screen and in the README. The README states that the figures inside the video were measured on v1 renderers and points to the v2 results below. Re-rendering a true v2 video needs a script change plus a test change, which is outside this lane.

## Claim reconciliation

- `README.md` Docker section: now says the image was built and the suite passed inside it, and points to `docs/DOCKER-EVIDENCE.md`.
- `README.md` main set: now names the six validation checks, including byte-identical spec and images.
- `README.md` sweep set: now says five checks and that the sweep has no identical-spec check (VERIFY-REPORT finding 2).
- `README.md` results: now points to `docs/VERIFY-REPORT.md` for the independent re-check.
- `docs/SUBMISSION.md`: opens with `Prepared 2026-12-01`, the evidence map points to `docs/VERIFY-REPORT.md` and `docs/DOCKER-EVIDENCE.md`, and the hygiene line says `before hand-off`.
- `.gitignore`: keeps `.omo/` and the existing `run-continuation/` line.
- Every number in README and SUBMISSION.md traces to `docs/RESULTS.md` (model tables, family tables, check counts, 405 items, 195 items, 270/270 and 273 files) or to `docs/VERIFY-REPORT.md` (43 passed, 84 s video, independent re-check). The v1 video label is explicit.

## Submission checklist

| Item | State | Evidence |
|---|---|---|
| Repo public | PASS | `gh repo view`: `visibility=PUBLIC`, `isPrivate=false` |
| README accurate | PASS | v2 tables match `docs/RESULTS.md`; v1 video label kept and explained |
| Video present | PASS | `docs/media/vtf-demo-v2.mp4`, 84 s, 1920x1080, h264 |
| Docker evidence | PASS | `docs/DOCKER-EVIDENCE.md` plus fresh `vtf:final` build and run above |
| Validation evidence | PASS | 405/405 on six checks, `problems: []`, `docs/VERIFY-REPORT.md` |
| Write-up | PASS | `docs/WRITEUP.md` tracked |
| No secrets | PASS | scan found no token or key files or values; the only matches are the literal grep patterns quoted in `docs/VERIFY-REPORT.md` |
| No dashes | PASS | 0 em dashes and 0 en dashes across 638 tracked files |
| Tree clean | PASS | `git status` empty |
| Not pushed, not merged to main, no PR | As instructed | none done |

## What remains for Srijan

- Decide whether to push `vtf-final` and open the PR before the deadline, Sun 6 Dec 2026 23:59 IST.
- The demo video is honest but old: its benchmark slide is v1, and the file name says v2. The README explains this. A true v2 video needs a `scripts/render_demo_video.py` change plus an update to `tests/test_demo_video.py::test_benchmark_labelled_v1`, which this lane was told not to touch.
