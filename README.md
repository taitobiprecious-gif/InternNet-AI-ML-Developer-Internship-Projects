```markdown
# Project README: California Housing Price Prediction

## 📌 Project Objective
This project was developed during the **AI/ML Developer Internship at InternNet**. The goal was to build an end-to-end machine learning regression pipeline to estimate median house values in California using scikit-learn's `fetch_california_housing` dataset.

---

## 🛠️ Workflow Steps Completed
1. **Data Loading & Inspection**: Verified the dataset dimensions ($20,640$ rows, $9$ columns) and confirmed zero missing values.
2. **Exploratory Data Analysis (EDA)**: Analyzed feature skewness, identified artificial capping limits in age and value, and plotted geographical pricing hot spots.
3. **Feature Engineering**: Formulated 3 highly predictive domain-specific features:
   - `distance_to_sf`: Spatial distance from San Francisco to leverage geographic pricing hubs.
   - `bedrms_per_room`: Ratio of bedrooms to total rooms to isolate and address multicollinearity ($0.85$ correlation).
   - `income_per_capita`: Median income normalized by block occupancy to proxy individual purchasing power.
4. **Data Partitioning**: Executed an 80/20 train/test split to guarantee fair model evaluation on unseen test data.
5. **Model Benchmarking**: Scaled from simple linear baselines to advanced sequential boosting algorithms.
6. **Model Serialization**: Saved the top-performing XGBoost model to `california_housing_xgb_model.joblib` and created a pipeline ready for prediction tasks.

---

## 📊 Performance Summary Table

| Model Stage | MAE ($100k) | RMSE ($100k) | R² Score | Key Improvement Driver |
| :--- | :---: | :---: | :---: | :--- |
| **Baseline Linear Regression** | 0.5332 | 0.7456 | **57.58%** | Simple baseline model |
| **Baseline Random Forest** | 0.3275 | 0.5053 | **80.51%** | Captured non-linear spatial interactions |
| **Engineered Random Forest** | 0.3032 | 0.4807 | **82.37%** | Added geographical & room ratio features |
| **Tuned Random Forest** | 0.3038 | 0.4786 | **82.52%** | Fine-tuned structural parameters |
| **XGBoost Regressor (Best)** | **0.2956** | **0.4537** | **84.29%** | Sequential error correction via gradient boosting |

---

## 🔑 Key Takeaways
- **XGBoost** outperformed all models, reducing error margins (**MAE**) down to **~$29,560** on average.
- **Feature Engineering** yielded the largest baseline performance jump (+1.86% R²) without adding any external raw data.
- Structuring our predictive model with **Joblib serialization** provides a plug-and-play architecture for deployment.
```