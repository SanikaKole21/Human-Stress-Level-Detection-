# Human Stress Level Detection — PRML Project

A machine learning pipeline that predicts whether a person experiences **High** or **Low** stress based on lifestyle and health survey data, using methods covered in the PRML course syllabus.

---

## Project Structure

```
.
├── Stress_Level_Detection.ipynb              # Main notebook (run end-to-end)
├── Sleep_health_and_lifestyle_dataset.csv    # Dataset (374 rows × 13 cols)
├── README.md                                 # This file
└── PRML_Stress_Detection.pptx                # Project presentation
```

---

## Dataset

- **Source:** [Sleep Health and Lifestyle Dataset on Kaggle](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset)
- **Rows:** 374 individuals
- **Unique profiles:** 132 (some profiles repeated up to 11 times — handled via group-aware CV)
- **Features (13):** Gender, Age, Occupation, Sleep Duration, Quality of Sleep, Physical Activity Level, Stress Level (target), BMI Category, Blood Pressure, Heart Rate, Daily Steps, Sleep Disorder
- **Target binarization:** `Stress Level ≥ 6` → **High Stress (1)**, otherwise **Low Stress (0)** → 166 vs 208 samples.

---

## Package Requirements

| Package      | Version (tested) |
|--------------|------------------|
| python       | 3.10+            |
| numpy        | ≥ 1.24           |
| pandas       | ≥ 2.0            |
| matplotlib   | ≥ 3.7            |
| seaborn      | ≥ 0.12           |
| scikit-learn | ≥ 1.3            |
| jupyter      | ≥ 1.0            |
| notebook     | ≥ 7.0            |

Install everything with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter notebook
```

---

## How to Run

1. **Clone / unzip** this project folder.
2. **Make sure** `Sleep_health_and_lifestyle_dataset.csv` is in the same directory as the notebook.
3. **Install dependencies** (see above).
4. **Launch Jupyter:**
   ```bash
   jupyter notebook Stress_Level_Detection.ipynb
   ```
5. **Run all cells** (`Cell → Run All` or `Kernel → Restart & Run All`).

The notebook executes end-to-end in roughly 2–4 minutes on a normal laptop (most of the time is spent in the RBF SVM grid search and the repeated group-aware CV loops). All figures, tables, and metrics are generated inline.

---



## Reproducibility

A fixed random seed (`RNG = 42`) is used for `numpy`, train/test splitting, all model initialization, and CV fold generation. Re-running the notebook produces identical results.

---

