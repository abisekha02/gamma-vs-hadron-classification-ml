# Gamma vs Hadron Classification using Machine Learning

## Overview
This project uses Machine Learning techniques to classify high-energy particle events as **Gamma** or **Hadron** based on observational data. The goal is to build a predictive model that accurately distinguishes between gamma-ray events and hadronic events using numerical features extracted from telescope observations.

This project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis, model training, evaluation, and prediction.

---

## Features

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature selection
- Binary classification (Gamma vs Hadron)
- Model training and evaluation
- Performance comparison using multiple ML algorithms
- Predict outcomes for new observations

---

## Tech Stack

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Structure

```
Gamma-vs-Hadron-Classification/
│
├── dataset/
│   └── magic04.csv
│
├── notebooks/
│   └── Gamma_vs_Hadron.ipynb
│
├── models/
│   └── trained_model.pkl
│
├── images/
│   └── confusion_matrix.png
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Dataset

The dataset contains several numerical features describing particle events observed by telescopes.

### Features

- fLength
- fWidth
- fSize
- fConc
- fConc1
- fAsym
- fM3Long
- fM3Trans
- fAlpha
- fDist

### Target

- **Gamma**
- **Hadron**

---

## Machine Learning Workflow

1. Import dataset
2. Data cleaning
3. Feature engineering
4. Train-Test Split
5. Model Training
6. Model Evaluation
7. Prediction

---

## Algorithms Used

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors
- XGBoost *(Optional)*

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC Score

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/gamma-vs-hadron-classification-ml.git
```

Move into the project directory

```bash
cd gamma-vs-hadron-classification-ml
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the project

```bash
jupyter notebook
```

---

## Usage

1. Load the dataset.
2. Train the machine learning model.
3. Evaluate model performance.
4. Save the trained model.
5. Predict Gamma or Hadron for new observations.

---

## Sample Output

```
Accuracy : 94.8%

Classification Report

Precision : 95%
Recall    : 94%
F1 Score  : 94%
```

*(Results may vary depending on the model and dataset split.)*

---

## Future Enhancements

- Hyperparameter tuning
- Deep Learning implementation
- Flask/Django web application
- Interactive dashboard
- Real-time prediction system
- Model deployment on cloud

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing
- Feature engineering
- Classification algorithms
- Model evaluation
- Machine Learning workflow
- Data visualization
- Performance optimization

---

##  License

This project is licensed under the MIT License.

---

##  Author

**Abisekha Melfin V**

- Python Developer
- Full Stack Developer
- AI & Machine Learning Enthusiast

GitHub: https://github.com/yourusername
LinkedIn: https://www.linkedin.com/in/yourprofile
