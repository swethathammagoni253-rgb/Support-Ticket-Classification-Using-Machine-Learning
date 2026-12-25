# 🎫 Support Ticket Classification Using Machine Learning & NLP

A Machine Learning project that uses Natural Language Processing (NLP) and Scikit-learn to classify customer support tickets into different categories and predict their priority levels.

## 📌 Project Overview

Customer support teams receive a large number of tickets every day. Manually reviewing and assigning categories and priorities can be time-consuming.

This project uses Machine Learning techniques to automatically classify customer support tickets based on their subject and description.

The system predicts:

- **Ticket Category:** Billing inquiry, Cancellation request, Product inquiry, Refund request, or Technical issue.
- **Ticket Priority:** High, Medium, or Low.

## 🎯 Project Objectives

- Analyze customer support ticket data.
- Perform text preprocessing and cleaning.
- Convert text into numerical features using TF-IDF.
- Train and compare multiple Machine Learning algorithms.
- Predict ticket categories and priority levels.
- Evaluate model performance using classification metrics.

## 📂 Dataset Information

**Dataset:** Customer Support Ticket Dataset

| Description | Details |
|---|---:|
| Total Records | 8,469 |
| Total Columns | 17 |
| Input Features | Ticket Subject, Ticket Description |
| Category Target | Ticket Type |
| Priority Target | Ticket Priority |

### Ticket Categories

- Billing inquiry
- Cancellation request
- Product inquiry
- Refund request
- Technical issue

### Ticket Priority Levels

- High
- Medium
- Low

The original Critical and High priority labels were combined into a single High category.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook (Anaconda)
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Natural Language Processing (NLP)

## ⚙️ Project Workflow

### 1. Data Loading and Exploration

- Loaded the customer support ticket dataset.
- Examined dataset dimensions and column information.
- Checked missing values and target labels.

### 2. Data Preprocessing

- Handled missing text values.
- Removed records with invalid target labels.
- Combined ticket subject and description.
- Converted text into lowercase.
- Removed URLs and special characters.
- Removed unwanted characters and extra whitespace.

### 3. Feature Extraction Using TF-IDF

Term Frequency–Inverse Document Frequency (TF-IDF) was used to convert text data into numerical features.

**TF-IDF Configuration:**

| Parameter | Value |
|---|---|
| max_features | 10,000 |
| ngram_range | (1, 2) |
| min_df | 2 |
| sublinear_tf | True |

Separate TF-IDF vectorizers were used for category and priority classification.

### 4. Train-Test Split

The dataset was divided into training and testing sets.

| Dataset | Records |
|---|---:|
| Training Data (80%) | 6,775 |
| Testing Data (20%) | 1,694 |

Stratified splitting was used with a fixed random state.

### 5. Machine Learning Algorithms

Three Machine Learning algorithms were compared:

- Multinomial Naive Bayes
- Logistic Regression
- Linear Support Vector Classifier (Linear SVC)

Separate models were developed for ticket category and priority prediction.

## 📊 Model Performance Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- Macro F1-score

### Ticket Category Classification

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.2172 | 0.2176 | 0.2175 | 0.2172 |
| Linear SVC | 0.2090 | 0.2089 | 0.2091 | 0.2090 |
| Naive Bayes | 0.1954 | 0.1907 | 0.1934 | 0.1882 |

**Selected Model:** Logistic Regression

**Macro F1-score:** 0.2172

### Ticket Priority Classification

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Naive Bayes | 0.4982 | 0.4993 | 0.3341 | 0.2231 |
| Logistic Regression | 0.3365 | 0.3195 | 0.3193 | 0.3156 |
| Linear SVC | 0.3849 | 0.3275 | 0.3285 | 0.3269 |

**Selected Model:** Linear SVC

**Macro F1-score:** 0.3269

The priority model was selected based on its macro F1-score, although Naive Bayes achieved higher accuracy.

**Note:** The evaluation results indicate that model performance is limited and further improvement is required.

## 🔄 Project Implementation Workflow

1. Load the customer support ticket dataset.
2. Explore and understand the data.
3. Clean and preprocess ticket text.
4. Extract features using TF-IDF.
5. Split the dataset into training and testing sets.
6. Train multiple Machine Learning algorithms.
7. Compare model performance.
8. Select the models based on macro F1-score.
9. Generate ticket category and priority predictions.
10. Export the prediction results.

## 📓 Jupyter Notebook

The complete project implementation was developed using Jupyter Notebook (Anaconda).

The notebook includes:

- Dataset loading and exploration
- Data preprocessing
- Text cleaning
- TF-IDF feature extraction
- Machine learning model development
- Model comparison
- Performance evaluation
- Confusion matrices
- Prediction functionality

**Development Environment:** Jupyter Notebook (Anaconda)

## 💾 Saved Model Files

The trained models and TF-IDF vectorizers were saved using Joblib.

| File Name | Description |
|---|---|
| `category_model.pkl` | Trained category classification model |
| `category_tfidf.pkl` | TF-IDF vectorizer for category prediction |
| `priority_model.pkl` | Trained priority classification model |
| `priority_tfidf.pkl` | TF-IDF vectorizer for priority prediction |

## 📁 Output Files

The output file contains 8,469 records and 8 columns:

- Ticket Subject
- Ticket Description
- Ticket Type
- Ticket Priority
- Ticket Text
- Cleaned Text
- Predicted Category
- Predicted Priority

## 🔮 Future Improvements

- Improve text preprocessing techniques.
- Remove common template phrases from ticket descriptions.
- Perform hyperparameter tuning.
- Experiment with additional Machine Learning and Deep Learning algorithms.
- Improve classification performance.
- Add prediction confidence scores.
- Develop a web-based user interface.
- Integrate the system with customer support platforms.
- Implement automated ticket routing.
- Monitor model performance and retrain when required.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming
- Data preprocessing and analysis
- Natural Language Processing
- TF-IDF feature extraction
- Machine Learning model training
- Model comparison and evaluation
- Classification techniques
- Model saving and prediction using Joblib

## 👩‍💻 Author

**THAMMAGONI SWETHA GOUD**

BCA Student | KLH University

## 📝 Conclusion

This project demonstrates how Machine Learning and Natural Language Processing can be applied to customer support ticket classification.

By using TF-IDF and comparing multiple Machine Learning algorithms, the system predicts ticket categories and priority levels based on customer-submitted text.

The project provided practical experience in developing an end-to-end text classification workflow, from dataset preprocessing to model evaluation and prediction.

**Project Focus:** Machine Learning | Natural Language Processing | Python | Scikit-learn
