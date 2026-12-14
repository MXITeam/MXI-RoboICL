# RoboDojo results

MXI-RoboICL uses GPT-6 Astra and one demonstration per core task. Scores measure task progress on a 0–100 scale.

| Category | Tasks | Scored layouts | Mean |
|---|---:|---:|---:|
| Generalization | 12 | 224 | 61.95 |
| Precision | 8 | 150 | 72.13 |
| Long-Horizon | 8 | 129 | 71.48 |
| Memory | 6 | 94 | 98.15 |
| **Four-category overall** | **34** | **597** | **75.93** |

Of 604 evaluations, 597 yielded scores. Three Make Toast, two Cover Blocks and two Swap T evaluations returned no score. Six additional Organize Table layouts brought the count for that task to nine, with its mean unchanged at 83.33.

We average scores over layouts within each task, then give each task equal weight within its category. The overall score is the mean of the category means. In Generalization, we pool standard and randomized layouts for each task. Giving the two variants equal weight as on the RoboDojo leaderboard yields 61.91 for Generalization and 75.92 overall.

## Comparison with RoboICL v1

| Tasks | RoboICL v1 | MXI-RoboICL | Gain (points) |
|---|---:|---:|---:|
| Precision | 38.53 | 72.13 | +33.60 |
| Long-Horizon | 44.11 | 71.48 | +27.37 |
| Memory | 70.00 | 98.15 | +28.15 |
| All 22 shared tasks | 50.88 | 80.58 | +29.71 |
| 17 tasks evaluated by both systems | 64.73 | 81.53 | +16.80 |

[Table 2 of RoboICL v1](https://arxiv.org/abs/2609.34261v1) assigns zero to five unevaluated tasks. The 17-task comparison excludes them. Both comparisons weight the three categories equally. Gains use unrounded means.

## Core task settings

The [one-shot profile](../configs/protocols/one_shot_j18_b6.json) supplies 18 demonstration transitions and up to six online interactions. **Demo** identifies the demonstration episode. **H** is the number of action steps per prediction. **Note** indicates whether the paper includes an additional task instruction. Use `--task-note` for rows marked Yes. The [measurement and route tools](task-tools.md) have independent switches.

### Generalization

| Task | Demo | H | Note | Scored layouts | Mean |
|---|---:|---:|:---:|---:|---:|
| Stack Bowls | 1 | 15 | No | 20 | 90.75 |
| Push T | 0 | 10 | Yes | 20 | 100.00 |
| Pack Objects into Box | 37 | 20 | Yes | 20 | 44.75 |
| Fold Clothes | 0 | 10 | No | 20 | 72.00 |
| Hang Mugs | 0 | 15 | Yes | 15 | 48.33 |
| Sweep Blocks | 0 | 15 | Yes | 20 | 20.00 |
| Pour Liquid into Cup | 0 | 5 | Yes | 20 | 45.00 |
| Make Toast | 6 | 20 | Yes | 17 | 27.94 |
| Arrange Largest Number | 0 | 15 | No | 20 | 92.25 |
| Sort Nesting Dolls by Size | 0 | 15 | No | 20 | 95.00 |
| Store Laptop and Headphones | 0 | 15 | Yes | 12 | 11.67 |
| Stack Blocks | 0 | 10 | No | 20 | 95.75 |

### Precision

| Task | Demo | H | Note | Scored layouts | Mean |
|---|---:|---:|:---:|---:|---:|
| Fasten Screws | 0 | 25 | Yes | 20 | 77.50 |
| Insert Tubes | 0 | 10 | No | 20 | 70.00 |
| Plug in Charger | 0 | 5 | No | 20 | 75.00 |
| Pour Balls into Vase | 0 | 10 | Yes | 10 | 80.00 |
| Play Xylophone | 0 | 10 | No | 20 | 65.00 |
| Deposit Coin | 0 | 5 | No | 20 | 83.00 |
| Insert Key | 0 | 5 | Yes | 20 | 40.50 |
| Build Tower | 0 | 15 | No | 20 | 86.00 |

### Long-Horizon

| Task | Demo | H | Note | Scored layouts | Mean |
|---|---:|---:|:---:|---:|---:|
| Put Bottles into Dustbin | 10 | 10 | No | 20 | 91.00 |
| Play Tic Tac Toe | 0 | 15 | No | 20 | 98.75 |
| Classify Objects | 0 | 15 | Yes | 20 | 100.00 |
| Fill Pen Holder | 47 | 15 | No | 20 | 46.25 |
| Fill Egg Holder | 12 | 10 | Yes | 20 | 39.50 |
| Organize Table | 0 | 15 | Yes | 9 | 83.33 |
| Play Stacking Toy | 0 | 20 | Yes | 10 | 53.00 |
| Make Kong | 0 | 10 | Yes | 10 | 60.00 |

### Memory

| Task | Demo | H | Note | Scored layouts | Mean |
|---|---:|---:|:---:|---:|---:|
| Cover Blocks | 0 | 15 | No | 18 | 100.00 |
| Match and Pick from Conveyor | 0 | 10 | No | 20 | 100.00 |
| Swap T | 0 | 5 | No | 18 | 88.89 |
| Press by Number | 0 | 10 | No | 20 | 100.00 |
| Imitate Sorting Sequence | 0 | 20 | No | 8 | 100.00 |
| Swap Blocks | 1 | 10 | No | 10 | 100.00 |

## Open tasks

The [zero-shot profile](../configs/protocols/zero_shot_b25.json) allows up to 25 online interactions. The eight Open tasks average **73.13**, giving a five-category mean of **75.37** across 42 tasks.

| Task | Mean |
|---|---:|
| Align Blocks | 95.00 |
| Solve Equation | 100.00 |
| Stack Blocks by Language | 100.00 |
| General Pickup | 95.00 |
| Classify Objects by Language | 85.00 |
| Pick from Conveyor by Image | 40.00 |
| Store Tools in Toolbox | 10.00 |
| Pour by Language | 60.00 |

## Route assistance

On ten matched Pour Balls into Vase layouts, adding route preview and execution to the shared transfer primitives raises the mean from 70 to 100. This experiment uses a fixed demonstration, prompt and 600-step budget. The core benchmark reports 80.00 for this task.
