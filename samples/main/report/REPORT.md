# Visual Task Factory: results

Dataset: 405 items, 9 families x 3 difficulties, master seed 7.
Validation: 405 items re-checked; answer re-derivation 405/405 agree; render probes 405/405 pass; byte-identical regeneration 405/405.

## Accuracy by model

| model | overall | easy | medium | hard | unparseable | median latency |
|---|---|---|---|---|---|---|
| oracle | 100% | 100% | 100% | 100% | 0 | 0.0s |
| random | 10% | 10% | 10% | 11% | 0 | 0.0s |
| qwen2.5-vl-3b | 58% | 66% | 58% | 50% | 6 | 17.54s |
| gemma3-4b | 45% | 56% | 46% | 35% | 14 | 35.41s |
| smolvlm2-2.2b | 36% | 52% | 32% | 24% | 21 | 12.96s |

## Accuracy by family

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

## Question types (real models)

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

## Knobs that hurt most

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

