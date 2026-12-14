# TRACK PULSE
### Dynamic Train Arrival Prediction & Delay Recovery System

<p align="center">
  Smart Automation · Team Tech Sprints · Team ID 141310
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-TRACK%20PULSE-222222?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FORECAST-LIVE%20ETA-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/COVERAGE-~4%2C700%20TRAINS-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/UPDATE-EVERY%205%20MINUTES-purple?style=for-the-badge" />
</p>

---

## 01 — PROJECT OVERVIEW

**Late now doesn't mean late there.**

Track Pulse predicts the expected arrival time of every station ahead of a running train, using historical running patterns, live train positions, weather conditions and railway congestion.

Unlike conventional running-status displays that simply add the current delay to the timetable, Track Pulse learns where each train typically gains or loses time along its journey.

It provides passengers, station displays and railway control offices with:

- Predicted arrival times for every upcoming station.
- Earliest, expected and latest arrival estimates.
- Delay recovery and delay propagation analysis.
- Weather and congestion-based predictions.
- Reasons behind changes in predicted arrival times.
- Platform conflict and possible unscheduled halt detection.

> **The key difference:** Traditional systems show how late a train is now. Track Pulse predicts how that delay will change along the remaining journey, how confident the prediction is, and why.

---

## 02 — WHAT TRACK PULSE DELIVERS

| Problem Statement Requirement | Track Pulse Implementation |
|:---|:---|
| Real-time ETA at every station | ETA for every station ahead of each live train, updated every 5 minutes |
| Historical delay patterns | Learns sectional running times from up to 5 years of runs |
| Weather and congestion | Open-Meteo rain and fog-proxy temperature; reports of other trains on the next 200 km |
| Prediction confidence | P10 / P50 / P90 arrival ranges |
| Delay recovery | Identifies where each train gains back time |
| Cascading delays | Identifies trains ahead and behind that may affect operations |
| Operating regimes | Normal, delayed and disrupted |
| Explainable predictions | Two inputs that moved each prediction most, in minutes |
| Unscheduled halts | Detects trains that may be held before reaching the next station |
| Platform conflicts | Identifies two trains due at one platform within 5 minutes |
| New and special trains | Supports any train number, with history fetched on first open |
| Scalability | Approximately 4,700 searchable trains |
| Continuous learning | Live ETA scoring, nightly retraining and champion/challenger model selection |
| API integration | JSON APIs for applications, station displays and control offices |

---

## 03 — PERFORMANCE & RESULTS

### Model Accuracy

Evaluated on **3,832 unseen runs across 90 days, from 4 August 2026**.

| Prediction Method | Average Error | Within 5 Minutes |
|:---|---:|---:|
| **Track Pulse** | **19.1 min** | **34%** |
| Delay Carried Forward | 33.8 min | — |
| Printed Timetable | 60.9 min | — |
| **Track Pulse (Next 30 Minutes)** | **3.3 min** | **86%** |

### Live Performance Comparison

First-day comparison using the same 415 arrivals:

| Prediction Method | Average Error |
|:---|---:|
| **Track Pulse** | **9.7 min** |
| RailRadar's Own Forecast | 10.5 min |
| Delay Carried Forward | 13.8 min |

Across all 923 live arrivals checked that day:

- Track Pulse: **11.4 minutes** average error.
- Delay carried forward: **16.7 minutes** average error.

### Delay Recovery Detection

Out of 24,001 instances where trains recovered 5 or more minutes between two stations, Track Pulse successfully predicted **81%**.

**Examples:**

| Train | Section | Actual Recovery | Predicted Recovery |
|:---|:---|---:|---:|
| Paschim Express (12925) | Kurukshetra – Ambala Cantt | 47 min | 49 min |
| Netaji Express (12312) | Mirzapur – Pt. Deen Dayal Upadhyaya Jn | 60 min | 61 min |

Carrying the current delay forward predicts no recovery.

### Long-Distance Train Behaviour

Long-distance trains are particularly challenging.

For example, Howrah Mail (12809) typically loses approximately 4 hours between Jalgaon and Kharagpur.

When the train is 5 hours 38 minutes late at Bhusaval, Track Pulse predicts approximately 10 hours of delay at Kharagpur, consistent with historical runs.

---

## 04 — PLATFORM FEATURES

| Module | Capabilities |
|:---|:---|
| **Home** | Search any train, running-train cards, mini journey tracks, accuracy, recovery and live comparisons |
| **Train** | Journey timeline, Expected / Earliest / Latest arrivals, recovery and delay sections, prediction reasons, what-if analysis and cascading delays |
| **Control** | Status counts, possible halts, platform clashes, delayed trains and trains affected by cascading delays |
| **Stations** | Station arrival board with platform, expected arrival and confidence range |
| **Map** | Operational railway lines across India, including single and double tracks, with live trains coloured by status |
| **How It Works** | Data sources, model inputs, experiments, accuracy, recovery, confidence ranges, limitations and APIs |

**Interface details:**

- Light theme.
- Mobile-friendly interface.
- Delay displayed in hours and minutes (e.g. `+5 h 38 min`).
- Correct day and date for arrivals after midnight.

A 3-minute walkthrough for judges is available in [DEMO.md](DEMO.md).

**Public link:** https://sih-26028.vercel.app

The public website serves a snapshot of the application. Running `python snapshot.py` rebuilds `public/`, and committing it updates the public link.

The live version, including the 5-minute feed and what-if form, runs on our server.

---

## 05 — SYSTEM WORKFLOW

Track Pulse combines historical railway data, live train positions, weather information and machine-learning predictions to estimate arrival times.

```mermaid
flowchart TD
    A["Historical Train Data"]
    B["Live Train Positions"]
    C["Weather & Congestion"]

    A --> D["Data Processing & Historical Analysis"]
    B --> E["Live Feed · Every 5 Minutes"]
    C --> F["Weather Integration"]

    D --> G["ETA Prediction Model"]
    E --> G
    F --> G

    G --> H["P10 / P50 / P90 Predictions"]
    H --> I["Home · Train · Stations"]
    H --> J["Control Office"]
    H --> K["JSON API"]

    L["Nightly Model Retraining"]
    I --> M["Live Arrival Scoring"]
    M --> L
    L --> G
```

### Processing Pipeline

**1. Historical Data Processing**

`etl/clean.py` converts stop-level run history into a unified `runs` table containing one row per train, run and station, with scheduled and actual times. Delay is calculated from timestamps, allowing early trains to have negative delay values.

**2. Live Position Collection**

`live/feed.py` collects train information from both live sources, keeps the fresher report per station, records observed stops, updates positions, logs RailRadar forecasts and expected platforms, and writes a heartbeat.

If the heartbeat stops for 15 minutes, the website indicates that live updates are paused and displays the last-known positions.

**3. ETA Prediction**

`model/eta.py` uses the train's current position and delay to calculate predictions for every upcoming station. P10 and P90 are derived from measured model errors.

**4. Continuous Learning**

Every live ETA is logged and scored when the train arrives. Models are retrained nightly, and a new model replaces the existing one only when it performs at least as accurately.

---

## 06 — MACHINE LEARNING MODEL

### Model Inputs

Track Pulse uses multiple factors to estimate future train delays:

- Current train delay and position.
- Remaining distance and journey time.
- Time of day, day and season.
- Similar historical train runs.
- Running performance on the same stretch over the last 14 days.
- Congestion on the railway line ahead.
- Weather conditions along the remaining route.

### Prediction Model

Track Pulse uses its own machine-learning model.

Several model types were evaluated against two baselines:

1. Delay carried forward.
2. Similar historical runs.

The most accurate model on a validation window is selected and evaluated on a later test window.

**Important:** The data split is always chronological, based on dates, never random. Model details are kept within the team.

### Prediction Confidence — P10 / P50 / P90

Each station receives three arrival estimates:

| Metric | Meaning |
|:---|:---|
| **P10** | Earliest likely arrival |
| **P50** | Expected arrival |
| **P90** | Latest likely arrival |

P10 and P90 are calculated using the model's actual errors on unseen runs, separately for each train and prediction horizon.

Prediction horizons:

- Next hour.
- 1–3 hours.
- 3–8 hours.
- 8–24 hours.
- More than a day.

The confidence range is calibrated so that approximately 8 out of 10 arrivals fall inside it.

### Explainable Predictions

Track Pulse identifies the contribution of each input and presents the two most influential reasons in plain language.

Example:

`Last 14 days on this stretch: +10 min`

### Cold Start Handling

For trains with fewer than 10 historical runs:

- The latest timetable is used.
- The model uses patterns from other trains on comparable stretches.
- Train-specific learning improves as its own running history grows.

---

## 07 — API DOCUMENTATION

All API responses use JSON, with timestamps in ISO 8601 format and IST.

### Available Endpoints

| Endpoint | Purpose | Used By |
|:---|:---|:---|
| `GET /api/trains` | Followed trains and their stations | Applications |
| `GET /api/trains/16021/eta?at=KPD&delay=30` | What-if ETAs for upcoming stations | Apps, controllers |
| `GET /api/trains/16021/live` | ETAs from the latest reported position | Applications |
| `POST /api/trains/16021/position` | Record a train position | Live feed |
| `GET /api/trains/16021/sections` | Timetable, usual and slow-day running times | Planners |
| `GET /api/stations/NDLS/arrivals` | Station arrival board with platform and P10/P50/P90 | Station displays |
| `GET /api/control` | Running trains, delays, trends, status and possible halts | Control office |
| `GET /api/platforms/clashes` | Platform conflicts within 5 minutes | Control office |
| `GET /api/accuracy` | Test accuracy and recovery results | Anyone |
| `GET /api/accuracy/live` | Live prediction scores | Anyone |

### Example Position Request

```json
{
  "station": "KPD",
  "delay": 30,
  "date": "2026-12-14",
  "reported_at": "2026-12-14T17:00:00+05:30"
}
```

### Station Prediction Fields

Each upcoming station includes:

| Field | Description |
|:---|:---|
| `scheduled` | Scheduled arrival |
| `eta` | Predicted arrival |
| `p10` | Earliest likely arrival |
| `p50` | Expected arrival |
| `p90` | Latest likely arrival |
| `delay_min` | Predicted delay in minutes |
| `change_min` | Delay change; negative means time recovered |
| `method` | Prediction method |
| `similar_runs` | Similar historical runs |
| `why` | Reasons behind the prediction |

---

## 08 — TECHNOLOGY & PROJECT STRUCTURE

### Project Layout

| Path | Responsibility |
|:---|:---|
| `app.py` | Website routes: home, train, control, stations, map, how it works |
| `api.py` | JSON API, live positions, control rows, platform clashes, station boards |
| `model/eta.py` | Inputs, similar runs, prediction, P10/P90 bands and reasons |
| `model/train.py` | Model training, best-model selection and champion/challenger |
| `model/backtest.py` | Accuracy, recovery detection and P10/P90 calibration |
| `model/score.py` | Live scoring and head-to-head comparison with RailRadar |
| `live/feed.py` | Live feed, backfill, new trains and nightly relearning |
| `live/weather.py` | Weather history and forecasts per 50 km square |
| `etl/` | Historical running-data cleaning |
| `templates/`, `static/` | Website pages, styles and network map data |
| `data/*.json` | Train and station names, accuracy and model reports |
| `network_map/`, `cross checked/`, `Railway Network Official.pdf` | Reference data from the first prototype |

---

## 09 — RUN LOCALLY

### Prerequisites

- Python.
- Required project dependencies.
- Historical railway data in `data/raw/`.

### Installation & Execution

**1. Install dependencies**

```bash
pip install -r requirements.txt
```

**2. Clean historical data**

```bash
python etl/clean.py
```

**3. Backfill historical runs**

```bash
python live/feed.py backfill 2025-03-01 2026-10-31
```

**4. Fetch weather data**

```bash
python live/weather.py
```

**5. Train and evaluate the model**

```bash
python model/train.py && python model/backtest.py
```

**6. Start the application**

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

**7. Start live updates**

Open a second terminal:

```bash
python live/feed.py live
```

**8. Run API checks**

```bash
python tests/check_api.py
```

### Access from a Mobile Device

Run the application using:

```bash
python -m flask --app app run --host 0.0.0.0
```

Open the laptop's IP address on port `5000` from your phone. A laptop hotspot works where campus Wi-Fi blocks devices from communicating with each other.

**Note:** The run database (over 100 MB) and trained model are built locally and are not stored in the repository.

---

## 10 — DATA SOURCES

| Source | Usage |
|:---|:---|
| Kaggle – Indian Railways: Stop-Level Delay History | Historical train running data |
| whereismytrain.in public cache | Live train positions |
| RailRadar | Live train positions and forecasts |
| datameet/railways | Train and station names |
| India Railway Network Open Data | Track geometry |
| Open-Meteo | Historical weather and forecasts |

**Data references:**

- Historical runs: Kaggle dataset (GPL-3.0), together with runs collected from live sources since March 2025.
- Train and station names: [datameet/railways](https://github.com/datameet/railways).
- Weather: [Open-Meteo](https://open-meteo.com/).

**Data limitation:** None of these are official Indian Railways data.

For production deployment, the same API can receive inputs from NTES, RTIS and COA without changing the prediction model.

---

## 11 — LIMITATIONS & FUTURE SCOPE

### Current Limitations

- Train positions come from station reports rather than GPS. With RTIS, the same API could receive positions every few seconds.
- Congestion and cascading-delay detection currently cover only trains followed by Track Pulse.
- Some routes end one or two stations early because predictions require historical station records.

### Planned Improvements

The following are planned for deployment and are not yet part of the prototype:

- Graph Neural Network for delay propagation.
- Kafka for real-time data streaming.
- TimescaleDB / PostGIS for scalable data storage.
- Redis caching.
- MLflow model registry.
- Zone-wise model rollout.

---

## 12 — PROJECT HISTORY

The first prototype was built using FastAPI and included:

- Railway network map.
- Station weather.
- Train schedules.
- September 2026 prototype features.

From **25 October 2026**, Track Pulse replaced the earlier prototype with a Flask application built around the ETA prediction model.

The current version continues to reuse the railway track data from the first prototype.

---

<p align="center">

  **TRACK PULSE**

  <br/>

  *Predicting Beyond the Current Delay.*

  <br/><br/>

  <br/>

  Team Tech Sprints · Team ID 141310 · SIH26028

</p>
