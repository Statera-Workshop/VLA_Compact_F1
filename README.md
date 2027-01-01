# VLA_Compact_F1

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | LIBERO-Spatial demonstrations at 64 x 64, open loop |
| Verdict | **pass** - converged, better than the mean action |
| Metric | val action error, 16 steps, normalised (lower is better) = **0.4241** (reference: chance / trivial baseline = 0.8008) |
| Training loss, first 10 % → last 10 % | 0.79693 → 0.09211 |
| Compute | 0.113 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

F1 (Lv et al. 2025): understanding, foresight and action experts with one-way attention, foresight image built from coarse to fine scales, actions as inverse dynamics towards it. Workshop: the scales are regressed, not classified as residual tokens; open loop, normalised actions; with the images of other frames 0.9247 (information); 22.3 M parameters, 20000 steps, batch 32, 41391 train windows, 320 val windows; peak VRAM 3.2 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/rob4c.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/rob4c.py --model f1_vla
python - <<'EOF'
import json; print(json.load(open("runs/rob4_f1_vla/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
