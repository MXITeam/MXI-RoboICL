<h1 align="center">MXI-RoboICL</h1>
<p align="center"><em>Geometry-Aware Embodied In-Context Learning</em></p>
<p align="center">
  <a href="https://mxiteam.github.io/MXI-RoboICL/">Project Page</a> ·
  <a href="docs/benchmark.md">Results</a> ·
  <a href="#quick-start">Quick Start</a>
</p>

![MXI-RoboICL overview](images/method_overview.png)

MXI-RoboICL uses a frozen vision-language model to control two robot arms from a single demonstration. At each decision, the model predicts a sequence of arm and gripper commands. The next observation and a record of the executed steps return to the model.

- **Demonstration and online history.** The model sees 18 transitions sampled across the demonstration and up to six from the current episode.
- **Camera geometry.** Each wrist image is paired with the camera pose and robot state at capture time.
- **Grasp references.** A red cross marks the nominal grasp center and cyan lines mark the inner finger-pad edges. The model also receives their pixel coordinates, the 3D grasp center, and the pad separation estimated from the preceding gripper command.

## Results

With GPT-6 Astra, MXI-RoboICL scores **75.93** across 34 one-shot RoboDojo tasks. Each category receives equal weight.

![Benchmark performance](images/teaser_benchmark.png)

| Category | Tasks | Scored layouts | MXI-RoboICL |
|---|---:|---:|---:|
| Generalization | 12 | 224 | 61.95 |
| Precision | 8 | 150 | 72.13 |
| Long-Horizon | 8 | 129 | 71.48 |
| Memory | 6 | 94 | 98.15 |
| **Four-category overall** | **34** | **597** | **75.93** |

Including eight zero-shot Open tasks (mean **73.13**) brings the five-category mean to **75.37** across 42 tasks.

On the 22 tasks shared with RoboICL v1, the three-category mean rises from 50.88 to 80.58 (+29.71 points). RoboICL v1 assigned zero to five unevaluated tasks. Across the 17 tasks both systems evaluated, the means are 64.73 and 81.53 (+16.80 points).

The [task results and settings](docs/benchmark.md) list each demonstration, action horizon and layout count. The paper uses an extra instruction on 15 tasks. For these tasks, pass `--task-note` to include it. Task-specific tools have [separate switches](#optional-extensions).

## Quick Start

### 1. Installation

Simulation requires **Linux, an NVIDIA GPU (CUDA/Vulkan), and Isaac Sim 5.1**. Use separate Python environments for the policy (Python 3.11) and simulator.

```bash
git clone --recurse-submodules https://github.com/MXITeam/MXI-RoboICL.git
cd MXI-RoboICL
```

For an existing checkout, initialize the pinned submodules (`configs/upstream.lock.json`):

```bash
git submodule update --init --recursive
```

Install Isaac Sim and the pinned IsaacLab and cuRobo dependencies in the simulator environment. Then set up the policy environment and install the simulator adapter dependencies.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r setup/requirements-policy.txt

export ROBOICL_POLICY_PYTHON="$PWD/.venv/bin/python"
export ROBOICL_SIM_PYTHON=/path/to/isaac-sim-environment/bin/python
export ROBOICL_DATA_ROOT="$PWD/data"
export ROBOICL_RESULTS_ROOT="$PWD/results"
source setup/paths.sh

"$ROBOICL_SIM_PYTHON" -m pip install -r setup/requirements-sim.txt -c setup/constraints-sim.txt
```

If the simulator needs a specific C++ runtime, set `ROBOICL_SIM_LD_PRELOAD` to the path of its `libstdc++.so.6`.

### 2. Assets and Demonstrations

Fetch the pinned RoboDojo asset tree:

```bash
"$ROBOICL_POLICY_PYTHON" setup/fetch_assets.py \
  --data-root "$ROBOICL_DATA_ROOT" \
  --cache /path/to/robodojo-asset-cache
```

For a one-shot task, use the episode listed in the [task settings](docs/benchmark.md#core-task-settings). Place its HDF5 file from the [RoboDojo dataset](https://huggingface.co/datasets/RoboDojo-Benchmark/RoboDojo) under:

```text
data/runtime-data/<task>/train/episode_*.hdf5
```

For the one-shot benchmark, the runner samples 18 non-overlapping action windows across the demonstration, from the first window to the last one that satisfies the action limits. It checks the images and their capture-time calibration.

### 3. Run Evaluation

Copy the profiles you plan to use. Set the Responses API `endpoint` and `model` in each copy.

```bash
cp configs/protocols/one_shot_j18_b6.json /path/to/profile.json
cp configs/protocols/zero_shot_b25.json /path/to/zero-shot-profile.json
export ASTRA_API_KEY=your-provider-key
```

Run a preflight check (no simulator or API calls):

```bash
"$ROBOICL_POLICY_PYTHON" -m roboicl.run fill_pen_holder \
  --shots 1 --seed 0 --profile /path/to/profile.json --dry-run
```

Launch evaluation:

```bash
# One-shot (default J18/B6, shared act interface)
"$ROBOICL_POLICY_PYTHON" -m roboicl.run fill_pen_holder \
  --shots 1 --seed 0 --gpu 0 --profile /path/to/profile.json

# Zero-shot Open tasks (J0/B25)
"$ROBOICL_POLICY_PYTHON" -m roboicl.run align_blocks \
  --shots 0 --seed 0 --gpu 0 --profile /path/to/zero-shot-profile.json
```

Use `--variant random` for randomized layouts and `--official-layout-id N` to evaluate a single layout (omit it to run the full layout set).

---

## Optional Extensions

Task notes and task-specific tools are off by default.

- `--task-note` adds the instruction for the selected task. See [task guidance](docs/task-guidance.md) for the 15 supported tasks.
- `--enable-task-geometry` enables handle and peg measurements for `hang_mugs`.
- `--enable-route-tools` enables route preview and execution for `pour_balls_into_vase`. See [tool examples](docs/task-tools.md).
- The [visual feedback experiments](docs/visual-feedback.md) use separate 12/12 profiles for triangulation, head-view projections and depth estimation.

---

## Repository Structure

```text
roboicl/        Policy loop, camera geometry, reference builder, runner, and optional extensions
configs/        Shared harness, protocol profiles, action horizons, and task configurations
setup/          Dependency pins, asset fetching, and environment setup scripts
docs/           Benchmark tables and optional extension references
third_party/    Pinned RoboDojo simulator and evaluator submodules
```

---

## Cite the project

```bibtex
@misc{mxi2026roboicl,
  title   = {MXI-RoboICL: Geometry-Aware Embodied In-Context Learning},
  author  = {{MXI Team}},
  year    = {2026},
  url     = {https://mxiteam.github.io/MXI-RoboICL/}
}
```

## Credits and License

MXI-RoboICL builds on [RoboICL](https://arxiv.org/abs/2609.34261) and [RoboDojo](https://github.com/Mosi-AI/RoboDojo). Project code is released under the [MIT License](LICENSE), except the optional route-transfer module under `roboicl/pour_route/`, which retains its [Apache-2.0 License](roboicl/pour_route/LICENSE).
