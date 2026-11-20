# Privacy notice: station01 weather station

This is a student learning project. It is not a certified weather instrument, a health system or a production service.

## What it does
It measures the temperature, humidity and air pressure at the place where the Raspberry Pi sits, every 5 seconds. It shows a simple state (for example "normal" or "attention") on a small LED display and a web page. The purpose is to learn how sensors, messages, rules and a small forecasting model fit together.

## What it records
- The three measurements.
- A station name (`station01`), which does not name any person or room.
- The time of each reading.
- Technical details: whether the data is real or simulated, a calibration label, and the state and reason shown.

It does not record names, images, sound, locations or accounts. It is not designed to show whether a person is present, and I do not use it for that.

## Where the data goes
- It is saved in a database on the Raspberry Pi.
- If MQTT is switched on, the readings are also sent to a program on my computer, which saves a copy. In some runs I switched MQTT off, so the data stayed on the Pi.
- I copied the database to my computer to train a small forecasting model. The model file holds numbers only, not readings.
- The web page runs on the Pi. I view it on the Pi, or on my computer through an encrypted SSH tunnel.
- Some screenshots and tables are kept in my project notes.

## Protection, and what is missing
- The message route on the lab network has a password, but it is **not encrypted**. Someone on the same network who captures traffic could read the readings.
- The database files on the Pi and on my computer are not encrypted.
- The web page only accepts connections from the Pi itself.

## How long it is kept
The program removes database rows older than seven days while it is running. This does not cover copies on my computer, exports or backups. I keep a copy of the readings used for training until the project is assessed, then I delete it. Deleting a file does not guarantee that it is erased from the SD card.

## Your controls
- You can pause the visual alert for 60 seconds from the web page or the joystick. Pausing does not stop the sensor.
- The station can be stopped at any time. I can clear the stored messages in the broker and delete the databases and exports.

## Limits
- The sensor is not calibrated, and it is warmed by the Pi, so it reads higher than the room.
- The states are my own rules, not official weather or health limits.
- The forecast is an experiment and is not a warning.

## Questions
Contact: C00328683@setu.ie

## Not decided
- A legal basis for any real deployment, and who would be responsible for the data.
- Whether anyone would need to be told or asked before the station was placed in a shared space.
- Encryption of messages and stored files for real use.

I have not claimed legal compliance.