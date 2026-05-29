# Co-localization Analysis of Slc39a9 and Lipid Rafts

This repository contains a single Jupyter Notebook that performs quantitative analysis of fluorescent signals in the nuclear regions.

## Analysis Overview
The notebook automates the following steps:
1. **Normalization:** Nuiclear signal channel is normalized via intensity percentile clipping (3rd to 97th percentiles).
2. **Segmentation:** Nuclear regions are segmented using the `Cellpose` (v<4) and eroded (enlarged) nuclear regions are defined
4. **Background Correction:** Image-wide background medians are calculated and subtracted from raw pixel intensities. This background estimation is sufficient in images of sparse colonies.
5. **Quantification & Co-localization:** Mean intensities are extracted from nuclear and eroded regions.

---

## Getting Started

This project uses `uv` for fast, reproducible dependency management. The exact environment state is locked in `uv.lock` and configured via `pyproject.toml`.

### Prerequisites
Make sure you have `uv` installed.

### Environment Replication & Running the Notebook

1. Clone the repository:

```Bash
git clone https://github.com/kAirdLab/2026_rbg_signal.git
cd 2026_rbg_signal
```

2. Recreate and sync the environment:

Run the following command in the project root. This will automatically create a local `.venv`:

```bash
uv sync
```

3. Run the jupyter notebook within the recreated environment