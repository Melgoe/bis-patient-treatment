# Patient Treatment in a Brazilian Hospital Emergency Room – Process Mining

Code for the practical exam report of **Business Information Systems** (Prof. Paolo Ceravolo, Università degli Studi di Milano), exam call of 30 November 2026.

Author: Melahat Gozaydin (matricola V14103)

## Contents

| File | Description |
|---|---|
| `BIS_PatientTreatment.ipynb` | The complete analysis (Knowledge Uplift Trail). Every code cell has an identifier `[Cx.y]` that is cited in the report. |
| `requirements.txt` | Python packages and versions |

| Section | Content |
|---|---|
| C0 | Setup and reproducibility |
| C1 | Data understanding |
| C2 | Cleaning and preprocessing (timestamp repair, tie ordering, event abstraction) |
| C3 | Filtering (noise, irrelevant data, infrequent behaviour, summarisation) |
| C4 | KPIs and performance profiling |
| C5 | Variant analysis |
| C6 | Segmentation by diagnosis and return |
| C7 | Statistical comparison of segments |
| C8 | Process discovery and model selection |
| C9 | Conformance checking (alignments, clinical rules) |
| C10 | Outlier analysis and the `outlier_label` attribute |
| C11 | Bottlenecks and resources |

## Data (not included)

The event log is anonymised but **not public**: it may be used only for the exam and is therefore **not included** in this repository, and the notebook is stored **without outputs**. The results are reported in the exam report.

To reproduce the analysis, download `BrazilianHREventLog.zip` from the Ariel platform (*Teaching materials*) and extract `UpFLux_Healthcare_Database_labeled.csv`.

## How to run

**Google Colab:** upload the CSV to Google Drive in `My Drive/BIS_data/`, open the notebook in Colab and choose *Runtime → Run all*. Cell [C0.1] installs PM4Py and cell [C0.3] mounts Google Drive.

**Locally:** `pip install -r requirements.txt`, set the environment variable `BIS_DATA` to the path of the CSV file (or place it in `../data/raw/` relative to the notebook), and run the notebook from top to bottom. The full run takes less than one minute.

Tested with Python 3.10, PM4Py 2.7.23.7, pandas 2.3, NumPy 2.2, SciPy 1.15, statsmodels 0.15, Matplotlib 3.10. Random seed: 42.
