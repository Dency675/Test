# Legal, ethical and societal review (LESI)

## Rating scale

- **Low:** unlikely, or the harm is small and easy to undo.
- **Medium:** could plausibly happen in a shared space, or the harm needs effort to undo.
- **High:** likely, or the harm is serious or hard to undo.

Ratings are my own judgement for this prototype. A rating is not proof that a risk is solved.

## Summary

| # | Concern | Likelihood | Impact |
|---|---|---|---|
| 1 | Privacy and purpose | Low | Medium |
| 2 | Security | Medium | Medium |
| 3 | Transparency and control | Low | Low |
| 4 | Fairness and placement | High | Low |
| 5 | Reliability and over-trust | Medium | Medium |
| 6 | Accessibility and exclusion | Medium | Medium |
| 7 | Sustainability | Low | Low |

## 1. Privacy and purpose
- **Affected people:** anyone who works or lives in the room where the station sits.
- **Plausible harm:** timestamps and temperature changes could be used to guess when someone is present, which is a purpose I did not set.
- **What I did:** the readings have no name, room label or occupancy field. The station ID is `station01`. I wrote the excluded use (no attendance or presence tracking) in `docs/data-flow.md`. Simulated and real data are labelled by `source`.
- **Limitation:** the timestamps are still stored, and a time series can still be read for patterns. Changing an ID would not anonymise it. Retention, deletion and the privacy notice reduce this but do not remove it.
- **Rating:** likelihood low (nobody is analysing it this way), impact medium (it is about people's presence).

## 2. Security
- **Affected people:** the owner of the station and anyone whose room it is in.
- **Plausible harm:** another reachable client could publish fake readings as the station, or read the data on the network.
- **What I did:** the broker rejects anonymous clients (my test gave "Connection Refused: not authorised") and needs a password. Flask listens on 127.0.0.1 only and its control form uses a CSRF token. Files in `data/` are owner-only (`-rw-------`, from `umask 077`). The remote browser path uses an SSH tunnel.
- **Limitation:** there is no TLS, so MQTT traffic is not encrypted. There is no per-device identity (every client with the password looks alike) and no per-topic access control. The database and the PC archive are not encrypted. I did not test payload limits.
- **Rating:** likelihood medium (shared network, no encryption), impact medium.

## 3. Transparency and control
- **Affected people:** anyone looking at the dashboard or the matrix.
- **Plausible harm:** a state appears without a reason, or the display claims something that has not happened.
- **What I did:** the dashboard gives the rule behind each state (for example, "Enter attention at 28 C or 75% RH; clear at 26 C AND 70% RH"). Stale data after 15 seconds shows "Unavailable" and "Unknown: check the station". The "muted" acknowledgement only appears after `station.py` applies the pause. Pausing while the station was stopped showed "requested" and no false acknowledgement. The new "Symbol on the matrix now" line also comes from the acknowledgement.
- **Limitation:** after Ctrl+C the matrix keeps its last symbol, because nothing is running to redraw it. The pause lasts 60 seconds and is not a permanent off switch.
- **Rating:** likelihood low, impact low.

## 4. Fairness and placement
- **Affected people:** everyone in the space, if the reading is taken as "the room".
- **Plausible harm:** a sensor beside a warm device reports temperatures that don't match what people in the room feel. My readings were about 35 to 37 °C, much warmer than a normal room.
- **What I did:** I recorded that the sensor is probably warmed by the Pi, labelled the sensor as `uncalibrated` and wrote this in the model card. The `attention` state is called a sensor reading and not a room reading.
- **Limitation:** I did not compare against a second thermometer, so I can't say how far off it is. One placement on one table does not represent the whole space.
- **Rating:** likelihood high (it already happens), impact low (it is a learning project).

## 5. Reliability and over-trust
- **Affected people:** anyone who reads the dashboard and treats it as a weather or health warning.
- **Plausible harm:** the forecast or heat index is mistaken for an official warning.
- **What I did:** the heat index is only calculated for 27 to 40 °C and 40 to 85% RH, and otherwise shows null. The forecast runs in shadow mode and does not control the alert. The model abstains when input is outside its training range or when source, station or calibration don't match. A persistence baseline is shown beside it. The dashboard says "The prediction does not control the LED".
- **Limitation:** the real model's guard coverage was 0%, so it gave no usable forecast. The states are my own rules, not official thresholds. The training data is only about 52 minutes from one board.
- **Rating:** likelihood medium, impact medium.

## 6. Accessibility and exclusion
- **Affected people:** people who can't see the matrix or colours, can't use a pointer, or have no reliable connection.
- **Plausible harm:** a person can't tell what state the station is in, or can't pause the alert.
- **What I did:** symbols (`!`, `=`, `?`, `O`) and page wording carry the meaning, not just colour. I tested keyboard only (Tab, Shift+Tab, Enter), 200% zoom and a 320 px wide window, and JavaScript disabled. If Flask stops, the page says the values are last known.
- **Limitation:** the matrix is only visible on the Pi and its photos showed the board sideways. I did not test with a screen reader or with real users. These checks are not a full accessibility conformance claim. The joystick is the only physical control and needs a person at the board.
- **Rating:** likelihood medium, impact medium.

## 7. Sustainability
- **Affected people:** the owner (storage, SD card wear, power) and anyone sharing the device.
- **Plausible harm:** sampling and storing readings for a long time with no useful purpose.
- **What I did:** a seven-day retention setting removes old rows about once an hour while the station runs, and old log files are removed too. The benchmark showed the model arithmetic costs about 0.006 ms and a whole sample about 22 to 36 ms, against a 5-second interval. The station can be stopped and the Pi shut down safely.
- **Limitation:** I did not measure power or energy. CPU time is not watts. The retention setting does not cover exports, model case files or backups.
- **Rating:** likelihood low, impact low.

## Remaining open items

- No encryption on MQTT, no per-device identity, no per-topic access control.
- No independent temperature comparison.
- No real deployment decisions made (who is responsible, who is told, how long data is kept for real users).