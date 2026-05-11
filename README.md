# Honeypot Anomaly Detection

Machine learning-based analysis of SSH honeypot (Cowrie) logs to detect and classify attack sessions using Isolation Forest and KMeans clustering.

## Overview

This project analyzes honeypot authentication logs to identify malicious SSH sessions. It uses anomaly detection (Isolation Forest) combined with behavioral clustering to categorize attacker patterns.

**Key Results:**
- F1 Score: 0.9273 (tuned model)
- Accuracy: 99.72%
- Recall: 95.26%
- Precision: 90.32%

## Features

- **Data Cleaning**: Handles missing values, deduplication, timestamp validation
- **Feature Engineering**: Session-level aggregation with behavioral metrics
  - Login attempts and success rates
  - Command diversity and keywords
  - Temporal patterns (hour, day-of-week)
  - Session duration and activity rates
  
- **Clustering**: K-means segmentation for behavior profiling
- **Anomaly Detection**: Isolation Forest with optimized threshold tuning
- **Visualization**: PCA projection, confusion matrix, cluster analysis

## Installation

### Requirements
- Python 3.8+
- Jupyter Notebook (optional, for interactive analysis)

### Setup

```bash
git clone https://github.com/yourusername/honeypot-detection.git
cd honeypot-detection
pip install -r requirements.txt
```

## Data Format

Expects Cowrie JSON logs (JSONL format) with fields:
- `timestamp`: ISO 8601 format
- `session`: unique session ID
- `eventid`: event type (cowrie.login.success, cowrie.login.failed, cowrie.command.input)
- `peerIP` or `src_ip`: source IP address
- `username`: SSH username
- `password`: SSH password
- `input`: command executed

## Usage

### Interactive (Notebook)

```bash
jupyter notebook Honeypot.ipynb
```

Then update the data path in cell 2:
```python
log_dir = Path("path/to/your/logs")
```

### Performance

Full pipeline execution time: ~40 seconds (on typical hardware)
- Data loading and cleaning: ~8s
- Feature engineering: ~35s
- Clustering and anomaly detection: ~10s
- Model evaluation: ~10s

## Project Structure

```
honeypot-detection/
├── Honeypot.ipynb          # Main analysis notebook
├── requirements.txt        # Python dependencies
├── .gitignore             # Git ignore file
└── README.md              # This file
```

## Results Interpretation

### Anomaly Scores
- **Negative scores**: Higher likelihood of anomaly
- **Tuned threshold**: -0.098311 (optimized for F1 score)
- Predictions: Sessions below threshold → Malicious

### Cluster Analysis
- KMeans automatically selects optimal clusters (k=2-8)
- Each cluster shows distinct behavioral patterns
- Malicious rate per cluster helps identify attack types

### Classification Reports
- **IsolationForest_Default**: Standard contamination=0.05 threshold
- **IsolationForest_Tuned**: Optimized via F1-score sweep on train set

## Notes

- Assumes Cowrie honeypot log structure
- Time-based train/test split to prevent data leakage
- Feature scaling via StandardScaler for fair distance metrics
- Randomized clustering metrics use 10k sample for speed
- All operations vectorized with NumPy for efficiency

## License

MIT

## Author

Created as honeypot security analysis project
