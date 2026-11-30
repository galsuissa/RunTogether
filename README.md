# 🏃 RunTogether – Real-Time Running Coach & Partner Matching

An Android + Wear OS app that streams live sensor data from a smartwatch, **predicts heart rate and speed with ML models**, gives the runner **pace recommendations every second**, and **matches runners** with partners of a similar fitness level and schedule.

> Final project, B.Sc. in Computer Science, Sapir Academic College (2025)
> **Team:** Gal Suissa, Guy Levi · **Supervisor:** Dr. Ami Hauptman
> **My part (Gal):** the real-time recommendation engine – feature engineering, the Ridge HR/speed models and the rules engine

---

## The Problem

Most runners get no immediate, personalized feedback during a run. Without it, it's hard to notice overexertion or an unstable pace in time to correct it. Running is also easier to keep up with a partner, but finding one with a similar level and schedule is hard. Existing apps mostly do one of these things: Strava tracks performance, while Meetup and TeamUp organize group activities. None combines **real-time analysis** with **personal partner matching**.

## System Architecture

```mermaid
flowchart LR
    W[Wear OS Watch<br/>HR · GPS · Cadence] -->|Wearable Data Layer| A[Android App<br/>Java]
    A -->|HTTP · every second| N[Node.js / Express<br/>Backend]
    N -->|/tick| P[Python FastAPI<br/>ML Engine]
    P -->|predictions + recommendation| N
    N --> A
    N <--> M[(MongoDB)]
```

| Component | Tech | Responsibility |
|-----------|------|----------------|
| **Wear OS app** | Java, foreground service | Collects heart rate and GPS from the watch sensors and streams them to the phone |
| **Android app** | Java, Android SDK, Volley | Live run screen, run history, partner search, invitations, profile |
| **Backend** | Node.js, Express, MongoDB (Mongoose), bcrypt | Users and auth, run history, invitations, matching algorithm, bridge to the ML engine |
| **ML engine** | Python, FastAPI, scikit-learn, pandas, NumPy | Real-time HR/speed prediction and the rules-based recommendation engine |

## How It Works

### 1. Data
The models were trained on **54 recorded runs** sampled **once per second** (heart rate, speed, cadence, altitude change, power, distance). The runs cover both flat and hilly routes and both easy runs and interval training. Training on the data as **time series** gave much better results than treating each sample independently.

<p align="center"><img src="docs/images/run_time_series.png" width="600" alt="Time series of a single run"></p>

### 2. Fitness-Level Clustering (K-Means)
Runners are grouped into fitness levels by average speed, cadence, heart rate and distance. We tried DBSCAN first, but **K-Means** separated the groups much more clearly. **K = 3** was chosen because it gave the highest Silhouette score.

<p align="center"><img src="docs/images/silhouette_k.png" width="420" alt="Silhouette score vs K"></p>

### 3. Real-Time Prediction (Ridge Regression)
There are two separate **Ridge (L2) regression** models: one predicts **heart rate**, the other predicts **speed 5 seconds ahead**. The features are engineered in `add_features()`: lags, rolling 5-second means, 30-second trends, cumulative load, a fatigue index and the run's progress ratio. The **same function runs at training time and at inference time**, so the model sees identical features in both.

| Model | RMSE | R² |
|-------|------|----|
| Heart rate (BPM) | 2.29 BPM | 0.965 |
| Speed @ t+5 (m/s) | 0.196 m/s | 0.794 |

<p align="center">
  <img src="docs/images/hr_pred_vs_actual.png" width="360" alt="HR prediction vs actual">
  <img src="docs/images/speed_pred_vs_actual.png" width="360" alt="Speed prediction vs actual">
</p>

### 4. Rules Engine – Recommendations Every Second *(my part)*
Each second, the engine combines the live measurements with the model predictions and detected patterns. It returns a predicted HR, a predicted speed and a text recommendation such as *"slow down"*, *"pick up the pace"* or *"keep your pace"*. Thresholds adapt to the runner's fitness level.

| Pattern | Measures | Triggers |
|---------|----------|----------|
| % of max HR | Intensity relative to capacity | Above the level-based threshold → slow down (active during warm-up too) |
| HR trend (30 s) | Rapid HR rise | Rise > 10 BPM → reduce pace |
| Fatigue index | Short-term vs. long-term HR load | Above threshold + high HR → slow down |
| Speed variation | Pace stability (std over 30 s) | > 0.5 m/s → stabilize pace |
| Predicted vs. actual | Effort compared with the model | HR well above or below the prediction → slow down or speed up |

During the first 30 seconds (warm-up), simpler rules based on % of max HR are used until there is enough data to compute features.

### 5. Partner Matching
Implemented in [`backend-server/utils/matchUtils.js`](backend-server/utils/matchUtils.js):

1. **Hard filters:** same city, at least one overlapping time slot (morning, noon or evening), and a fitness-level gap of less than 2.
2. **Availability score:** F1 between the two users' time slots (precision = overlap ÷ candidate slots, recall = overlap ÷ user slots).
3. **Level similarity:** 1.0 for the same level, 0.4 for an adjacent level.
4. **Weighted score:** `0.45·F1 + 0.50·levelSim + 0.05·city`. Candidates scoring at least 70% are returned, sorted in descending order.

## Results
The recommendation engine was tested in a **second-by-second simulation** of 5 runs, each 25 to 60 minutes long, from runners at different levels:

- **Beginner who started too fast** (88% of max HR after 20 s): told to slow down during warm-up, then mostly "keep your pace".
- **Intermediate runner whose pace became unstable after 18 minutes:** told to stabilize the pace.
- **Beginner with early fatigue** (fatigue index 1.25, 82% of max HR): told to slow down.

## Repository Structure

```
RunTogether/
├── android-app/
│   ├── App Android/     # Phone app (Java): run screen, history, matching, invitations
│   └── Wear/            # Wear OS app: HR + GPS foreground service
├── backend-server/      # Node.js + Express + MongoDB
│   ├── routes/          # users, history, match, invitations, simulation...
│   ├── models/          # Mongoose schemas
│   └── utils/matchUtils.js
└── ml-engine/           # Python + FastAPI
    ├── utils/           # rt_recommendation_service.py (API), features.py
    ├── regression/      # Training scripts, Ridge models
    └── clustering/      # K-Means fitness-level clustering
```

## How to Run

**1. ML engine (Python)**
```bash
cd ml-engine
pip install -r requirements.txt
python -m uvicorn utils.rt_recommendation_service:app --host 0.0.0.0 --port 8000 --reload
```
API docs: http://localhost:8000/docs

**2. Backend (Node.js)**
```bash
cd backend-server
npm install
npm start          # http://localhost:3000, connects to MongoDB via .env
```

**3. Android app**
Open `android-app/App Android` in Android Studio. The API base URL should be `http://10.0.2.2:3000`, which is how the emulator reaches `localhost`. Then run the app on an emulator or a device.

## Future Work
- Field testing with a group of real runners
- Richer matching: training goals, running style, history of past partnerships
- Advanced run-history analytics and charts
- Lower watch → phone → server latency

## Tech Stack
Java · Android SDK · Wear OS · Node.js · Express · MongoDB · Python · FastAPI · scikit-learn · pandas · NumPy

## Acknowledgments
The training data is based on the [athlete_hr_predict](https://github.com/rikluost/athlete_hr_predict) dataset.
