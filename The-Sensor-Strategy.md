# The Sensor Strategy

To power the AI for both the **Tax Shield** and **Retention Shield**, MarginMaster utilizes a unified data collection engine. This avoids the need for intrusive surveillance while providing high-fidelity logs for compliance and analysis.

---

## 📊 The Three Pillars of Data
Our data schema is built on three core telemetry categories:

1. **Technical Context (The "What"):** 
   - Captures active application names and window titles.
   - Used to verify if a user is in a development environment (VS Code, Terminal) or administrative environment (Outlook, Excel).
2. **Interaction Density (The "How"):** 
   - Measures clicks and keyboard activity frequency. 
   - *Note:* We do not log actual keys, only the density of interaction to protect privacy.
3. **Temporal Footprint (The "When"):** 
   - Precise start/stop times and idle detection.
   - Provides contemporaneous evidence for tax audits.

---

## ⚖️ IRS Four-Part Test Mapping (Section 41)
As an Enrolled Agent (EA) driven tool, MarginMaster maps `window_title` data directly to the IRS statutory requirements:
- **Permitted Purpose:** Mapping technical documentation and specs.
- **Elimination of Uncertainty:** Identifying time spent on bug fixes and new architecture.
- **Process of Experimentation:** Automatically flagging sessions in IDEs and testing environments.
- **Technological in Nature:** Filtering for software engineering and data science processes.

---

## 🌩️ The Burnout Model: Atmospheric Signal Variance
Borrowing from **Atmospheric Science**, we treat work patterns like a weather system. We look for "pressure changes" in employee data:
- **Focus Latency:** If the time it takes to return to "Deep Work" after an idle break increases significantly over time, it flags cognitive fatigue.
- **Erratic Velocity:** Rapid context-switching (moving between many apps quickly) can indicate anxiety or lack of direction.
- **Anomaly Detection:** Comparing current activity against the employee's unique 30-day baseline to predict burnout before it leads to resignation.