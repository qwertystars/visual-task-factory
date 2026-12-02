# Visual Task Factory: results

Dataset: 195 items, 6 families x 3 difficulties, master seed 99.
Validation: 195 items re-checked; answer re-derivation 195/195 agree; render probes 195/195 pass; byte-identical regeneration 195/195.

## Accuracy by model

| model | overall | easy | medium | hard | unparseable | median latency |
|---|---|---|---|---|---|---|
| oracle | 100% | n/a | 100% | n/a | 0 | 0.0s |
| random | 6% | n/a | 6% | n/a | 0 | 0.0s |
| qwen2.5-vl-3b | 48% | n/a | 48% | n/a | 0 | 19.14s |
| gemma3-4b | 35% | n/a | 35% | n/a | 0 | 46.4s |
| smolvlm2-2.2b | 31% | n/a | 31% | n/a | 1 | 19.32s |

## Accuracy by family

| family | oracle | random | qwen2.5-vl-3b | gemma3-4b | smolvlm2-2.2b |
|---|---|---|---|---|---|
| bar_chart | 100% | 15% | 90% | 65% | 57% |
| clock | 100% | 0% | 0% | 0% | 0% |
| pie_chart | 100% | 33% | 89% | 56% | 61% |
| receipt | 100% | 0% | 66% | 57% | 45% |
| shapes | 100% | 0% | 42% | 0% | 8% |
| table | 100% | 0% | 17% | 17% | 14% |

## Question types (real models)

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

## Knobs that hurt most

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


## Controlled sweeps (same content, one knob changed)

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

