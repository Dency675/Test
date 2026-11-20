# Data flow

## Diagram

```mermaid
flowchart LR
    S[Sense HAT sensors] --> ST[station.py on the Pi]
    ST --> DB[(Pi SQLite database)]
    ST -->|MQTT, port 1883| B[Pi Mosquitto broker]
    B -->|MQTT| R[PC receiver]
    R --> A[(PC archive)]
    DB -->|manual copy of weather.db| TR[PC training]
    TR --> M[Model JSON files]
    M -->|manual copy| ST
    DB --> F[Flask dashboard on the Pi]
    F -->|127.0.0.1 or SSH tunnel| BR[Browser]
    DB -.-> E[Exported evidence: screenshots, tables, notes]
```

## What each arrow carries

| Arrow | Data | Purpose | Destination | Encrypted? | Who can access it |
|---|---|---|---|---|---|
| Sensor to `station.py` | Temperature, humidity, pressure | Take a reading every 5 seconds | Memory in `station.py` | Not applicable (local hardware) | Only `station.py` touches the Sense HAT |
| `station.py` to SQLite | One full reading: station ID, run ID, timestamp, source, calibration, three measurements, valid flag, state, reason, heat index, baseline, forecast | Keep a local record | `weather.db` on the Pi | **No.** A local file is not encrypted just because it is local | Anyone who can log in to the Pi as my user or as an administrator, or who has the SD card |
| `station.py` to broker | The same reading as a message (telemetry), plus a status message | Send readings to the PC | Mosquitto on the Pi, port 1883 | **No.** Password login only; no TLS | Clients that have the broker password, and anyone on the network who can capture traffic |
| Broker to PC receiver | Telemetry and status | Archive the readings | PC | **No** | Same as above |
| PC receiver to PC archive | Readings | Keep a copy for later checks | PC database file | **No** (unless the PC disk is encrypted, which I have not checked) | Whoever can use my PC account |
| Pi database to PC (manual copy) | `weather.db` | Train the model | PC | Depends on the copy method; the file itself is not encrypted | Me; anyone with access to either computer |
| Training to model files | Model numbers (about 1.5 KB JSON) and a report | Run the forecast on the Pi | `models/*.json` | No | Me; anyone with access to the files. No raw readings are stored in the model file |
| Database to Flask to browser | Latest readings, state, reason, forecast | Show the station state | Browser | On the Pi's own browser the traffic stays on the Pi. From the PC the SSH tunnel is encrypted | Anyone who can use the Pi's browser or has SSH access. Flask is bound to 127.0.0.1 only |
| Exports | Screenshots, tables, notes, terminal output | Evidence for the journal | `docs/` and `docs/images/` | No | Whoever receives the journal |

- The SSH tunnel protects only the browser path. It does not protect the MQTT traffic, which is a separate route.
- The optional password exercise changed who can connect to the broker. It did not add encryption.
- Retained messages are a copy held by the broker itself, for the `telemetry` and `status` topics of `station01`.

## Who can open the files on the Pi

Files in `data/` (the databases, `runtime.csv` and the benchmark files) are readable and writable by my user only (`-rw-------`), because I set `umask 077`. This stops other normal users on the Pi from reading them. It does not stop an administrator, anyone with the SD card, or a copy that is made elsewhere. `station.lock` is the one file with wider permissions, and it is empty.

The broker is at `localhost` on port 1883 and the station logs in as `station01` with a password. That is a login for the station, not a separate identity for each device.

## What is stored in a reading

Station ID, run ID and sample ID, timestamp, sample interval, source (`sense_hat` or `simulated`), calibration ID and offset, raw and usable temperature, humidity, pressure, a valid flag and errors, the MQTT state, the context (state, reason, heat index), the baseline and the forecast.

There is no name, room label, account, location or image in any reading.

## Could this identify someone?

- **Station ID.** `station01` is a neutral label. It does not name a person, desk or room.
- **Timestamps.** A series of readings shows when a heater, a warm device or a person nearby changed the temperature. On its own it does not say who was there.
- **Excluded use.** I do not use this station to track attendance or presence. I did not add a room label, occupancy field or any link to a person.
- **Changing an ID does not anonymise data.** If the station were moved to one person's office, the timestamps and placement would still point to that person, whatever the ID said.

## Prediction: a station named after one person's office

**Prediction:** the readings would become information about that person, because the ID ties every reading to them. Changes in temperature and humidity with the times they happen could suggest when they are in or out, and that is a purpose I never designed or told anyone about.

**Reason:** with `station01` there is nothing in the data that points to a person. A name such as an individual's office adds that link to every reading, to every MQTT topic (`weather/<station_id>/...`) and to every copy of the database.

**Result:** I did not run this as a test. It is a reasoning check against the fields above. The station ID appears in the database, in the topic names and in the retained messages, so renaming would spread the link across all of those places.