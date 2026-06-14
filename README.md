# Network Traffic Anomaly Detection using Wireshark & Machine Learning

## 📌 Project Overview
This project focuses on identifying unusual or suspicious behavior (anomalies) in wireless network traffic data. Raw data packets captured using **Wireshark** are processed and analyzed using Python. Three distinct methodologies—**Threshold-based rules**, **Statistical measures (Z-Score)**, and **Machine Learning (Isolation Forest)**—are implemented and compared to evaluate their efficiency in securing a network medium.

---

## 🛠️ Implementation Phases

### 1. Data Capture & Transformation
* **Traffic Capture:** Live packet data was safely captured over a Wi-Fi medium using Wireshark.
* **Export:** Raw PCAP files were structured and converted into a `.csv` dataset (`traffic.csv`) to handle seamless programmatic manipulation.

### 2. Feature Extraction & Engineering
To prepare the dataset for predictive filtering, categorical and situational transformations were applied:
* **Protocol Digitization:** Non-numeric identifiers (e.g., TCP, UDP, MDNS, QUIC) were converted into numeric values using string factorization (`Protocol_Numeric`).
* **Time Interval Delta:** Captured packet transmission intervals were tracked chronologically using the step differences (`Time_Interval`).
* **Rolling Size Average:** A rolling window average evaluated data load variations (`Avg_Packet_Size`).

### 3. Anomaly Detection Methodologies
* **Method A (Threshold-Based):** Static filtering where any packet size exceeding `1200 bytes` is declared anomalous.
* **Method B (Statistical / Z-Score):** Outlier classification evaluating standard deviations. Any packet tracking a sequence deviation score $|Z| > 3$ from the packet length distribution mean is labeled abnormal.
* **Method C (Machine Learning):** An **Isolation Forest** model was trained using multidimensional features (`Length`, `Protocol_Numeric`, `Time_Interval`) with a contamination margin set to `3%` to isolate network anomalies organically.

---

## 📊 Evaluation Summary & Results

The system scans **18,437 individual packets** to generate comparisons across all models:

| Analysis Criteria | Method A: Threshold | Method B: Z-Score | Method C: Machine Learning |
| :--- | :---: | :---: | :---: |
| **Anomalies Detected** | **9,241** | **193** | **554** |
| **Accuracy / Realism** | Very Low (High False Positives) | Medium | High (Realistic Baseline) |

### Key Project Insights:
* **False Positives Danger:** The Threshold method flags normal bulk traffic (like large video streaming chunks) as a security anomaly. It incorrectly identifies nearly half the dataset as threat points.
* **Statistical Precision:** The Z-Score configuration strictly isolates extreme outliers but struggles to pick up contextual patterns where multi-variable sequences conflict simultaneously.
* **Isolation Forest Superiority:** Machine Learning yields optimal, production-ready accuracy (~3% anomaly rate) because it analyzes packet sizes alongside protocol changes and timing intervals simultaneously.

---

