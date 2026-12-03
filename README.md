# 📊 Customer Churn Prediction Using Machine Learning

## 📌 Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave a company's services or continue using them.

The project uses **Logistic Regression**, a supervised machine learning classification algorithm, to analyze customer information and predict customer churn.

A Streamlit web application provides an interactive interface where users can upload a customer dataset, explore churn statistics, evaluate model performance, and predict customer churn using individual customer details.

## 🎯 Project Objectives

- Analyze customer data and identify churn patterns.
- Understand customer behavior using data analysis.
- Build a classification model using Logistic Regression.
- Predict whether a customer is likely to churn.
- Provide an interactive web application for predictions.
- Help businesses understand customer retention opportunities.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning and model evaluation |
| Streamlit | Web application development |
| Matplotlib / Seaborn | Data visualization |

## 🤖 Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for binary classification.

In this project, it predicts two possible outcomes:

- 0 – Customer will stay.
- 1 – Customer will churn.

The model calculates the probability of customer churn based on the provided customer information.

## ⚙️ Project Workflow

1. **Data Collection:** Upload the customer churn dataset in CSV format.
2. **Data Preprocessing:** Handle missing values and prepare numerical and categorical features.
3. **Feature Engineering:** Separate independent variables and the target variable.
4. **Model Training:** Train the Logistic Regression classification model.
5. **Model Evaluation:** Evaluate performance using accuracy, precision, recall, F1-score and ROC-AUC.
6. **Prediction:** Accept customer details and generate churn predictions.
7. **Visualization:** Display customer churn distribution and model evaluation results.

## 📈 Model Evaluation Metrics

The model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

These metrics help understand how effectively the model identifies customers who are likely to leave.

## 🌟 Streamlit Application Features

- Interactive customer churn dashboard.
- CSV dataset upload functionality.
- Customer dataset preview.
- Customer churn distribution visualization.
- Model performance metrics.
- Confusion matrix.
- Individual customer churn prediction.
- Churn probability display.
- Customer retention suggestions based on prediction.

## 📂 Project Structure

```text
Customer_Churn_Prediction/
│
├── app.py
├── Churn.csv
├── README.md
└── requirements.txt
```

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd churn
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
python -m streamlit run churn.py
```

### 5. Open the application

```text
http://localhost:8501
```

Upload the Churn.csv dataset through the sidebar to start using the application.

## 📦 Requirements

```text
streamlit
pandas
numpy
scikit-learn
```

## 🔮 Future Enhancements

- Implement additional classification algorithms.
- Improve model performance through hyperparameter tuning.
- Add customer segmentation.
- Develop advanced customer behavior analytics.
- Deploy the application online.
- Provide more detailed customer retention recommendations.

## 👩‍💻 Author

**Anuja Deshmukh**

Machine Learning | Data Analytics | Python | SQL | Power BI

## 📌 Conclusion

This project demonstrates how Machine Learning can be applied to customer churn prediction. By identifying customers who may discontinue a service, businesses can develop better customer retention strategies and improve customer satisfaction.

The Streamlit application makes the prediction process interactive and accessible without requiring users to write Python code.
