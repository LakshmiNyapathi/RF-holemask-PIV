# Hole-masked PIV for epithelial monolayers

Random-forest hole detection and PIV with hole masking on phase-contrast
time-lapse movies of epithelial monolayers.

> **Pre-trained models and training labels are archived on Zenodo:**
> [10.5281/zenodo.25429755](https://doi.org/10.5281/zenodo.25429755)
> Download them before running the notebook (see Contents below).

## Contents

**In this repo:**
- `piv_pipeline.ipynb` — the analysis notebook
- `README.md`, `LICENSE`

**On [Zenodo](https://doi.org/10.5281/zenodo.25429755)** (large files, download before running the notebook and place next to `piv_pipeline.ipynb`):
- `hole_detector_rf.pkl` — pre-trained random-forest hole detector (Nikon spinning-disk MDCK monolayers)
- `rf_labels_X.npy`, `rf_labels_y.npy` — hand-drawn pixel labels used to train the Nikon model
- `hole_detector_rf_zeiss.pkl` — Zeiss-specific model, retrained on top of the Nikon base with additional Zeiss labels
- `rf_labels_X_zeiss.npy`, `rf_labels_y_zeiss.npy` — the Zeiss training labels

## Setup

Python 3.10 or 3.11. In a terminal in the repo folder:

```bash
conda create -n hpiv python=3.11 -y
conda activate hpiv
pip install jupyterlab
jupyter lab
```

Open `piv_pipeline.ipynb` and **run cell §0 once** to install all
dependencies (`nd2reader`, `czifile`, `tifffile`, `scikit-learn`,
`scikit-image`, `openpiv`, `joblib`, `tqdm`, `matplotlib`, `seaborn`,
`pandas`).

## Input data

The pipeline reads `.tif`, `.tiff`, `.nd2`, and `.czi` directly. TIFF is
the most reliable — if you can, export your movies from Fiji as single-
channel phase TIFF (`File → Save As → Tiff...`) before running.

Put your movies anywhere inside `DATA_ROOT` (see §2 of the notebook).
Flat folders work; so do date/condition subfolders — the notebook
auto-discovers either way.

## What to edit

**§2** — set `DATA_ROOT` to your data folder:
```python
DATA_ROOT = Path(r"C:\path\to\your\data")
```

**§3** — in the active dataset block, set:
- `pixel_size_um` — microns per pixel
- `frame_interval_s` — seconds between frames
- `max_frames` — `None` for the whole movie, or an integer cap
- `phase_channel` — 0-based index of the phase channel (`0` for single-channel TIFF)
- `file_glob` — `'*.tif*'`, `'*.nd2*'`, or `'*.czi'`

Pick which dataset to run with `ACTIVE_DATASET` at the bottom of §3.

## Running

Run cells top to bottom. §9b (interactive labelling) is optional and only
works with a desktop; skip it on a headless machine.

## Outputs

Everything goes into `DATA_ROOT/piv_results/<ACTIVE_DATASET>/` and nothing
is overwritten — batch cells skip movies whose output already exists.

```
piv_results/<ACTIVE_DATASET>/
├── data/              # .npz per movie: u, v, hole masks, derived metrics
├── hole_masks/        # .tif per movie: binary hole masks over time
├── quivers/           # .tif per movie: RGB quiver timelapse
└── metrics.csv        # one row per (movie, frame)
```

## Retraining the hole detector on a different microscope

Set `'rf_labels_prefix': 'mylab'` in your dataset config and run §9b. The
retrained model saves as `hole_detector_rf_mylab.pkl` without
overwriting the original.

## Citation

If you use this code or the models, please cite:

> *[paper citation here once accepted]*

The models and training data are archived on Zenodo:
[10.5281/zenodo.25429755](https://doi.org/10.5281/zenodo.25429755)

## License

MIT — see the [LICENSE](LICENSE) file.
