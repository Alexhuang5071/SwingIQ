# SwingIQ: Cost-Effective Golf Shot Analysis with IMU-Based Sensing

A portable, low-cost golf shot analyzer that uses a custom PCB with an IMU sensor mounted on a club shaft to predict ball speed, carry distance, and shot type using machine learning.

## Overview

Golf swing analysis is typically expensive and inaccessible, with systems like Trackman costing tens of thousands of dollars. SwingIQ proposes an affordable alternative: a lightweight, club-mounted IMU sensor that captures swing dynamics and predicts key shot metrics through machine learning.

The device captures 6-axis accelerometer and gyroscope data at ~360Hz during a golf swing, processes it through a feature engineering pipeline, and feeds 88 engineered features into regression and classification models.

## Key Results

| Task | Model | Metric | Score |
|------|-------|--------|-------|
| Ball Speed Prediction | RandomForest | R² | **0.740** |
| Ball Speed Prediction | RandomForest | MAE | 2.27 m/s |
| Carry Distance Prediction | XGBoost | R² | 0.300 |
| Carry Distance Prediction | XGBoost | MAE | 13.00 m |
| Shot Type Classification | RandomForest | Accuracy | 0.55 |

## Hardware

- **IMU**: LSM6DS3TR-C + LIS3MDL (accelerometer ±16g, gyroscope ±2000 dps, ODR up to 1.6 KHz)
- **Microcontroller**: XIAO nRF52840 (21 × 17.8 mm, BLE-capable, 1MB flash)
- **Storage**: SD card interface for onboard data logging
- **Mount**: Custom 3D-printed bracket (~30g) attached to club shaft via rubber hose clamps
- **PCB**: Custom-designed board integrating IMU, microcontroller, SD interface, button/LED, and battery circuit

## Project Structure

```
SwingIQ/
├── notebooks/
│   └── SwingIQ_Analysis.ipynb       # Full ML pipeline (data loading → feature engineering → modeling)
├── data/
│   ├── raw/                         # Raw IMU sensor CSVs from device
│   │   ├── session1/                # 28 swings
│   │   ├── session2/                # 89 swings
│   │   └── session3/                # 43 swings
│   ├── cleaned/                     # Filtered dataset (removed sub-50m and dirty shots)
│   │   ├── session2/                # 80 swings
│   │   └── session3/                # 42 swings
│   └── labels/
│       ├── golf_shots.xlsx          # Raw Trackman ground truth for all sessions
│       └── golf_shots_cleaned.xlsx  # Cleaned ground truth (100 usable swings)
├── results/
│   ├── Pre-Clean(Ball Speed).png    # Ball speed model comparison
│   ├── Pre-Clean(Carry).png         # Carry distance model comparison
│   └── Pre-Clean(Classification).png# Shot type confusion matrices
├── docs/
│   ├── SwingIQ Final Report.pdf     # Full research paper
│   └── SwingIQ_Presentation.pptx    # Project presentation
├── .gitignore
└── README.md
```

## Data Format

Each CSV contains time-series IMU data for a single swing:

| Column | Description |
|--------|-------------|
| `time (ms)` | Timestamp in milliseconds |
| `Ax (m/s^2)` | X-axis acceleration |
| `Ay` | Y-axis acceleration |
| `Az` | Z-axis acceleration |
| `Gx (rads/s)` | X-axis angular velocity |
| `Gy` | Y-axis angular velocity |
| `Gz` | Z-axis angular velocity |
| `temperature (C)` | Sensor temperature |

Ground truth labels (from Trackman 4 simulator) include carry distance, curve, ball speed, and launch direction.

## Pipeline

### 1. Data Collection
177 total swings collected from a single participant using a Trackman 4 simulator as ground truth. The onboard button initiates logging; three ground taps calibrate the start, followed by the swing.

### 2. Data Cleaning
77 swings removed: 22 sub-50m shots and 55 dirty samples. Swing isolation performed by finding peak gyroscope magnitude and trimming a ±600ms window around it.

### 3. Feature Engineering (88 features)
For each of the 6 sensor axes, the following are computed: basic statistics (mean, std, min, max, median, quantiles, RMS, skew, kurtosis), rate-of-change features (diff_mean, diff_std, diff_max), timing (time_to_max_abs), and velocity change range (integral of acceleration). Plus overall swing duration.

### 4. Modeling
Three models compared for both regression and classification:

- **RandomForest** — Best for ball speed (R² = 0.740) and classification (accuracy = 0.55)
- **XGBoost** — Best for carry distance (R² = 0.300)
- **SVM** — Baseline comparison

Shot type classification uses curve thresholds: Fade (>0.5), Straight (-0.5 to 0.5), Draw (<-0.5).

## Getting Started

### Requirements
```
pandas
numpy
scikit-learn
xgboost
scipy
matplotlib
tqdm
imbalanced-learn
```

### Running the Analysis
1. Open `notebooks/SwingIQ_Analysis.ipynb` in Jupyter or Google Colab
2. Update the data paths to point to the `data/` directory
3. Run all cells sequentially

> **Note**: The notebook was originally written for Google Colab. You may need to adjust file upload/path cells for local execution.

## Top Predictive Features

The top 4 features (out of 88) capture 25% of the model's predictive power:

| Rank | Feature | Interpretation |
|------|---------|----------------|
| 1 | `Gy_time_to_max` | Time from downswing onset to peak acceleration |
| 2 | `Gy_q75` | Upper quartile of downswing acceleration |
| 3 | `Az_min` | Most negative vertical acceleration during transition |
| 4 | `Gx` | Acceleration away from player (contributes to spin) |

## Known Limitations

- **Single participant**: All 177 swings from one golfer, limiting generalizability
- **Driver only**: Testing limited to one club type
- **Sensor saturation**: Some swings exceeded the IMU's ±16g range
- **Class imbalance**: 84% straight shots vs. 16% draw/fade for classification
- **Indoor only**: Trained on simulator data, doesn't capture outdoor wind/weather dynamics

## Authors

- Alex Huang, Robert Warren, Vivek Keval, Lance Lui, Hossam Aldossary
- The University of Texas at Austin

## License

This project was developed for a Human Signals course at The University of Texas at Austin.
