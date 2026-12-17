# Indian Rainfall Forecasting Using ARIMA and SARIMA

## Project Overview

This project analyzes historical rainfall observations and builds time-series forecasting models to estimate monthly rainfall for the next 24 months (2 years). It compares **ARIMA** and **SARIMA** models using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).

The analysis is implemented in a Jupyter Notebook and is designed to run in Google Colab.

## Objectives

- Load and inspect historical rainfall data.
- Clean date, rainfall, and station information.
- Aggregate rainfall observations into a monthly time series.
- Explore the rainfall trend and assess stationarity.
- Apply log transformation and differencing.
- Train and compare ARIMA and SARIMA models.
- Forecast rainfall for the next 24 months.
- Visualize historical rainfall, test-period predictions, and future forecasts.

## Dataset

The notebook expects an Excel file named:

`india_weather_rainfall_data.xlsx`

The data should contain these columns:

| Column | Description |
|---|---|
| `date_of_record` | Date of the rainfall observation |
| `rainfall` | Rainfall value |
| `station_name` | Name or identifier of the weather station |

**Important:** The dataset is not embedded in this notebook. The notebook currently reads it from Google Drive at:

`/content/drive/MyDrive/india_weather_rainfall_data.xlsx`

Upload the Excel file to the root of your Google Drive, or update the file path in the notebook to match its location.

## Technologies and Libraries

- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Statsmodels
- Scikit-learn

## Installation

The notebook installs its required packages in its first cell:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn
```

If running locally, install the packages in your Python environment with the same command.

## How to Run

1. Download or open `Indian_Rainfall_Forecasting (1).ipynb` in Google Colab.
2. Upload `india_weather_rainfall_data.xlsx` to Google Drive.
3. Confirm that the dataset path in the notebook is correct.
4. Run the notebook cells from top to bottom.
5. Review the data inspection and cleaning output.
6. Review the monthly rainfall and stationarity plots.
7. Review the ARIMA and SARIMA evaluation metrics.
8. Review the 24-month forecast table and forecast plot.

When using Google Colab, the notebook mounts Google Drive. If you run it outside Colab, replace the Drive-mount and file-path cells with a local file path.

## Project Workflow

1. **Data loading and inspection** – Read the Excel file and inspect its shape, data types, summary statistics, and missing values.
2. **Data preprocessing** – Convert `date_of_record` to datetime, convert `rainfall` to numeric, remove rows missing the date, rainfall, or station name, and sort by date.
3. **Monthly aggregation** – Sum rainfall by station and month, then calculate the mean of the station-level monthly totals to create the overall monthly rainfall series.
4. **Exploratory analysis** – Plot the monthly rainfall series.
5. **Stationarity analysis** – Use the Augmented Dickey-Fuller (ADF) and KPSS tests. The notebook also examines a log-transformed series, first differences, seasonal differences, and a combined differenced series.
6. **Train/test split** – Use the final 24 months as the test set and the earlier observations for training.
7. **Model fitting** – Fit ARIMA `(1, 1, 1)` and SARIMA `(1, 1, 1) × (1, 1, 1, 12)` models to the log-transformed rainfall series.
8. **Evaluation** – Convert predictions back to the rainfall scale and compare the models using MAE and RMSE.
9. **Future forecasting** – Refit both models on the complete series and generate forecasts for the next 24 months.

## Models

### ARIMA

The notebook uses:

`ARIMA(order=(1, 1, 1))`

### SARIMA

The notebook uses a seasonal model with a 12-month seasonal period:

`SARIMAX(order=(1, 1, 1), seasonal_order=(1, 1, 1, 12))`

The models are fitted to `Log_Rainfall`, created using `numpy.log1p`. Forecasts are transformed back using `numpy.expm1` and clipped at zero to avoid negative rainfall predictions.

## Evaluation Metrics

- **MAE (Mean Absolute Error):** Average absolute difference between actual and predicted rainfall. Lower is better.
- **RMSE (Root Mean Squared Error):** Square root of the average squared prediction error. Lower is better and larger errors receive more weight.

The notebook prints a comparison table containing MAE and RMSE for ARIMA and SARIMA. The model with the lower error is better on that metric for the held-out test period; the notebook does not hard-code a winning model.

## Outputs

After all cells run successfully, the notebook produces:

- Data inspection and cleaning summaries.
- Monthly rainfall time-series plots.
- Stationarity test p-values and transformation/differencing plots.
- ARIMA and SARIMA model summaries.
- Actual-versus-predicted rainfall plot for the 24-month test period.
- MAE and RMSE comparison table.
- A 24-month future forecast table for both models.
- A plot showing historical rainfall and the future ARIMA/SARIMA forecasts.

## Notes and Limitations

- Forecast quality depends on the quality, coverage, and consistency of the input rainfall data.
- The notebook aggregates station-level monthly rainfall totals by taking their mean. This is the aggregation approach implemented in the notebook; it should not automatically be interpreted as an official national rainfall average.
- The model orders are fixed in the notebook and are not selected through an automated parameter search.
- The 24-month test period is used for evaluation; performance may differ in other periods or locations.
- The notebook contains the analysis code, but the source Excel dataset must be supplied separately.
- Run all cells in order so that the variables used by later model and plotting cells are defined.

## Repository Files

```text
.
├── Indian_Rainfall_Forecasting (1).ipynb
├── india_weather_rainfall_data.xlsx   # Add this dataset separately
└── README.md
```

## Author

Add your name, course, institution, or contact details here if required for your submission.
