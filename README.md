# Portuguese Bank Marketing Prediction

## Project Overview
This project uses machine learning to predict whether a customer will subscribe to a term deposit based on Portuguese bank marketing campaign data.

The goal is to analyze customer and campaign information, identify important factors influencing subscriptions, and help banks improve their marketing strategies.

## Dataset
- Dataset: Portuguese Bank Marketing Dataset
- Records after duplicate removal: 41,176
- Features used for prediction: 19
- Target variable: `y` (Yes/No)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Imbalanced-learn (SMOTE)
- Jupyter Notebook

## Project Workflow
1. Data loading and understanding
2. Data cleaning and duplicate removal
3. Exploratory Data Analysis (EDA)
4. Data preprocessing and encoding
5. Train-test splitting
6. Handling class imbalance using SMOTE
7. Building and comparing machine learning models
8. Hyperparameter tuning
9. Feature importance analysis
10. Business recommendations and conclusions

## Machine Learning Models
The following models were developed and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 88.06% | 47.56% | 57.65% | 52.12% | 80.67% |
| Decision Tree | 86.95% | 43.94% | 57.44% | 49.79% | 77.99% |
| XGBoost | 89.39% | 53.57% | 43.64% | 48.10% | 79.57% |
| Logistic Regression | 82.26% | 34.75% | 65.41% | 45.38% | 79.91% |

Random Forest was selected as the best overall model based on F1-score and ROC-AUC.

## Key Findings
- The dataset contains an imbalanced target variable.
- Economic indicators such as Euribor 3-month rate and number of employees were among the most important predictive features.
- Customer contact method and previous campaign outcomes also contributed to predictions.
- The `duration` feature was excluded from the final prediction model to avoid using information that would only be available after a call.

## Business Recommendations
- Improve customer targeting using campaign history.
- Analyze the effectiveness of different contact methods.
- Avoid excessive repeated customer contacts.
- Use predictive insights to improve marketing campaign efficiency.

## Project Conclusion
This project demonstrates the application of exploratory data analysis and machine learning to a real-world banking marketing problem. Four classification models were compared, and Random Forest achieved the best overall balance of F1-score and ROC-AUC among the evaluated models.

## How to Run
1. Clone or download this repository.
2. Install the required Python libraries.
3. Download the `bank-additional-full.csv` dataset and place it in the same folder as the notebook.
4. Open `Portuguese_Bank_Marketing_Analysis.ipynb` in Jupyter Notebook or Google Colab.
5. Run the notebook cells in order.

---
**Project by Ashwani Gupta**
