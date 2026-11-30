# Applied Python for Electrical Engineering & EV Systems

**Objective:** A computational laboratory for simulating, analyzing, and optimizing Battery Management Systems (BMS) using Python.

## 📂 Repository Contents

### 1. Battery Logic & Control
*   Fundamental EV calculations (Watt-hour capacity, C-rate).
*   Charging control loops (CC/CV simulation).
*   Basic circuit modeling.

### 2. Signal Processing & Simulation
*   Synthetic sensor data generation with Gaussian noise injection.
*   Fault detection algorithms (Over-current logic).
*   Li-ion discharge curve modeling with UVLO (Under-Voltage Lockout).
*   **Active Balancing Algorithm:** Simulated a logic controller for 4S configuration to equalize voltage imbalances with proportionality gain tunable efficiency parameters ($\eta$).

### 3. Real-World Data Analytics
**A. Sensor Log Diagnostics (Pandas)**
*   Ingestion of time-series CSV sensor logs (Voltage, Current, Temp).
*   Thermal event detection filters (e.g., T > 30°C) to identify safety risks.
*   Calculated derived physics metrics: Instantaneous **Power (W)** and **Total Energy (Wh)**.

**B. NASA PCoE Battery Research (Advanced)**
*   **MATLAB Bridge:** Built a custom parser using `scipy.io` to mine data from nested NASA `.mat` structs.
*   **SOH Estimator:** Algorithmically extracted specific discharge cycles and implemented **numerical integration (Trapezoidal Rule)** to calculate Total Capacity (Ah).
*   **Degradation Analysis:** Visualized voltage relaxation effects and capacity fade compared to rated specifications (SOH%).
*   **Dashboard:** 3-View subplot visualizing synchronized V/I/T thermodynamic profiles.
*   **Lifecycle Aging Analysis:** Generated the complete **Capacity Degradation Curve** across 168 cycles, successfully identifying the **End-of-Life (EOL)** point and characterizing **Capacity Regeneration** phenomena during rest periods.

### 4. Predictive Maintenance (Scalability & Machine Learning)
*   **Automated Batch Processing:** Created Python functions to dynamically parse and aggregate data from multiple battery datasets simultaneously.
*   **Comparative Analysis:** Analyzed performance variance across different physical cells to identify "Strong" vs "Weak" batteries.
*   **Remaining Useful Life (RUL) Prediction:** Integrated linear regression algorithms to forecast the precise cycle number where battery health will cross the critical 70% threshold.

# ⚡ Interactive EEE Python Journey 

*A creative, interactive web application exploring Electrical & Electronic Engineering concepts using all the previous codes from here, and with the help of Google's Antigravity.*
👉 **[Link for the webapp!](https://applied-eee-python-lab-jcwfypjz7e5vlan3mmod5v.streamlit.app/)**

## 🛠 Tools Used
*   **Language:** Python 3.12+
*   **Libraries:** NumPy, Pandas, Matplotlib, SciPy
*   **Environment:** Jupyter Notebook / Anaconda

---
**Author:** Ohi
**Status:** Complete (learning project, 2026). Not under active development.

## ⚠️ Limitations
This is a learning project, and several models are deliberately simplified:

*   **Active balancing is a logic-level simulation, not a physical model.** Each step moves a fixed *voltage* from the highest cell to the lowest. Real active balancers transfer *charge* through a converter with losses, and balance on state of charge (SoC) rather than terminal voltage, because the voltage–SoC relationship is non-linear. The efficiency parameter ($\eta$) mentioned above is not used in the web app.
*   **The End-of-Life "prediction" is fitted on each battery's full history.** For cells that have already crossed the threshold (e.g. B0006), the predicted EOL cycle is retrospective rather than a forecast. A proper evaluation would fit only early cycles and compare the result with the actual crossing. Capacity regeneration spikes also make a straight-line fit approximate.
*   **SOH uses a fixed rated capacity of 2.0 Ah.** Cells whose measured initial capacity is slightly above 2.0 Ah (e.g. B0006) therefore start above 100% SOH.
*   **`00_Fundamental_Logic_Test.ipynb` uses `input()`** and must be run interactively; it stops when executed automatically.

## 📚 Dataset Reference
*   **Source:** [NASA Prognostics Data Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)
*   **Dataset:** "5. Batteries" (Experimental Li-ion Battery Aging Data Set)
*   **Citation:** B. Saha and K. Goebel (2007). "Battery Data Set", NASA Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA.
