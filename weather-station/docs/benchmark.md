# Benchmark

## Conditions
- Machine: Raspberry Pi, Linux 6.18.50+rpt-rpi-v8, aarch64, Python 3.13.5. The OS release is in `docs/environment.txt`.
- Model: real model `dafeaa2d2e78`, 1,550 bytes
- CPU temperature: 51.1 °C and throttling flags `0x0` (no undervoltage or throttling recorded). These were checked after runs 1 to 3, and not repeated after runs 4 to 6.
- Background programs: only the terminal was open. `station.py` was not running during the benchmark.
- Command: `python benchmark.py --iterations 5000 --output data/benchmark-runN.json`. It runs 200 warm-up calls, then 5,000 timed calls on the 94 test cases.

## Six runs (real model)
Runs 4 to 6 are my main three runs. They were done straight after a 12-sample run on the real Sense HAT. Runs 1 to 3 were done earlier, after a simulated station run.

| | Run 1 | Run 2 | Run 3 | Run 4 | Run 5 | Run 6 |
|---|---|---|---|---|---|---|
| Model load, one run (ms) | 0.448 | 0.445 | 0.450 | 0.514 | 0.454 | 0.453 |
| Baseline median (ms) | 0.000445 | 0.000462 | 0.000481 | 0.000445 | 0.000481 | 0.000463 |
| Baseline 95th percentile (ms) | 0.000518 | 0.000518 | 0.000537 | 0.000500 | 0.000518 | 0.000519 |
| Ridge arithmetic median (ms) | 0.005945 | 0.006000 | 0.005889 | 0.006149 | 0.005982 | 0.006148 |
| Ridge arithmetic 95th percentile (ms) | 0.006111 | 0.006130 | 0.006037 | 0.006297 | 0.006130 | 0.006297 |
| Process peak memory (MiB) | 13.84 | 13.83 | 13.84 | 13.84 | 13.84 | 13.84 |
| Local sample path median / 95th percentile (ms) | 22.27 / 33.82 | 22.27 / 33.82 | 22.27 / 33.82 | 35.65 / 49.57 | 35.65 / 49.57 | 35.65 / 49.57 |
| Station run it read | simulated | simulated | simulated | real sensor | real sensor | real sensor |

The model timings are almost the same in all six runs, so they are stable on this Pi.

## What each timing includes
- **Baseline and Ridge medians and 95th percentiles:** only the prediction function, called on stored test cases. They leave out sensing, feature calculation, storage, network, display and loading the model. The 95th percentile means about 95% of calls were at or below that time.
- **Model load:** one measurement of reading and checking the JSON file. One value is noisy.
- **Process peak memory:** the highest memory used by the whole benchmark process, including Python itself. It is not the memory of the model alone.
- **CPU percentage (about 100% in every run):** this only shows the test loop ran flat out on one core. It is not the station's real CPU use.
- **Not measured:** power or energy (CPU time is not watts), and end-to-end delay from sensor to display or to the PC.

## Local sample path (from `data/runtime.csv`)
This is the time for one whole reading on the Pi: sensor read, features, forecast, saving to the database, and sending to MQTT where enabled (it was off here). It leaves out waiting for the next sample, broker delivery, browser refresh and writing the timing log itself. The benchmark reports the last station run, so each group of runs shows one station run's figures.

| Station run | Source | Median (ms) | 95th percentile (ms) | Shown in |
|---|---|---|---|---|
| 0aa2302df261 (12 samples) | sense_hat | 35.65 | 49.57 | Runs 4 to 6 |
| 97eeb19e4f22 (12 samples) | sense_hat | 30.88 | 67.44 | First benchmark, before runs 1 to 6 |
| 65b74d97dcc3 (12 samples, real model abstaining) | simulated | 22.27 | 33.82 | Runs 1 to 3 |
| bbf37b9f4e32 (12 samples, simulated model) | simulated | 22.19 | 25.87 | Simulated-model benchmark |

The real-sensor runs took longer (about 31 to 36 ms median) than the simulated ones (about 22 ms), probably because they read the actual sensor, but I haven't measured that separately.

## Simulated model (one run, software check)
Model `994a0372deca`, 1,553 bytes. Load 0.453 ms. Baseline median 0.000519 ms (95th percentile 0.000611). Ridge median 0.006204 ms (95th percentile 0.006407). Peak memory 14.08 MiB.

## Explanation
- The baseline is faster, but only about 0.0005 ms against 0.006 ms for Ridge. Ridge costs roughly 12 to 14 times as much, but both are tiny next to the 5-second sampling interval and the 22 to 36 ms whole-sample path.
- On accuracy, Ridge was slightly better than the baseline on all test cases, but the guard rejected every one (pressure was above the training range). So in practice the extra cost buys no usable forecast with the current data, and the baseline is what effectively runs.