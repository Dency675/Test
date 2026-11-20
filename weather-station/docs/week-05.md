# Week 5 Journal

## What I tried
- Created `requirements-training.txt` (numpy and scikit-learn version ranges), installed it on the PC and saved the exact versions to `docs/python-packages-week-05.txt`.
- On the PC, created `model_runtime.py`, `train_model.py`, `generate_demo_data.py` and `tests/test_training.py`.
- On the Pi, created `timing.py`, `benchmark.py` and `tests/test_model.py`, and extended `station.py` so every reading also gets a baseline and a forecast.
- Trained a model on my real Sense HAT data (628 observations), and a second model on 1,800 simulated observations as a software check.
- On the PC, ran the training test (`test_training.py`). It passed, which shows the training, validation and test periods don't overlap.
- Copied `model_runtime.py` and the model files from the PC to the Pi.
- On the Pi: ran all 16 tests (all passed), ran the station with the real model for 12 samples, and ran the benchmark.
- Ran the simulated route twice, with and without the simulated model (see the comparison below).
- Ran the real-model benchmark three times, and recorded the CPU temperature (51.1 °C) and throttling flags (`0x0`, none).

## What I learned
- Training and inference are separate jobs. Training runs on the PC with scikit-learn. The Pi only does simple arithmetic from a small JSON file (about 1.5 KB), so it doesn't need scikit-learn, and it doesn't load an executable pickle file.
- The data has to be split in time order: earlier readings for training, middle for validation, latest for testing. The scaler is fitted on training data only, and no input-and-target span crosses a split, so later data can't leak backwards.
- The baseline (persistence) just predicts "no change". Indoor temperature changes slowly, so it is hard to beat.
- My real model's error was slightly lower than the baseline (0.060 vs 0.074 °C), but its guard coverage was 0%. It rejected every test case, so there is no usable improvement to claim.
- Coverage matters. A small error means little if the model abstains on most or all cases.
- The model refuses to predict when the input is outside the range it was trained on, or when its source, station or calibration doesn't match. Giving an explanation and no number is more honest than a made-up prediction.
- The forecast runs in shadow mode. It doesn't control the attention alert.
- The benchmark times only the model arithmetic (about 0.006 ms). The whole sample path on the Pi takes about 20–30 ms, and the station waits 5 seconds between readings. CPU time is not energy.
- In the latest real run the sensor read about 36.9 °C, so `attention` started on real data for the first time. The sensor is probably warmed by the Pi itself, so this shows what the sensor read, not the room temperature.
- The heat index stayed null in that run because humidity (39.8%) was below the 40% lower limit of its allowed range.

## Results
| | Real model | Simulated model |
|---|---|---|
| Source | sense_hat | simulated |
| Model ID | dafeaa2d2e78 | 994a0372deca |
| Observations | 628 | 1,800 |
| Train / validation / test examples | 246 / 110 / 94 | 1,064 / 344 / 344 |
| Selected alpha | 10 | 1 |
| Baseline error on all test cases (MAE) | 0.074 °C | 1.493 °C |
| Ridge error before the guard (MAE) | 0.060 °C | 0.452 °C |
| Guard coverage | **0%** | 98.3% |

The simulated numbers are a software check only, because the data is artificial.

## Prediction and test
- **Prediction:** the learned model would beat the baseline, but only slightly, because the temperature changes slowly.
- **Result:** the model was slightly better on all test cases (0.060 vs 0.074 °C MAE, a difference of about 0.014 °C). But the guard rejected all 94 test cases, so in use the real model would give no prediction and the baseline is what the station effectively uses. On the live run, every forecast from sample 5 onward said "Outside observed training feature ranges; model abstains."

## Difference between the two simulated commands
Both commands run the simulation without MQTT for 12 samples. The only difference is `--model models/simulated_model.json`.

- **Command A (with the simulated model):**
  `python station.py --config config_sim.json --simulate --no-mqtt --model models/simulated_model.json --samples 12`
- **Command B (without `--model`, so the default real model is used):**
  `python station.py --config config_sim.json --simulate --no-mqtt --samples 12`

| | Command A: with `--model models/simulated_model.json` | Command B: without `--model` |
|---|---|---|
| Model loaded | The simulated model (source `simulated`, ID 994a0372deca) | The default `models/temperature_model.json`, the real model (source `sense_hat`) |
| Samples 1–4 | "Waiting for valid history." | "Waiting for valid history." |
| Samples 5–12 | A forecast each time, between about 27.4 and 29.3 °C | No prediction: "Model/measurement mismatch: source." |
| Baseline (`baseline_60s_c`) | Same as the current temperature | Same as the current temperature |

- **Why:** each model records the source it was trained on. The real model refuses simulated readings, so it abstains, which is the guard working. The simulated model matches the simulated readings, so it predicts.
- **Limit of the check:** 12 samples last about a minute, so I can't compare the forecasts with what happened 60 seconds later. This shows the guard and the plumbing work. It doesn't show the forecast is accurate.

## Problems I investigated
- **Not enough data.** The first training attempt stopped with "Need at least 600 observations". The database didn't have enough readings yet, so I collected more on the Pi, copied the database to the PC again and trained on 628.