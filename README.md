# DS-495: Forecasting Weekly Food Rescue at Aloha Harvest

**Izack Takazawa** | Chaminade University of Honolulu
Presented at the Data Science Directed Research Symposium, December 2, 2026

## Background

Aloha Harvest collects surplus food from local businesses and redistributes it to nonprofit agencies serving communities across Hawaiʻi. Predicting weekly food recovery volumes could help the organization anticipate resource needs and improve route optimization, staffing, and distribution planning.

## Research Question

How accurately can historical weekly food recovery data be used to forecast pounds of food collected by Aloha Harvest, and what seasonal patterns, if any, influence forecast performance?

## Data

- Aloha Harvest pickup records, aggregated into 247 weeks (January 2022 to September 2026)
- Only rescued pounds are included; Route E and zero-pound records are removed
- Main variables: `week_start`, `total_lbs`, `total_pickups`

The raw data belongs to Aloha Harvest and is not meant for redistribution. To run the analysis, you need your own authorized copy saved as `data/08_26.csv`.

## Methods

1. Clean the pickup records and aggregate them by week (Monday start)
2. Explore weekly volume, its distribution, pickup frequency, yearly patterns, STL decomposition, and high-poundage weeks
3. Split into training (January 2022 to November 2024, 152 weeks) and test (December 2024 to September 2026, 95 weeks) sets
4. Fit models on log-transformed pounds: mean benchmark, seasonal naive, ETS, ARIMA(1,0,1), auto.arima, and ARIMA with Fourier terms
5. Compare MAPE, RMSE, and MAE on the original pounds scale

## Results

| Model | MAPE | RMSE (lbs) | MAE (lbs) |
|---|---|---|---|
| Mean benchmark | 17.9% | 15,819 | 11,511 |
| **ARIMA(1,0,1)** (focal model) | 18.3% | 15,743 | 11,605 |
| Auto ARIMA (0,1,1) | 19.2% | 13,983 | 10,649 |
| ETS (M,N,N) | 19.4% | 14,016 | 10,695 |
| ARIMA + Fourier | 25.4% | 16,545 | 13,641 |
| Seasonal naive | 28.9% | 21,129 | 16,674 |

- No model clearly beat the mean benchmark across all three metrics. The mean had the lowest MAPE, while Auto ARIMA had the lowest RMSE and MAE.
- Seasonality is weak (STL seasonal strength 0.14).
- Weekly volume rose from about 51,000 lbs (2022–23) to about 60,000 lbs (2024–26).
- Irregular spikes, including 5 weeks above 99,000 lbs, are a major source of uncertainty.

## Discussion

Historical pickups provide a useful planning baseline for transportation and staffing, but not a precise weekly estimate.

**Future improvements:** add donor-level data, truck volume, truck availability, and event calendars as predictors, and model routes or donors separately.

## How to Run

1. Place the data file at `data/08_26.csv`.
2. Render the report:

   ```bash
   quarto render DS495_FINAL.qmd
   ```

## Acknowledgments

Special thanks to Victoria Dela Cruz for providing the Aloha Harvest data and her mentorship throughout this project, to Connor Flynn for sharing his expertise and guidance in Bayesian statistics, and to Dr. Amber Camp for her invaluable mentorship, support, and encouragement.
