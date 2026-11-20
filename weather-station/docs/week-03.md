# Week 3 Journal

## What I tried
- Installed Mosquitto on the Pi and set it up as the broker (port 1883). Tested it locally: a subscriber on one terminal received "hello from my Pi" on `weather/station01/check`, and the Mosquitto log showed no errors.
- Recorded the dependency range (`paho-mqtt>=2.1,<3`), installed it and saved the exact versions with `pip freeze` to `docs/python-packages-week-03.txt`.
- Wrote `mqtt_link.py` and extended `station.py` so the Pi publishes each reading.
- Set up the PC project (`weather-station-pc`), copied `common.py`, `storage.py`, `mqtt_link.py` and `inspect_data.py` over from the Pi with `scp`, and created `config_pc.json` and `central_receiver.py`.
- Received live readings on the PC. The receiver printed "recent saved valid: True" for each one, and `inspect_data.py` on the PC showed 132 saved observations with source `sense_hat`.
- Tested three failures: PC receiver stopped, broker stopped, and Pi Wi-Fi turned off.
- Added a dedicated MQTT password (stretch) and tested correct and wrong passwords on each side.
- Ran `replay_history.py` on the Pi to resend saved readings and checked the PC.

## Route of a reading
Sense HAT → `station.py` on the Pi (publisher, saves locally first) → Mosquitto on the Pi (broker) → `central_receiver.py` on the PC (subscriber, saves to its own database).

## What I learned
- The Pi runs both the publisher and the broker. The PC only runs the subscriber.
- `localhost` means the computer running the program, so the PC has to use the Pi's IP address.
- If the PC is off, the Pi keeps sensing and saving locally. The PC does not automatically get the missed readings when it restarts.
- `publish()` succeeding only means the message was queued. A broker acknowledgement is not the same as the PC saving it, so I checked the PC's output and count.
- The Pi can say "MQTT connected" during a Wi-Fi outage because its broker is on the same computer. Only the PC side shows that it isn't receiving.
- A retained message gives a new subscriber only the latest value, not the missed history.
- Replays go on a separate history topic so old readings don't look like the latest one. The PC labels them "stale/history" and live ones "recent".
- Duplicates are ignored using the station/sample key, so replaying twice does not double the count.
- A message claiming to be `station02` on `station01`'s topic is rejected. This check isn't real authentication, because someone could fake both.
- A password stops unauthorised clients, but on port 1883 the password and data are still sent unencrypted.
- The "online" and "offline" status messages (the broker's last will) show when the Pi's station program has started or stopped.

## Failure tests
| Test | What I saw | Explanation |
|---|---|---|
| Stop only the PC receiver | Pi kept collecting | The Pi saves locally and doesn't depend on the PC. |
| Stop Mosquitto on the Pi | Pi printed "MQTT unreachable; local collection continues". PC printed "Cannot reach broker; check the Pi address, broker and network." | Without the broker nothing reaches the PC, but sensing and local saving carry on. |
| Turn off the Pi's Wi-Fi | Pi kept collecting. When Wi-Fi came back, the PC showed "Connected. Waiting for stations...", then "broker status: online" and data resumed. | The Pi-to-broker path is local. Only the broker-to-PC path was broken, and readings from the gap never reached the PC. |

## Password tests
- Correct password on both Pi and PC: communication works.
- Wrong password on the Pi, correct on the PC: the Pi kept collecting locally but printed "MQTT authentication/connection rejected: Not authorized". The PC showed the broker status as offline and waited for the Pi.
- Correct password on the Pi, wrong on the PC: the Pi stayed connected, but the PC printed "Connection rejected: Not authorized".
- Wrong password on both: the PC showed the broker status as offline and waited, while the Pi kept collecting locally and printed the authentication-rejected message.
- Anonymous client rejected: yes. Running `mosquitto_pub` on the Pi with no username or password gave "Connection Refused: not authorised".
- Limits: still unencrypted (no TLS), one shared username, no per-device identity and no per-topic permissions.

## Replay result
- The Pi reported 200 records acknowledged by the broker, on both runs.
- **First replay (PC receiver running):** the PC output was a mix of "stale/history saved" for readings it had missed (for example during the receiver stop and Wi-Fi outage) and "duplicate ignored" for readings it already had. So the replay recovered the gaps.
- **Second replay:** every line said "duplicate ignored", so nothing new was saved and the count did not double.
- PC count before replay: 132. After replay: 212. The Pi's own database has 200 observations, so the PC holds 12 more than the Pi. The replay can't explain that, because it only sends what the Pi has stored.
- The broker acknowledgement alone does not prove the PC stored everything. The PC's "saved" and "duplicate ignored" lines and its count do.

## Security
- MQTT was first anonymous for testing, then password-protected. It stayed **unencrypted**.
- Only environmental readings were sent, with no names, credentials or occupancy information.

## Problems I investigated
- The `scp` copy failed at first because the project folder on the Pi has an odd character in its name (`¬`) that the workbook doesn't include. I added it to the path and the copy worked.