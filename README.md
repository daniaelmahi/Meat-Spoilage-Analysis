# 🥩 Meat Quality & Spoilage Analysis

### Power BI | Python | SQL | Data Analytics

An end-to-end data analytics project focused on meat quality assessment, spoilage monitoring, environmental conditions, and operational risk analysis using Python, SQL, Excel, and Power BI.

🔗 **GitHub Repository:** [Meat-Spoilage-Analysis](https://github.com/daniaelmahi/Meat-Spoilage-Analysis)

---

## 📌 Project Overview

This project analyzes meat quality and spoilage patterns across different meat types, packaging methods, facilities, storage conditions, and elapsed time.

The objective is to transform data into actionable insights that support food quality monitoring, operational decision-making, and spoilage management.

The analysis combines data cleaning, exploratory data analysis, SQL-based data processing, sensor correlation analysis, and interactive Power BI visualization.

## 📊 Dataset

- **Total observations:** 127,459
- **Source fields:** 20
- **Observation period:** January 1, 2025 – January 16, 2026
- **Meat categories:** Beef, Pork, Chicken, Lamb, and Unknown
- **Packaging types:** Aerobic, Vacuum, MAP, and Unknown
- **Facility types:** Retail, Transit, and Warehouse

## 🛠️ Tools & Technologies

- **Power BI** – Interactive dashboards and KPI visualization
- **Python** – Data analysis and exploratory analytics
- **Pandas** – Data processing and manipulation
- **Jupyter Notebook** – Reproducible analytical workflow
- **SQL** – Data querying and analytical processing
- **Microsoft Excel** – Dataset preparation and reporting

## 📈 Key Performance Indicators

| Metric | Result |
|---|---:|
| Total observations | 127,459 |
| Spoiled observations | 41,568 |
| Overall spoilage rate | 32.61% |
| Fresh observations | 68,016 |
| Fresh proportion | 53.36% |
| Acceptable observations | 17,875 |
| Average TVC (log10) | 5.844 |

## 🔍 Key Findings

### 1. Spoilage by Meat Type

- Chicken exhibited the highest observed spoilage rate (39.78%).
- Pork followed at 36.24%.
- Beef and Lamb showed lower observed rates of 27.81% and 26.82%, respectively.

### 2. Facility-Level Performance

- Retail facilities showed a spoilage rate of 56.61%.
- Transit facilities showed 24.03%.
- Warehouse facilities showed 17.22%.

Retail operations were identified as a priority for further investigation.

### 3. Elapsed Time

Observations exceeding 168 hours showed a spoilage rate of 55.33%, highlighting the importance of reviewing inventory dwell time and stock rotation.

### 4. Sensor Correlations

Several gas-sensor channels demonstrated strong positive Pearson correlations with Target_TVC_log10:

- MQ2: r = 0.948
- MQ3: r = 0.948
- MQ135: r = 0.946
- MQ137: r = 0.932

These relationships are descriptive and require independent validation before predictive deployment.

## 📊 Power BI Dashboard

The Power BI component provides a visual analytics environment for exploring:

- Spoilage distribution and quality indicators
- Meat-type comparisons
- Facility performance
- Environmental and storage conditions
- Sensor relationships with TVC
- Operational risk indicators

## 📁 Repository Structure

```text
Meat-Spoilage-Analysis/
│
├── Final project.pbix
├── Final project 5 (1).ipynb
├── Meat_Spoilage_Corrected(3).xlsx
├── Meat_Spoilage_Management_Analysis_Report25.11.docx
├── SQLQuery final project
└── README.md
```

## 💡 Management Recommendations

- Prioritize investigation of high-spoilage retail facilities.
- Review inventory dwell time and stock rotation practices.
- Audit unusual temperature readings and sensor calibration.
- Improve meat-type and packaging metadata completeness.
- Validate sensor-based spoilage prediction against independent laboratory measurements.
- Establish routine monitoring through interactive dashboards.

## ⚠️ Limitations

This analysis is observational. Correlations and group differences do not establish causation.

Sensor-based predictive applications require independent validation, appropriate train/test separation, and laboratory reference measurements.

## 👩‍💻 Author

**Dania Elmahi**

Data Analytics | Power BI | Python | SQL | Food Quality Analytics

---

⭐ If you find this project useful, feel free to explore the repository and its analytical resources.
