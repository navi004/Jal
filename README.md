# 💧 Project Jal
### AI-Driven Smart Water Level Monitoring and Predictive Tank Refill System

> *Jal* (जल) — Sanskrit and Hindi for *water*.

Project Jal is an intelligent, fully automated water management system that combines IoT sensors, cloud messaging, machine learning, and a live dashboard to proactively manage household water availability. Unlike traditional float-switch systems that react after the tank is already low, Jal **predicts tomorrow's demand tonight** and acts accordingly.

---

## 🧠 The Core Idea

Most water management systems are reactive — the pump turns on when the tank hits a low threshold. Project Jal flips this:

- It learns that your household uses **42.6% more water on Sundays** (laundry, full cleaning)
- At **10 PM on Saturday night**, it automatically tops up the tank
- Sunday morning, there is no shortage — because the system saw it coming

---

## 🏗️ System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  HARDWARE LAYER                                               │
│  Ultrasonic Sensor → ESP32 → Arduino IoT Cloud (MQTT)        │
│                                    ↕ motor_state topic        │
│                              Pump Relay ←                     │
└──────────────────────────────────────────────────────────────┘
                                    ↕
┌──────────────────────────────────────────────────────────────┐
│  DATA LAYER                                                   │
│  Arduino IoT Cloud → Python Subscriber → Firebase Realtime DB │
└──────────────────────────────────────────────────────────────┘
                                    ↕
┌──────────────────────────────────────────────────────────────┐
│  AI/ML LAYER                                                  │
│  PythonAnywhere Cron (10 PM daily)                           │
│  Firebase → Clean → Feature Engineer → Random Forest → Predict│
└──────────────────────────────────────────────────────────────┘
                                    ↕
┌──────────────────────────────────────────────────────────────┐
│  CONTROL LAYER                                                │
│  Forecast → Staged Refill Logic → MQTT → ESP32 → Pump        │
└──────────────────────────────────────────────────────────────┘
                                    ↕
┌──────────────────────────────────────────────────────────────┐
│  DASHBOARD LAYER                                              │
│  Streamlit Cloud → Live level, forecast, motor history        │
└──────────────────────────────────────────────────────────────┘
```

---

## ⚙️ How It Works

### 1. Hardware (ESP32)
The ESP32 microcontroller reads water level from an ultrasonic sensor and converts it to a percentage (0–100%). It acts as both a **publisher** (sends sensor readings to `jal/water_level` MQTT topic every 30 seconds) and a **subscriber** (listens on `jal/motor_state` topic and controls the pump relay accordingly).

### 2. MQTT Broker (Arduino IoT Cloud)
Arduino IoT Cloud acts as the central MQTT broker. All communication between the ESP32, the AI layer, and the data layer flows through it — no component talks to another directly. This decoupling makes the system modular and reliable.

### 3. Data Storage (Firebase Realtime DB)
Every sensor reading is pushed to Firebase as a timestamped JSON node. Firebase replaces Google Sheets for its real-time capabilities, IoT-native design, and scalability. Over time, this accumulates the historical data the ML model learns from.

### 4. AI/ML Forecasting (Python + Random Forest)
A Python script runs automatically every night at 10 PM via PythonAnywhere cron. It:
- Pulls the last 90 days of readings from Firebase
- Aggregates 6000+ raw readings into daily summaries
- Feature engineers `day_of_week`, `is_weekend`, and lag features from timestamps
- Discovers hidden weekly usage patterns (e.g. Sunday is highest, Wednesday lowest)
- Trains a Random Forest model to predict tomorrow's water consumption
- Writes the forecast and motor decision back to Firebase

**Model Performance:**
| Metric | Value |
|--------|-------|
| MAE | 1.39% |
| RMSE | 1.78% |
| R² | 0.723 |

### 5. Staged Motor Control
Instead of a binary ON/OFF, Jal uses intelligent staged refill logic:

```
If predicted end level < 25%  →  fill to 95%  (critical day ahead)
If predicted end level < 40%  →  fill to 75%  (heavy usage day)
If predicted end level < 55%  →  fill to 60%  (moderate top-up)
Else                          →  no action    (tank is fine)
```

This prevents overflow, saves electricity, and avoids unnecessary full fills.

### 6. Dashboard (Streamlit)
A live web dashboard shows current water level, tomorrow's forecast, day-of-week trend insights, motor ON/OFF history, and the 90-day water level timeline.

---

## 📊 Key Findings

Weekly usage trends discovered by the model from historical data:

| Day | Avg Usage | vs Average | Pattern |
|-----|-----------|------------|---------|
| Sunday | 17.44% | +42.6% | Laundry, full household cleaning |
| Saturday | 15.68% | +28.2% | Household chores |
| Monday | 12.41% | +1.5% | Average |
| Thursday | 11.08% | −9.4% | Slightly low |
| Friday | 10.46% | −14.4% | Slightly low |
| Tuesday | 9.17% | −25.0% | Low activity |
| Wednesday | 8.63% | −29.4% | Quietest day |

The two most important predictive features are `day_of_week_num` and `is_weekend` — confirming that **when** matters more than recent history for forecasting water demand.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Microcontroller | ESP32 |
| Sensor | Ultrasonic (HC-SR04) |
| MQTT Broker | Arduino IoT Cloud |
| Database | Firebase Realtime DB |
| ML Model | Random Forest (R + Python) |
| Statistical Analysis | R (tidyverse, lubridate, randomForest, ggplot2) |
| Backend / Scheduler | Python on PythonAnywhere |
| Dashboard | Streamlit (Streamlit Community Cloud) |
| Data Logging (v1) | Google Apps Script → Google Sheets |

---

## 📁 Repository Structure

```
project-jal/
│
├── hardware/
│   └── esp32_main.ino          # ESP32 firmware — sensor read, MQTT pub/sub
│
├── data/
│   └── jal_synthetic_water_data.csv   # 90-day synthetic dataset (training)
│
├── ml/
│   ├── jal_forecasting.R       # Full R pipeline — clean, feature engineer, train, forecast
│   └── forecasting_jalAI.ipynb # Jupyter notebook with outputs and plots
│
├── backend/
│   ├── mqtt_bridge.py          # Python MQTT subscriber + Firebase writer
│   └── motor_controller.py     # Reads forecast, publishes motor_state decision
│
├── dashboard/
│   └── app.py                  # Streamlit dashboard
│
├── plots/
│   ├── jal_plot1_dow_trends.png
│   ├── jal_plot2_actual_vs_predicted.png
│   ├── jal_plot3_water_level_timeline.png
│   └── jal_plot4_feature_importance.png
│
└── README.md
```

---

## 🚀 Setup

### Hardware
1. Connect ultrasonic sensor to ESP32 (Trig → GPIO 5, Echo → GPIO 18)
2. Connect pump relay to ESP32 (GPIO 26)
3. Flash `hardware/esp32_main.ino` via Arduino IDE
4. Configure Arduino IoT Cloud credentials in the sketch

### Backend
```bash
pip install paho-mqtt firebase-admin scikit-learn pandas
```
Add your Firebase service account JSON and Arduino IoT Cloud credentials to environment variables, then run:
```bash
python backend/mqtt_bridge.py
```

### ML Model (R)
```r
# Install dependencies
install.packages(c("tidyverse", "lubridate", "randomForest", "ggplot2", "scales"))

# Run full pipeline
source("ml/jal_forecasting.R")
```

### Dashboard
```bash
pip install streamlit
streamlit run dashboard/app.py
```

## 📄 License

MIT License — free to use, modify, and distribute with attribution
