# Week 6: A calm, understandable interface

Date: 2026-11-20
Station: station01 (Raspberry Pi, Sense HAT)

## Objective

Let someone understand the station at a glance, see why it shows a state, and
temporarily change the physical display without interrupting sensing.

## Files changed or created

- `requirements-web.txt` (Flask range; exact versions saved with `pip freeze`)
- `matrix.py` (new): matrix symbols, joystick pause, display acknowledgement
- `station.py` (edited, old copy in `docs/station-before-week-06.py`)
- `webapp.py` (new): Flask dashboard, view model, CSRF-protected control
- `templates/index.html`, `static/style.css`, `static/dashboard.js` (new)
- `tests/test_web.py` (new)

## Design: five states

| State | Matrix | Dashboard wording | Action still available |
|---|---|---|---|
| No readings / warming up | `?` | "warming up" / "No readings yet" | Wait; check station.py |
| Normal | `O` | "Station state: normal" | Pause visual alerts |
| Attention | `!` | "Station state: attention" plus the rule that triggered it | Pause visual alerts |
| Stale or invalid | `?` | "Reading stale..." / "Invalid measurement..." | Refresh; check station.py |
| Paused visual alert | `=` | "Visual alert pause requested" and acknowledgement `muted` | Resume |

## Two different pauses

- **Pause dashboard updates** only freezes this browser's displayed values and
  says so. It does not touch the station.
- **Pause visual alerts for 60 seconds** writes a request to the database.
  `station.py` applies it to the matrix and then records an acknowledgement.
- Neither stops sensor collection.

## Hardware ownership rule

Only `station.py` talks to the Sense HAT. Flask never reads the sensor or
draws on the matrix; it writes a request to the local database, and
`station.py` applies it. This is why the dashboard only shows "muted" once the
station has acknowledged it.

## Tests and observed results

| Check | What I did | Result |
|---|---|---|
| Keyboard only | Tab, Shift+Tab, Enter; used Pause/Resume dashboard updates | Focus visible, buttons operable, button text and status text changed |
| 200% zoom and 320 px | Browser zoom, then device toolbar at 320 px | Readable, no sideways scrolling, all buttons visible, buttons wrapped |
| Symbols without colour | Read matrix and page text only | `!`, `=` and `?` distinguishable by shape and by the wording on the page (matrix photos below) |
| Real attention state | Real sensor, about 36 C | State attention with reason shown (case 2) |
| Normal state | Simulation | Matrix `O (normal)` in terminal (case 3) |
| Stale data | Ctrl+C on station.py, waited over 15 s | Measurements "Unavailable", "Reading stale", "No forecast from stale/invalid data", display "Unknown: check the station" (case 4) |
| Pause with station stopped | Pressed pause after stopping station.py | Page said "requested"; acknowledgement stayed "Unknown: check the station", so no false acknowledgement (case 5) |
| Pause with station running | Pressed pause on dashboard, then joystick centre | Acknowledgement became `muted`; matrix changed `!` to `=` and back; joystick gave the same result (case 6) |
| Invalid reading | Simulation with `--fault-every 7` | Matrix `? (unknown)` and dashboard "Invalid measurement"; sampling continued afterwards |
| JavaScript disabled | Reloaded with JS off | Manual refresh, server-rendered text and pause/resume forms worked; noscript message shown |
| Stop webapp.py | Stopped Flask with the page open | Page said: "Dashboard connection lost. Readings shown are last known values, not current measurements." |
| Unit tests | `python -m unittest discover -s tests -v` | 20 tests ran, OK, no skips |
| SSH tunnel | `ssh -N -L 5000:127.0.0.1:5000` from the PC | Dashboard opened on the PC at 127.0.0.1:5000 |

### Evidence

**Attention state, real sensor** (source `sense_hat`, reason shown):

![Attention state on the real sensor](images/case02-attention-real.png)

**Normal state, simulation** (terminal shows `SIMULATED MATRIX: O (normal)`, then `? (unknown)` at the next invalid reading):

![Simulation terminal output](images/case03-normal-terminal-sim.png)

**Invalid reading, simulation** (dashboard shows unknown and "Invalid measurement"):

![Invalid measurement in the simulation](images/case08-invalid-dashboard-sim.png)

**Stale data after stopping station.py** (state unknown, stale reason):

![Stale state](images/case04-stale-state.png)

**Stale data: prediction and display acknowledgement** (no forecast, "Unknown: check the station"):

![Stale prediction and display controls](images/case04-stale-prediction-control.png)

**Pause pressed while station.py was stopped** ("requested", acknowledgement unchanged):

![Pause with the station stopped](images/case05-pause-station-stopped.png)

**Pause pressed while station.py was running** (acknowledgement `muted`):

![Pause acknowledged as muted](images/case06-dashboard-muted.png)

**Matrix photos on the real Sense HAT** (the board sits sideways in the photos, so the symbols look turned 90 degrees):

`?` while warming up:

![Matrix showing ?](images/case07-matrix-question.jpg)

`!` for attention:

![Matrix showing !](images/case07-matrix-attention.jpg)

`=` while the visual alert is paused:

![Matrix showing =](images/case07-matrix-muted.jpg)

## A problem I investigated

The SSH tunnel printed "channel 2: open failed: connect failed: Connection
refused" even though my password was accepted. The tunnel forwards to
127.0.0.1:5000 on the Pi, and I had stopped webapp.py, so nothing was
listening. Starting `station.py` and `webapp.py` again fixed it.

## Limitations

- After Ctrl+C on station.py the matrix stays on its last symbol, because
  nothing is running to redraw it. The dashboard says unknown after 15 seconds
  but the LEDs do not.
- The simulated matrix tests state selection only, not real LED visibility or
  the joystick.
- My room is too warm to show `O` on the real sensor; I saw normal only in the
  simulation.
- These checks are not a full accessibility conformance claim.

## Before / after improvement: show the symbol on the matrix

**Problem:** the dashboard only described the matrix symbols in a legend
sentence, so a person had to work out for themselves which symbol the LEDs
were showing.

**Before:** the "Control the physical display" section had the acknowledgement
and the legend, but no line stating the current symbol.

![Before: no symbol line](images/improvement2-before.png)

**Change:** I added a "Symbol on the matrix now" line. In `webapp.py` a
`MATRIX_SYMBOLS` dictionary matches the symbols in `matrix.py`, and
`view_model()` builds the text from the station's acknowledgement. In
`templates/index.html` the new line uses `data-field="matrix"`, so the existing
JavaScript updates it without any change to `dashboard.js`.

**Why it comes from the acknowledgement:** the symbol comes from what
`station.py` applied, not from the web request, so the dashboard never claims
the LEDs changed when they did not.

**After:** the dashboard now shows "Symbol on the matrix now" next to the
acknowledgement.

![After: symbol line added](images/improvement2-after.png)

**Result:** with the station running in attention, the new line reads
`! (attention)`, which matches the acknowledgement and the `!` shown on the
matrix.
