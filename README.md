# Network Anomaly Detector

## Problem
Suricata and Zeek logs are only useful when analysts can spot abnormal traffic quickly.

## Approach
The detector computes a simple statistical baseline over flow volume and flags outliers with clear context.

## Architecture
```mermaid
flowchart LR
    A[Demo data] --> B[Parser]
    B --> C[Heuristics and scoring]
    C --> D[HTML and JSON report]
    D --> E[Audit artifacts]
```

## How to Run
1. Create a virtual environment if desired.
2. Install dependencies with `pip install -r requirements.txt`.
3. Run `python app.py --html`.
4. Open the generated `output/network-anomaly-detector-report.html` file.

## MITRE ATT&CK Mapping
T1041 (Exfiltration Over C2 Channel), T1071 (Application Layer Protocol)

## Results
The demo flags unusual spikes in network bytes and labels the suspicious source hosts.

## Next Steps
Replace the heuristic baseline with an ML model and add protocol-specific feature engineering.
