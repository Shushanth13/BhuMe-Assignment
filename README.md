# BhuMe Boundary Assignment

A reproducible Python pipeline developed for the BhuMe boundary correction take-home assignment. It downloads the assignment data, generates corrected or flagged plot boundary predictions, validates the output schema, and optionally scores predictions against the provided example truths.

## Repository Structure

```
bhume-assignment-main/
├── data/
│   ├── malatavadi/
│   │   ├── predictions.geojson
│   │   ├── manifest.json
│   │   └── score.json
│   └── vadnerbhairav/
│       ├── predictions.geojson
│       ├── manifest.json
│       └── score.json
├── src/
│   ├── __init__.py
│   ├── cli.py
│   ├── config.py
│   ├── deps.py
│   ├── download.py
│   ├── geometry.py
│   ├── io_utils.py
│   ├── scorer.py
│   ├── solver.py
│   └── validate.py
├── scripts/
│   └── run_pipeline.py
├── pyproject.toml
├── uv.lock
├── requirements.txt
└── README.md
```

### Source Modules (`src/`)

| Module | Purpose |
| --- | --- |
| `cli.py` | Command-line entry point (`fetch`, `solve`, `score`, presets) |
| `config.py` | Pipeline configuration and solver presets |
| `deps.py` | Dependency checks and environment setup |
| `download.py` | Fetches village inputs and starter kit data |
| `geometry.py` | Geometry helpers for plot boundaries |
| `io_utils.py` | File I/O utilities for rasters, GeoJSON, and manifests |
| `scorer.py` | Computes IoU and overlap scores against example truths |
| `solver.py` | Core boundary correction/flagging logic |
| `validate.py` | Output schema and geometry validation |

### Data (`data/`)

Each village folder under `data/` contains the submission-ready artifacts:

- `predictions.geojson` — corrected/flagged plot geometries
- `manifest.json` — run manifest for the solve
- `score.json` — scoring results against example truths

Currently included: `malatavadi/`, `vadnerbhairav/`.

The repository intentionally does not track downloaded raw rasters, starter-kit unpacking, validation runs, or preset sweeps. These are reproducible local artifacts that would otherwise add noise to the submission. Raw data can be fetched directly from the BhuMe website using the command below.

## Installation

```powershell
python -m venv .venv
.venv/Scripts/Activate.ps1
pip install -r requirements.txt
pip install -e .
```

Alternatively, using [uv](https://docs.astral.sh/uv/) with the provided lockfile:

```powershell
uv sync
```

Requires Python 3.10 or newer.

## Pipeline Overview

1. **Fetch** — downloads village inputs and the starter kit into `data/raw`.
2. **Solve** — reads each village folder, applies a conservative correction preset, writes `predictions.geojson`, and records a run manifest.
3. **Validate** — checks required fields, allowed statuses, confidence bounds, and invalid geometry counts.
4. **Score** — compares predictions to `example_truths.geojson` where example truths are available.
5. **Finalize** — stores the resulting artifacts under `data/<village>/`.

The solver treats satellite imagery as the primary signal and `boundaries.tif` as a secondary hint. The hint layer is first aligned onto the imagery grid, then blended at a controlled weight, since the assignment describes it as approximate: it can support an edge decision but is not treated as ground truth.

Each prediction feature includes:

- `plot_number`
- `status` — `corrected` or `flagged`
- `confidence` — numeric value between `0` and `1`
- `method_note` — short explanation of the solver's decision
- `geometry` — resulting plot geometry

## Evaluation Snapshot

The public example truths are small samples, so they are used as schema and sanity checks rather than as a complete leaderboard. The final preset corrects a plot only when local imagery and the aligned boundary hint beat the official geometry by a calibrated margin; otherwise the plot is flagged to preserve precision and calibration.

| Village | Plots | Corrected | Flagged | Example-truth overlap | Baseline IoU | Prediction IoU | Mean IoU delta |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Vadnerbhairav | 2,457 | 923 | 1,534 | 4/6 | 0.5988 | 0.7464 | +0.1475 |
| Malatavadi | 2,508 | 231 | 2,277 | 1/3 | 0.4301 | 0.5146 | +0.0845 |

On the public example truths, the final output improves corrected plots without regressing any public example: Vadnerbhairav has 4 corrected and 2 flagged examples, and Malatavadi has 1 corrected and 2 flagged examples. The video walkthrough emphasizes that these are small public samples and that the hidden set is the real target.

Confidence is an evidence score rather than a learned probability. Higher values require the best candidate shift to beat the official baseline by a clear score margin, with special handling for one-pixel candidate plateaus. Flagged plots retain low confidence unless rejected outright for geometry or area mismatch.

## Signal Ablation Snapshot

A public-truth signal ablation was run during development. It is not required for submission, but the result is summarized here because it explains why the final combined mode is conservative.

| Signal mode | Vadner public delta | Malatavadi public delta | Interpretation |
| --- | ---: | ---: | --- |
| Imagery only | 0.0000 | 0.0000 | Imagery alone is too weak on the public subset. |
| Boundaries only | +0.2350 | -0.0799 | Strong on Vadnerbhairav but harmful on Malatavadi. |
| Imagery + boundaries | +0.1475 | +0.0845 | Final mode: improves both public subsets while preserving flags. |

## Reproducing the Results

**Download assignment data:**

```powershell
python -m bhume.cli fetch --out data/raw
```

**Run the full workflow for both villages using the final preset:**

```powershell
python scripts/run_pipeline.py --preset golden --include-flagged --run-score --json --out-root data
```

**Generate final outputs manually for one village:**

```powershell
python -m bhume.cli solve `
  --out data/vadnerbhairav/predictions.geojson `
  --manifest data/vadnerbhairav/manifest.json `
  --preset golden `
  --include-flagged
```

**Score one output:**

```powershell
python -m bhume.cli score `
  --predictions data/vadnerbhairav/predictions.geojson `
  --truth data/raw/34855_vadnerbhairav_chandavad_nashik/example_truths.geojson `
  --out data/vadnerbhairav/score.json
```

## Useful Commands

**List CLI commands:**

```powershell
python -m bhume.cli --help
```

**List solver presets:**

```powershell
python -m bhume.cli solve --list-presets
```

## Deliverables

The checked-in final outputs are:

- `data/vadnerbhairav/predictions.geojson`
- `data/vadnerbhairav/manifest.json`
- `data/vadnerbhairav/score.json`
- `data/malatavadi/predictions.geojson`
- `data/malatavadi/manifest.json`
- `data/malatavadi/score.json`

