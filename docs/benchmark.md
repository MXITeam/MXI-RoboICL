# Reported benchmark results

These are the aggregate results reported in the paper. The cover plot is rendered from the paper's benchmark figure.

| Category | Tasks | Scored layouts | Mean |
|---|---:|---:|---:|
| Generalization | 12 | 224 | 61.95 |
| Precision | 8 | 150 | 72.13 |
| Long-Horizon | 8 | 129 | 71.48 |
| Memory | 6 | 94 | 98.15 |
| **Four-category overall** | **34** | **597** | **75.93** |

The four-category score weights tasks equally within each category, then weights the four category means equally. Values are rounded only after aggregation. Of 604 core layout records, 597 have numerical scores, with 8–20 scored layouts per task. Organize Table averages 83.33 on nine scored layouts, including six follow-up evaluations.

| Additional comparison | Mean |
|---|---:|
| Open: eight historical tasks | 73.13 |
| Five-category overall | 75.37 |
| Shared 22-task, three-category mean | 80.58 |
| Original RoboICL on those three categories | 50.88 |
| Gain over original RoboICL | 29.71 |

Open results are historical reported scores, separate from the 597 scored non-Open layouts. The shared 22-task comparison covers Precision, Long-Horizon, and Memory.

## Configuration scope

The reported non-Open configuration uses one demonstration, J18/B6, task-specific fixed action horizons, calibrated camera views, wrist gripper guides, and `act` as the model-facing tool. The Open configuration uses zero demonstrations and J0/B25.

Task-local route tools, landmark measurements, alternative task guidance, and visual-feedback presets define additional configurations. Enabling them or changing demonstrations is not a reproduction of the reported core benchmark.

Runtime evaluation writes its own outputs under the configured results directory.
