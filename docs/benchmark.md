# Benchmark Results

Summary of the evaluation results reported in the MXI-RoboICL paper on RoboDojo with GPT-6 Astra.

| Category | Tasks | Scored layouts | Mean |
|---|---:|---:|---:|
| Generalization | 12 | 224 | 61.95 |
| Precision | 8 | 150 | 72.13 |
| Long-Horizon | 8 | 129 | 71.48 |
| Memory | 6 | 94 | 98.15 |
| **Four-category overall** | **34** | **597** | **75.93** |

Tasks are weighted equally within each category, and categories are weighted equally overall. Of 604 core layout records, 597 have numerical scores, with 8–20 scored layouts per task. Organize Table averages 83.33 on nine scored layouts, including six follow-up evaluations.

| Additional comparison | Mean |
|---|---:|
| Open category (8 zero-shot tasks) | 73.13 |
| Five-category overall (42 tasks) | 75.37 |
| Shared 22-task, three-category mean | 80.58 |
| Original RoboICL Report (22 shared tasks) | 50.88 |
| Gain over original RoboICL | +29.71 |

The shared 22-task comparison covers Precision, Long-Horizon, and Memory.

## Default Configuration

The default one-shot profile (`configs/protocols/one_shot_j18_b6.json`) uses J18/B6 with task-specific action horizons (`configs/adaptive_horizons.json`), calibrated camera views, observation-bound wrist poses, and projected wrist grasp references over the `act` interface. Optional task notes and task-local tools are disabled by default; see the [README](../README.md#optional-extensions) to enable them.
