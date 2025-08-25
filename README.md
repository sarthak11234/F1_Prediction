# F1 Race Prediction Models (Prediction1 to Prediction8)

This project contains a series of Python scripts (Prediction1 to Prediction8) that use machine learning and data from the FastF1 library to predict Formula 1 race results for the 2025 season. Each script explores different modeling strategies, features, and data sources. Below is a summary of each model:

---

## Prediction1
- **Race:** 2024 Australian GP
- **Features:** 2025 Qualifying times only
- **Model:** Gradient Boosting Regressor
- **Description:** Predicts 2025 Chinese GP race times using only qualifying times, mapping driver names to FastF1 codes and merging with 2024 race lap times.

## Prediction2
- **Race:** 2024 Chinese GP
- **Features:** 2025 Qualifying times + 2024 average sector times
- **Model:** Gradient Boosting Regressor
- **Description:** Uses both qualifying and sector times as features. Merges 2025 qualifying data with 2024 sector averages for each driver.

## Prediction2_nochange
- **Race:** 2024 Chinese GP
- **Features:** 2025 Qualifying times only
- **Model:** Gradient Boosting Regressor
- **Description:** Similar to Prediction1 but for the Chinese GP, using only qualifying times for prediction.

## Prediction2_olddrivers
- **Race:** 2024 Chinese GP
- **Features:** 2025 Qualifying times + 2024 average sector times (only for drivers present in both years)
- **Model:** Gradient Boosting Regressor
- **Description:** Restricts predictions to drivers who raced in both 2024 and 2025, using qualifying and sector times.

## Prediction3
- **Race:** 2024 Japanese GP
- **Features:** 2025 Qualifying times + wet performance factor + weather data
- **Model:** Gradient Boosting Regressor
- **Description:** Adds a wet performance factor for each driver and fetches weather data for the race weekend to enhance predictions.

## Prediction4
- **Race:** 2024 Bahrain GP
- **Features:** 2025 Qualifying times + wet performance factor + 2025 season points
- **Model:** Gradient Boosting Regressor
- **Description:** Incorporates a wet performance factor and current season points to account for form and conditions.

## Prediction5
- **Race:** 2024 Saudi Arabian GP (Jeddah)
- **Features:** 2025 Qualifying times + average 2025 lap times + wet performance factor + weather data
- **Model:** Gradient Boosting Regressor
- **Description:** Uses more advanced features, including average lap times for the 2025 season and weather data for the race.

## Prediction6
- **Race:** 2024 Miami GP
- **Features:** 2025 Qualifying times + clean air race pace + weather data
- **Model:** Gradient Boosting Regressor
- **Description:** Adds clean air race pace as a feature and includes weather data for Miami.

## Prediction7
- **Race:** 2024 Emilia Romagna GP (Imola)
- **Features:** 2025 Qualifying times + clean air race pace
- **Model:** Gradient Boosting Regressor
- **Description:** Focuses on clean air race pace and qualifying times for Imola predictions.

## Prediction8
- **Race:** 2024 Monaco GP
- **Features:** 2025 Qualifying times + clean air race pace
- **Model:** Gradient Boosting Regressor
- **Description:** Uses Monaco-specific data, qualifying times, and clean air race pace for predictions.

---

## General Notes
- All models use FastF1 for historical F1 data and scikit-learn for machine learning.
- Weather and wet performance factors are included in some models for realism.
- Each script is tailored to a specific race and may use different features or driver lists.

---

## Usage
1. Install dependencies from `Requirement.txt`.
2. Run any prediction script with Python:
   ```
   python prediction1.py
   ```
3. Review the output for predicted race results and model error (MAE).

---

## Credits
- Data: [FastF1](https://theoehrly.github.io/Fast-F1/)
- ML: scikit-learn
- Weather: OpenWeatherMap API (where used)

---

For more details, see comments in each script.
