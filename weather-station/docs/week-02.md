# Week 2 Journal

## What I tried
- Installed the Sense HAT library and checked it imports.
- Read temperature, humidity and pressure from the Sense HAT.
- Created `config.json` (real readings, `data/weather.db`) and `config_sim.json` (simulated readings, `data/simulated.db`).
- Wrote the project files: `common.py`, `sensors.py`, `storage.py`, `station.py`, `inspect_data.py` and `tests/test_core.py`.
- Ran the station for 6 real observations and saved them to the database.
- Checked the saved data with `inspect_data.py` instead of trusting the terminal output.
- Ran the tests.
- Ran the simulation with a fault every 3rd reading to test failed data.

## What I learned
- Printing two decimal places does not make a sensor accurate. It only changes how the number looks.
- A missing value is not the same as zero. Missing or invalid readings are saved as `null` and marked `valid: false` with a reason.
- A hardware error should stop the program, not quietly switch to fake readings. Simulation only runs when I choose `--simulate`, and every reading is labelled with its source.
- Save the reading to the database first, then send it over the network, so an outage doesn't stop logging.
- The database's primary key stops the same sample being saved twice.
- A script printing a reading does not prove it was saved. I checked the database separately for the station ID, count, timestamp, source and valid flag.
- Deleting database rows does not delete CSV exports or backups. They are separate copies.
- A passing normal test is not enough. The invalid, missing and duplicate cases must also behave as expected.
- Accuracy means how close a reading is to a proper reference. Precision means how repeatable the readings are. A sensor can be precise but still not accurate.
- The Pi's own heat can make temperature readings higher than the real room temperature.

## Data collected
- Sampling interval: 5 seconds
- Units: temperature in °C, humidity in %, pressure in hPa
- Source labels: `sense_hat` (real) and `simulated` (fake)
- Failed-data test: ran the simulation with `--fault-every 3`. Every third temperature was saved as `null` with `valid: false` and an error reason, in the separate simulated database.

## Problem I investigated
I got a syntax error and a spelling error in my code. I read the file name and line number Python showed me, fixed the typos, and the program ran. 