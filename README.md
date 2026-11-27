# riga-quantum-landcover
# Quantum Machine Learning for Land Cover Classification in Latvia

Course project: *Quantum Computing Use Cases in Latvia* (DatZD014), Full project.
Task: forest vs. cropland classification for 10 m pixels around Riga
(Sentinel-2 summer 2021 features, ESA WorldCover v200 labels).
Methods: quantum kernel SVM and variational quantum classifier (VQC), compared
with classical SVM / random forest. Ideal and noisy simulation, plus runs on
IBM `ibm_fez` and IQM Emerald.

## Files

| File | Content |
|---|---|
| `Riga-quantum-landcover.ipynb` | The notebook with all code and saved outputs |
| `data/riga_forest_vs_crop.csv` | Sampled pixels: 6 features, label, row/col (2,000 samples) |
| `data/quantum_data.npz` | 4-feature quantum-ready subsets (100 train / 50 test) |
| `data/results_ibm.npz` | Trained VQC weights, test samples, ideal / noisy-sim / IBM predictions |
| `data/results_ibm_kernel.npz` | Kernel matrices (ideal, noisy-sim, IBM hardware) |
| `data/results_iqm.npz` | VQC predictions on IQM Emerald |
| `data/results_iqm_kernel_small.npz` | 6-sample kernel on IQM Emerald |
| `data/results_limits.npz`, `data/limits_experiment.png` | Qubit / training-size sweep |
| `data/iqm_jobs_export.json` | Job history exported from IQM Resonance (raw counts) |

Not included: the Sentinel-2 composite (`riga_s2_composite_2021.nc`, large).
It is rebuilt by the data steps in the notebook (Steps 1-9). A rebuild can differ
slightly from ours (the data server returned temporary HTTP 503 errors during our
download), so use the CSV to reproduce the reported results.

## How to read the notebook

The notebook is a record of the experiments as they were run, in several Google
Colab sessions with restarts in between. **Do not use "Run all".**

- The saved cell outputs are the reference for all numbers in the report.
- Some cells document failed attempts on purpose (for example the first VQC
  inference check, the IQM mock backend, and the declined IQM job).
- **Hardware cells** (IBM Runtime, IQM Resonance) submit real jobs. They need
  your own accounts and tokens (stored as Colab Secrets, never in the code) and
  they consume free quota. Skip them and use the saved outputs and the
  `results_*.npz` files.

## Reproducing results without hardware

1. Put the files of `data/` where the notebook expects them. The notebook reads
   from `P = "/content/drive/MyDrive/"` (Google Drive). Either copy the files
   there, or set `P = "data/"` after cloning this repository.
2. Run the data and classical steps (Steps 7-12) and the ideal / noisy
   simulations. Load saved hardware results from the `.npz` files.
3. Section numbers of the report: data (Steps 1-11), kernel (Step 12),
   VQC (Step 13), noisy simulation (Step 15), IBM hardware (Steps 16-17),
   IQM hardware (Steps 18-19), limits experiment (Step 20), worked examples (Step 21).

## Software versions

- IBM runs and simulations: qiskit 2.6.2, qiskit-ibm-runtime 0.52.1, qiskit-aer 0.18.2
- IQM runs and limits experiment: qiskit 2.1.2, qiskit-aer 0.17.2, iqm-client 37.0.0,
  numpy 2.5.4, scikit-learn 1.6.1
- `qiskit-machine-learning` version was not recorded.
- Importing `iqm-client` on Colab (IPython 7.34) failed until a small compatibility
  shim for `IPython.core.display_functions` was added (see Step 18a-pre).

## Data sources and licences

- Copernicus Sentinel-2 L2A, via Microsoft Planetary Computer
- ESA WorldCover v200 (2021), CC BY 4.0

## Use of AI

Claude (Anthropic) was used for coding, debugging, planning and drafting.
All code was run by the author and numbers were taken from the outputs and
platform dashboards. See the AI Use Statement in the report.
