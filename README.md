# 🌫️ AQI Health Risk Predictor

> An ML-powered web app that predicts your personal health risk level based on air quality data and provides actionable precautions — built for **SDG 3: Good Health & Well-Being** and **SDG 13: Climate Action**

![SDG 3](https://img.shields.io/badge/SDG-3%20Good%20Health-green)
![SDG 13](https://img.shields.io/badge/SDG-13%20Climate%20Action-teal)
![IBM Watson ML](https://img.shields.io/badge/IBM-Watson%20ML-blue)
![IBM AutoAI](https://img.shields.io/badge/IBM-AutoAI-blue)
![Status](https://img.shields.io/badge/Status-Live-brightgreen)

---

## 🌍 Problem Statement

Air pollution kills over **7 million people every year** worldwide. In India, cities like Delhi, Kanpur, and Lucknow regularly record AQI values in the "Severe" category — yet most people have no idea what that means for *their* health personally.

Generic AQI alerts exist, but no tool converts them into personalised health risk levels based on your city, age group, temperature, and humidity. Vulnerable groups — children, elderly, and those with respiratory conditions — are left without specific guidance.

---

## 💡 Solution

A clean, fast web app that:

- Takes **4 simple inputs**: City, AQI, Temperature, Humidity
- Sends the data to a **live IBM Watson ML model** for classification
- Returns a **personalised health risk level**: Low / Moderate / High / Very High
- Provides **targeted precautions** based on your risk level and age group

---

## 🛠️ How It's Built

### Machine Learning (IBM AutoAI)

- A synthetic dataset of **10,000 rows** was generated using Python (`numpy`, `pandas`) with realistic AQI profiles across **20 Indian cities** with seasonal variations
- The dataset was uploaded to **IBM Watson Studio** and trained using **IBM AutoAI**, which automatically tested multiple ML pipelines
- The best pipeline — **Random Forest / Extra Trees Classifier** — was selected, saved, and deployed as a **live REST API** via IBM Watson Machine Learning

### Frontend / UI (Claude AI)

The entire frontend interface was designed and built by [Claude](https://claude.ai) (Anthropic's AI assistant). This includes:

- A dark sci-fi environmental dashboard UI with animated AQI slider
- Live colour-coded AQI category (Good → Satisfactory → Moderate → Poor → Very Poor → Severe)
- Animated risk meter bar with smooth transitions
- Result card showing risk level, precaution, and model stats
- Fully responsive HTML/CSS/JavaScript — no frameworks, single file

### Personalised Precautions Engine

Precautions are not generic — they are triggered based on the predicted risk level:

- **Low** → Safe for all outdoor activities, stay hydrated
- **Moderate** → Sensitive groups reduce outdoor exertion, consider mask
- **High** → Avoid outdoor activity, wear N95 mask, keep children indoors
- **Very High** → Emergency — stay indoors, seal windows, seek medical help if symptomatic

---

## 💻 Tech Stack

| Layer | Technology |
|---|---|
| Dataset Generation | Python (NumPy, Pandas) |
| ML Training | IBM AutoAI (Watson Studio) |
| ML Deployment | IBM Watson Machine Learning |
| Authentication | IBM IAM Token API |
| Frontend | HTML, CSS, JavaScript (single file) |
| UI Design | Claude AI (Anthropic) |
| Hosting | GitHub Pages |

---

## 🤖 Model Details

| Property | Value |
|---|---|
| Algorithm | Random Forest / Extra Trees Classifier |
| Dataset Size | 10,000 rows |
| Features | AQI, temperature, humidity, city, season, age group, dominant pollutant + derived features |
| Target | `health_risk` (Low / Moderate / High / Very High) |
| Expected Accuracy | ~90% |
| Training Platform | IBM AutoAI (Watson Studio) |

---

## 🚀 How to Run Locally

1. Clone this repository:
```bash
git clone https://github.com/ritvik302005/AQI-Health-Risk-Predictor.git
```

2. Open `index.html` in any browser — no server needed.

---

## 📁 Project Structure

```
AQI-Health-Risk-Predictor/
├── index.html                    # Full UI + IBM Watson ML integration
├── aqi_health_risk_dataset.csv   # 10,000 row training dataset
└── README.md                     # Project documentation
```

---

## 🔗 Live Demo

👉 [https://ritvik302005.github.io/AQI-Health-Risk-Predictor/](https://ritvik302005.github.io/AQI-Health-Risk-Predictor/)

---

## 👤 Author

**Team Boomer** — IBM SkillsBuild Gen AI Bootcamp — 2026

---

## 🙏 Acknowledgements

- **IBM Watson Studio & AutoAI** — for no-code ML training and deployment
- **Claude by Anthropic** — for designing and building the entire frontend UI
- **United Nations SDGs** — for the problem framework (SDG 3 & SDG 13)
- **CPCB / OpenAQ** — for air quality data inspiration
