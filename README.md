
<div align="center">

# 🌬️ O₂–CO₂ Air Quality & Exposure Monitoring System

### A hardware-connected system for monitoring oxygen and carbon-dioxide levels, analysing exposure patterns, and generating intelligent risk alerts.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Data%20Processing-Pandas-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/Numerical%20Computing-NumPy-013243?logo=numpy)
![Project](https://img.shields.io/badge/Project-Prototype-orange)

**Hardware + Sensor Data Processing + Risk Analysis + Alert Generation**

</div>

---

## 📌 Overview

The **O₂–CO₂ Air Quality & Exposure Monitoring System** is designed to monitor oxygen (O₂) and carbon-dioxide (CO₂) concentrations and convert sensor measurements into meaningful environmental risk indicators.

The project combines a **physical hardware component** for collecting environmental gas readings with a Python-based data-processing pipeline.

The software processes sensor readings, reduces measurement noise, establishes dynamic baselines, tracks accumulated exposure, and calculates a combined risk score. Based on the score, the system generates different alert levels to communicate changing environmental conditions.

Instead of displaying raw gas measurements alone, the system aims to provide understandable alerts:

- 🟢 **Safe**
- 🟡 **Air quality rising**
- 🟠 **Take short break**
- 🔴 **ARE YOU OKAY? REMOVE MASK** — sustained high-risk spike alert

> **Note:** This is a prototype monitoring system, not a certified life-safety or medical device.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔬 Hardware-based sensing | Physical sensing component for collecting O₂ and CO₂ readings |
| 📉 Signal smoothing | Rolling mean filtering to reduce short-term fluctuations |
| 📊 Dynamic baseline | Rolling median-based reference calculation |
| ⏱️ Exposure tracking | Accumulates elevated CO₂ readings over time with gradual decay |
| 🧠 Multi-factor risk scoring | Combines CO₂ deviation, exposure, trend, O₂ deviation, and recent changes |
| 🚦 Tiered alert system | Generates four levels of environmental risk |
| ⚡ Spike detection | Detects sustained high-risk readings across consecutive samples |
| 📁 Data export | Exports processed measurements and calculated indicators to Excel |

---

## 🧩 System Architecture

The system consists of two major components:

1. **Hardware Layer:** Collects environmental oxygen and carbon-dioxide measurements.
2. **Software Layer:** Processes the readings, calculates risk indicators, and generates alerts.

```mermaid
flowchart LR
    A["🌫️ Surrounding Environment"] --> B["🔬 O₂ and CO₂ Sensors"]
    B --> C["⚙️ Hardware Controller"]
    C --> D["📥 Sensor Readings"]
    D --> E["🐍 Python Processing Pipeline"]
    E --> F["📊 Risk Score Calculation"]
    F --> G["🚦 Alert Classification"]
    G --> H["🔔 User Notification"]
```

### End-to-End Data Processing Pipeline

```mermaid
flowchart TD
    A["Raw Sensor Readings"] --> B["Rolling Mean Filtering"]
    B --> C["Rolling Median Baseline"]
    C --> D["Feature Extraction"]

    D --> E1["CO₂ Deviation"]
    D --> E2["O₂ Deviation"]
    D --> E3["CO₂ Trend"]
    D --> E4["5-Step CO₂ Change"]
    D --> E5["Accumulated Exposure"]

    E1 --> F["Feature Normalization"]
    E2 --> F
    E3 --> F
    E4 --> F
    E5 --> F

    F --> G["Weighted Risk Calculation"]
    G --> H["Risk Thresholds"]
    H --> I["Alert Levels 0–3"]
    H --> J["Sustained Spike Detection"]
    I --> K["Alert Message"]
    J --> K
```

---

## 🔬 How the Software Works

The current implementation is available in:

`o2co2finaldetection.ipynb`

### 1. Sensor Data Input

The notebook loads a CSV dataset containing:

| Column | Description |
|---|---|
| `time_seconds` | Time associated with each observation |
| `raw_co2_ppm` | Raw CO₂ concentration in parts per million |
| `raw_o2_percent` | Raw oxygen concentration as a percentage |

The current notebook uses a Kaggle dataset. For live hardware integration, sensor measurements must be provided in a compatible format.

### 2. Signal Smoothing

A rolling mean is applied to both gas measurements using a 30-sample window.

\[
CO2_{filtered}(t) = Mean(CO2_{raw}, 30)
\]

\[
O2_{filtered}(t) = Mean(O2_{raw}, 30)
\]

This reduces short-term measurement fluctuations before risk calculation.

### 3. Dynamic Baseline Calculation

A rolling median with a 1000-sample window establishes the reference level for each gas.

\[
CO2_{baseline}(t) = Median(CO2_{filtered}, 1000)
\]

\[
O2_{baseline}(t) = Median(O2_{filtered}, 1000)
\]

The system evaluates changes relative to recent environmental conditions rather than relying exclusively on fixed values.

### 4. Feature Extraction

Five risk-related features are calculated:

| Feature | Description |
|---|---|
| `co2_deviation` | Relative increase in filtered CO₂ above its baseline |
| `exposure_norm` | Normalized accumulation of elevated CO₂ readings |
| `trend_norm` | Normalized positive one-step CO₂ change |
| `o2_deviation` | Relative decrease in filtered O₂ below its baseline |
| `change_norm` | Normalized five-step CO₂ change |

Negative deviations are clipped to zero so that only the intended direction of change contributes to each feature.

### 5. Exposure Accumulation

The exposure counter increases when CO₂ deviation exceeds its dataset-derived 70th percentile threshold.

Otherwise, the accumulated exposure gradually decays by a factor of `0.98`.

```python
if value > EXPOSURE_THRESHOLD:
    exposure += 1
else:
    exposure *= 0.98
```

The accumulated value is normalized using a divisor of `300` and clipped to the range `[0, 1]`.

### 6. Risk Score Calculation

The prototype uses a weighted multi-factor risk score:

\[
\begin{aligned}
Risk =\;&0.4(CO2_{deviation})\\
&+0.3(Exposure_{norm})\\
&+0.1(Trend_{norm})\\
&+0.1(O2_{deviation})\\
&+0.1(Change_{norm})
\end{aligned}
\]

The calculated score is clipped to `[0, 1]`, multiplied by a sensitivity factor of `1.2`, and clipped again.

> The weights, normalization parameters, and sensitivity factor are prototype settings and require calibration and validation before real-world safety use.

### 7. Alert Classification

Three thresholds are derived from the risk-score distribution:

- `p1`: maximum of `0.05` and the 50th percentile.
- `p2`: maximum of `0.10` and the 75th percentile.
- `p3`: maximum of `0.15` and the 90th percentile.

| Level | Condition | Alert |
|---|---|---|
| 0 | Risk below `p1` | 🟢 Safe |
| 1 | Risk ≥ `p1` and below `p2` | 🟡 Air quality rising |
| 2 | Risk ≥ `p2` and below `p3` | 🟠 Take short break |
| 3 | Risk ≥ `p3` | 🔴 High risk |

### 8. Sustained Spike Detection

A separate counter tracks consecutive samples at or above `p3`.

When the condition persists for at least three consecutive samples, `spike_alert` becomes `1`.

The alert message logic prioritizes the spike warning:

```python
if spike == 1:
    message = "ARE YOU OKAY? REMOVE MASK"
elif level == 2:
    message = "Take short break"
elif level == 1:
    message = "Air quality rising"
else:
    message = "Safe"
```

---

## 🔩 Hardware Component

This project also incorporates a **physical hardware component** designed to collect environmental O₂ and CO₂ measurements.

The hardware layer acts as the sensing interface between the surrounding environment and the software-based risk analysis pipeline.

### Hardware-to-Software Interaction

```mermaid
flowchart LR
    A["Surrounding Environment"] --> B["O₂ Sensor"]
    A --> C["CO₂ Sensor"]

    B --> D["Hardware Controller"]
    C --> D

    D --> E["Measurement Output"]
    E --> F["Python Processing Pipeline"]
    F --> G["Risk Calculation"]
    G --> H["Alert Generation"]
    H --> I["User Display / Notification"]
```

### Hardware Components

| Component | Function |
|---|---|
| CO₂ Sensor | Measures carbon-dioxide concentration |
| O₂ Sensor | Measures oxygen concentration |
| Microcontroller / Board | Reads sensor measurements and transfers data |
| Display / Indicator | Presents system status and alerts, if included |
| Power Supply | Provides power to the hardware |
| Communication Interface | Transfers readings to the software pipeline |

**Note:** Add the exact sensor models, controller, wiring, and communication protocol used in your physical prototype. These details are not identified in the current notebook.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Input | CSV sensor dataset |
| Visualization | Matplotlib |
| Development Environment | Jupyter Notebook |
| Hardware | O₂ and CO₂ sensing hardware |
| Output | Risk scores, alert levels, Excel reports |

---

## 📂 Project Structure

```text
O2-CO2-Monitoring-System/
│
├── README.md
│
├── o2co2finaldetection.ipynb
│
├── data/
│   └── test_dataset_large.csv
│
└── hardware/
    ├── README.md
    └── images/
        └── prototype.jpg
```

*The directory structure above is a suggested organization. Add the actual files and hardware photographs as applicable.*

---

## 🚀 Running the Project

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab
- Dataset containing:
  - `time_seconds`
  - `raw_co2_ppm`
  - `raw_o2_percent`

### Install Dependencies

```bash
pip install pandas numpy matplotlib openpyxl jupyter
```

### Execution Steps

1. Clone or download the repository.
2. Place the input CSV dataset in the data directory.
3. Update the CSV path inside the notebook.
4. Open `o2co2finaldetection.ipynb`.
5. Execute the notebook cells sequentially.
6. Review the generated risk-score and alert visualizations.
7. Access the processed Excel output, `test_output2.xlsx`, from the configured output directory.

---

## 📈 System Outputs

The processing pipeline generates:

- Filtered CO₂ measurements
- Filtered O₂ measurements
- Rolling CO₂ and O₂ baselines
- CO₂ and O₂ deviations
- CO₂ trend and five-step change
- Accumulated exposure
- Normalized exposure
- Combined risk score
- Alert classification
- Sustained spike indicator
- Human-readable alert messages

The notebook also generates visualizations of risk scores, alert levels, and spike alerts over time.

Processed data is exported to an Excel workbook.

---

## ⚠️ Limitations and Future Improvements

The current implementation is a prototype. The following improvements are important before deployment:

- **Hardware Documentation:** Document exact sensor models, controller, wiring, power requirements, and communication protocol.
- **Live Sensor Integration:** Replace the static CSV input with a real-time hardware data stream.
- **Sampling Validation:** Confirm the sampling interval. A 30-sample window represents 30 seconds only when readings arrive once per second.
- **Threshold Calibration:** Validate risk thresholds against appropriate reference data and avoid calibrating thresholds using future or test observations.
- **Sensor Calibration:** Evaluate sensor accuracy, drift, response time, and failure behavior.
- **Robust Alerting:** Add missing-data handling, out-of-range detection, sensor-disconnection detection, and alert debouncing.
- **Safety Validation:** Validate thresholds and alert behavior with qualified domain experts. Do not use this prototype as the sole means of safety protection.

---

## 🧭 Future Roadmap

```mermaid
flowchart TD
    A["Current CSV-Based Risk Analysis"]
    --> B["Document and Validate Hardware"]

    B --> C["Integrate Live O₂ / CO₂ Readings"]
    C --> D["Sensor Calibration and Sampling Validation"]
    D --> E["Real-Time Risk Calculation"]

    E --> F["Display / Buzzer / Notification Integration"]
    F --> G["Field Testing"]
    G --> H["Threshold and Performance Validation"]
```

---

## 🤝 Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test the implementation.
5. Submit a pull request with a clear description.

---

<div align="center">

### 🌱 Turning Gas Measurements into Actionable Awareness

**Built using Python, environmental sensor data, and hardware-connected monitoring.**

</div>
