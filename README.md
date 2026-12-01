# Visual Task Factory

Make synthetic pictures with questions whose answers are known by construction, check that each picture really shows what its answer claims, then grade any vision model and see where it breaks.

[![Demo video: the pipeline run end to end](docs/img/video-poster.png)](docs/media/vtf-demo-v2.mp4)

[Watch the 84 s demo (1080p, silent)](docs/media/vtf-demo-v2.mp4). It generates one dataset twice from the same seed, validates both copies item by item, has a model answer, and grades the replies. The benchmark figures shown inside the video were measured on v1 renderers, as the video states on screen; the current v2 numbers are in the results section below.

![one item per task family and difficulty](docs/img/samples.png)

## What it does

1. **Generate.** A seed picks a spec (bar values, clock time, shape positions, receipt lines...). The image is drawn from the spec and the answer is computed from the spec. No model ever writes an answer.
2. **Verify.** Each item passes three checks before it enters the dataset:
   - a separate verifier module recomputes the answer from the spec with different code;
   - pixel probes read the saved PNG and confirm it matches the spec (bar lengths in pixels, hand angles, cell colours, visible area of each shape, text inside its cell);
   - ambiguity guards drop items a careful person could get wrong for honest reasons (near-tied bars under 3 px apart, overlapping clock hands, hidden shapes, tied maxima). Rejected candidates are counted in `generation.json`.
3. **Run.** Ask any OpenAI-compatible vision endpoint (llama.cpp, vLLM, Ollama, a hosted API). Runs resume after a crash.
4. **Grade.** Typed checkers: exact label (must name exactly one valid option), numeric with tolerance, clock time (12-hour wrap), ordering, yes/no. Each miss is tagged correct / near miss / wrong / unparseable.
5. **Report.** Accuracy by family, difficulty, question type and difficulty knob, a heatmap, and a gallery of failures.

## Task families

| family | questions | difficulty knobs |
|---|---|---|
| bar_chart | tallest, shortest, value of a bar, count above a threshold, difference, top-3 order | bar count, near-ties, horizontal bars, rotated labels, value labels on/off, gridlines, colour shades |
| line_chart | highest series in a month, value at a point, peak month, crossings | series count, points, markers, gridlines, legend outside, line styles |
| pie_chart | largest, smallest, share of a slice | slices, percentages shown / names only / legend only, similar shades, start angle |
| shapes | count by colour, by kind, by both; colour of the largest; leftmost kind; total | object count, colours, overlap, noisy background |
| clock | read the time; minutes to the next hour | watch dials: numerals all / quarters / Roman / none, minute ticks, second hand, subdial, date window, bevel and shadow, similar hand lengths |
| table | cell lookup, column sum, row with the max, count above a threshold | rows, columns, font size, zebra stripes, rules on/off, photographed sheet (paper, skew, lighting) |
| receipt | final total, units bought, line total, priciest item | photographed thermal receipt: store header, barcode, five currencies (decimal comma for euro), items, discount, skew, perspective, uneven light, faded ink, dot dropout |
| grid_path | shortest path length, reachable or not, wall count | grid size, wall density, grid lines |
| chart_table | product with most or fewest units, units of a product, price of the top seller, revenue leader, units in a category (needs the chart and the table together) | products, value labels on/off, gridlines, theme, palette, font size, currency |

## Setup

Needs Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
scripts/demo.sh                     # 81 items, validation, oracle and random baselines, report
scripts/determinism.sh runs/det 7 10   # generate twice, validate both, compare every PNG and JSON byte for byte
```

With a local model (free, CPU is enough):

```bash
scripts/fetch_models.sh             # llama.cpp CPU build + three small vision models (about 8 GB)
scripts/serve.sh qwen2.5-vl-3b 8090 &
scripts/demo.sh http://127.0.0.1:8090 qwen2.5-vl-3b
```

## Docker

The image pins its base images by digest and installs from the lock file. It was built and the full test suite passed inside it on this machine; the real build and run output is in [docs/DOCKER-EVIDENCE.md](docs/DOCKER-EVIDENCE.md).

```bash
docker build -t vtf .
docker run --rm vtf                                    # test suite
docker run --rm -v "$PWD/out:/data" vtf uv run --frozen vtf generate /data/ds --seed 7
docker run --rm -v "$PWD/out:/data" vtf uv run --frozen vtf validate /data/ds --seed 7
docker run --rm -v "$PWD/out:/data" vtf scripts/determinism.sh /data/det 7 10
```

## Commands

```bash
uv run vtf generate runs/main --per-cell 15 --seed 7      # 9 families x 3 difficulties x 15 = 405 items
uv run vtf validate runs/main --seed 7                    # regenerate + re-derive + re-probe + grader self-test
uv run vtf run runs/main oracle                           # must score 100%
uv run vtf run runs/main random                           # lower bound
uv run vtf run runs/main openai:http://127.0.0.1:8090:qwen2.5-vl-3b
uv run vtf report runs/main oracle random qwen2.5-vl-3b   # runs/main/report/REPORT.md and index.html
uv run vtf samples runs/main docs/img/samples.png
uv run pytest -q
```

Set `VTF_API_KEY` to send a bearer token to a hosted endpoint.

## Adding a task family

Write four functions and register them (see `src/vtf/families/scenes.py`):

- `build(rng, difficulty) -> (spec, knobs)`
- `render(spec, knobs, path) -> render_info` (pixel geometry for probes)
- `probe(spec, render_info, image) -> [failures]`
- `ask(spec, render_info, rng, difficulty) -> Question` (raise `Reject` when the item would be ambiguous)

Then add the matching rule to `src/vtf/verify.py`. `vtf validate` and the tests pick the family up on their own.

## Results and write-up

These are the current v2 numbers, measured with llama.cpp on CPU on this box. Every figure is in [docs/RESULTS.md](docs/RESULTS.md); the technical write-up is in [docs/WRITEUP.md](docs/WRITEUP.md).

Main set: 405 items, 9 families x 3 difficulties, seed 7, 15 items per cell. Every validation check passes 405/405 (six checks): answer re-derivation, byte-identical spec and images, render probes, grader accepts the true answer, and grader rejects a corrupted one.

| model | overall | easy | medium | hard | unparseable | median latency |
|---|---|---|---|---|---|---|
| oracle | 100% | 100% | 100% | 100% | 0 | 0.0s |
| random | 10% | 10% | 10% | 11% | 0 | 0.0s |
| qwen2.5-vl-3b | 58% | 66% | 58% | 50% | 6 | 17.54s |
| gemma3-4b | 45% | 56% | 46% | 35% | 14 | 35.41s |
| smolvlm2-2.2b | 36% | 52% | 32% | 24% | 21 | 12.96s |

Sweep set: 195 items across 6 families, seed 99, the same content with one visual knob changed at a time. Every check passes 195/195 (five checks; the sweep has no identical-spec check). Overall accuracy: qwen2.5-vl-3b 48%, gemma3-4b 35%, smolvlm2-2.2b 31%. Oracle 100%, random 6%.

![Main set accuracy heatmap](docs/img/heatmap-v2-main.png)

![Sweep set accuracy heatmap](docs/img/heatmap-v2-sweep.png)

An independent re-check of these claims, with its own commands and output, is in [docs/VERIFY-REPORT.md](docs/VERIFY-REPORT.md).

What the numbers show:

- Clocks are the weak spot: the clock family scores 2% for all three models, and clock/time scores 4%, 0% and 0% on 28 items.
- Tables are the other weak spot: the table family scores 64%, 58% and 29%, and table/col_sum scores 0% for all three.
- Reading a chart and a table together is hard: chart_table scores 24%, 33% and 7%.
- These are small vision models only (2.2B to 4B) run locally on CPU. No cloud model was used.

Sample images, model replies, validation evidence and HTML reports are in [samples/](samples/).
