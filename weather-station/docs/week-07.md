# Week 7 Journal

## What I tried
- Created `docs/data-flow.md`: a diagram and a table of every arrow, with the data, purpose, destination, encryption and who can access it.
- Created `docs/lesi-review.md`: seven risks, each with an affected group, a harm, a measure, a limitation and a low/medium/high rating.
- Created `clear_retained.py` on the Pi and checked it parses.
- Ran the retention check: the automated temporary-database test, then `python inspect_data.py --config config_sim.json --purge` with `station.py`, the receiver and Flask stopped.
- Ran `clear_retained.py` with `station.py` stopped and the broker running.
- Created `docs/retention.md`, `docs/privacy-notice.md` and `docs/final-review.md`.
- Stopped Mosquitto and disabled it so it doesn't start at boot.

## What I learned
- Every copy of the data needs its own plan. Clearing the broker's retained messages doesn't remove the Pi database, the PC archive, exports or screenshots.
- A local file is not encrypted just because it is local. The SSH tunnel protects the browser path, not the MQTT traffic. The password exercise changed who can connect, not encryption.
- A station name can add a link to a person. Changing an ID doesn't anonymise a dataset, because timestamps and placement can still point to someone.
- A purge removes rows from a database. It doesn't guarantee erasure from flash storage.
- The retention setting is 7 days. It only works while the station is running, and it checks about once an hour (`station.py` purges when more than 3,600 seconds have passed), so expiry is not instant.
- Each risk should point to something I can show: a field, a setting, a test or a missing control.

## Prediction and test
- **Prediction 1:** a station named after one person's office would make the readings information about that person, because the ID ties every reading to them and the timestamps could suggest when they are in or out.
- **Result:** reasoning check only. The station ID appears in the database, the topic names and the retained messages, so renaming would spread the link through all of them.
- **Prediction 2:** after clearing telemetry and status, a file on the PC could still hold old readings, because the receiver had already saved its own copy.
- **Result:** `clear_retained.py` printed that the broker acknowledged the empty retained values. The PC archive and the Pi database are separate files and were not changed by it. I then subscribed to `weather/station01/#` as `station01` for 5 seconds. Nothing arrived and it ended with "Timed out", so no retained value was left on those topics.
- **Purge result:** "Removed old database rows: 0" and "Saved observations for this station: 191". Nothing had expired yet.

## Evidence

**Broker cleanup** (`clear_retained.py` asked me to type `station01`, then printed that the broker acknowledged the empty retained values):

![clear_retained.py confirmation](images/week07-clear-retained.png)

**Check with a new subscription** (nothing arrived on `weather/station01/#` and it ended with "Timed out"):

![Empty subscription](images/week07-subscription-timeout.png)

The first picture shows only that the broker acknowledged the request. The second is the separate check that no retained value came back. Neither shows that the Pi database, the PC archive or my exports were cleared.

## Problem I investigated
My first check for retained messages failed with "Connection Refused: not authorised". I had expected `mosquitto_sub` to ask for the password like my Python script does, but it doesn't, and my first attempt gave no working password, so the broker rejected it. This is the same message as my anonymous-client test in Week 3, which shows the password is enforced. It also meant the empty-subscription check had not actually happened yet. I read the password without showing it (`read -s`) and passed it with `-P`, and the second attempt connected and received nothing. I didn't count the first failure as evidence of deletion.

## Reflection
- **What I implemented:** a retained-message cleanup script that checks the station ID before changing anything, waits for broker acknowledgement and exits with a message if the broker is down or the delete is not acknowledged. I also wrote the data-flow map, risk review, retention policy, privacy notice and final review.
- **What the tests established:** the broker acknowledged the cleanup and a new subscription then received no retained value. The purge ran without errors on the simulated database, and all 20 unit tests passed, including `test_storage_deduplicates_and_purges`. Anonymous or password-less clients are rejected.
- **What remains uncertain:** whether the data is truly gone from the SD card; whether the PC copies are deleted; whether any other client or log kept a copy of the earlier broker messages; whether the hourly purge removes rows exactly when I expect, because I only tested the purge command by hand.
- **What would have to change before anyone relied on this station:** encrypted MQTT, a separate identity for each device, encrypted storage, a calibrated and better-placed sensor, a longer training period, a decision on purpose and responsibility, and a notice to the people in the space.

## Final inventory
- **Keeping for now:** `docs/`, `docs/images/`, model files, the real `weather.db` copy, `data-flow.md`, `lesi-review.md`, `retention.md`, `privacy-notice.md`, `final-review.md`.
- **Mosquitto:** stopped and disabled. Start it with `sudo systemctl start mosquitto` if needed.
- **Shutdown:** `sudo shutdown now` after everything is stopped.