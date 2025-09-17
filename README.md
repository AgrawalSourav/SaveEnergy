# Smart Home Energy Optimization Model

## Project Overview

This project leverages predictive analytics and machine learning to analyze smart home energy data. By applying time-series analysis and advanced modeling techniques, it provides accurate energy consumption forecasts and prescriptive recommendations to help homeowners optimize usage, reduce costs, and minimize their environmental impact. The core of the analysis involves detecting significant changes in energy patterns and building high-performance predictive models to forecast future needs.

***

## Key Features

-   **Data Ingestion & Cleaning:** Processes raw time-series data, handling missing values, and normalizing column structures.
-   **Database Normalization:** Structures the cleaned data into a relational SQLite database for efficient querying.
-   **Exploratory Data Analysis (EDA):** Uncovers patterns in appliance usage, weather impact, and time-of-day consumption.
-   **Change Point Detection:** Implements the `changefinder` algorithm to automatically detect anomalous spikes or shifts in energy consumption.
-   **Predictive Modeling:** Develops and compares two distinct time-series models to forecast energy usage:
    1.  **VAR (Vector Autoregression):** A classical statistical model for multivariate time-series data.
    2.  **LightGBM Regressor:** A high-performance gradient boosting model that incorporates weather and time-based features.

***

## Results and Key Findings

The models were evaluated using Mean Absolute Error (MAE), where a lower value indicates a more accurate forecast. The LightGBM model demonstrated significantly better performance across all prediction targets.

### Model Performance (MAE)

| Target                         | VAR MAE     | LightGBM Regressor MAE |
| ------------------------------ | ----------- | ---------------------- |
| Total Energy Consumption       | `0.45957`   | **`0.348378`** |
| Wine Cellar Energy Consumption | `0.0499433` | **`0.0244349`** |

**Conclusion**: The LightGBM model, which leverages a rich feature set including weather data and temporal information, is substantially more accurate than the traditional VAR model for this forecasting task. This highlights the effectiveness of gradient boosting for complex time-series problems.

***

## Technologies Used

-   **Data Manipulation:** Pandas, NumPy
-   **Database:** SQLite
-   **Modeling:** Statsmodels, LightGBM, Scikit-learn, Changefinder
-   **Visualization:** Holoviews, Seaborn, Matplotlib
-   **Utilities:** Tabulate

***

## Setup and Installation

To explore this project on your local machine, follow these steps:

**1. Prerequisites:**
   - Python 3.9+ and Pip
   - The dataset file `HomeC.csv`, which must be downloaded from its original source and placed in the project directory.

**2. Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
   cd your-repository-name
   ```

**3. Install Dependencies:**
   Install all the required libraries using the `requirements.txt` file.
   ```bash
   pip install -r requirements.txt
   ```

***

## Usage

The complete analysis, code, methodology, and all visualizations are contained within the Jupyter Notebook.

1.  Ensure the `HomeC.csv` data file is in the root directory.
2.  Open and run the `HomeEnergy.ipynb` notebook in a compatible editor like VS Code or JupyterLab.

***

## Team Members

This project was developed by:
- Sourav Agrawal
- Athang Bachhav
- Anirudh Devella
- Madhuri Naik

***