# Anomaly-Detection-System-for-Business-Metrics
---

## Version A: Data Analyst–Focused README

### Overview
This project demonstrates an end-to-end anomaly detection pipeline for business metrics to identify unusual patterns such as sudden spikes or drops. The focus is on **data quality, trend analysis, and clear business interpretation**,moving beyond exploratory notebooks into automation and scheduled execution using Zerve.

---

### Problem Statement
Manual monitoring of sales or revenue data does not scale and often misses important anomalies. This project provides an automated way to flag abnormal behavior so teams can investigate issues early.

---

### Pipeline Design
The project is structured into modular notebooks that is converted into Zerve workflows:

1. **Data Ingestion** – Load and validate time-series data
2. **EDA & Feature Preparation** – Understand baseline behavior and prepare inputs
3. **Modeling** – Train an Isolation Forest model for unsupervised anomaly detection
4. **Automation** – Parameterized pipeline designed for scheduled execution

---

### Modeling Approach
- Isolation Forest for unsupervised anomaly detection

---

### Key Skills Demonstrated
- Data cleaning and validation
- Exploratory data analysis
- Time-series understanding
- Translating anomalies into business signals

---

### Results
- Reliable detection of abnormal spikes and drops
- Reproducible anomaly detection pipeline
- Clear outputs suitable for monitoring and alerts

---

### Visual Outputs
**Anomaly Score Distribution**
![Anomaly Scores](outputs/output.png)

**Zerve Canvas Visualization**
![Zerve Canvas Output](outputs/canvas.png)