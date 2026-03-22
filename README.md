# Industrial_Machine_Sensor_Analysis (Excel Project)
A real-world data analysis project exploring machine behaviour, identifying performance patterns, anomalies, and maintenance insights using excel.
**Tool:** Microsoft Excel | **Dataset:** 3,015 sensor readings | **Domain:** Manufacturing / Predictive Maintenance

---

## 📌 Project Overview

This project analyses real-world vibration sensor data collected from an industrial machine to identify performance patterns, anomalies, and maintenance insights. The dataset contains timestamped readings across three vibration axes (X, Y, Z), duty cycle percentages, voltage, battery, alert signals, and signal strength.

The goal was to support data-driven maintenance decisions by uncovering how operating conditions affect machine behaviour.

---

## 📂 Dataset Description

| Column | Description |
|---|---|
| X_Vibration_mm_s | Vibration on the X-axis (mm/s) |
| X_Frequency_hz | Frequency on the X-axis (Hz) |
| Y_Vibration_mm_s | Vibration on the Y-axis (mm/s) |
| Y_Frequency_hz | Frequency on the Y-axis (Hz) |
| Z_Vibration_mms | Vibration on the Z-axis (mm/s) |
| Z_Frequency_hz | Frequency on the Z-axis (Hz) |
| Duty_Cycle_Percentage | Machine operating load (%) |
| Battery | Battery level (%) |
| Alert_Sent | Whether an alert was triggered (True/False) |
| Signal_Strength | Wireless signal strength |
| Voltage | Operating voltage (V) |
| Date | Date of reading |
| Time | Time of reading |

**Total Records:** 3,015 sensor readings

---

## ❓ Analysis Questions

### Q1. Which axis experiences the highest average vibration?

**Approach:** Calculated AVERAGE, MAX, and STANDARD DEVIATION for all three axes. Validated using PivotTable.

| Axis | Average (mm/s) | Max (mm/s) | Std Deviation |
|---|---|---|---|
| X | 12.45 | 32.7 | 9.93 |
| Y | 13.03 | 37.9 | 10.35 |
| **Z** | **17.48** | **46.8** | **13.81** |

**Finding:** The Z-axis records the highest average vibration at 17.48 mm/s and also shows the greatest variability (SD = 13.81), suggesting it is the most mechanically stressed axis.

**Business Insight:** Maintenance checks should prioritise the Z-axis. Its high variability also indicates unpredictable stress patterns, which increases the risk of unexpected failure.

---

### Q2. Does vibration increase when frequency increases?

**Approach:** Calculated Pearson correlation coefficient between frequency and vibration for each axis using the CORREL function.

| Axis | Correlation Coefficient | Interpretation |
|---|---|---|
| X | 0.898 | Very strong positive relationship |
| Y | 0.847 | Strong positive relationship |
| Z | 0.799 | Strong positive relationship |

**Finding:** All three axes show a strong to very strong positive correlation between frequency and vibration. As frequency increases, vibration increases consistently across all axes.

**Business Insight:** Controlling operating frequency is a direct lever for managing vibration levels. Running the machine at lower frequencies during non-critical periods could reduce wear and extend machine lifespan.

---

### Q3. Does duty cycle percentage affect vibration levels?

**Approach:** Grouped data by duty cycle percentage using PivotTable and analysed average vibration per duty cycle band.

**Finding:** Vibration levels generally increase as the duty cycle rises, indicating a positive relationship. However, the trend is non-linear — a significant anomaly is observed at the 50% duty cycle, where vibration drops sharply before rising again.

| Duty Cycle (%) | Avg Z-Vibration (mm/s) |
|---|---|
| 0 | 0.00 |
| 10 | 5.34 |
| 30 | 16.45 |
| 40 | 21.00 |
| **50** | **4.00 ← anomaly** |
| 60 | 11.15 |
| 100 | 27.47 |

**Business Insight:** The sharp dip at 50% duty cycle is unexpected and warrants investigation. This could indicate a protective mechanism, a calibration setting, or a data collection issue at that operating point.

---

### Q4. Is there a non-linear pattern across the dataset overall?

**Approach:** Reviewed correlation results alongside PivotTable visualisations across all duty cycle bands.

**Finding:** The dataset shows a predominantly linear positive relationship between frequency and vibration. However, localised non-linear fluctuations exist — particularly around the 40–50% duty cycle range — indicating minor irregular behaviour that deviates from the overall trend.

**Business Insight:** While the machine behaves predictably at most operating levels, the 40–50% duty cycle range is a zone of irregular behaviour. Operations teams should monitor this range more closely and investigate whether these fluctuations correlate with any known maintenance events.

---

### Q5. At what time does the machine experience its highest vibration?

**Approach:** Used MAX function and PivotTable to identify peak vibration value and its corresponding timestamp.

**Finding:** The highest vibration recorded was **46.8 mm/s** on the Z-axis. However, the corresponding time value is **missing from the dataset**. The next highest recorded vibration values by time are:

| Time | Max Z-Vibration (mm/s) |
|---|---|
| 02:30 | 45.0 |
| 21:20 | 44.0 |
| 01:00 | 43.3 |
| 06:40 | 42.5 |

> ⚠️ **Data Quality Note:** The timestamp for the peak vibration reading (46.8 mm/s) is absent from the dataset. This limits the ability to pinpoint the exact time of maximum stress. This issue has been flagged and should be addressed at the data collection stage to ensure complete records for future analysis.

**Business Insight:** Peak vibration events appear concentrated in late-night and early-morning hours (01:00–06:40), with another spike at 21:20. If confirmed, this pattern may point to specific shift conditions or reduced monitoring periods that allow the machine to reach dangerous vibration levels undetected.

---

### Q6. How do machine performance indicators vary across duty cycle percentages?

**Approach:** Used PivotTable to aggregate average vibration (all axes), voltage, battery, signal strength, and alert count across each duty cycle band.

| Duty Cycle (%) | Avg Z-Vib (mm/s) | Avg Voltage (V) | Battery (%) | Alert Count | Signal Strength |
|---|---|---|---|---|---|
| 0 | 0.00 | 3.07 | 100 | 1,085 | 77.1 |
| 10 | 5.34 | 3.08 | 100 | 5 | 75.0 |
| 30 | 16.45 | 3.08 | 100 | 2 | 79.0 |
| 50 | 4.00 | 3.08 | 100 | 1 | 75.0 |
| 100 | 27.47 | 3.07 | 100 | 1,911 | 78.7 |

**Finding:**
- **Vibration** increases with duty cycle (with the noted 50% anomaly)
- **Voltage and Battery** remain stable across all duty cycle levels — indicating consistent power supply regardless of operating load
- **Alerts** spike dramatically at 0% and 100% duty cycles (1,085 and 1,911 respectively), while mid-range duty cycles generate very few alerts

**Business Insight:** The alert spike at 0% duty cycle (machine idle/off) and 100% (maximum load) suggests that the machine is most at risk at the extremes of its operating range. Mid-range operation (10–90%) appears to be the stable operating zone. This has direct implications for maintenance scheduling and alert threshold configuration.

---

## 🔍 Key Findings Summary

| # | Finding |
|---|---|
| 1 | Z-axis carries the most vibration stress and is the highest maintenance priority |
| 2 | Strong frequency-vibration correlation across all axes (r = 0.80–0.90) |
| 3 | Non-linear anomaly at 50% duty cycle — requires further investigation |
| 4 | Peak vibration timestamp missing — data quality gap flagged |
| 5 | Alert spikes at 0% and 100% duty cycle — machine most vulnerable at extremes |
| 6 | Voltage and battery remain stable — power supply is not a performance variable |

---

## 🛠️ Tools & Techniques Used

- **Microsoft Excel** — Data cleaning, formula-based analysis, PivotTables
- **Functions:** AVERAGE, MAX, MIN, STDEV, CORREL, AVERAGEIF
- **PivotTables** — Used to validate all formula-based results (dual-method verification)
- **Data Visualisation** — Bar and column charts for each analysis question
- **Data Quality Documentation** — Missing timestamp flagged and reported transparently

---

## 💡 Methodology Note

Every analytical result in this project was validated using two independent methods:
1. **Formula-based calculation** (e.g., AVERAGE, CORREL)
2. **PivotTable verification**
	
This dual-method approach ensures accuracy and builds confidence in the findings. Where discrepancies or data quality issues were found, they are documented transparently rather than omitted.

---

*Dataset provided as part of a supervised group project. Company identity withheld for confidentiality.*

