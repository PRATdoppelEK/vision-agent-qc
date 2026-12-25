# vision-agent-qc 🔍

> **Battery Cell Visual Quality Control with Multi-Agent Architecture**
> CNN-based defect detection · A2A-style agent messaging · Cross-session Memory · QC pipeline prototype (synthetic data)

---

> **📌 About this repo:** This is a showcase repo — write-up, architecture, and results only. The full implementation lives in a private core repo (kept private to protect the code and as a backup) and is available for a live walkthrough on request, e.g. in an interview.

---

## 🎯 What This Is

A visual quality control prototype for battery cell manufacturing, trained and tested on synthetic images. Multiple specialized agents communicate through an **A2A-style typed message protocol** (own schema, in-process — inspired by Agent-to-Agent, not the Google A2A spec) to inspect, remember, decide, and learn from every cell that passes through the line.

| Gap Covered | How |
|---|---|
| **Computer Vision** | CNN defect detection on a simulated cell-production scenario (synthetic images) |
| **CNNs** | Custom PyTorch CNN — Conv2D, BatchNorm, MaxPool, 5-class output |
| **Multi-Agent orchestration** | 4 agents with explicit A2A message routing |
| **Multi-Turn / Memory / Drift** | Memory Agent tracks history across sessions, detects batch drift |
| **A2A-style messaging** | Own typed message schema — every agent interaction is a structured message |
| **Agentic Benchmarks** | Per-class precision/recall/F1 evaluation on test set |

---

## 📸 Screenshots

### Synthetic Data Generator — 5 Defect Classes
![Data Generator](screenshots/data_generator.png)

### CNN Training — 50 Epochs on Apple M2 (MPS)
![CNN Training](screenshots/cnn_training.png)

### Multi-Agent Pipeline — A2A Message Flow
![Pipeline A2A](screenshots/pipeline_a2a.png)

### Benchmark Results — 98.8% Accuracy on Synthetic Test Set
![Benchmarks](screenshots/benchmarks.png)

### Streamlit Dashboard — Pipeline Overview & A2A Flow
![Dashboard 1](screenshots/dashboard_1.png)

### Streamlit Dashboard — Defect Distribution & Decisions
![Dashboard 2](screenshots/dashboard_2.png)

### Streamlit Dashboard — Memory Agent, CNN Metrics & Drift Detection
![Dashboard 3](screenshots/dashboard_3.png)

---

## 🏗️ Architecture

```
CAMERA / IMAGE INPUT (128x128 RGB)
        ↓
┌─────────────────────────────────────┐
│         VISION AGENT                │
│  CNN inference → defect class +     │
│  confidence + per-class probs       │
└────────────┬────────────────────────┘
             ↓  A2A: defect_detected
┌─────────────────────────────────────┐
│         MEMORY AGENT                │
│  Cross-session history store        │
│  Rolling defect rate per batch      │
│  Recurring pattern detection        │
│  Defect-rate alert: rate > 40%      │
└────────────┬────────────────────────┘
             ↓  A2A: history_summary
┌─────────────────────────────────────┐
│         DECISION AGENT              │
│  PASS / FAIL / REINSPECT            │
│  Considers: defect + confidence +   │
│  batch history + drift + patterns   │
└────────────┬────────────────────────┘
             ↓  A2A: decision_made
┌─────────────────────────────────────┐
│         FEEDBACK AGENT              │
│  Human corrections stored           │
│  Retraining queue built             │
│  Correction → Memory Agent update   │
└─────────────────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│         STREAMLIT DASHBOARD         │
│  Live inspection feed               │
│  A2A message flow visualization     │
│  Defect heatmap by batch            │
│  Drift detection charts             │
│  CNN benchmark metrics              │
└─────────────────────────────────────┘
```

---

## 📦 Project Structure

```
vision-agent-qc/
├── data/
│   └── data_generator.py         # Generates synthetic battery cell images
│
├── models/
│   ├── cnn_defect_detector.py    # CNN architecture (PyTorch)
│   └── train.py                  # Training script with early stopping
│
├── a2a/
│   ├── protocol.py               # A2A message schema + factory functions
│   └── router.py                 # Agent-to-agent message router + log
│
├── agents/
│   ├── vision_agent.py           # Agent 1 — CNN inference
│   ├── memory_agent.py           # Agent 2 — cross-session history + drift
│   ├── decision_agent.py         # Agent 3 — PASS/FAIL/REINSPECT logic
│   └── feedback_agent.py         # Agent 4 — human corrections + retraining
│
├── pipeline/
│   └── orchestrator.py           # Wires all agents + runs batch inspection
│
├── benchmarks/
│   └── eval.py                   # Per-class precision/recall/F1 evaluation
│
├── dashboard/
│   └── app.py                    # Streamlit monitoring dashboard
│
├── screenshots/                  # Project screenshots
├── results/                      # Pipeline outputs (gitignored)
│   ├── decisions.jsonl
│   ├── corrections.jsonl
│   ├── retrain_queue.jsonl
│   ├── inspection_history/
│   ├── message_log/
│   └── benchmark_results.json
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| Deep Learning | PyTorch 2.6 (MPS — Apple M2) |
| Computer Vision | Custom CNN + OpenCV + PIL |
| Multi-Agent | Pure Python A2A protocol |
| Dashboard | Streamlit |
| Data | Synthetic battery cell images (5 defect classes) |

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/PRATdoppelEK/vision-agent-qc.git
cd vision-agent-qc

# Install
pip install -r requirements.txt

# Step 1: Generate synthetic training data (2750 images)
python data/data_generator.py

# Step 2: Train the CNN
python models/train.py

# Step 3: Run the full agent pipeline
python pipeline/orchestrator.py

# Step 4: Evaluate
python benchmarks/eval.py

# Step 5: Launch dashboard
streamlit run dashboard/app.py
```

---

## 📊 Results

| Metric | Value |
|---|---|
| Test Accuracy | **98.8%** |
| Macro F1 | **0.988** |
| Avg Confidence | **0.985** |
| High Conf Rate (≥0.80) | **98.4%** |
| Total Test Samples | 250 (synthetic images) |
| A2A Messages (per batch) | 50 |
| Training Epochs | 50 |
| Best Val Loss | 0.0346 |

---

## 🤖 A2A Protocol

Every agent communicates via typed A2A messages:

```python
{
    "msg_id":     "a3f9d12b-4c8e",
    "msg_type":   "defect_detected",
    "sender":     "vision_agent",
    "receiver":   "memory_agent",
    "session_id": "session_20260628_183000",
    "payload": {
        "cell_id":      "cell_batch001_0042",
        "defect_class": "scratch",
        "confidence":   0.91,
        "probabilities":{"ok": 0.04, "scratch": 0.91, ...},
        "batch_id":     "batch001"
    },
    "timestamp":  "2026-06-28T18:30:00.123456"
}
```

---

## 🔋 Defect Classes

| Class | Description | Visual |
|---|---|---|
| `ok` | Clean cell — no defects | Uniform metallic surface |
| `scratch` | Linear surface scratches | Thin bright/dark lines |
| `dent` | Physical deformation | Circular shadow + highlight |
| `contamination` | Electrolyte stains | Brownish/yellowish blobs |
| `edge_fault` | Damaged cell edge | Dark irregular border damage |

---

## 🧠 Memory Agent — Multi-Turn / Drift Detection

The Memory Agent persists inspection history across sessions:

- **Rolling window**: tracks last 20 inspections per batch
- **Defect rate**: alerts when batch defect rate exceeds 40%
- **Recurring patterns**: flags when one defect type dominates a batch
- **Cross-session**: history survives process restarts (JSONL store)

---

## 📊 CNN Architecture

```
Input: (B, 3, 128, 128)
  → ConvBlock(32):  Conv2D(3→32, k=3) + BN + ReLU + MaxPool → (B, 32, 64, 64)
  → ConvBlock(64):  Conv2D(32→64)     + BN + ReLU + MaxPool → (B, 64, 32, 32)
  → ConvBlock(128): Conv2D(64→128)    + BN + ReLU + MaxPool → (B, 128, 16, 16)
  → ConvBlock(256): Conv2D(128→256)   + BN + ReLU           → (B, 256, 16, 16)
  → AdaptiveAvgPool2d(4, 4)                                  → (B, 256, 4, 4)
  → Flatten → FC(4096→512) → ReLU → Dropout(0.4) → FC(512→5)
Output: (B, 5) logits
Parameters: ~2.5M (the FC 4096→512 layer alone is ~2.1M)
```

---

## 📅 Build Status

| Component | Status |
|---|---|
| Synthetic data generator | ✅ Done |
| CNN architecture + training | ✅ Done |
| A2A protocol + router | ✅ Done |
| Vision Agent | ✅ Done |
| Memory Agent (multi-turn + drift) | ✅ Done |
| Decision Agent | ✅ Done |
| Feedback Agent | ✅ Done |
| Pipeline orchestrator | ✅ Done |
| Benchmark evaluation | ✅ Done |
| Streamlit dashboard | ✅ Done |

---

## 👤 Author

**Prateek Gaur** — ML Engineer, Munich
GitHub: [@PRATdoppelEK](https://github.com/PRATdoppelEK)

---

## 📄 License

© 2026 Prateek Gaur. All rights reserved.

This repository is public so that employers and clients can view my work. Please ask before copying or reusing any part of it.
