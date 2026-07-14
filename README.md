# DNA

Analysis code and Jupyter notebooks for DNA biophysics experiments.

## Contents

- `main.py` — small entry-point script.
- `*.ipynb` — analysis notebooks for individual experiments and techniques
  (e.g. magnetic field effect (MFE), ODMR, circular dichroism, and melting curves).
- Dated folders (e.g. `2026-07-14/`) — raw data and results from individual measurement sessions.

## Requirements

The analysis code uses the scientific Python stack:

- [NumPy](https://numpy.org/)
- [matplotlib](https://matplotlib.org/)

Install with:

```bash
pip install numpy matplotlib
```

## Usage

Run the entry-point script:

```bash
python main.py
```

Open the notebooks with Jupyter to reproduce individual analyses:

```bash
jupyter lab
```
