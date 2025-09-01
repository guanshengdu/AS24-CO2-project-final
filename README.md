# Machine Learning for Classification of Psychiatric Disorders Using EEG Features

This project explores the application of various machine learning models to classify individuals as either "Healthy Controls" (HCs) or as having a psychiatric disorder. The classification is based on a combination of demographic, cognitive, and resting-state EEG-derived features. A primary challenge in this dataset is the significant class imbalance, with a much smaller number of healthy controls compared to individuals with psychiatric disorders. This repository contains the complete Jupyter Notebook detailing the data preprocessing, exploratory data analysis, model implementation, and evaluation.

## Overview

This project explores the application of various machine learning models to classify individuals as either "Healthy Controls" (HCs) or as having a psychiatric disorder. The classification is based on a combination of demographic, cognitive, and resting-state EEG-derived features. A primary challenge in this dataset is the significant class imbalance, with a much smaller number of healthy controls compared to individuals with psychiatric disorders. This repository contains the complete Jupyter Notebook detailing the data preprocessing, exploratory data analysis, model implementation, and evaluation.

## Dataset

The study utilizes a publicly available dataset from the work by Park et al. (2021). It includes data from 945 participants (95 HCs and 850 with psychiatric disorders).

*   **Data Source:** [Park, S. M., et al. (2021). *Frontiers in Psychiatry*.](https://doi.org/10.3389/fpsyt.2021.707581)
*   **Dataset Link:** [https://osf.io/8bsvr/](https://osf.io/8bsvr/)
*   **Features:** The dataset includes demographic variables (age, sex, education, IQ) and EEG-specific features like Power Spectrum Density (PSD) and Functional Connectivity (FC) across multiple frequency bands.

## Key Features of the Notebook

*   **Exploratory Data Analysis (EDA):** Visualization of feature distributions, disorder categories, and analysis of correlations between features.
*   **Data Preprocessing:** A complete pipeline for cleaning the data, encoding categorical features, and standardizing numerical features for optimal model performance.
*   **Model Implementation:** Training and evaluation of five different classification models.
*   **Hyperparameter Tuning:** Use of `RandomizedSearchCV` to find the best-performing parameters for each model.
*   **Comprehensive Evaluation:** Model performance is assessed using F1-Score, AUC (Area Under the Curve), classification reports, and confusion matrices, with a focus on metrics suitable for imbalanced datasets.

## Models Implemented

1.  **Elastic Net** (Logistic Regression)
2.  **Random Forest**
3.  **Support Vector Machine (SVM)**
4.  **XGBoost**
5.  **Neural Network** (using PyTorch)

## Results and Conclusion

The results show that models like Elastic Net, XGBoost, and the Neural Network achieve high F1-scores and AUC values, indicating strong overall classification performance. However, a detailed analysis of the confusion matrices reveals a common limitation: while the models are effective at identifying individuals with psychiatric disorders (the majority class), they struggle with sensitivity for the healthy control group (the minority class).

This project successfully demonstrates the potential of machine learning for psychiatric disorder classification while also highlighting the critical need for advanced techniques to address class imbalance to build clinically reliable models.

<p align="center">
  <img src="assets/final_prediction_plot.png" alt="Final Model Predictions" width="800">
</p>

## Future Work

*   Implement resampling techniques like SMOTE or ADASYN to balance the dataset.
*   Explore class-weighted loss functions during model training.
*   Investigate advanced feature engineering and selection methods to find more discriminative features for the HC class.

