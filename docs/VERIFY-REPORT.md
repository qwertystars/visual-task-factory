# Verification report: Innodata VTF v2 submission

- Date: 2026-12-01 (UTC)
- Branch: `vtf-verify`
- Commit under test: `5ea1743f41cb5ab077330131bfb6383a6de038ed`
- Lane: independent verification. Product code was read only. The only tracked change is this file. `runs/` output is gitignored.
- Rule applied: every number below comes from a command run in this lane, not copied from `docs/RESULTS.md` or `docs/WRITEUP.md`.

## Verdict summary

| # | Claim | Result | Evidence |
|---|---|---|---|
| 1 | Test suite passes | PASS | `43 passed in 118.24s` |
| 2 | Main set is 405 items, seed 7, 15 per cell | PASS | `items.jsonl` 405 lines, 405 PNGs, 45 per family, 135 per difficulty |
| 3 | Main validation is 405/405 on all six checks, problems empty | PASS | `vtf validate runs/v2-main --seed 7` |
| 4 | Main accuracies: oracle 100%, random 10%, qwen 58%, gemma 45%, smolvlm 36% | PASS | Recomputed from `graded/*.jsonl` |
| 5 | Sweep set is 195 items, seed 99, validation 195/195 | PASS | `vtf validate runs/v2-sweep --seed 99` (five checks, see finding 2) |
| 6 | Sweep accuracies: 48% / 35% / 31% | PASS | Recomputed from `graded/*.jsonl` |
| 7 | Determinism: same seed twice is byte identical, validation passes both | PASS | `scripts/determinism.sh runs/verify-det 7 3`: `IDENTICAL 84 files`, 81/81 both |
| 8 | Demo video is 84 s, 1920x1080, h264 | PASS | `ffprobe`: 84.000000 s, 1920x1080, h264, 30 fps, 2520 frames |
| 9 | Demo video content matches the v2 results | FAIL (stale) | 75 s slide is titled `v1 renderers` and shows the v1 table |
| 10 | Four spot-check images answer their items correctly | PASS (4 of 4) | Falcon minus Delta, Honey revenue, Vertex Q2, receipt total |
| 11 | Hygiene: no dashes, secrets, absolute home paths, internal words | PASS | 0 hits over 633 tracked files, positive control 1/1 |

## Commands and real output

### 1. Install and test suite

```
$ uv sync --frozen
Checked 16 packages in 0.55ms

$ uv run --frozen pytest -q
...........................................                              [100%]
43 passed in 118.24s (0:01:58)
WALL=118.69s
```

No failures, no skips reported.

### 2. Copy the main dataset and validate it

```
$ cp -a /data/projects/hackathons/innodata-wt-v2-eval/runs/v2-main ./runs/v2-main
$ wc -l runs/v2-main/items.jsonl
405
$ ls runs/v2-main/images | wc -l
405
```

The first copy nested a duplicate because `runs/v2-main` already existed. Both trees were byte identical to the source (`diff -rq` exit 0), so the redundant nested copy was removed. Final state: 424 files, 74M, `diff -rq` against the source exits 0.

```
$ uv run --frozen vtf validate runs/v2-main --seed 7
{
 "items_checked": 405,
 "identical_spec": 405,
 "identical_images": 405,
 "rederive_agree": 405,
 "probe_pass": 405,
 "grader_accepts_truth": 405,
 "grader_rejects_corrupt": 405
}
WALL=302.39s
```

The CLI prints the six counts but not `problems`. The persisted file has it:

```
$ python3 -c "import json;print(json.dumps(json.load(open('runs/v2-main/validation.json')),indent=1))"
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

### 3. Four image spot checks

Answers come from `runs/v2-main/items.jsonl`. Image read done once per image.

| Item | Question | JSON answer | Read from image | Result |
|---|---|---|---|---|
| `bar_chart-easy-009` | Falcon minus Delta | -35 | Falcon 25, Delta 60, 25 - 60 = -35 | MATCH |
| `chart_table-medium-000` | Product with most revenue | Honey | Honey 46 x 10.55 = 485.30, highest of five | MATCH |
| `table-easy-014` | Q2 value for Vertex | 34 | Vertex row: 34 under Q2 | MATCH |
| `receipt-easy-004` | Final total | 80.53 | Total line 80.53 | MATCH |

4 of 4 match. No mismatch and no cannot tell.

### 4. Determinism

```
$ scripts/determinism.sh runs/verify-det 7 3
IDENTICAL 84 files
WALL=163.41s
```

84 files is 81 items plus 3 sidecar files (`items.jsonl`, `generation.json`, `validation.json`). Both SHA lists have 84 lines and `cmp` found no difference.

```
validate-a.txt:
{"items_checked": 81, "identical_spec": 81, "identical_images": 81, "rederive_agree": 81,
 "probe_pass": 81, "grader_accepts_truth": 81, "grader_rejects_corrupt": 81}

validate-b.txt:
{"items_checked": 81, "identical_spec": 81, "identical_images": 81, "rederive_agree": 81,
 "probe_pass": 81, "grader_accepts_truth": 81, "grader_rejects_corrupt": 81}
```

### 5. Sweep set

```
$ cp -a /data/projects/hackathons/innodata-wt-v2-eval/runs/v2-sweep ./runs/v2-sweep
$ uv run --frozen vtf validate runs/v2-sweep --seed 99
{
 "items_checked": 195,
 "rederive_agree": 195,
 "identical_images": 195,
 "probe_pass": 195,
 "grader_accepts_truth": 195,
 "grader_rejects_corrupt": 195
}
WALL=112.91s
```

`problems` is `[]` in `runs/v2-sweep/validation.json`. The sweep has no `identical_spec` check; see finding 2.

### 6. Accuracy recomputation

Counted `correct: true` in each `graded/*.jsonl`.

Main set (`runs/v2-main`, 405 items):

| model | correct / total | pct |
|---|---|---|
| oracle | 405 / 405 | 100.0 |
| random | 42 / 405 | 10.4 |
| qwen2.5-vl-3b | 234 / 405 | 57.8 |
| gemma3-4b | 184 / 405 | 45.4 |
| smolvlm2-2.2b | 146 / 405 | 36.0 |

Sweep set (`runs/v2-sweep`, 195 items):

| model | correct / total | pct |
|---|---|---|
| oracle | 195 / 195 | 100.0 |
| random | 12 / 195 | 6.2 |
| qwen2.5-vl-3b | 94 / 195 | 48.2 |
| gemma3-4b | 69 / 195 | 35.4 |
| smolvlm2-2.2b | 61 / 195 | 31.3 |

### 7. Demo video

```
$ ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,r_frame_rate,avg_frame_rate,nb_frames,duration,pix_fmt -of default=noprint_wrappers=1 <video>
codec_name=h264
width=1920
height=1080
pix_fmt=yuv420p
r_frame_rate=30/1
avg_frame_rate=30/1
duration=84.000000
nb_frames=2520

$ ffprobe -v error -show_entries format=duration,size,format_name -of default=noprint_wrappers=1 <video>
format_name=mov,mp4,m4a,3gp,3g2,mj2
duration=84.000000
size=3398500
```

Stills were extracted at 10 s, 30 s, 55 s and 75 s to `/data/projects/hackathons/innodata-wt-verify-notes/stills/`.

- 10 s: pipeline slide, seed to spec to image to probes to question to independent re-check. No numbers.
- 30 s: crossfade between a `chart_table` slide (Tea, answer 69) and the receipt slide (`receipt-hard-001`, answer 20 units). Both answers are consistent with their items. The frame is mid transition, not a clean slide.
- 55 s: independent verifier slide. Tea question, generator 69, verifier 69, agree. Validation block says 54/54 on all five lines, consistent with 54 items. The Tea bar reads about 68 by eye; the item spec has `units[7] = 69`, so this is a one unit read error, not a data error.
- 75 s: results table titled `Accuracy by family, v1 renderers`. The numbers match the v1 `docs/RESULTS.md` table at the video commit (`git show 0b20976:docs/RESULTS.md`), not the current v2 table. Example: qwen `bar_chart` 78% on screen versus 89% in the current v2 results.

The video technical claims (84 s, 1920x1080, h264, 30 fps) all pass. The results content is stale. See finding 1.

### 8. Hygiene scan

Scope: `git ls-files`, 633 tracked files. `grep -I` skips binaries.

```
$ git ls-files | wc -l
633
$ git ls-files -z | xargs -0 grep -I -o $'\u2014' | wc -l
0
$ git ls-files -z | xargs -0 grep -I -o $'\u2013' | wc -l
0
```

Positive control: a temporary file with one em dash and one en dash returned 1 and 1, so the pattern works.

```
$ git ls-files -z | xargs -0 grep -I -n -E 'ghp_|github_pat_|sk-|AKIA|api_key|token='
(no output)
$ git ls-files -z | xargs -0 grep -I -n '/home/'
(no output)
$ git ls-files -z | xargs -0 grep -I -n -E 'briefs/|STATUS-| opencode| hc |omo-lane'
(no output)
```

Total hits: 0 em dashes, 0 en dashes, 0 secrets, 0 absolute home paths, 0 internal words.

## Findings, ordered by severity

### 1. Medium: the v2-named demo video shows the v1 results

`/data/projects/hackathons/innodata/runs/demo/vtf-demo-v2.mp4` is named v2, but its 75 s results slide is titled `Accuracy by family, v1 renderers` and its cells match the v1 table exactly. The script hardcodes the label at `scripts/render_demo_video.py:410` and reads `docs/RESULTS.md` at render time. At the video commit (`0b20976`) that file held v1 data.

Impact: a reviewer who watches the v2 demo sees v1 family accuracies that contradict the current v2 results (for example qwen `bar_chart` 78% on screen versus 89% in `docs/RESULTS.md`). The slide is honest about saying v1, but the file name and the v2 submission invite the reader to treat it as v2.

Suggested fix, not applied in this read-only lane: re-render the video against the current `docs/RESULTS.md`, or rename it to make the v1 content explicit.

### 2. Low: the sweep validation runs five checks, not six

Main validation checks `identical_spec`, `identical_images`, `rederive_agree`, `probe_pass`, `grader_accepts_truth`, `grader_rejects_corrupt`. Sweep validation omits `identical_spec` because sweep items are checked by re-render instead. `src/vtf/validate.py:53` makes this explicit in a comment.

Impact: the sentence "every validation check passes 195/195" is true, but the sweep check set is narrower than the main set. A reader comparing the two may assume six checks. Suggested fix: say "five checks" for the sweep.

### 3. Info: the 30 s still is a crossfade, not a clean slide

The 30 s frame blends the `chart_table` slide and the receipt slide. The next frame at 31 s is a clean `chart_table` slide. Both answers shown are correct for their items. No wrong number, but the 30 s sample is not a clean single slide.

### 4. Info: the Tea bar reads 68 by eye against answer 69

At 55 s the chart has no value labels for the bars. The R4 (Tea) bar reads about 68 on the 0 to 100 axis. The item spec behind the demo run is `units[7] = 69`, and the generator and verifier both say 69. This is a one unit visual read error, not a render or answer defect.

### 5. Info: nested copy from `cp -a` into an existing directory

The first copy command produced `runs/v2-main/v2-main` alongside the real tree, doubling the size to 147M. Both trees were byte identical to the source, so only the nested copy was removed. Final tree: 74M, 424 files, `diff -rq` against the source exits 0. No source data was deleted.

## Not run

- The full size determinism run at per-cell 10 (270 items, 273 files). The lane brief allowed the smaller per-cell 3 run, which was done and passed. The file count pattern is consistent: 81 items plus 3 sidecar files equals 84, and 270 plus 3 equals 273.
- Model inference was not re-run. Accuracies were recomputed from the recorded `graded/*.jsonl` files, not by calling the models again.

## Working tree

Only `docs/VERIFY-REPORT.md` is added on `vtf-verify`. `runs/` is gitignored. Product files are unchanged.
