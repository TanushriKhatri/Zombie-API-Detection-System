# 🧟‍♂️ Zombie API Detection System (AETHER Sentinel)

An AI-powered end-to-end cybersecurity solution that processes 2M+ network records, leverages behavioral feature engineering and machine learning (Isolation Forest & Random Forest) to detect Zombie APIs, classify attacks, generate explainable threat intelligence, and secure dashboard access through face authentication.
---

## 🚀 Project Overview

Zombie APIs are hidden or compromised endpoints that show abnormal traffic patterns and can be exploited for attacks like DDoS, scanning, and bot activity.

This project focuses on:

- 📊 Understanding network data
- ⚙️ Engineering meaningful features
- 📈 Visualizing behavior patterns
- 🤖 Applying ML for detection
- 🔐 Securing access using face authentication

---

## 🧠 Key Highlights

- ⭐ Strong focus on Feature Engineering
- 📊 Extensive Data Visualization & Insights
- 🤖 Hybrid ML Approach (Anomaly Detection + Classification)
- 📈 Explainable Outputs (Risk Score + Behavior Tags)
- 🔐 Secure Dashboard using Face Authentication

---

## 📁 Project Structure

```text
Python_Zombie_Api/
│
├── auth/                          # Face authentication (FaceNet, OpenCV)
├── ZombieApi/
│   ├── artifacts/                 # Saved models, scaler, encoders
│   ├── dashboard/                 # FastAPI backend + frontend UI
│   ├── data/                      # Processed datasets (train/test)
│   ├── data_prep/                 # Data cleaning scripts
│   ├── feature_engineering/       # Feature engineering pipeline
│   │   └── feature_engineering_ml.py
│   ├── models/                    # ML training & prediction
│
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Core Components

### 🔹 1. Data Handling

- Cleaned large dataset (~2M+ rows)
- Removed NaN and infinite values
- Selected numerical features
- Used sampling for performance optimization

---

### 🔹 2. Feature Engineering (Core Strength ⭐)

Converted raw network traffic into behavior-based features.

#### 📡 Traffic Features

- `packets_per_second` → Traffic speed
- `bytes_per_packet` → Average packet size

#### ⚖️ Behavioral Features

- `packet_ratio` → Imbalance detection
- `forward_dominance` → One-sided traffic identification

#### 🚨 Attack Indicators

- `flag_ratio` → SYN flood detection
- `reset_rate` → Abnormal connection resets

#### ⏱️ Timing Features

- `time_between_requests`
- `iat_variability`

#### 🔁 Pattern Features

- `burstiness` → Sudden traffic spikes
- `traffic_imbalance`
- `repeat_call_ratio` → Bot-like behavior detection

#### 🌐 Network Behavior Features

- `endpoint_diversity` → Port scanning detection

---

### 🔹 3. Data Preprocessing

- Log transformation for skewed features
- StandardScaler for normalization
- Correlation-based feature removal
- Random Forest-based feature importance analysis

---

### 🔹 4. Data Visualization 📊

Used multiple visualizations to understand traffic behavior:

- Scatter Plots → Behavior separation
- Box Plots → Distribution comparison
- KDE Plots → Timing pattern analysis
- Histograms → Feature spread
- Heatmaps → Correlation analysis

**Benefits:**

- Understand attack vs normal traffic
- Discover hidden patterns
- Improve feature selection

---

### 🔹 5. Machine Learning 🤖

#### Isolation Forest

- Detects anomalous traffic patterns
- Identifies previously unseen attacks

#### Random Forest

- Classifies attack categories
- Provides prediction confidence

#### Insight Layer

Generates:

- `risk_score`
- `risk_level` (High / Medium / Low)
- `behavior_tag`

---

### 🔹 6. Face Authentication 🔐

Secures access to the system using:

- OpenCV → Image capture
- MTCNN → Face detection
- FaceNet → Face embeddings
- Cosine Similarity → User verification

✅ Only authorized users can access the dashboard.

---

### 🔹 7. Backend (FastAPI)

Available APIs:

| Endpoint | Description |
|-----------|-------------|
| `/face-login` | User authentication |
| `/upload-data` | Execute detection pipeline |
| `/results` | Retrieve detection insights |

---

### 🔹 8. Frontend

Dashboard Features:

- Secure face-based login
- Visual analytics dashboard
- Dynamic detection results
- Risk analysis display

---

## 🔁 System Workflow

```text
Face Login
     ↓
Upload Data
     ↓
Feature Engineering
     ↓
Visualization
     ↓
Machine Learning
     ↓
Risk Analysis & Insights
```

---

## ⚙️ Installation

```bash
git clone https://github.com/<your-username>/ZombieApi.git

cd Python_Zombie_Api

python -m venv venv

# Windows
venv\Scripts\activate

pip install -r requirements.txt
```

---

## ▶️ Run the Project

### Train Models

```bash
python ZombieApi/models/train.py
```

### Start FastAPI Server

```bash
cd ZombieApi/dashboard

uvicorn main:app --reload
```

### Open in Browser

```text
http://127.0.0.1:8000
```

---

## 📊 Output

The system provides:

- Anomaly Detection Results
- Attack Classification
- Risk Score
- Risk Level
- Behavioral Insights
- Explainable Security Alerts

---

## 🔮 Future Scope

- Real-time traffic monitoring
- Graph-based anomaly detection
- Cloud deployment
- SIEM & security tool integration
- Advanced threat intelligence support

---

## 📌 Conclusion

AETHER Sentinel focuses on understanding network behavior rather than relying solely on prediction.

By transforming raw network traffic into actionable, explainable, and security-focused insights, the system improves intrusion detection while maintaining transparency and interpretability for security analysts.

---
