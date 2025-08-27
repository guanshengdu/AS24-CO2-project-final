# Time-Series Forecasting of Atmospheric CO2

This project develops and compares three different models for forecasting future atmospheric CO2 concentrations based on the classic Mauna Loa dataset. The goal is to systematically evaluate the performance of a simple baseline, a traditional statistical model (SARIMA), and a deep learning model (LSTM).

The analysis demonstrates an end-to-end time-series workflow, including data preprocessing, exploratory data analysis, model building, and comparative evaluation.

<p align="center">
  <img src="assets/final_prediction_plot.png" alt="Final Model Predictions" width="800">
</p>

---

## Key Features

-   **End-to-End Time-Series Analysis:** From data cleaning and visualization to forecasting and evaluation.
-   **Model Comparison:** Systematically implements and compares Linear Regression, SARIMA, and LSTM models.
-   **Deep Learning for Forecasting:** A complete implementation of an LSTM network in Keras/TensorFlow for time-series prediction.
-   **Statistical Modeling:** A robust implementation of a SARIMA model, including grid search for optimal parameters to handle trend and seasonality.

---

## Results

The models were evaluated using the Root Mean Squared Error (RMSE) on the test set. The LSTM model achieved the best performance, demonstrating its ability to capture the complex, non-linear patterns in the data more effectively than the other models.

| Model                 | RMSE on Test Set |
| --------------------- | :--------------: |
| Linear Regression     |      ~9.72       |
| SARIMA                |      ~1.29       |
| **LSTM (Best Model)** |    **~0.88**     |

---

## Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/guanshengdu/your-new-repo-name.git
    cd your-new-repo-name
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the analysis:**
    The complete analysis, from data loading to model comparison, is available in the Jupyter Notebook:
    ```bash
    jupyter notebook notebooks/co2_forecasting_analysis.ipynb
    ```

---

## Dataset

The project uses the monthly mean CO2 concentration data from the Mauna Loa Observatory, provided in `data/co2_mm_mlo.csv`. This dataset is a cornerstone of climate science.

