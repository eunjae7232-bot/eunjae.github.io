---
name: motionbricks
description: "Set up and use NVIDIA MotionBricks, a real-time generative motion model that fills in character or Unitree G1 robot animation between poses. Use when the user wants to generate in-between motion, locomotion or object interactions with MotionBricks, run its demos or editors, or integrate its runtime or ONNX models."
---

# NVIDIA MotionBricks

Upstream: https://github.com/NVlabs/motionbricks (reviewed at `54fc563aeaaf819a753d72cc9fdc6713989cdd43`).
This is a wrapper written for this repository. MotionBricks is a Python library
with demos and ships no skill of its own; its code and models are not vendored here.

## Check first

- The runtime, demos and editors need an NVIDIA GPU (TensorRT, CUDA 12), on
  Windows or x86-64 Linux. Upstream tested an RTX 4090. Run `nvidia-smi`; if it
  fails, do not try to run them.
- Also needed: Git LFS, uv, Python 3.12+.
- A Claude Code cloud session has no GPU, and its anonymous git access does not
  serve LFS files, so the models arrive as small pointer files. Code can be read
  and written there, but not run against the models.
- Without a supported GPU, the ONNX models can be called directly with ONNX
  Runtime, its CPU provider included. That skips the engines, demos and editors,
  and the caller prepares every tensor. See `docs/onnx_inference.md`.

## Install (on the GPU computer)

`/external/` is ignored by this repository's `.gitignore`:

```bash
git clone https://github.com/NVlabs/motionbricks.git external/motionbricks
cd external/motionbricks
git checkout 54fc563aeaaf819a753d72cc9fdc6713989cdd43
git lfs pull
uv sync
```

The first launch of each model builds a TensorRT plan and takes a few minutes.

## Run (from `external/motionbricks`)

| Goal | Command |
| --- | --- |
| Smallest test, no viewer | `uv run python docs/examples/generate_once.py` |
| Locomotion loop, no viewer | `uv run python docs/examples/locomotion_loop.py --model unitree_g1` |
| Generate between placed poses | `uv run python -m app.inbetweener_demo` |
| Character in a scene | `uv run python -m app.scene_preview --scene assets/scenes/soma_gym.scene.json` |
| Author a Smart Primitive | `uv run python -m app.smart_primitive_editor` |
| Author a scene | `uv run python -m app.scene_editor` |

## How it works

- Input: four context poses (the most recent ones shown) and one to four target poses.
- Output: 6 to 16 tokens of four poses at 30 Hz, about 0.6 to 1.9 s. The model picks the length.
- Longer motion: play the result, record what was shown, and use the last four
  poses as the next context.
- Two rigs: the SOMA human body and the Unitree G1 robot. A game character with
  another skeleton needs retargeting from SOMA.

Read before writing code: `docs/runtime_api.md` (integration), `docs/onnx_inference.md`
(tensors), `docs/guided_tutorial.md` (the apps). Upstream provides no Godot or
Unreal plugin in this repository; do not imply one exists.

## Licences

Code is Apache 2.0. Models use the NVIDIA Open Model Agreement, which permits
commercial use under its terms. The sample motions in `assets/motions` are for
evaluation only: do not ship them in a game.
