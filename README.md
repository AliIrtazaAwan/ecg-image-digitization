# Hybrid 12-Lead ECG Image Digitization

Reproducible pipeline combining 8 deterministic image-processing stages (deskewing, cropping, HSV grid suppression with Telea inpainting, Hough alignment, projection-based row localization, and run-based column tracking) with a 20,929-parameter 1D convolutional encoder–decoder waveform filter.

## Repository Contents
- `final-result.ipynb`: Complete preprocessing, time registration, 1D-CNN training, Savitzky–Golay baseline, and bootstrap evaluation notebook.
- `RUN_REPORT.txt`: Full run configuration and summary metrics across 977 PhysioNet ECG Image Database records (146 held-out test records).
- `per_lead_raw_r.csv`, `per_lead_sg_r.csv`, `per_lead_cnn_r.csv`: Per-lead Pearson correlation results on held-out test records.
- `macros.tex`, `perlead_rows.tex`: Auto-generated LaTeX macros and table rows used in the manuscript.

## Environment
- Python 3, TensorFlow 2.21.0, OpenCV, NumPy, SciPy
- Dataset: [PhysioNet ECG Image Database](https://physionet.org/) (training partition, variant 0001)
