# Week 4 Journal

## What I tried
- Created `features.py`: keeps the last five valid readings and calculates six named features (current temperature, humidity and pressure, the five-reading mean temperature and humidity, and the temperature change from oldest to newest).
- Created `context.py`: turns those features into a state (`warming_up`, `normal`, `attention` or `unknown`) with a reason, and a restricted heat-index calculation.
- Extended `station.py` so every reading gets a `context` before it is saved. Each saved reading now also stores its context (state, reason and heat index).
- Created `tests/test_context.py` and ran all the tests.
- Ran the station in simulation with a deliberate fault: 12 samples, every 7th reading invalidated, no MQTT.

## What I learned
- One reading can be noisy, so the context uses the mean of the last five valid readings instead.
- The window only uses past and present readings, never a future one.
- Five readings at 5-second spacing span 20 seconds, not 25.
- An invalid reading, a gap or a restart clears the window. The station waits for five fresh valid readings instead of filling the gaps with zeros or borrowing older data.
- `unknown` is not `normal`. A failed reading must not look like good news.
- Hysteresis means a different rule to enter an alert than to leave it. Attention starts at 28 °C **or** 75% humidity, and clears only when **both** are at or below 26 °C and 70%. This stops it flickering near one threshold.
- The heat index is only calculated for 27–40 °C and 40–85% humidity. Outside that it returns nothing (null) instead of a made-up number. It is an exploratory value, not a comfort or health guarantee.
- The states are my project's own rules, not official weather or health thresholds.
- The same feature code and the same feature order must be used for training and for live readings, so they stay consistent.

## Prediction and test
- **Prediction:** after an invalid reading, the context would go to unknown and need five new valid readings before it came back.
- **Result:** the simulated run did exactly that (see below). All 13 tests passed: 6 new context tests and the 7 earlier ones.

## One reading, its window and the explanation
- **Raw reading (sample 5):** temperature 25.80 °C, humidity 60.47%, pressure 1012.19 hPa, source `simulated`, valid.
- **Feature window:** samples 1 to 5. Mean temperature 25.6 °C, mean humidity 59.4%, temperature change from oldest to newest +0.63 °C.
- **Resulting context:** `normal`, because the means are below 28 °C and 75%. The heat index is null because the mean temperature is below 27 °C.

## Simulated run (12 samples, fault at sample 7)
| Sample | State | Why |
|---|---|---|
| 1–4 | warming_up | Fewer than five valid readings |
| 5 | normal | First full window (25.6 °C, 59.4%) |
| 6 | normal | Window of samples 2–6 (25.8 °C, 59.7%) |
| 7 | unknown | Temperature set to null, reading marked invalid, window cleared |
| 8–11 | warming_up | Collecting five new valid readings |
| 12 | normal | Five valid readings again (about 27.0 °C, 62.5%) |

- It took five valid readings after the fault (samples 8 to 12) before the context returned.
- The raw temperature was still saved at sample 7, but the usable temperature was null.
- Attention never started in this run, because the means stayed below 28 °C and 75%. I checked hysteresis with the tests instead (below).
- The heat index stayed null all the way through, because the mean temperature was just under 27 °C (about 26.99 at sample 12).
- The readings went into the simulated database only, not the real one.

## Hysteresis test
**What I did:** I ran the hysteresis test in `tests/test_context.py` with `python -m unittest discover -s tests -v`. It feeds made-up temperature and humidity pairs into the policy one after another, and the policy remembers its previous state between them. The test passed. This is what it checks:

| Input (temperature °C, humidity %) | State | Why |
|---|---|---|
| 28, 50 | attention | Temperature reached 28, so attention starts. |
| 27, 50 | attention | Still attention. 27 is below 28 but above the clearing limit of 26. |
| 26, 50 | normal | Temperature is 26 or less and humidity is 70 or less, so attention clears. |
| 24, 75 | attention | Humidity reached 75, so attention starts again. |
| 24, 72 | attention | Still attention. 72 is below 75 but above the clearing limit of 70. |
| 24, 70 | normal | Both values are at or below the clearing limits, so attention clears. |