# Model Card: station01 temperature forecast

## Target
This station's own sensor temperature about 60 seconds ahead (12 readings at 5-second spacing). It is not a weather forecast.

## Model
- Model ID: `dafeaa2d2e78`
- Type: Ridge regression, standardised inputs, exported as a 1,550-byte JSON file (no pickle)
- Selected alpha: 10, chosen on the validation period from 0.1, 1, 10 and 100 (validation MAE 0.051 °C)
- Trained on the PC with Python 3.12.10, numpy 2.5.5 and scikit-learn 1.9.1

## Data source
- Real Sense HAT readings (`source: sense_hat`) from `station01`, 5-second interval, 628 observations
- Uncalibrated (`calibration_id: uncalibrated`, offset 0)
- Collected on the Pi and copied to the PC as `data/weather.db`
- Simulated data was not mixed in. The separate simulated model was trained on its own file.

## Collection conditions
- Indoors, on a table.
- No interruptions while collecting.
- 628 readings at 5-second spacing is about 52 minutes of readings in total.
- The database also holds the earlier short station runs from Weeks 2 and 3, so there are gaps between runs. 130 of the 612 possible examples were dropped because their span crossed a gap, a new run or an invalid reading.
- The readings I looked at were about 35–37 °C, much warmer than a normal room, so the sensor is probably warmed by the Pi's own heat.

## Chronological split
- Examples are built from five readings as input and the reading 12 steps later as the target.
- The timeline is split in order: first 60% training, next 20% validation, last 20% test.
- Any example whose input and target span would cross a boundary was discarded.
- Counts: 246 training, 110 validation, 94 test (482 examples were possible, 32 crossed a boundary).

## Features (in this fixed order)
1. current temperature (°C)
2. current humidity (%)
3. current pressure (hPa)
4. mean temperature of the last five readings
5. mean humidity of the last five readings
6. temperature change from oldest to newest of the five readings

## Metrics (test period, 94 examples)
| Measure | MAE (°C) | RMSE (°C) |
|---|---|---|
| Baseline (persistence), all test cases | 0.074 | 0.090 |
| Ridge, all test cases, before the guard | 0.060 | 0.073 |
| Ridge, accepted cases only | none | none |
| Baseline on the same accepted cases | none | none |

## Coverage
**0%.** `temperature_model.report.json` shows `test_guard_coverage: 0.0`, meaning the runtime guard accepted none of the 94 test cases. The guard only accepts a case when all six features are inside the minimum–maximum range seen in training, so every test case had at least one feature outside it. Because of this there are no accepted-case results, and no improvement over the baseline can be claimed for the deployed model. On the Pi, live 12-sample runs also abstained on every forecast from sample 5 onward ("Outside observed training feature ranges; model abstains").

**Which features were out of range** (training range against test range, checked with a small script on the saved model and test cases):

| Feature | Training range | Test range | Result |
|---|---|---|---|
| Pressure (hPa) | 979.2 to 995.37 | 995.48 to 995.66 | Every test case above the training maximum |
| Temperature (°C) | 34.52 to 37.01 | 36.70 to 37.03 | Max just above (by 0.02) |
| Humidity (%) | 39.94 to 42.68 | 39.05 to 41.12 | Min below |
| Mean humidity of 5 (%) | 40.31 to 42.63 | 40.23 to 40.80 | Min just below |
| Mean temperature of 5 (°C) | 34.57 to 36.95 | 36.79 to 36.94 | Inside |
| Temperature change (°C) | -0.32 to 0.41 | -0.20 to 0.29 | Inside |

- **Pressure is the main cause.** It rose through the data (about 979 up to 995 hPa), so the test period, which is the latest data, sits entirely above anything in the training period. That alone rejects all 94 test cases, because the guard needs only one feature outside its range.
- **The live runs fit this.** Pressure was about 996.6 hPa in the first live run and about 997.5 hPa in a later one, both above the training maximum of 995.37 hPa, so the model abstained. The sensor temperature of about 36 °C was not the cause.
- **Lesson.** A feature that follows the weather and keeps rising will fall outside the earlier range in any later period, and a time-ordered split exposes this. The guard was not relaxed to get predictions.

## Intended use
- Learning only: a comparison forecast in shadow mode.
- It does not control the attention alert and is not a weather warning.

## Limitations
- The test is a time-ordered holdout from one station, one board and one period. It is not independent field validation, and neighbouring errors are correlated.
- The model may be fitting the Pi's heating rather than the room conditions.
- The sensor is uncalibrated.
- Pressure follows the weather and drifted upward while collecting, so the latest data (the test period) was above the pressure range seen in training. A model trained on a longer, more varied period would be more likely to cover it.
- The difference between the model and the baseline is small (about 0.014 °C), and with 0% coverage it can't be relied on.
- The model only predicts when the source, station, calibration, sampling interval and offset match, and when the input is inside its training range. Otherwise it abstains.
- The data set is small (628 observations).

## Separate simulated model (software check only)
- Model ID `994a0372deca`, source `simulated`, trained on 1,800 artificial observations. Examples: 1,064 training, 344 validation, 344 test. Alpha 1.
- Test: baseline MAE 1.493 °C, Ridge MAE 0.452 °C, coverage 98.3%.
- This only shows the code works. It says nothing about the real sensor or real conditions.