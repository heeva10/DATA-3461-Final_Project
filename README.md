# Predicting Flight Arrival Delays 
**Class:** DATA 3461 Machine Learning, Fall 2026  
**Department:** Data Science, University of Texas at Arlington  
**Team:** Clarissa Terones Bejar and Heeva Movaghar   

---
**Data set:** US Flight Delays and Cancellations 2025-2026
**Source:** Kaggle (samuelpombourcq)
https://www.kaggle.com/datasets/samuelpombourcq/us-flight-delays-and-cancellations-2025-2026
 
**About:** This dataset has records of US domestic flights from January 2025 to August 2026, including schedules, airlines, airports, delays, and cancellations. We use it to study flight reliability and to predict late arrivals.
 
| Item | Value |
|---|---|
| Total flight records | 11,730,351 |
| Completed flights used | 11,488,350 |
| Airlines | 14 |
| Routes flown (full dataset) | 7,344 |
| Late rate (completed flights) | 22.8% |
 
**Split by date (no random shuffling):**
 
| Split | Period | Flights | Late rate |
|---|---|---|---|
| Train | January 2025 to April 2026 | 9,082,564 | 22.1% |
| Validation | May to June 2026 | 1,199,541 | 23.6% |
| Test | July to August 2026 | 1,206,245 | 27.6% |
 
---
 
## Files
 
| File | What it does |
|---|---|
| `flight_delay_eda.ipynb` | Exploratory analysis: date coverage, missing values, late rates by carrier, route, hour, day of week, and holiday windows. |
| `flight_delay_baseline.ipynb` | Builds the two baselines (B0 and B1), scores them on validation and test |
| `flight_delay_models.ipynb` | Trains logistic regression, random forest, tuned random forest, and LightGBM; selects the model on validation; scores the selected model once on test; includes the confusion matrix and the live demo. |
| `README.md` | This file. |


## Setup
 
Run the notebooks in Google Colab.

**Data:** The notebooks download the dataset from Kaggle the first time they run.
 
**Memory:** The data has about 11.7 million rows.
 
## How to run
 
Run each notebook from top to bottom, in this order:
 
1. `flight_delay_eda.ipynb` (optional)
2. `flight_delay_baseline.ipynb`. 
3. `flight_delay_models.ipynb`


## Results
 
Test set (July–August 2026), scored once:
 
| Model | Precision | Recall | F1 | PR-AUC |
|---|---|---|---|---|
| B0: always "on time" | 0.000 | 0.000 | 0.000 | 0.276 |
| B1: carrier–airport rule | 0.290 | 0.913 | 0.440 | 0.330 |
| **LightGBM (selected)** | **0.394** | 0.708 | **0.506** | **0.436** |
 
- LightGBM was selected because it had the highest validation PR-AUC (0.379).
- Compared with B1, LightGBM catches fewer late flights but is more precise: about 39% of its late flags are correct, versus 29% for B1.
- Late rates jump around holidays. About 47% of flights were late on November 30, 2025.
 
 
## Limitations
 
- The model has no weather, air traffic, or aircraft data, which are likely the biggest causes of delay.
- The test period has a higher late rate (27.6%) than training (22.1%), so results may look different on other data.
- The three main models were trained on a random sample of 500,000 training rows.
 
