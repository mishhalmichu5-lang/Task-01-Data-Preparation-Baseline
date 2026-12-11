# Machine Learning Internship – Tasks 01 & 02

This repository contains my first two machine learning internship tasks. These tasks focus on data preparation, building a baseline model, and comparing different machine learning algorithms using the Iris dataset.

## 📌 Dataset

- **Dataset:** Iris Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Samples:** 150
- **Features:** 4
- **Target Classes:** 3

## 📝 Task 01: Data Preparation & Baseline Model

### Objective
To prepare a public dataset, perform a train-test split, build a simple baseline model, and train a Decision Tree classifier.

### Steps Performed
1. Loaded the Iris dataset.
2. Separated input features (X) and target variable (y).
3. Split the dataset into 80% training and 20% testing data.
4. Built a baseline model using DummyClassifier.
5. Trained a Decision Tree classifier.
6. Evaluated model performance using accuracy.

### Results

| Model | Accuracy |
|---|---:|
| Baseline | 33.33% |
| Decision Tree | 93.33% |

## 📝 Task 02: Data Model Comparison

### Objective
To train and compare multiple machine learning classification algorithms using the same dataset and train-test split.

### Algorithms Used
1. Decision Tree Classifier
2. K-Nearest Neighbors (KNN)
3. Random Forest Classifier

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score

### Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Decision Tree | 0.933 | 0.933 | 0.933 | 0.933 |
| KNN | 0.933 | 0.944 | 0.933 | 0.933 |
| Random Forest | 0.900 | 0.902 | 0.900 | 0.900 |

### Best Performing Models

Decision Tree and KNN achieved the highest F1-score of 0.933.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## 📂 Repository Structure

```text
Machine-Learning-Internship/
│
├── Task_01_Data_Preparation_Baseline.ipynb
├── Task_02_Data_Model_Comparison.ipynb
└── README.md
```

## 🎯 Learning Outcomes

- Understanding dataset preparation.
- Performing train-test splitting.
- Building baseline classification models.
- Training machine learning algorithms.
- Evaluating classification performance.
- Comparing multiple models using evaluation metrics.
- Visualizing model performance.

## Conclusion

Through these two tasks, I gained practical experience in data preparation, baseline modeling, classification algorithms, and model evaluation.

These projects are part of my continuous learning journey in Data Science and Machine Learning.

**Internship Learning – Data Science & Machine Learning.**
