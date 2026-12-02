# Results

Full reports for the current v2 sets, copied from the generated reports. Every number below comes from the bench; nothing is rounded by hand.

## v2 main set

Dataset: 405 items, 9 families x 3 difficulties, master seed 7, 15 items per cell.
Validation (`vtf validate runs/v2-main --seed 7`): 405 items re-checked; answer re-derivation 405/405 agree; render probes 405/405 pass; byte-identical regeneration 405/405; grader accepts the true answer 405/405 and rejects a corrupted one 405/405.
Generation drew 523 candidates and accepted 405 (118 rejected: 68 probe rejects, 50 ambiguity rejects).

### Accuracy by model

| model | overall | easy | medium | hard | unparseable | median latency |
|---|---|---|---|---|---|---|
| oracle | 100% | 100% | 100% | 100% | 0 | 0.0s |
| random | 10% | 10% | 10% | 11% | 0 | 0.0s |
| qwen2.5-vl-3b | 58% | 66% | 58% | 50% | 6 | 17.54s |
| gemma3-4b | 45% | 56% | 46% | 35% | 14 | 35.41s |
| smolvlm2-2.2b | 36% | 52% | 32% | 24% | 21 | 12.96s |

### Accuracy by family

| family | oracle | random | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b |
|---|---|---|---|---|---|
| bar_chart | 100% | 13% | 89% | 53% | 53% |
| chart_table | 100% | 13% | 24% | 33% | 7% |
| clock | 100% | 2% | 2% | 2% | 2% |
| grid_path | 100% | 13% | 27% | 22% | 38% |
| line_chart | 100% | 16% | 76% | 47% | 31% |
| pie_chart | 100% | 31% | 96% | 69% | 62% |
| receipt | 100% | 0% | 78% | 76% | 47% |
| shapes | 100% | 2% | 64% | 49% | 56% |
| table | 100% | 2% | 64% | 58% | 29% |

### Question types (real models)

| family/question | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b | n |
|---|---|---|---|---|
| bar_chart/count_above | 56% | 33% | 33% | 9 |
| bar_chart/diff | 100% | 38% | 25% | 8 |
| bar_chart/shortest | 100% | 57% | 86% | 7 |
| bar_chart/tallest | 100% | 71% | 57% | 7 |
| bar_chart/top3 | 83% | 33% | 17% | 6 |
| bar_chart/value_of | 100% | 88% | 100% | 8 |
| chart_table/category_units | 0% | 0% | 0% | 1 |
| chart_table/name_of_max | 14% | 14% | 14% | 7 |
| chart_table/name_of_min | 22% | 56% | 0% | 9 |
| chart_table/price_of_max | 30% | 30% | 20% | 10 |
| chart_table/revenue_argmax | 25% | 38% | 0% | 8 |
| chart_table/units_of_name | 30% | 30% | 0% | 10 |
| clock/minutes_to_hour | 0% | 6% | 6% | 17 |
| clock/time | 4% | 0% | 0% | 28 |
| grid_path/path_len | 12% | 12% | 17% | 24 |
| grid_path/reachable | 88% | 62% | 88% | 8 |
| grid_path/walls | 15% | 15% | 46% | 13 |
| line_chart/crossings | 55% | 0% | 0% | 11 |
| line_chart/highest_at | 88% | 88% | 75% | 8 |
| line_chart/peak_month | 67% | 42% | 25% | 12 |
| line_chart/value_at | 93% | 64% | 36% | 14 |
| pie_chart/largest | 100% | 83% | 75% | 12 |
| pie_chart/share_of | 95% | 71% | 62% | 21 |
| pie_chart/smallest | 92% | 50% | 50% | 12 |
| receipt/line_total | 100% | 100% | 69% | 13 |
| receipt/priciest | 71% | 57% | 0% | 7 |
| receipt/total | 94% | 88% | 65% | 17 |
| receipt/units | 12% | 25% | 12% | 8 |
| shapes/count_color | 100% | 33% | 33% | 3 |
| shapes/count_combo | 91% | 73% | 82% | 11 |
| shapes/count_kind | 11% | 22% | 22% | 9 |
| shapes/largest_color | 100% | 33% | 67% | 3 |
| shapes/leftmost_kind | 62% | 62% | 69% | 13 |
| shapes/total | 67% | 33% | 33% | 6 |
| table/col_sum | 0% | 0% | 0% | 6 |
| table/count_gt | 30% | 10% | 10% | 10 |
| table/lookup | 96% | 100% | 50% | 24 |
| table/row_max | 60% | 20% | 0% | 5 |

### Knobs that hurt most

Accuracy for each value of a difficulty knob, within one family (largest spread first; groups of 3 or more items).

**qwen2.5-vl-3b**

- table / face: "dejavu": 61% (n=18), "narrow": 50% (n=8), "sans": 100% (n=5), "serif": 64% (n=14)
- line_chart / n_series: 2: 88% (n=26), 3: 45% (n=11), 4: 75% (n=8)
- receipt / blur: 0.0: 100% (n=15), 0.3: 73% (n=15), 0.8: 60% (n=15)
- receipt / dropout: 0.0: 100% (n=15), 0.015: 73% (n=15), 0.035: 60% (n=15)
- receipt / font_px: 15: 60% (n=15), 16: 73% (n=15), 18: 100% (n=15)
- receipt / light: 0.1: 100% (n=15), 0.2: 73% (n=15), 0.32: 60% (n=15)
- receipt / perspective: 0.0: 100% (n=15), 0.012: 73% (n=15), 0.028: 60% (n=15)
- receipt / sensor: 1.5: 100% (n=15), 2.5: 73% (n=15), 3.5: 60% (n=15)

**gemma3-4b**

- pie_chart / n_slices: 3: 89% (n=9), 4: 85% (n=13), 5: 67% (n=3), 6: 62% (n=13), 7: 20% (n=5), 8: 50% (n=2)
- bar_chart / label_rotation: 0: 68% (n=22), 30: 62% (n=8), 45: 14% (n=7), 60: 60% (n=5), 90: 0% (n=3)
- shapes / n_colors: 3: 73% (n=15), 5: 53% (n=15), 8: 20% (n=15)
- table / face: "dejavu": 56% (n=18), "narrow": 50% (n=8), "sans": 100% (n=5), "serif": 50% (n=14)
- pie_chart / start_angle: 0: 57% (n=7), 135: 80% (n=5), 45: 33% (n=6), 90: 78% (n=27)
- pie_chart / labels: "legend": 47% (n=15), "name": 67% (n=15), "pct": 93% (n=15)
- bar_chart / colors: "distinct": 60% (n=20), "shades": 20% (n=10), "single": 67% (n=15)
- bar_chart / dual_axis: false: 61% (n=38), true: 14% (n=7)

**smolvlm2-2.2b**

- receipt / blur: 0.0: 80% (n=15), 0.3: 20% (n=15), 0.8: 40% (n=15)
- receipt / dropout: 0.0: 80% (n=15), 0.015: 20% (n=15), 0.035: 40% (n=15)
- receipt / font_px: 15: 40% (n=15), 16: 20% (n=15), 18: 80% (n=15)
- receipt / light: 0.1: 80% (n=15), 0.2: 20% (n=15), 0.32: 40% (n=15)
- receipt / perspective: 0.0: 80% (n=15), 0.012: 20% (n=15), 0.028: 40% (n=15)
- receipt / sensor: 1.5: 80% (n=15), 2.5: 20% (n=15), 3.5: 40% (n=15)
- receipt / thermal_fade: 0.15: 80% (n=15), 0.28: 20% (n=15), 0.38: 40% (n=15)
- receipt / vignette: 0.1: 80% (n=15), 0.2: 20% (n=15), 0.3: 40% (n=15)

## v2 determinism

`scripts/determinism.sh` (seed 7, per-cell 10) generated the same dataset twice into two folders and compared every file byte for byte: 270/270 items identical across both passes, 273 files SHA-256 identical (270 PNGs plus the items, generation and validation records). `vtf validate` scored 270/270 on every check in both passes: identical spec, identical images, re-derivation, render probes, grader accepts truth, grader rejects corrupt. The fresh `vtf validate` on the main set above (405/405 on every check) re-confirms the same guarantees at full size.

## v2 sweep set

Dataset: 195 items, 6 families x 3 difficulties, master seed 99. Same content repeated with one visual knob changed at a time.
Validation (`vtf validate runs/v2-sweep --seed 99`): 195 items re-checked; answer re-derivation 195/195 agree; render probes 195/195 pass; byte-identical regeneration 195/195; grader accepts the true answer 195/195 and rejects a corrupted one 195/195.

### Accuracy by model

| model | overall | easy | medium | hard | unparseable | median latency |
|---|---|---|---|---|---|---|
| oracle | 100% | n/a | 100% | n/a | 0 | 0.0s |
| random | 6% | n/a | 6% | n/a | 0 | 0.0s |
| qwen2.5-vl-3b | 48% | n/a | 48% | n/a | 0 | 19.14s |
| gemma3-4b | 35% | n/a | 35% | n/a | 0 | 46.4s |
| smolvlm2-2.2b | 31% | n/a | 31% | n/a | 1 | 19.32s |

### Accuracy by family

| family | oracle | random | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b |
|---|---|---|---|---|---|
| bar_chart | 100% | 15% | 90% | 65% | 57% |
| clock | 100% | 0% | 0% | 0% | 0% |
| pie_chart | 100% | 33% | 89% | 56% | 61% |
| receipt | 100% | 0% | 66% | 57% | 45% |
| shapes | 100% | 0% | 42% | 0% | 8% |
| table | 100% | 0% | 17% | 17% | 14% |

### Question types (real models)

| family/question | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b | n |
|---|---|---|---|---|
| bar_chart/count_above | 100% | 71% | 86% | 7 |
| bar_chart/diff | 100% | 0% | 0% | 6 |
| bar_chart/tallest | 100% | 86% | 71% | 7 |
| bar_chart/top3 | 33% | 17% | 0% | 6 |
| bar_chart/value_of | 100% | 100% | 86% | 14 |
| clock/time | 0% | 0% | 0% | 42 |
| pie_chart/largest | 100% | 33% | 67% | 3 |
| pie_chart/share_of | 83% | 67% | 50% | 12 |
| pie_chart/smallest | 100% | 33% | 100% | 3 |
| receipt/line_total | 100% | 94% | 75% | 16 |
| receipt/priciest | 100% | 43% | 14% | 7 |
| receipt/total | 100% | 100% | 100% | 8 |
| receipt/units | 0% | 6% | 0% | 16 |
| shapes/count_color | 38% | 0% | 12% | 8 |
| shapes/count_kind | 0% | 0% | 0% | 2 |
| shapes/total | 100% | 0% | 0% | 2 |
| table/col_sum | 0% | 0% | 0% | 18 |
| table/count_gt | 0% | 0% | 0% | 6 |
| table/lookup | 100% | 100% | 83% | 6 |
| table/row_max | 0% | 0% | 0% | 6 |

### Knobs that hurt most

Accuracy for each value of a difficulty knob, within one family (largest spread first; groups of 3 or more items).

**qwen2.5-vl-3b**

- table / light_dir: [-0.534, 0.846]: 0% (n=6), [-0.896, -0.445]: 0% (n=6), [0.122, -0.993]: 0% (n=6), [0.632, 0.775]: 100% (n=6), [0.86, 0.51]: 0% (n=6), [0.907, -0.421]: 0% (n=6)
- table / noise_seed: 1374723393: 0% (n=6), 1618420509: 100% (n=6), 1664218163: 0% (n=6), 235836843: 0% (n=6), 611876534: 0% (n=6), 889335363: 0% (n=6)
- table / skew_deg: -0.08: 0% (n=6), -1.42: 100% (n=6), 0.5: 0% (n=6), 1.02: 0% (n=6), 1.06: 0% (n=6), 1.73: 0% (n=6)
- receipt / light_dir: [-0.249, 0.969]: 0% (n=8), [-0.374, -0.928]: 0% (n=8), [-0.573, 0.819]: 100% (n=7), [-0.653, 0.757]: 100% (n=8), [-0.99, -0.141]: 100% (n=8), [0.774, 0.633]: 100% (n=8)
- receipt / noise_seed: 1567211832: 100% (n=8), 2108418017: 100% (n=7), 512459556: 100% (n=8), 635694469: 0% (n=8), 965595243: 0% (n=8), 981432854: 100% (n=8)
- receipt / surface: "linen": 47% (n=15), "slate": 100% (n=8), "wood": 67% (n=24)
- table / face: "dejavu": 0% (n=18), "sans": 0% (n=6), "serif": 50% (n=12)
- receipt / face: "courier": 100% (n=8), "mono": 59% (n=39)

**gemma3-4b**

- table / light_dir: [-0.534, 0.846]: 0% (n=6), [-0.896, -0.445]: 0% (n=6), [0.122, -0.993]: 0% (n=6), [0.632, 0.775]: 100% (n=6), [0.86, 0.51]: 0% (n=6), [0.907, -0.421]: 0% (n=6)
- table / noise_seed: 1374723393: 0% (n=6), 1618420509: 100% (n=6), 1664218163: 0% (n=6), 235836843: 0% (n=6), 611876534: 0% (n=6), 889335363: 0% (n=6)
- table / skew_deg: -0.08: 0% (n=6), -1.42: 100% (n=6), 0.5: 0% (n=6), 1.02: 0% (n=6), 1.06: 0% (n=6), 1.73: 0% (n=6)
- receipt / light_dir: [-0.249, 0.969]: 0% (n=8), [-0.374, -0.928]: 12% (n=8), [-0.573, 0.819]: 43% (n=7), [-0.653, 0.757]: 100% (n=8), [-0.99, -0.141]: 100% (n=8), [0.774, 0.633]: 88% (n=8)
- receipt / noise_seed: 1567211832: 100% (n=8), 2108418017: 43% (n=7), 512459556: 100% (n=8), 635694469: 12% (n=8), 965595243: 0% (n=8), 981432854: 88% (n=8)
- bar_chart / n_bars: 6: 86% (n=14), 7: 70% (n=20), 8: 0% (n=6)
- pie_chart / labels: "legend": 50% (n=6), "name": 17% (n=6), "pct": 100% (n=6)
- receipt / surface: "linen": 20% (n=15), "slate": 100% (n=8), "wood": 67% (n=24)

**smolvlm2-2.2b**

- receipt / light_dir: [-0.249, 0.969]: 0% (n=8), [-0.374, -0.928]: 0% (n=8), [-0.573, 0.819]: 14% (n=7), [-0.653, 0.757]: 100% (n=8), [-0.99, -0.141]: 88% (n=8), [0.774, 0.633]: 62% (n=8)
- receipt / noise_seed: 1567211832: 88% (n=8), 2108418017: 14% (n=7), 512459556: 100% (n=8), 635694469: 0% (n=8), 965595243: 0% (n=8), 981432854: 62% (n=8)
- bar_chart / n_bars: 6: 86% (n=14), 7: 55% (n=20), 8: 0% (n=6)
- pie_chart / labels: "legend": 17% (n=6), "name": 67% (n=6), "pct": 100% (n=6)
- table / light_dir: [-0.534, 0.846]: 0% (n=6), [-0.896, -0.445]: 0% (n=6), [0.122, -0.993]: 0% (n=6), [0.632, 0.775]: 83% (n=6), [0.86, 0.51]: 0% (n=6), [0.907, -0.421]: 0% (n=6)
- table / noise_seed: 1374723393: 0% (n=6), 1618420509: 83% (n=6), 1664218163: 0% (n=6), 235836843: 0% (n=6), 611876534: 0% (n=6), 889335363: 0% (n=6)
- table / skew_deg: -0.08: 0% (n=6), -1.42: 83% (n=6), 0.5: 0% (n=6), 1.02: 0% (n=6), 1.06: 0% (n=6), 1.73: 0% (n=6)
- receipt / surface: "linen": 7% (n=15), "slate": 88% (n=8), "wood": 54% (n=24)

### Controlled sweeps (same content, one knob changed)

Accuracy for each knob value; *flips* = groups where changing only this knob turned a right answer wrong or the reverse.

**qwen2.5-vl-3b**

| family / knob | value: accuracy | flips |
|---|---|---|
| bar_chart / gridlines | false: 83%, true: 100% | 1/6 |
| bar_chart / horizontal | false: 100%, true: 83% | 1/6 |
| bar_chart / label_rotation | 0: 100%, 30: 100%, 45: 83%, 90: 100% | 1/6 |
| bar_chart / value_labels | false: 100%, true: 83% | 1/6 |
| clock / minute_ticks | false: 0%, true: 0% | 0/6 |
| clock / numerals | "all": 0%, "none": 0%, "quarters": 0%, "roman": 0% | 0/6 |
| clock / second_hand | false: 0%, true: 0% | 0/6 |
| clock / similar_hands | false: 0%, true: 0% | 0/6 |
| pie_chart / labels | "legend": 83%, "name": 83%, "pct": 100% | 1/6 |
| receipt / blur | 0.0: 67%, 0.3: 67%, 0.8: 67%, 1.5: 67% | 0/6 |
| receipt / ink | "dark": 67%, "faded": 67% | 0/6 |
| receipt / skew_deg | -0.0: 100%, -0.99: 100%, -1.5: 67%, 0.0: 60%, 0.22: 0%, 1.11: 0%, 1.5: 67%, 1.51: 100%, 1.73: 100% | 0/6 |
| shapes / background | "noise": 50%, "plain": 33% | 1/6 |
| table / font_px | 10: 17%, 12: 17%, 15: 17%, 20: 17% | 0/6 |
| table / rules | false: 17%, true: 17% | 0/6 |
| table / zebra | false: 17%, true: 17% | 0/6 |

**gemma3-4b**

| family / knob | value: accuracy | flips |
|---|---|---|
| bar_chart / gridlines | false: 50%, true: 67% | 1/6 |
| bar_chart / horizontal | false: 67%, true: 50% | 1/6 |
| bar_chart / label_rotation | 0: 67%, 30: 100%, 45: 67%, 90: 83% | 1/6 |
| bar_chart / value_labels | false: 50%, true: 67% | 1/6 |
| clock / minute_ticks | false: 0%, true: 0% | 0/6 |
| clock / numerals | "all": 0%, "none": 0%, "quarters": 0%, "roman": 0% | 0/6 |
| clock / second_hand | false: 0%, true: 0% | 0/6 |
| clock / similar_hands | false: 0%, true: 0% | 0/6 |
| pie_chart / labels | "legend": 50%, "name": 17%, "pct": 100% | 5/6 |
| receipt / blur | 0.0: 50%, 0.3: 50%, 0.8: 50%, 1.5: 50% | 2/6 |
| receipt / ink | "dark": 50%, "faded": 50% | 0/6 |
| receipt / skew_deg | -0.0: 0%, -0.99: 100%, -1.5: 67%, 0.0: 60%, 0.22: 0%, 1.11: 0%, 1.5: 83%, 1.51: 100%, 1.73: 100% | 2/6 |
| shapes / background | "noise": 0%, "plain": 0% | 0/6 |
| table / font_px | 10: 17%, 12: 17%, 15: 17%, 20: 17% | 0/6 |
| table / rules | false: 17%, true: 17% | 0/6 |
| table / zebra | false: 17%, true: 17% | 0/6 |

**smolvlm2-2.2b**

| family / knob | value: accuracy | flips |
|---|---|---|
| bar_chart / gridlines | false: 67%, true: 67% | 0/6 |
| bar_chart / horizontal | false: 67%, true: 33% | 2/6 |
| bar_chart / label_rotation | 0: 67%, 30: 100%, 45: 50%, 90: 67% | 1/6 |
| bar_chart / value_labels | false: 50%, true: 50% | 2/6 |
| clock / minute_ticks | false: 0%, true: 0% | 0/6 |
| clock / numerals | "all": 0%, "none": 0%, "quarters": 0%, "roman": 0% | 0/6 |
| clock / second_hand | false: 0%, true: 0% | 0/6 |
| clock / similar_hands | false: 0%, true: 0% | 0/6 |
| pie_chart / labels | "legend": 17%, "name": 67%, "pct": 100% | 5/6 |
| receipt / blur | 0.0: 50%, 0.3: 50%, 0.8: 50%, 1.5: 17% | 2/6 |
| receipt / ink | "dark": 50%, "faded": 50% | 0/6 |
| receipt / skew_deg | -0.0: 0%, -0.99: 100%, -1.5: 33%, 0.0: 40%, 0.22: 0%, 1.11: 0%, 1.5: 67%, 1.51: 100%, 1.73: 100% | 2/6 |
| shapes / background | "noise": 17%, "plain": 0% | 1/6 |
| table / font_px | 10: 0%, 12: 17%, 15: 17%, 20: 17% | 1/6 |
| table / rules | false: 17%, true: 17% | 0/6 |
| table / zebra | false: 17%, true: 17% | 0/6 |

## v1 historical results (8 families, pre-realism images)

These numbers are from the earlier v1 build, before the realism upgrades (photographed receipts and tables, realistic watch dials, press-style charts) and before the chart_table family. They are kept for comparison only; the v2 tables above are the current results.

### v1 main set

Dataset: 360 items, 8 families x 3 difficulties, master seed 7.
Validation: 360 items re-checked; answer re-derivation 360/360 agree; render probes 360/360 pass; byte-identical regeneration 360/360.

| model | overall | easy | medium | hard | unparseable | median latency |
|---|---|---|---|---|---|---|
| oracle | 100% | 100% | 100% | 100% | 0 | 0.0s |
| random | 10% | 11% | 10% | 8% | 0 | 0.0s |
| qwen2.5-vl-3b | 61% | 71% | 57% | 55% | 0 | 8.97s |
| gemma3-4b | 47% | 57% | 44% | 41% | 1 | 18.49s |
| smolvlm2-2.2b | 45% | 58% | 43% | 32% | 2 | 6.14s |

| family | oracle | random | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b |
|---|---|---|---|---|---|
| bar_chart | 100% | 9% | 78% | 62% | 56% |
| clock | 100% | 0% | 7% | 0% | 7% |
| grid_path | 100% | 13% | 27% | 22% | 38% |
| line_chart | 100% | 18% | 91% | 49% | 47% |
| pie_chart | 100% | 27% | 87% | 64% | 62% |
| receipt | 100% | 2% | 84% | 80% | 60% |
| shapes | 100% | 2% | 64% | 49% | 56% |
| table | 100% | 7% | 51% | 51% | 33% |

### v1 sweep set

Dataset: 184 items, 6 families x 3 difficulties, master seed 99.
Validation: 184 items re-checked; answer re-derivation 184/184 agree; render probes 184/184 pass; byte-identical regeneration 184/184.

| model | overall | unparseable | median latency |
|---|---|---|---|
| oracle | 100% | 0 | 0.0s |
| random | 7% | 0 | 0.0s |
| qwen2.5-vl-3b | 55% | 0 | 9.71s |
| gemma3-4b | 40% | 0 | 21.47s |
| smolvlm2-2.2b | 28% | 3 | 6.83s |

| family | oracle | random | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b |
|---|---|---|---|---|---|
| bar_chart | 100% | 15% | 90% | 60% | 45% |
| clock | 100% | 0% | 0% | 0% | 0% |
| pie_chart | 100% | 33% | 78% | 61% | 44% |
| receipt | 100% | 0% | 81% | 69% | 53% |
| shapes | 100% | 0% | 42% | 0% | 8% |
| table | 100% | 0% | 50% | 39% | 14% |

The v1 per-question, per-knob and controlled-sweep tables are in the repository history (commit before the v2 results update) and in the HTML reports shipped with the v1 sample outputs.
