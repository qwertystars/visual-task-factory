# Sample refresh: validated v2 runs

Date: 2026-12-02 (UTC)
Branch: `vtf-final`

## What changed

`docs/RESULTS.md`, `docs/SUBMISSION.md` and the deck already described the v2 sets, but `samples/` still held the earlier v1 snapshot (360 main items over 8 families and 184 sweep items). This refresh replaces both shipped sample sets with the validated v2 runs.

- `samples/main` now comes from the validated `v2-main` run: 405 items, 9 families x 3 difficulties, 15 items per cell, master seed 7.
- `samples/sweep` now comes from the validated `v2-sweep` run: 195 items over 6 families, master seed 99.
- Copied entries in each set: `items.jsonl`, `images/`, `preds/`, `graded/`, `report/`, `validation.json`, `generation.json`.
- Not shipped: `models.DONE` and `run_models.log` (run-control files).
- No stale image or item files remained inside `samples/`. The copy used `rsync --delete`, and the resulting file lists match the sources exactly.

## Copy proof

Source: the validated v2 evaluation checkout (`v2-main` and `v2-sweep`). Commands:

```bash
rsync -a --delete --exclude=models.DONE --exclude=run_models.log "$V2_EVAL/runs/v2-main/" samples/main/
rsync -a --delete --exclude=models.DONE --exclude=run_models.log "$V2_EVAL/runs/v2-sweep/" samples/sweep/
```

Counts after the copy:

| set | items.jsonl lines | image files | all files | families |
|---|---|---|---|---|
| samples/main | 405 | 405 | 422 | 9 |
| samples/sweep | 195 | 195 | 212 | 6 |

`diff -rq` reported no differences for each of the seven copied entries in both sets. The file lists, excluding the two run-control files, are identical: 0 extra and 0 missing files on either side.

## Tree proof

```text
$ uv sync --frozen
Checked 16 packages in 718ms

$ uv run --frozen pytest -q
............................................                             [100%]
44 passed in 152.00s (0:02:32)
```

`vtf validate` accepts a dataset directory. Main uses seed 7; sweep uses seed 99 to match its generation seed.

```text
$ uv run --frozen vtf validate samples/main --seed 7
{
 "items_checked": 405,
 "identical_spec": 405,
 "identical_images": 405,
 "rederive_agree": 405,
 "probe_pass": 405,
 "grader_accepts_truth": 405,
 "grader_rejects_corrupt": 405
}

$ uv run --frozen vtf validate samples/sweep --seed 99
{
 "items_checked": 195,
 "rederive_agree": 195,
 "identical_images": 195,
 "probe_pass": 195,
 "grader_accepts_truth": 195,
 "grader_rejects_corrupt": 195
}
```

The CLI prints the check counts. The persisted files add `problems`:

- `samples/main/validation.json`: six checks at 405/405, `"problems": []`.
- `samples/sweep/validation.json`: five checks at 195/195, `"problems": []`. The sweep omits `identical_spec` because its items are checked by re-render.

Both persisted files are byte-identical to the source validation files after the run.

## Docs reconciliation

- `docs/RESULTS.md`: removed the earlier v1 historical tables so every table in the document equals the shipped report tables. The v2 main and sweep table rows match `samples/main/report/REPORT.md` and `samples/sweep/report/REPORT.md` exactly (58 and 91 table rows).
- `docs/WRITEUP.md`: the v1 comparison now points to the repository history instead of a RESULTS section that no longer exists.
- No product code, grader, verifier, probes or tests changed. The suite already held 44 tests and did not hard-code the old sample counts.

## Remaining token matches

The tracked text has no stale set-size claims. A few matches for the searched tokens are ordinary data:

- `184` in `docs/VERIFY-REPORT.md` is the gemma3-4b correct-answer count (`184 / 405`).
- `360` in `src/vtf/families/scenes.py` and `scripts/render_demo_video.py` is an angle or a pixel coordinate.
- `184` inside `samples/` is part of noise seeds and model reply text, and the sample tree is an exact copy of the validated runs.
