# VISIONTRACK

### Real-Time AI Object Detection, Tracking & Analytics

![Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![YOLO](https://img.shields.io/badge/YOLO-11-purple)
![Tests](https://img.shields.io/badge/Counter_Tests-17_Passed-success)
![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-red)

## Overview

VISIONTRACK is an AI-powered computer vision application designed for real-time object detection, object tracking, entry and exit monitoring, and visual analytics.

The system processes webcam footage using YOLO11 and ByteTrack, records object movement across a configurable counting line, and presents the collected data through an interactive Streamlit dashboard.

## Dashboard Preview

![VISIONTRACK Dashboard](assets/dashboard-preview.png)

## Key Features

- Real-time AI object detection
- Unique object tracking IDs
- Automated entry and exit counting
- Estimated occupancy monitoring
- Interactive analytics dashboard
- Object classification and traffic analytics
- Timestamped event logging
- Event filtering and CSV export
- Automatically refreshed camera previews
- Automated counter testing

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Object Detection | YOLO11 |
| Object Tracking | ByteTrack |
| Computer Vision | OpenCV |
| Dashboard | Streamlit |
| Data Analysis | Pandas |
| Data Visualization | Plotly |
| Data Storage | CSV |
| Testing | Pytest |

## System Architecture

```mermaid
graph TD
    A[Webcam Input] --> B[OpenCV]
    B --> C[YOLO11 Detection]
    C --> D[ByteTrack Tracking]
    D --> E[Entry and Exit Counter]
    E --> F[Event Logger]
    E --> G[Annotated Camera Frame]
    F --> H[Streamlit Dashboard]
    G --> H
    H --> I[Analytics and Reports]
```

## Applications

VISIONTRACK demonstrates potential applications in:

- Smart surveillance systems
- Retail footfall analytics
- Entry and exit monitoring
- Occupancy estimation
- Automated object counting
- Intelligent traffic analytics

## Installation

### Clone the repository

```bash
git clone https://github.com/Reyzsh/VISIONTRACK.git
cd VISIONTRACK
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Start detection and tracking

```bash
python main.py
```

### Launch the analytics dashboard

Open a separate terminal:

```bash
python -m streamlit run live_dashboard.py
```

Access the dashboard at:

http://localhost:8501

Python 3.12, a working webcam and internet access for the initial model download are recommended.

## Testing

```bash
python -m pytest tests -v
```

Latest documented results:

- 17 counter tests passed
- Crossing direction validation
- Duplicate counting prevention
- Counter reset validation
- Object movement validation

## Documentation

- [System Architecture](docs/architecture.md)
- [Test Plan](docs/test_plan.md)
- [Test Results](docs/test_results.md)

## Deployment

VISIONTRACK is a locally executed computer vision application.

It uses the host computer's webcam and processing resources. The dashboard runs locally, and camera data is processed on the host machine.

Detection accuracy depends on environmental conditions, camera positioning and model performance. Dashboard camera previews are periodically refreshed snapshots.

## Project Status

Completed | Local Application | Portfolio Project

## Developer

**Reyaansh Singh**

GitHub: https://github.com/Reyzsh

---

**VISIONTRACK**

Transforming visual data into actionable insights.
