# Quick Start Guide

## 1. Setup

Clone the repository:
```bash
git clone https://github.com/yourusername/honeypot-detection.git
cd honeypot-detection
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## 2. Prepare Data

Place your Cowrie JSON log files in a `logs/` directory:
```
honeypot-detection/
├── logs/
│   ├── cowrie.json.2024-01-01
│   ├── cowrie.json.2024-01-02
│   └── ...
├── Honeypot.ipynb
└── README.md
```

The notebook expects files matching the pattern `cowrie.json*` in the `./logs/` directory.

**Expected Cowrie Log Format (JSONL):**
```json
{"timestamp": "2024-01-01T12:00:00.000000+00:00", "session": "abc123", "eventid": "cowrie.login.failed", "peerIP": "192.168.1.1", "username": "admin", "password": "password"}
```

## 3. Run the Analysis

```bash
jupyter notebook Honeypot.ipynb
```

Execute all cells in order (Kernel → Run All Cells).

**Processing time:** ~40 seconds for typical honeypot datasets

## 4. Expected Output

The notebook produces:
- Data quality and schema validation
- Session-level feature engineering
- Clustering analysis with elbow method
- Anomaly detection results with confusion matrix
- Per-cluster behavior summary
- Top suspicious sessions ranked by anomaly score

## 5. Key Results

Model performance on test set:
- **Accuracy:** 99.72%
- **F1 Score:** 0.9273
- **Precision:** 90.32%
- **Recall:** 95.26%
- **ROC-AUC:** 0.995

## Customization

To adjust parameters:

**Cell 11** (Evaluation):
- `metric_sample_size`: Sample size for clustering metrics (default: 10,000)
- `threshold_steps`: Number of threshold candidates to evaluate (default: 35)

**Cell 9** (Clustering):
- `max_k`: Maximum clusters to test (default: 8)

**Cell 7** (Feature Engineering):
- Modify `keyword_pattern` to adjust suspicious command detection

## Troubleshooting

**No logs found:** Verify `logs/` directory exists and contains `cowrie.json*` files

**Missing columns:** Check Cowrie log schema matches expected fields (peerIP, username, input, eventid, etc.)

**Memory issues:** Reduce `metric_sample_size` in Cell 11 if dataset is very large

## Notes

- Time-based train/test split (80/20) to prevent data leakage
- All anomaly scores are normalized (negative = more anomalous)
- Tuned threshold optimized via F1-score grid search
- K-means initialized with 10 restarts for stability
