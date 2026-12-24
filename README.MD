# REAMDE.MD
# Multi-Algorithm Comparative Analysis for Student Discipline Classification

An interactive **Early Warning System (EWS)** web application built with **Streamlit** and **MySQL** to classify and predict student discipline levels based on socio-behavioral questionnaire factors. Developed for Guidance and Counseling (*Bimbingan Konseling / BK*) teachers at **SMP N 1 Mayong** (Universitas Muria Kudus, 2026).

---

## Overview

This project implements an end-to-end Machine Learning pipeline to compare three classification algorithms—**Gaussian Naïve Bayes**, **Random Forest**, and **XGBoost (Tuned)**—along with a **Soft Voting Ensemble** classifier. The system classifies students into five ordinal discipline categories:

| Class Label | Category | Description |
| :---: | :--- | :--- |
| `1` | **Sangat Disiplin** | Very Disciplined (Total Score $\le 28$) |
| `2` | **Disiplin** | Disciplined (Total Score $29 - 41$) |
| `3` | **Cukup Disiplin** | Moderately Disciplined (Total Score $42 - 54$) |
| `4` | **Kurang Disiplin** | Less Disciplined (Total Score $55 - 67$) |
| `5` | **Tidak Disiplin** | Undisciplined (Total Score $> 67$) |

---

## Key Features

- **Role-Based Authentication**: Login portal for BK teachers backed by MySQL with SHA-256 password hashing.
- **Interactive Quick-Prediction Dashboard**: Upload training and testing datasets directly for Soft Voting predictions and interactive Plotly bar charts.
- **End-to-End ML Pipeline**:
  1. **Pembersihan Data** — Automated duplicate removal and missing-value (`NaN`) dropping.
  2. **Transformasi Data** — Maps 16 socio-behavioral questionnaire responses into weighted Likert scales (`1–5`) while preserving original ordinal scales.
  3. **Konstruksi Label** — Generates 5-class ordinal target labels from total scores with controlled simulation variance.
  4. **Seleksi Fitur** — Spearman Rank Correlation Heatmap and Mutual Information (Information Gain) feature ranking across all 17 features.
  5. **Pembagian Data** — Stratified 80:20 Train-Test split to prevent data leakage.
  6. **Penanganan Imbalanced (SMOTE)** — Applies Synthetic Minority Over-sampling Technique exclusively to training data.
  7. **Validasi Data** — 10-Fold Cross-Validation strategy integrated into model training and hyperparameter tuning.
  8. **Multi-Algorithm Modelling**:
     - **Naïve Bayes** (`GaussianNB` with `GridSearchCV` tuning on `var_smoothing`)
     - **Random Forest** (`n_estimators=300`, `max_depth=10`, `min_samples_split=5`)
     - **XGBoost (Tuned)** (`GridSearchCV` with 10-Fold CV, `multi:softprob`)
  9. **Comparative Evaluation** — Confusion Matrix heatmaps, Macro ROC-AUC, Mean Absolute Error (MAE), Accuracy, Precision, Recall, F1-Score, and Log Loss tracking.
  10. **Hasil Klasifikasi (Soft Voting Ensemble)** — Combines predicted probabilities from all three saved `.pkl` models to produce final individual predictions and summary visualizations.
- **File History Manager**: Logs generated `.csv`, `.pkl`, and `.png` artifacts to MySQL with search, download, rename, and delete actions.

---

## Project Structure

```text
Multi-Algorithm_Comparative_Analysis_for_Student_Discipline_Classification/
├── app_ews2.py                    # Main Streamlit application & ML pipeline
├── requirements.txt               # Python package dependencies
├── .gitignore                     # Ignored files (models, raw/output CSVs, cache)
├── README.md                      # Project documentation
├── database/
│   └── ews_bk_structure.sql       # MySQL database schema only (no dummy/production data)
├── data/                          # Local directory for raw/processed CSV datasets (gitignored)
├── models/                        # Local directory for exported .pkl models (gitignored)
└── outputs/                       # Local directory for evaluation charts & reports (gitignored)
```

---

## Tech Stack

- **Frontend / Web Framework**: Streamlit, Custom Dark CSS, Plotly Express, Matplotlib, Seaborn
- **Machine Learning**: scikit-learn, XGBoost, imbalanced-learn (SMOTE), Joblib
- **Data Processing**: Pandas, NumPy
- **Database**: MySQL / MariaDB (`mysql-connector-python`)

---

## Database Setup (Structure Only)

1. Start your local MySQL / MariaDB server (e.g., via **XAMPP** or **Laragon**).
2. Open **phpMyAdmin** (or MySQL CLI) and import `database/ews_bk_structure.sql`.
   - This creates the `ews_bk` database along with empty `users` and `history_file` tables.
3. Add an initial BK teacher account to log in (passwords are hashed with **SHA-256**):

```sql
USE ews_bk;

INSERT INTO users (username, password, nama_guru)
VALUES ('admin_bk', SHA2('your_password_here', 256), 'Guru BK');
```

4. *(Optional)* Update database credentials in `get_db_connection()` inside `app_ews2.py` if your MySQL host, user, or password differs from the default (`localhost`, `root`, empty password).

---

## Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Multi-Algorithm_Comparative_Analysis_for_Student_Discipline_Classification.git
   cd Multi-Algorithm_Comparative_Analysis_for_Student_Discipline_Classification
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Streamlit application**
   ```bash
   streamlit run app_ews2.py
   ```

5. Open the local URL shown in your terminal (default: `http://localhost:8501`) and sign in using the account created in the database setup step.

---

## Author

**Tegar Oktaviano Ramadhan**  
Information Systems — Faculty of Engineering, Universitas Muria Kudus  
© 2026
