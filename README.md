# 🎫 Support Ticket Classification Using Machine Learning & NLP

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-blue?logo=scikitlearn)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

Support Ticket Classification is a Machine Learning and Natural Language Processing (NLP) project that automatically classifies customer support tickets based on their subject and description.

The system predicts the category of customer issues and assigns priority levels using text preprocessing, TF-IDF feature extraction, and machine learning algorithms.

The project develops two independent classification models:

- **Ticket Category Classification:** Identifies the type of customer issue.
- **Ticket Priority Classification:** Predicts the urgency level of the ticket.

## 🎯 Project Objectives

- Automate customer support ticket classification.
- Analyze customer support ticket data.
- Perform text cleaning and preprocessing.
- Apply Natural Language Processing techniques.
- Convert text into numerical features using TF-IDF.
- Train and compare multiple ML algorithms.
- Evaluate model performance using classification metrics.
- Generate predictions for new customer support tickets.

## 📊 Dataset Information

| Dataset Details | Description |
|---|---|
| Dataset Name | Customer Support Ticket Dataset |
| File Format | CSV |
| Total Records | 8,469 |
| Total Columns | 17 |
| Training Data | 80% (6,775 records) |
| Testing Data | 20% (1,694 records) |
| Input Features | Ticket Subject, Ticket Description |
| Category Target | Ticket Type |
| Priority Target | Ticket Priority |

### Ticket Categories

1. Billing Inquiry
2. Cancellation Request
3. Product Inquiry
4. Refund Request
5. Technical Issue

### Ticket Priority Levels

- High
- Medium
- Low

*Critical and High priorities from the original dataset were combined into the High category.*

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Scikit-learn | Machine Learning |
| NLP | Text Processing |
| TF-IDF | Feature Extraction |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Joblib | Model Saving |
| Jupyter Notebook | Development Environment |

## 🧹 Data Preprocessing

The following preprocessing operations were performed:

- Lowercase conversion
- URL removal
- Special character removal
- Unnecessary symbol removal
- Missing value handling
- Combining ticket subject and description
- Priority label mapping
- Train-test splitting with stratification

## 🔤 TF-IDF Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to transform textual data into numerical features for machine learning.

| Parameter | Configuration |
|---|---|
| Maximum Features | 10,000 |
| N-gram Range | (1, 2) |
| Minimum Document Frequency | 2 |
| Sublinear TF | True |

Separate TF-IDF vectorizers were developed for category and priority classification.

## 🤖 Machine Learning Algorithms

Three classification algorithms were implemented and compared:

1. Multinomial Naive Bayes
2. Logistic Regression
3. Linear Support Vector Classification (Linear SVC)

### Selected Models

| Prediction Task | Selected Algorithm |
|---|---|
| Ticket Category | Logistic Regression |
| Ticket Priority | Linear SVC |

Models were selected based on their macro F1-scores.

## 📈 Model Performance & Evaluation Metrics

### 1. Ticket Category Classification

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.2172 | 0.2176 | 0.2175 | 0.2172 |
| Linear SVC | 0.2090 | 0.2089 | 0.2091 | 0.2090 |
| Naive Bayes | 0.1954 | 0.1907 | 0.1934 | 0.1882 |

**Best Model:** Logistic Regression

**Macro F1-Score:** 0.2172

### 2. Ticket Priority Classification

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Naive Bayes | 0.4982 | 0.4993 | 0.3341 | 0.2231 |
| Logistic Regression | 0.3365 | 0.3195 | 0.3193 | 0.3156 |
| Linear SVC | 0.3849 | 0.3275 | 0.3285 | 0.3269 |

**Best Model:** Linear SVC

**Macro F1-Score:** 0.3269

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- Macro F1-Score
- Confusion Matrix

**Note:** Macro F1-score was used for model selection. The results indicate that further improvements in preprocessing, feature engineering, and model tuning are required.

## 🔄 Project Workflow

1. Dataset Loading
2. Data Exploration
3. Data Cleaning
4. Text Preprocessing
5. Feature Selection
6. TF-IDF Feature Extraction
7. Train-Test Split
8. Model Training
9. Model Comparison
10. Model Evaluation
11. Ticket Category Prediction
12. Ticket Priority Prediction
13. Results Export
14. Model Saving

## 📂 Project Structure

```text
SUPPORT-TICKET-CLASSIFICATION/
│
├── dataset/
│   └── customer_support_tickets.csv
│
├── notebooks/
│   └── Support Ticket Classification.ipynb
│
├── models/
│   ├── category_model.pkl
│   ├── category_tfidf.pkl
│   ├── priority_model.pkl
│   └── priority_tfidf.pkl
│
├── outputs/
│   └── customer_support_classification_results.csv
│
├── graphs/
│   ├── category_distribution.png
│   ├── priority_distribution.png
│   └── confusion_matrix.png
│
├── SUPPORT TICKET CLASSIFICATION.pdf
└── README.md
```

## 📓 Jupyter Notebook

The complete implementation of the project is available in the Jupyter Notebook.

**Notebook:** [Support Ticket Classification.ipynb](notebooks/Support%20Ticket%20Classification.ipynb)

The notebook includes:

- Dataset loading and exploration
- Data preprocessing
- Text cleaning
- TF-IDF feature extraction
- Machine learning model development
- Model comparison
- Performance evaluation
- Confusion matrices
- Prediction function

**Development Environment:** Jupyter Notebook (Anaconda)

## 💾 Model Files

The trained machine learning models and TF-IDF vectorizers were saved using Joblib.

| File | Description |
|---|---|
| category_model.pkl | Category Classification Model |
| category_tfidf.pkl | Category TF-IDF Vectorizer |
| priority_model.pkl | Priority Classification Model |
| priority_tfidf.pkl | Priority TF-IDF Vectorizer |

## 📁 Project Outputs

The system generates:

- Predicted Ticket Categories
- Predicted Ticket Priorities
- Classification Results CSV
- Saved ML Models
- TF-IDF Vectorizers
- Data Visualization Graphs
- Confusion Matrices

**Output File:** `customer_support_classification_results.csv`

Total Records: 8,469

Total Columns: 8

## 🚀 Future Enhancements

- Improve text preprocessing.
- Perform hyperparameter tuning.
- Experiment with advanced NLP techniques.
- Implement Deep Learning models.
- Introduce prediction confidence scores.
- Develop a web-based user interface.
- Integrate automated ticket routing.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Python Programming
- Natural Language Processing
- Text Preprocessing
- TF-IDF Feature Engineering
- Machine Learning Algorithms
- Classification Techniques
- Model Evaluation
- Data Visualization
- Model Serialization

## 👩‍💻 Author

**THAMMAGONI SWETHA GOUD**

Bachelor of Computer Applications (BCA)  
KLH University

## ⭐ Conclusion

This project demonstrates how Machine Learning and Natural Language Processing can be applied to automate customer support ticket classification.

By developing separate models for ticket category and priority prediction, the system provides an approach to organizing customer support requests and improving ticket management workflows.

---

**Project Domain:** Machine Learning | Natural Language Processing | Text Classification

**Developed using:** Python, NLP, TF-IDF & Scikit-learn

