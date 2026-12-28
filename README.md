# Predictive Assessment and Social-Cost Estimation of Methane Emissions in Bio-Slurry Amended Systems

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-%23EB4034.svg?style=for-the-badge&logo=xgboost&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

## 📄 Abstract

This repository contains the official implementation and dataset for the paper **"Predictive Assessment and Social-Cost Estimation of Methane Emissions in Bio-Slurry Amended Systems"**, published at **STI 2025** (DOI [10.1109/STI69347.2025.11367519](https://doi.org/10.1109/STI69347.2025.11367519)).

The study focuses on predicting methane emissions from bio-slurry amended systems using advanced ensemble machine learning techniques. By leveraging a dataset of 350 samples, we employed various regression and classification models, including Linear Regression, Random Forest, XGBoost, LightGBM, and CatBoost, along with a Stacking Regressor to achieve robust prediction performance.

## 🔗 Quick Links

*   **Paper:** [10.1109/STI69347.2025.11367519](https://doi.org/10.1109/STI69347.2025.11367519) (STI 2025)
*   **Kaggle Dataset:** [Bio-Slurry Methane Emission Dataset](https://www.kaggle.com/datasets/musfiqurtuhin/bio-slurry-methane-emission-dataset)
*   **Hugging Face Dataset:** [bioslurry-methane-emission](https://huggingface.co/datasets/musfiqurtuhin/bioslurry-methane-emission)

## 💾 Dataset Description

The dataset consists of **350 samples** (after preprocessing) collected to analyze methane emissions. It includes various physicochemical parameters of the bio-slurry systems.

*   **Total Samples:** 350
*   **Target Variable:** Methane Emission Levels (Regression & Classification)
*   **Format:** CSV

## 🧠 Methodology

We implemented a multi-stage machine learning pipeline:

1.  **Data Preprocessing:** Outlier removal (IQR method), feature scaling.
2.  **Model Selection:**
    *   **Regression:** Linear Regression, Random Forest, XGBoost, LightGBM, CatBoost.
    *   **Ensemble:** Stacking Regressor (combining base models for improved accuracy).
3.  **Classification:** Categorizing emission levels into Low, Medium, and High.

## 📊 Result Analysis

### Regression Performance (5-Fold CV)

| Model | R² (mean ± SD) |
| :--- | :--- |
| **Stacking Regressor** | **0.6643 ± 0.0479** |
| CatBoost | 0.6584 ± 0.0508 |
| Random Forest | 0.6334 ± 0.0592 |
| LightGBM | 0.6062 ± 0.1001 |
| XGBoost | 0.5896 ± 0.0500 |
| Linear Regression | 0.5000 ± 0.1137 |

### Classification Performance

*   **Accuracy:** 68.57% ± 2.35%
*   **Precision/Recall:** Balanced across Low, Medium, and High classes.

## 📝 Citation

If you use this dataset or code, please cite the following:

```bibtex
@misc{md__musfiqur_rahman_2025,
	title={Bio-Slurry Methane Emission Dataset},
	url={https://www.kaggle.com/dsv/13932927},
	DOI={10.34740/KAGGLE/DSV/13932927},
	publisher={Kaggle},
	author={Md. Musfiqur Rahman},
	year={2025}
}
```

## 📬 Contact

For any queries, please contact: **Md. Musfiqur Rahman**
