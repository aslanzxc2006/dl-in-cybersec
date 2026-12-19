# Assignment 1: Data Preparation and MLP-Based Intrusion Detection (CIC-IDS2017)

**Student:** Aslan Ulzhebayev (Barcode: 240482)
**Course:** Deep Learning in Cybersecurity (DLC), Astana IT University, Fall 2026

## Files
- `DLC_Assignment1.ipynb`: Executed Google Colab notebook (Tesla T4 GPU, Python 3.13.18, PyTorch 2.14.1+cu130, scikit-learn 1.6.1) containing Parts A through D with saved outputs and plots.
- `Assignment_1_Report_Ulzhebayev_Aslan_240482.pdf`: Final A4 PDF report.
- `partA_feature_audit.csv`: Full 78-feature drop/retain audit log with Spearman correlations against binary target `y`.
- `figures/`: Saved 300-DPI figures (`fig1_split_shift.png` through `fig5_confusion_matrices.png`).

## How to Reproduce
1. Open `DLC_Assignment1.ipynb` in Google Colab with a T4 GPU runtime.
2. Run all cells (`Runtime -> Run all`). The notebook downloads the offline CIC-IDS2017 CSVs via `kagglehub` (`chethuhn/network-intrusion-dataset`), applies contiguous 500-flow block subsampling (max 50 blocks per capture file), holds out the Friday DDoS file for regime-shift testing, and splits the remaining 7 files chronologically 70/15/15 by block with verified zero overlap.

## Key Test Results
| Model | PR-AUC | Precision | Recall | Macro F1 | FPR | Infer (ms/1k) |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.3813 | 0.5676 | 0.4608 | 0.7512 | 0.0049 | 0.56 |
| HistGradientBoosting | 0.7831 | 0.7485 | 0.7837 | 0.8812 | 0.0037 | 18.79 |
| ResidualMLP (3 seeds) | 0.7447 +/- 0.0553 | 0.8082 +/- 0.0203 | 0.5225 +/- 0.0065 | 0.8152 +/- 0.0025 | 0.0017 +/- 0.0002 | 0.86 +/- 0.19 |

Under Gaussian feature noise (`sigma = 0.5`), HistGradientBoosting PR-AUC drops from `0.7831` to `0.2662` (`-66.0%`), while ResidualMLP stays at `0.5902` (`-20.7%`).

## Individual Contribution Statement
Completed individually by Aslan Ulzhebayev (240482), covering data cleaning and split auditing, baseline and ResidualMLP training, multi-seed evaluation, regime-shift stress testing, error analysis, Git commits, and report preparation.

## Dataset Citation
Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*. ICISSP 2018, pp. 108-116.
