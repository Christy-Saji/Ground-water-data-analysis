# Groundwater Analysis

A Flask application for analyzing and predicting groundwater quality using machine learning.

## Description

This project analyzes groundwater data from various states, providing insights into water quality parameters such as pH, Conductivity, B.O.D., Nitrate, and Coliform levels. It uses a Decision Tree Regressor to predict groundwater quality based on these parameters.

## Features

-   **Data Analysis**: Visualizes historical groundwater quality data.
-   **Prediction**: Predicts future groundwater quality trends using Machine Learning.
-   **State-wise Analysis**: Allows users to select specific states for detailed analysis.
-   **Model Metrics**: Displays model performance metrics (R2 score, MSE, MAE).

## Installation

1.  Clone the repository:
    ```bash
    git clone <repository-url>
    cd Analysis
    ```

2.  Create a virtual environment (optional but recommended):
    ```bash
    python -m venv .venv
    # On Windows:
    .venv\Scripts\activate
    # On macOS/Linux:
    source .venv/bin/activate
    ```

3.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  Run the Flask application:
    ```bash
    python app.py
    ```

2.  Open your web browser and navigate to `http://127.0.0.1:5000/`.

## Project Structure

-   `app.py`: Main Flask application file.
-   `data/`: Directory containing groundwater data files (CSV/Excel).
-   `templates/`: HTML templates for the web interface.
-   `static/`: Static files (CSS, JS, images).
-   `requirements.txt`: Python dependencies.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
