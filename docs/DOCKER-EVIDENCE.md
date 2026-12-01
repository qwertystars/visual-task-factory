# Docker evidence

The Dockerfile was built and the container was run on this machine on 2026-12-01 (UTC).
Every command below was run in this checkout, and the output pasted here is the real output.

## Machine

- 16 CPU cores (AMD EPYC 7402 24-Core Processor)
- no GPU (no `/dev/nvidia0`, no `nvidia-smi`)
- Docker 29.1.3, uv 0.13.10
- base images pinned by digest in the Dockerfile
- disk on `/` after the runs: 15 GB free

## Build

Command, from the checkout root:

```bash
sudo -n docker build -t vtf:submit .
```

Result: exit 0, image `vtf:submit`, ID `55c567d7d734`.
`docker images` reports 643 MB (image inspect `Size` is 152,660,914 bytes).
Full log: a local build log, not tracked.

The first build passed. The test run below then failed for one real reason:
`tests/test_demo_video.py` reads `docs/RESULTS.md`, and `.dockerignore` excluded `docs`,
so the file was not in the image. The fix is two lines: `.dockerignore` keeps only
`docs/img` out of the context, and the Dockerfile copies `docs/RESULTS.md`.
No test and no product code changed.

## Test run

Command:

```bash
sudo -n docker run --rm vtf:submit
```

No override is needed: the image command is `uv run --frozen pytest -q`.
The image contains `src/`, `tests/` and `scripts/`.

Result:

```text
43 passed in 164.60s (0:02:44)
```

This record is from commit `91efcb4`. The final tree adds one test, described below.

Before the fix the same command ended `35 passed, 8 errors`, all 8 from the missing
`docs/RESULTS.md`.

## Final tree re-run

The record above is from commit `91efcb4`. The final tree replaces the demo video test
and adds one test, so the suite has 44. Both commands were re-run on the final tree on
2026-12-01 (UTC).

Build, from the checkout root:

```bash
sudo -n docker build -t vtf:final .
```

Result: exit 0, image `vtf:final`, ID `2bb01c25a539`.
`docker images` reports 643 MB (image inspect `Size` is 152,661,473 bytes).

Test run:

```bash
sudo -n docker run --rm vtf:final
```

Result:

```text
44 passed in 143.77s (0:02:23)
```

Wall time for the run: 168 s. The full logs are `08-docker-build-final.log` and
`09-docker-run-final.log` in the local evidence output directory, not tracked.

## Generate

Command:

```bash
sudo -n docker run --rm -v "$PWD/docker-out:/data" vtf:submit \
  uv run --frozen vtf generate /data/ds --seed 7 --per-cell 2
```

Result (counts kept, the reject table trimmed):

```json
{
 "master_seed": 7,
 "items": 54,
 "families": ["bar_chart", "chart_table", "clock", "grid_path", "line_chart",
              "pie_chart", "receipt", "shapes", "table"],
 "per_cell": 2
}
```

9 families x 3 difficulties x 2 items per cell = 54 items.

## Validate

Command:

```bash
sudo -n docker run --rm -v "$PWD/docker-out:/data" vtf:submit \
  uv run --frozen vtf validate /data/ds --seed 7
```

Every check is 54 of 54, and `validation.json` has an empty problems list:

```json
{
 "items_checked": 54,
 "identical_spec": 54,
 "identical_images": 54,
 "rederive_agree": 54,
 "probe_pass": 54,
 "grader_accepts_truth": 54,
 "grader_rejects_corrupt": 54,
 "problems": []
}
```

## Determinism

Command (argument order is OUT_DIR SEED PER_CELL, as in `scripts/determinism.sh`):

```bash
sudo -n docker run --rm -v "$PWD/docker-out:/data" vtf:submit \
  scripts/determinism.sh /data/det 7 2
```

The script generates the seed twice, validates both runs, hashes every PNG and JSON
file, and compares the two hash lists. Result:

```text
IDENTICAL 57 files
```

Each run wrote 54 images plus `items.jsonl`, `generation.json` and `validation.json`.

## Non-root user

The image defines no `USER`, so it runs as root by default. A non-root uid can run the
tools only with a writable HOME and uv cache. Real results:

```bash
sudo -n docker run --rm --user 1000:1000 vtf:submit uv run --frozen vtf families
# error: Failed to initialize cache at `/.cache/uv`
# cause: failed to create directory `/.cache/uv`: Permission denied (os error 13)

sudo -n docker run --rm --user 1000:1000 -e HOME=/tmp -e UV_CACHE_DIR=/tmp/uv-cache \
  vtf:submit uv run --frozen vtf families
# lists all 9 families, exit 0
```

A small non-root generate (`--families shapes --per-cell 1`) also worked with the same
two environment variables.

## Files changed for this check

```text
.dockerignore   docs -> docs/img
Dockerfile      + COPY docs/RESULTS.md ./docs/RESULTS.md
```
