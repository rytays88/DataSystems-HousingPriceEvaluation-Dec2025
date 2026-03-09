# Housing Price Classification & Model Evaluation

This project explores multiple machine learning classification techniques using the California Housing dataset. The goal is to predict whether a housing price is **high or low** based on several economic and geographic features.  

The project demonstrates model training, evaluation, and comparison using Logistic Regression, Decision Trees, and Ensemble methods, while also analyzing model performance using metrics such as accuracy, precision, recall, F1-score, ROC curves, and AUC.

---

## Overview

The California Housing dataset from `sklearn.datasets` is used to build classification models that predict whether a home price exceeds a defined threshold.

Price values are converted into a **binary classification problem**:

- **Class 1** → High price (price > 2.5)
- **Class 0** → Low price (price ≤ 2.5)

Several machine learning techniques are implemented and evaluated to compare their performance and understand model behavior.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

Machine learning concepts demonstrated:

- Logistic Regression
- Decision Trees
- Random Forest
- Gradient Boosting
- ROC Curves & AUC
- Cross-Validation
- Confusion Matrices
- Precision, Recall, F1 Score
- Model Overfitting Analysis

---

## Dataset

The dataset used is the **California Housing dataset** provided by Scikit-learn.

Features include:

- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

The dataset is standardized using **z-score normalization** before model training.

---

## Project Structure

```text
Housing-Classification/
│
├── part1_calculations.ipynb      # Main project code
├── HW5_part_2.ipynb              # Main project code
├── README.md                     # Project documentation
├── HW5_part_1.docx               # Project documentation for Part 1
├── dfp041_HW5_part_1.pdf         # Project documentation for Part 1