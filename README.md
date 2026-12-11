# Task 01 – Data Preparation and Baseline

## Project Overview
This project focuses on preparing a public dataset and building a simple Machine Learning baseline model.

## Dataset
- Dataset: Iris Flower Dataset
- Source: Scikit-learn
- Problem Type: Classification
- Total Samples: 150

## Steps Performed
1. Loaded the Iris dataset.
2. Split the dataset into 80% training and 20% testing data.
3. Created a baseline model using DummyClassifier.
4. Trained a Decision Tree Classifier.
5. Evaluated both models using accuracy.

## Results

| Model | Accuracy |
|---|---:|
| Baseline | 33.33% |
| Decision Tree | 93.33% |

## Conclusion
The Decision Tree model achieved 93.33% accuracy, outperforming the baseline model's 33.33% accuracy.

## Tools and Libraries
- Python
- Google Colab
- Scikit-learn
- Pandas

- Task 02 – Train and Compare Models

Project Overview

This project focuses on training and comparing three different machine learning classification algorithms using the Iris dataset.

Dataset

- Iris Dataset (Scikit-learn)

Algorithms Used

- Decision Tree Classifier
- K-Nearest Neighbors (KNN)
- Random Forest Classifier

Workflow

- Loaded the Iris dataset.
- Split the data into 80% training and 20% testing.
- Used the same train-test split for all three models.
- Applied feature scaling for KNN.
- Trained and tested all three models.
- Compared model performance using evaluation metrics.

Evaluation Metrics

- Accuracy
- Precision (Macro)
- Recall (Macro)
- F1-Score (Macro)

Best Model

Decision Tree achieved the highest F1-score of 93.33% in this experiment.

Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

How to Run

1. Clone or download this repository.

2. Install the required libraries:
   
   "pip install pandas scikit-learn matplotlib"

3. Open the notebook in Jupyter Notebook or Google Colab.

4. Run all cells in order.

Conclusion

Three classification algorithms were trained and evaluated using identical training and testing data. Their performance was compared using multiple evaluation metrics to identify the best-performing model.

## How to Run
1. Download the notebook.
2. Open https://colab.research.google.com/
3. Upload the notebook.
4. Run the cells from top to bottom.
