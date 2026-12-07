# Predicting Flight Arrival Delays 
**Class:** DATA 3461 Machine Learning, Fall 2026  
**Department:** Data Science, University of Texas at Arlington  
**Team:** Clarissa Terones Bejar and Heeva Movaghar   

---
**Data Set:** US Flight Delays and Cancellations 2025-2026  
**Source:** Kaggle (samuelpombourcq)  
https://www.kaggle.com/datasets/samuelpombourcq/us-flight-delays-and-cancellations-2025-2026  

---
**About:** This dataset has records of US domestic flights from January 2025 to August 2026, including schedules, airlines, airports, delays, and cancellations. We use it to study flight reliability and to predict late arrivals.  

| Item | Value |
|---|---|
| Total flight records | 11,730,351 |
| Completed flights used | 11,488,350 |
| Airlines | 14 |
| Routes flown | 7,344 |
| Late rate (completed flights) | 22.8% |


**Split by date (no random shuffling):**
 
| Split | Period | Flights | Late rate |
|---|---|---|---|
| Train | January 2025 to April 2026 | 9,082,564 | 22.1% |
| Validation | May to June 2026 | 1,199,541 | 23.6% |
| Test | July to August 2026 | 1,206,245 | 27.6% |

---
**Main ML Question:** Given an airline, route, and travel date, how well can we predict whether a flight will arrive 15 or more minutes late, compared with a simple baseline?

---
**Task Type and Target Variable:**
- **Task:** Binary classification (0 = on time, 1 = late)
- **Target:** `arr_del15`, using completed flights only. Cancelled and diverted flights were removed.
- **Inputs:** Only information known before departure: airline, origin, destination, departure time block, date features, distance, and scheduled elapsed time.

---
**Methods:**
 
1. **Exploratory data analysis:** missing values, late rates by airline, route, hour, day of week, and holidays.
2. **Data leakage prevention:** removed delay causes, departure delay, in-flight times, arrival outcomes, and cancellation fields, because they are only known after the flight is underway.
3. **Baselines:**
   - B0: always predict "on time"
   - B1: predict each airline and origin airport's late rate from the training data
4. **Models:** logistic regression, random forest, tuned random forest, and LightGBM.
5. **Model selection:** chosen on validation data by PR-AUC. Each model's cutoff was set on validation to maximize F1.
6. **Final test:** the selected model was run once on the test set.
 
---
**Evaluation:**
 
We use PR-AUC as the main score, because only about 23% of flights are late and accuracy alone can look good by always predicting "on time." F1, precision, recall, and ROC-AUC are reported too.


**Validation results:**
 
| Model | Accuracy | Precision | Recall | F1 | PR-AUC | ROC-AUC |
|---|---|---|---|---|---|---|
| B0: always "on time" | 0.764 | 0.000 | 0.000 | 0.000 | 0.236 | 0.500 |
| B1: carrier-airport rule | 0.326 | 0.248 | 0.919 | 0.391 | 0.279 | 0.564 |
| Logistic regression | 0.570 | 0.318 | 0.719 | 0.441 | 0.362 | 0.667 |
| Random forest | 0.558 | 0.313 | 0.729 | 0.437 | 0.356 | 0.661 |
| Tuned random forest | 0.577 | 0.320 | 0.707 | 0.441 | 0.364 | 0.668 |
| **LightGBM (selected)** | **0.594** | **0.331** | **0.708** | **0.451** | **0.379** | **0.682** |


**Final test results (single run):**
 
| Model | Accuracy | Precision | Recall | F1 | PR-AUC | ROC-AUC |
|---|---|---|---|---|---|---|
| B0: always "on time" | 0.724 | 0.000 | 0.000 | 0.000 | 0.276 | 0.500 |
| B1: carrier-airport rule | 0.358 | 0.290 | 0.913 | 0.440 | 0.330 | 0.574 |
| **LightGBM** | **0.618** | **0.394** | 0.708 | **0.506** | **0.436** | **0.694** |

---

**Key findings:**
- LightGBM beats both baselines on PR-AUC, F1, and ROC-AUC on the test set.
- B1 catches more late flights (recall 0.91), but LightGBM is more precise (0.39 vs. 0.29).
- Late rates rise during holiday periods. For example, the rate reached about 47% on November 30, 2025.

  
**Limitations and Potential Improvements**: The model uses only information known before departure, so it has no weather, air traffic, or inbound-aircraft data, which are likely the biggest sources of delay. Its gain over the carrier-airport baseline is real: it catches about 7 in 10 late flights, and about 39% of its late flags are correct. The test period also has a higher late rate (27.6%) than training, so results should be read with that shift in mind. Future work could add weather and airport congestion data, include the delay of the aircraft's previous flight if it is available before departure, retrain on more recent data, and choose the decision cutoff based on whether catching late flights or avoiding false alarms matters more. We did not test these ideas in this project.









