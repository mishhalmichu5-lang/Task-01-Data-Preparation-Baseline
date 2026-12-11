# Data Science & Machine Learning Internship

This repository contains my tasks and practical learning projects completed during my Data Science & Machine Learning internship.

The projects focus on data preparation, baseline modeling, machine learning algorithms, and model performance comparison.

---

## Task 01: Data Preparation & Baseline Model

### Objective
To prepare a public dataset, perform a train-test split, build a baseline model, and compare its performance with a Decision Tree classifier.

### Dataset
- Dataset: Iris Dataset
- Source: Scikit-learn
- Total Samples: 150
- Features: 4
- Target Classes: 3

### Steps Performed
1. Loaded the Iris dataset.
2. Separated input features (X) and target variable (y).
3. Split the dataset into 80% training and 20% testing data.
4. Used stratified train-test splitting.
5. Created a baseline model using DummyClassifier.
6. Trained a Decision Tree classifier.
7. Evaluated both models using accuracy.

### Results

| Model | Accuracy |
|---|---:|
| Baseline Model | 33.33% |
| Decision Tree | 93.33% |

### Conclusion
The Decision Tree classifier achieved 93.33% accuracy, performing better than the baseline model, which achieved 33.33%.

---

## Task 02: Data Model Comparison

### Objective
To train and compare different machine learning classification algorithms using the Iris dataset.

### Dataset
- Dataset: Iris Dataset
- Source: Scikit-learn
- Total Samples: 150
- Features: 4
- Target Classes: 3

### Algorithms Used
1. Decision Tree Classifier
2. K-Nearest Neighbors (KNN)
3. Random Forest Classifier

### Steps Performed
1. Loaded the Iris dataset.
2. Separated input features (X) and target variable (y).
3. Performed an 80:20 train-test split.
4. Applied StandardScaler using a Pipeline for KNN.
5. Trained three machine learning models.
6. Evaluated models using Accuracy, Precision, Recall, and F1-score.
7. Compared model performance using a bar chart.
8. Identified the best-performing model based on F1-score.

### Model Comparison Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Decision Tree | 0.933 | 0.933 | 0.933 | 0.933 |
| KNN | 0.933 | 0.944 | 0.933 | 0.933 |
| Random Forest | 0.900 | 0.902 | 0.900 | 0.900 |

### Best Performing Models
Decision Tree and KNN achieved the highest F1-score of 0.933.

### Conclusion
Three machine learning classification algorithms were trained and compared. Decision Tree and KNN showed the best performance based on the F1-score.

---

## Technologies & Libraries Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
Data-Science-ML-Internship/
│
├── Task_01_Data_Preparation_Baseline.ipynb
├── Task_02_Data_Model_Comparison.ipynb
└── README.md
```

## Learning Outcomes

- Understanding data preparation.
- Performing train-test splitting.
- Building baseline classification models.
- Training different machine learning algorithms.
- Understanding classification evaluation metrics.
- Comparing model performance.
- Visualizing machine learning results.

---

## Overall Conclusion

These two tasks helped me gain practical experience in data preparation, baseline modeling, classification algorithms, and model evaluation.

I will continue improving my skills by completing more practical Data Science and Machine Learning projects.

**Internship: Data Science & Machine Learning**
