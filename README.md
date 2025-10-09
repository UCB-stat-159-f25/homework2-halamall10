
# LIGO Gravitational-Wave Tutorial (Stat 159/259 – HW2)

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/halamall10/homework2/binder?labpath=LOSC_Event_tutorial.ipynb)

This repo restructures the LIGO tutorial for **reproducibility**:
- Packages the helper script as a Python module: `ligotools/readligo.py`
- Provides a pinned Conda environment (`environment.yml`) so the notebook runs the same on DataHub and Binder
- Fixes SciPy window calls to work on modern SciPy (`scipy.signal.windows`)
- Includes a Binder launch so graders can run the notebook in the cloud

## Contents
- `LOSC_Event_tutorial.ipynb` – main analysis notebook (auto-opens on Binder)
- `ligotools/` – Python package (`__init__.py`, `readligo.py`)
- `environment.yml` – Conda env (Python + numpy/scipy/matplotlib/h5py + decorator + ipykernel)
- Data files: `BBH_events_v3.json`, `*_template.hdf5`, `H-*.hdf5`, `L-*.hdf5`
- `ai_documentation.txt` – required AI usage log


