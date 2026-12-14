# Visual feedback experiments

These one-shot presets use 12 demonstration transitions and up to 12 online
interactions, three RGB cameras and common guidance for grasping, carrying,
placing and recovering. The main benchmark uses an 18/6 split. The presets
leave the task notes unchanged.

| Preset under `configs/experimental/visual_feedback/` | Explicit depth | Conditional triangulation | Head marks |
|---|---:|---:|---:|
| `depth.json` | yes | no | no |
| `tri.json` | no | yes | no |
| `headtri.json` | no | yes | yes |

Follow the [setup instructions](../README.md#quick-start), set `ASTRA_API_KEY`
and configure a copy of the preset. For example, to run Insert Tubes with
two-view triangulation, check the configuration before starting the simulator.

```bash
cp configs/experimental/visual_feedback/tri.json /path/to/visual-profile.json
# Configure endpoint and model in the copied profile.
"$ROBOICL_POLICY_PYTHON" -m roboicl.run insert_tubes \
  --shots 1 --seed 0 \
  --profile /path/to/visual-profile.json --dry-run

"$ROBOICL_POLICY_PYTHON" -m roboicl.run insert_tubes \
  --shots 1 --seed 0 \
  --profile /path/to/visual-profile.json
```

For a full-task evaluation, omit both `--layout` and `--official-layout-id`. These presets disable provider-specific prompt caching.

## Input geometry and image coordinates

Each RGB observation includes camera intrinsics, camera poses and robot
state. The runner updates the wrist poses at each observation. The inputs
exclude depth images, object poses, masks, detections and rewards.

Use the current `observation_id` for queries about that observation. Its
`view_specs` give each tile’s dimensions, scaled intrinsics K, camera pose T
in the environment frame and `layout_offset_uv`. Specify pixels as
`[column, row]` from the top left of the individual tile. At 640 × 480
pixels per tile, the left wrist, head and right wrist start at `[0,0]`,
`[640,0]` and `[1280,0]` in the combined image. Thumbnail intrinsics
use the displayed resolution. Use the current tiles for measurements.

If calibration is unavailable, the images remain visible and triangulation
is disabled for that observation. The runner caches each rendering and keeps
the original images intact.

## Head projection

`include_head_gripper_projection=true` marks the left gripper in magenta and
the right gripper in yellow on a copy of the head image. Each cross projects
a reference point 0.150 m along the positive x-axis of link 6, the same point
used in the wrist guides. The marks give nominal gripper positions.
They do not indicate contact or account for occlusion.

Each frame uses its own camera calibration and robot state. The runner
omits points behind the camera or outside the image. Missing calibration
leaves the image unmarked.

## Triangulation

With `include_conditional_triangulation=true`, the model can request a
position estimate before calling `act`. It selects the same visible feature
in two current views and sends a JSON message.

```json
{"type":"localization_request","observation_id":"COPY_CURRENT_ID","target":"visible tube tip","pixels":{"cam_head":[220,237],"cam_left_wrist":[402,410]}}
```

The host fits a point to the two camera rays by least squares. It checks
positive depth, ray angle and conditioning. The maximum reprojection error
is 2 pixels and the maximum ray gap is 0.02 m. A one-pixel perturbation
may change each coordinate by at most 0.02 m.

The host returns `localization_result` with the estimate and offsets to
the gripper centers, or a rejection. The model then sends
`act(actions, execution_note)` for the same observation. It may also
call `act` directly. A query adds one model request and consumes no
simulator steps. The runner rejects repeated queries, stale observation
IDs and messages that combine text with an action.

## Depth estimates

`require_depth_estimates=true` extends the action arguments for this preset.

```text
act(actions, execution_note, observation_id, depth_estimates)
```

`depth_estimates` contains 1–32 entries of this form.

```json
{"object":"visible object label","camera":"cam_head","pixel_uv":[220,237],"depth_m":0.45}
```

Estimate depth along the camera’s optical axis in meters. Include the object
being manipulated and, during placement, its destination. Each prediction
still supplies actions for both arms. The depth estimates apply to the
current decision. Demonstration actions keep their original format.

The runner checks the observation ID, fields, labels, camera, finite values,
pixel bounds and positive depth. It does not use the estimate to adjust
the action. When the object is occluded, the model can report missing depth.

```json
{"type":"depth_unavailable","observation_id":"COPY_CURRENT_ID","reason":"target is occluded"}
```

This ends inference without issuing a new motion. Invalid actions use the
runner’s recovery procedure, which holds the observed joint and gripper
targets for one simulator step. Depth estimation and triangulation run in
separate experiments.

## Timing and logs

A query and its subsequent action share a 105-second decision budget within
the 120-second simulator timeout. After a timeout, the runner waits for the
pending request to exit before sending another. Nonretryable errors,
including HTTP 402, stop requests on that model instance.

Logs include camera calibration, projected points, localization queries,
depth estimates and request errors. `triangulation_ok` records whether a
point passed the geometric checks. For depth estimates, `syntax_valid`
records whether the message matched the expected format.
