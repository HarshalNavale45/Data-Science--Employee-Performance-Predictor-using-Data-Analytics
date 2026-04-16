# 🎯 Employee Performance Predictor (EmpIQ)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Scikit_Learn-orange?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Streamlit](https://img.shields.io/badge/UI-Streamlit_1.30+-red?style=for-the-badge&logo=streamlit&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Domain-HR_Analytics-brightgreen?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portfolio_Ready-purple?style=for-the-badge)

**EmpIQ** is a premium, AI‑powered HR intelligence system built to predict employee performance, visualise workforce health, and automatically generate actionable 30‑60‑90‑day improvement plans. 

</div>

---

## 📌 Table of Contents

- [Why This Project Stands Out](#-why-this-project-stands-out)
- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Tech Stack & Architecture](#-tech-stack--architecture)
- [Quick Installation & Setup](#-quick-installation--setup)
- [How to Run It](#-how-to-run-it)
- [Model Performance Metrics](#-model-performance-metrics)
- [Repository Structure](#-repository-structure)
- [Contact Details](#-contact-details)

---

## 🌟 Why This Project Stands Out

**For Recruiters & Engineering Managers:**
This repository demonstrates a **complete, end-to-end data science lifecycle** that goes beyond just a Jupyter Notebook. 
- **Business Impact:** Solves a tangible HR problem—retaining top talent and identifying at-risk employees by predicting performance bands.
- **Production-Ready Code:** Clean, modular structure using Object-Oriented principles, complete with configuration files and dependency management.
- **Exceptional UI/UX:** Not just raw data; includes a stunning, dark-mode "Cyber-Pro" glassmorphism dashboard built with Streamlit, Plotly, and Lottie animations.
- **Explainable AI:** Model outputs are seamlessly integrated with actionable business insights (e.g., automated Performance Improvement Plans).

---

## 📖 Project Overview

Companies are increasingly relying on data-driven insights to manage talent and reduce attrition. **EmpIQ** simulates a realistic corporate environment by generating 1,500 synthetic employee records and leveraging a **Class-Balanced Random Forest Model** to categorize employees into three distinct performance bands (**High**, **Medium**, **Low**).

The system then visualizes this data in a sleek, interactive dashboard, allowing HR professionals to run real-time predictions and analyze workforce trajectories.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **🧬 Synthetic Data Engine** | Generates highly realistic personnel data, capturing features like attendance, project completion, engagement level, and historical ratings over 3 cycles. |
| **🧠 Predictive Modeling** | Employs an optimized Random Forest classifier achieving **~84% balanced accuracy**. Includes automated feature scaling and encoding. |
| **🖥️ Premium Dashboard** | A highly polished user interface featuring a neon dark theme, KPI tracking, and interactive heatmaps. |
| **📈 Individual Forecasting** | Input employee metrics to instantly receive performance band predictions, confidence probabilities, and a 3-cycle historical trajectory. |
| **⚠️ Intervention Center** | Generates dynamic root-cause analysis (e.g., Burnout, Skill Gap) and constructs personalized 30-60-90 day HR improvement plans for struggling employees. |

---

## ⚙️ Tech Stack & Architecture

- **Data Processing & Engineering:** Python, Pandas, NumPy
- **Machine Learning:** Scikit-Learn
- **Model Persistence:** Joblib
- **Frontend / Dashboarding:** Streamlit, Streamlit-Lottie, Streamlit-Extras
- **Data Visualization:** Plotly (Express & Graph Objects)
- **Styling:** Custom Vanilla CSS (Injected via Streamlit)

---

## 🚀 Quick Installation & Setup

All prerequisites are neatly packaged. To get started locally:

```bash
# 1. Clone the repository
git clone https://github.com/HarshalNavale45/employee-performance-predictor.git
cd employee-performance-predictor

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate   # For Windows
# source venv/bin/activate  # For macOS/Linux

# 3. Install the required dependencies
pip install -r requirements.txt
```

---

## 🏃‍♂️ How to Run It

EmpIQ is fully modularized. Execute the pipeline using the following steps:

1. **Generate the Training Data:**
   ```bash
   python src/generator.py
   ```
   *(This creates `employee_performance.csv` in the `data/` directory).*

2. **Train the ML Model:**
   ```bash
   python src/train_model.py
   ```
   *(This persists the trained Random Forest and preprocessing scalers to the `models/` directory).*

3. **Launch the Dashboard:**
   ```bash
   streamlit run src/dashboard.py
   ```
   *(Opens the interactive UI in your default web browser).*

---

## 📊 Model Performance Metrics

The Random Forest model was evaluated using 5-fold cross-validation to ensure robustness.

| Metric | Score |
|:---|:---|
| **Overall Accuracy** | ~ 84% |
| **Precision (Macro Avg)** | ~ 83% |
| **Recall (Macro Avg)** | ~ 84% |
| **F1-Score (Macro Avg)** | ~ 83% |
| **Balanced Accuracy** | ~ 84% |

---

## 📂 Repository Structure

```text
employee-performance-predictor/
├── data/
│   └── employee_performance.csv    # Generated synthetic data
├── models/
│   ├── performance_model.pkl       # Serialized RF model
│   ├── scaler.pkl                  # Feature scaler
│   └── le_*.pkl                    # Label encoders
├── src/
│   ├── generator.py                # Data generation logic
│   ├── preprocess.py               # Feature engineering pipeline
│   ├── train_model.py              # ML training script
│   └── dashboard.py                # Streamlit UI & Visualizations
├── requirements.txt                # Package dependencies
└── README.md                       # Project documentation
```

---

## 📸 Dashboard Preview 

*(Note: Once pushed to GitHub, add your screenshot images to an `assets/` folder and link them below).*

> **Overview Page:** High-level KPIs, Demographics, and Department Health.  
> **Predict Engine:** Real-time forecasting and trajectory analysis.  
> **Intervention Tool:** Root cause badges and automated HR planning.  

*(Place your images in the repository and update the links like this: `![Overview](assets/overview.png)`)*

---

## 📬 Contact Details

Designed and Developed by:
**Harshal Navale**
- **LinkedIn:** [linkedin.com/in/harshalnavale](https://www.linkedin.com/in/harshalnavale)
- **GitHub:** [github.com/HarshalNavale45](https://github.com/HarshalNavale45)

> *Thank you for visiting my portfolio. If you are a recruiter or hiring manager, I would love to connect!*
