# Visual Task Factory: technical write-up

## Problem

Vision-language models read charts, clocks, tables and receipts, but it is hard to say how well, and where they fail. Hand-labelled test sets are slow to build, leak into training data, and their labels can be wrong. We want an unlimited supply of fresh visual questions whose answers are certain, and a test bench that shows which visual factors break a model.

## Approach

**The answer comes from the spec, never from a model.** A seed picks a spec: the values behind a bar chart, the time on a clock, where each shape sits, the lines on a receipt. The image is drawn from the spec and the answer is computed from the same spec. Seeds are hashed per item, so any item can be rebuilt alone, and the same seed gives byte-identical PNGs.

**Nine task families, three difficulty levels, many knobs.**

- *bar_chart*: tallest, shortest, value of a bar, count above a threshold, difference, top-3 order. Knobs: bar count, near-ties, horizontal bars, rotated labels, value labels, gridlines, colour shades, dual axes, callout annotations.
- *line_chart*: highest series in a month, value at a point, peak month, crossings. Knobs: series count, points, markers, gridlines, legend placement, line styles, event bands.
- *pie_chart*: largest, smallest, share of a slice. Knobs: slice count, percentages shown or names only or legend only, similar shades, start angle, donut style.
- *shapes*: count by colour, by kind, by both; colour of the largest; leftmost kind; total. Knobs: object count, colours, overlap, noisy background.
- *clock*: read the time; minutes to the next hour. Knobs: watch dials with numerals all, quarters, Roman or none, minute ticks, second hand, subdial, date window, bevel and shadow, similar hand lengths.
- *table*: cell lookup, column sum, row with the max, count above a threshold. Knobs: rows, columns, font size and face, zebra stripes, rules, and a photographed sheet with paper texture, skew and uneven lighting.
- *receipt*: final total, units bought, line total, priciest item. Knobs: a photographed thermal receipt with store header, barcode, five currencies including the euro decimal comma, items, discount, skew, perspective, uneven light, faded ink, dot dropout.
- *grid_path*: shortest path length, reachable or not, wall count. Knobs: grid size, wall density, grid lines.
- *chart_table*: product with most or fewest units, units of a product, price of the top seller, revenue leader, units in a category. The answer needs the chart and the table together, so the model must combine two views of the same data. Knobs: products, value labels, gridlines, theme, palette, font size, currency.

The v2 realism upgrade moved receipts and tables from flat renders to photographed sheets, redrew clocks as watch dials, gave charts press-style themes, and added the chart_table family. Each item stores its knob settings, so results can be cut by any knob.

**Answers are shown to be right, not claimed to be right.** Each item must pass three independent checks:

1. *Re-derivation.* A separate verifier module, written with different code (plain loops, a Bellman-Ford relaxation instead of the generator's breadth-first search, decimal rounding instead of integer arithmetic), recomputes every answer from the spec. Any disagreement stops generation.
2. *Render probes.* Pixel checks on the saved PNG confirm the image shows what the spec says: each bar is measured in pixels and must match its value within 3 px; clock hands must sit at the right angles; every grid cell has the right colour; each shape keeps at least 60% of its area visible and shows its colour; table text fits its cell; receipt lines stay on the paper; photographed items must keep contrast, ink retention and row alignment inside fixed bounds. No OCR and no model is involved.
3. *Ambiguity guards.* Items that a careful person could get wrong for honest reasons are dropped and redrawn: top bars less than 3 px apart, slices within 3 points, overlapping clock hands, a largest shape that is partly hidden, tied maxima, thresholds sitting on a data value, a revenue leader that a small chart reading error could flip.

`vtf validate` repeats all of this from scratch for a finished dataset: it regenerates every item from its seed, compares spec, question and image bytes, re-runs the verifier and the probes, and tests the grader by feeding it the true answer (must pass) and a corrupted one (must fail).

**Determinism is checked end to end.** `scripts/determinism.sh` generates the same dataset twice from seed 7 and compares every file byte for byte. A v2 run (9 families, 10 items per cell) gave 270/270 items identical across the two passes, with 273 files SHA-256 identical, and `vtf validate` scored 270/270 on every check in both passes. The same guarantees hold at full size: on the 405-item main set below, every validation check passes 405/405. Regeneration, probing and grading are pure functions of the seed, so a result can always be reproduced exactly.

**Grading free text fairly.** Small models answer in loose prose. Typed checkers turn a reply into a value: labels must name exactly one valid option (so "Pears or Plums" fails), numbers allow a stated tolerance only where reading off an unlabelled axis needs one, clock times wrap at 12 hours, orderings must match in sequence, euro amounts accept a decimal comma. Every miss is tagged as near miss, wrong or unparseable, which separates reading errors from format errors. An oracle baseline must score 100% and a random baseline gives the floor.

**Controlled sweeps.** The main set varies many factors at once. A sweep holds the content and question fixed and changes one knob at a time (gridlines on or off, numerals style, blur, font size and so on). If a model's answer flips, that knob alone caused it.

**Model-agnostic runs.** Any OpenAI-compatible vision endpoint plugs in. We used only free, local compute: llama.cpp on CPU with three small open models (Qwen2.5-VL 3B, Gemma 3 4B, SmolVLM2 2.2B, 4-bit). Runs resume after a crash.

## Results

Two v2 sets were built and checked, then answered by an oracle, a random guesser and the three small models. The full tables are in the results document; the numbers below come from the bench.

- **Main set:** 405 items, 9 families x 3 difficulties, seed 7, 15 items per cell. Validation: answer re-derivation 405/405 agree, render probes 405/405 pass, byte-identical regeneration 405/405, grader self-test 405/405. Generation drew 523 candidates and rejected 118 of them.
- **Sweep set:** 195 items, one knob changed at a time, seed 99. Every validation check passes 195/195.

**Main set accuracy**

| model | overall | easy | medium | hard | unparseable | median latency |
|---|---|---|---|---|---|---|
| oracle | 100% | 100% | 100% | 100% | 0 | 0.0s |
| random | 10% | 10% | 10% | 11% | 0 | 0.0s |
| qwen2.5-vl-3b | 58% | 66% | 58% | 50% | 6 | 17.54s |
| gemma3-4b | 45% | 56% | 46% | 35% | 14 | 35.41s |
| smolvlm2-2.2b | 36% | 52% | 32% | 24% | 21 | 12.96s |

The oracle scores 100% and random sits at 10%, so the grader and the items behave. Accuracy falls from easy to hard for every model, so the difficulty levels do what they claim.

![Accuracy heatmap for the v2 main set](img/heatmap-v2-main.png)

**By family (main set)**

| family | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b |
|---|---|---|---|
| bar_chart | 89% | 53% | 53% |
| chart_table | 24% | 33% | 7% |
| clock | 2% | 2% | 2% |
| grid_path | 27% | 22% | 38% |
| line_chart | 76% | 47% | 31% |
| pie_chart | 96% | 69% | 62% |
| receipt | 78% | 76% | 47% |
| shapes | 64% | 49% | 56% |
| table | 64% | 58% | 29% |

What we learned:

- **Combining a chart and a table is hard.** The new chart_table family scores 24%, 33% and 7%. Every question in it needs data from both the chart and the table, and no small model holds both views at once. smolvlm2-2.2b answers almost nothing here (7%).
- **Analog clocks still defeat all three models.** clock/time scores 4%, 0% and 0% (28 items), and the whole clock family sits at 2% for every model. Replies are well formed times that are simply wrong, so this is a reading failure, not a format failure. The watch-dial rendering did not change the picture from v1, where the family also sat near the floor.
- **Reading is easy, arithmetic over the image is not.** On photographed tables, lookup scores 96%, 100% and 50%, but column sums score 0% for all three (table/col_sum). On photographed receipts the printed total scores 94%, 88% and 65%, while counting units scores 12%, 25% and 12%.
- **Maze path length is near the floor.** grid_path/path_len scores 12%, 12% and 17%, while "is it reachable" scores 88%, 62% and 88%.
- **Photographed realism costs accuracy.** Receipts moved from flat renders to photographed thermal paper in v2; the family went from 84%, 80% and 60% (v1) to 78%, 76% and 47%. The smallest model lost the most. Unparseable replies also rose across the board (6, 14 and 21 against 0, 1 and 2 in v1): realistic photos push small models into prose the parser cannot type.
- **Layout details still move small models.** gemma3-4b reads bar labels at 68% when flat but 14% at 45 degrees and 0% at 90 degrees, and falls from 61% to 14% when a second axis is added. On receipts, qwen2.5-vl-3b degrades monotonically with every photo knob: blur, dot dropout, uneven light, perspective and sensor grain each take it from 100% to 73% to 60% as the level rises.

**Sweep set (one knob changed, content fixed)**

| model | overall on sweep set |
|---|---|
| oracle | 100% |
| random | 6% |
| qwen2.5-vl-3b | 48% |
| gemma3-4b | 35% |
| smolvlm2-2.2b | 31% |

![Accuracy heatmap for the v2 sweep set](img/heatmap-v2-sweep.png)

A flip is a group where changing only one knob turned a right answer wrong or the reverse. The clearest single-knob effects:

- gemma3-4b and smolvlm2-2.2b, pie labels: both flip 5/6 groups. smolvlm2-2.2b reads a slice share at 100% with percent labels and 17% with a legend.
- The photographed table in the sweep is harder than the flat one: qwen2.5-vl-3b scores 17% on table content there, and the light direction of the photo alone moves whole groups between 0% and 100%. The sweep's receipt surface matters too: slate 100%, wood 67%, linen 47% for qwen2.5-vl-3b.
- Clock knobs cause zero flips because every clock answer is already wrong; no single knob is to blame.
- Receipt blur levels cause no flips for qwen2.5-vl-3b (0/6 groups) on top of the same content, so its receipt losses in the main set come from the harder questions, not from blur alone.

**Determinism evidence.** The v2 determinism run: 270/270 items identical across two independent generations from seed 7, 273 files SHA-256 identical, `vtf validate` 270/270 on every check in both passes. On the main set itself, every check passes 405/405, including byte-identical regeneration of all 405 PNGs.

## Demo

`runs/vtf-demo-v2.mp4` (84 seconds, 1080p) shows the real pipeline with no staging: the dataset is generated twice from the same seed, both copies are validated item by item, a model answers, and the grader scores the replies. The two generations match byte for byte on screen.

## Limits and next steps

- Small CPU models only; the bench runs any hosted model unchanged by pointing at its endpoint.
- Photographed realism is simulated (skew, perspective, light, grain, fade, dropout), not collected from a real camera.
- Tolerances for estimated values (unlabelled axes) are set by hand per question type.
- Next: more families (maps, flowcharts, floor plans), multi-image questions, and per-model difficulty calibration so each set sits near a target accuracy.

The v1 results (8 families, 360 items, flat renders) are kept in a labelled historical section of the results document for comparison.
