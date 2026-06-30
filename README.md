# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Project Overview

This project predicts whether a patient is likely to have heart disease based on various medical parameters using Machine Learning classification algorithms. The project was developed as part of the **CodeAlpha Machine Learning Internship**.

The objective is to analyze patient data, train multiple machine learning models, compare their performance, and predict the likelihood of heart disease.

---

## 🎯 Objective

To build an accurate machine learning model that predicts heart disease using patient medical data and compare different classification algorithms.

---

## 📂 Dataset

- **Dataset:** Heart Disease Dataset
- **Type:** Binary Classification
- **Target Variable:** `target`

Target Values:

- **0** → No Heart Disease
- **1** → Heart Disease

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## 🤖 Machine Learning Algorithms

The following classification algorithms were implemented and compared:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

---

## 📊 Evaluation Metrics

The models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report
- ROC-AUC Score

---

## 📁 Project Structure

```
CodeAlpha_DiseasePrediction
│
├── dataset
│   └── heart.csv
│
├── notebook
│   └── DiseasePrediction.ipynb
│
├── model
│   └── heart_disease_model.pkl
│
├── images
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/sanjaybalakrishnangit/CodeAlpha_DiseasePrediction.git

### 2. Navigate to the project

```bash
cd CodeAlpha_DiseasePrediction
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Open the Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run all notebook cells

The notebook will:

- Load the dataset
- Perform data analysis
- Train machine learning models
- Compare model performance
- Save the best model

---

## 📈 Results

The project compares Logistic Regression, Decision Tree, and Random Forest classifiers.

Among these models, the classifier with the highest accuracy was selected as the final model and saved for future predictions using Joblib..

---

## 💾 Saved Model

The trained model is stored as:

```
model/heart_disease_model.pkl
```

This model can be loaded later for making predictions on new patient data.

---

## 📚 Learning Outcomes

Through this project, the following concepts were implemented:

- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Selection
- Model Training
- Model Evaluation
- Performance Comparison
- Model Saving using Joblib

---

## 📜 Internship

This project was completed as part of the **Machine Learning Internship** offered by **CodeAlpha**.

---

## 👨‍💻 Author

**Sanjay B**

B.Tech – Information Technology

MNM Jain Engineering College

GitHub: https://github.com/sanjaybalakrishnangit

LinkedIn: https://www.linkedin.com/in/sanjay-b-285879336/

---

## 📸 Project Outputs

### Heart Disease Distribution

![Heart Disease Distribution](images/Heart%20Disease%20Distribution.png)

### Age Distribution

![Age Distribution](images/Age%20Distribution.png)

### Gender Distribution

![Gender Distribution](images/Gender%20Distribution.png)

### Chest Pain Type Distribution

![Chest Pain Type](images/Chest%20Pain%20Type.png)

### Cholesterol Distribution

![Cholesterol Distribution](images/Cholesterol%20Distribution.png)

### Correlation Matrix

![Correlation Matrix](images/Correlation%20Matrix.png)

### Confusion Matrix

![Confusion Matrix](images/Confusion%20Matrix.png)

### Model Accuracy Comparison

![Model Accuracy Comparison](images/Model%20Accuracy%20Comparison.png)

### ROC Curve

![ROC Curve](images/ROC%20Curve.png)