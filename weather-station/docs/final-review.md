# Final review

## What I built
A Raspberry Pi weather station with a Sense HAT that:
- reads temperature, humidity and pressure every 5 seconds
- stores each reading in a local SQLite database
- adds a context state with a reason (using a five-reading window and hysteresis)
- sends readings over MQTT to my PC
- makes a 60-second forecast with a small Ridge model beside a persistence baseline
- shows the result on the LED matrix and on a Flask dashboard

This follows the lectures *Sensor Technologies*, *Middleware*, *Context-Aware Systems*, *Intelligence at the Edge*, *Ambient Intelligence* and *User Interface Design for Ubiquitous Computing*.

## What I tested and learned
- Real and simulated data are labelled and kept apart, and the unit tests (20 in the last run) checked the rules, the model checks and the dashboard.
- An invalid reading clears the window and the state goes to unknown. It takes five new valid readings to recover.
- The model was slightly better than the baseline on error (0.060 against 0.074 °C), but its guard accepted none of the 94 test cases, because pressure had risen above the training range. Coverage matters more than a small error.
- The dashboard says what it knows. After stopping `station.py`, it showed "stale" and "Unknown: check the station". A pause pressed with the station stopped showed "requested", not "muted".
- The broker rejected an anonymous client ("not authorised"), but the route is still unencrypted.
- Clearing retained messages removes only the broker's copy. The database, the PC archive and exports need separate action, and a purge does not prove erasure from flash storage.
- In the lecture *Legal, Ethical, and Societal Implications of AI at the Edge*, data protection depends on purpose, retention and access. This is why my notes list each copy of the data. I used the Data Protection Commission pages on principles of data protection, lawful bases and retention periods.

## Important limitations
- MQTT has no encryption, no per-device identity and no per-topic access control. The databases and the PC archive are not encrypted.
- The sensor is uncalibrated and warmed by the Pi (about 36 °C), with no second thermometer to compare.
- The model has 0% guard coverage on the test period, and was trained on only about 52 minutes of data from one board.
- The states and the heat index are my own rules, not weather or health limits.
- My accessibility checks are limited: no screen reader and no real users.
- Power and energy were not measured.

## Conditions before deployment
Before anyone relied on this station I would require:
- a decision on who is responsible, the purpose and the lawful basis, and a notice to the people in the space
- encrypted MQTT (TLS), a separate identity for each device, and topic-level access control
- encrypted storage and a retention rule that covers copies, exports and backups
- sensor placement away from warm parts and a comparison with a calibrated thermometer
- a longer, more varied data collection and a retrain, with coverage reported
- testing with real users, including a screen reader
- a clear statement that the station is not a weather warning or health service

## One benefit, one trade-off, one unsolved concern
- **Benefit:** the dashboard gives the reason for every state, so a person can see why "attention" appeared and what would clear it.
- **Trade-off:** the guard stops the model giving a made-up forecast outside its training range. This is more honest, but with my data it meant no usable forecast at all.
- **Not solved:** unencrypted MQTT traffic. The password only controls who can connect, and anyone able to capture traffic on the network can read the readings.