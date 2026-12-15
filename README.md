# Detecting Cyberattacks in IoT Network Traffic

## Overview
IoT devices—such as cameras, sensors, and smart home hardware—are often poorly secured and frequently targeted by cyberattacks like DDoS floods. Effective intrusion detection systems must catch high-impact attacks quickly without overwhelming operators with false alarms.

This project applies unsupervised and supervised machine learning to IoT network flow data to answer four core questions:
1. Can PCA trained on normal traffic alone flag cyberattacks as anomalies?
2. How well can supervised models classify specific attack categories?
3. How well can a model distinguish malicious traffic from benign traffic?
4. Which attack types are hardest to detect, and why?

---

## Repository Contents
* `Final Project.ipynb` — Complete Jupyter Notebook containing data exploration, preprocessing, PCA anomaly detection, and supervised modeling.
* `Final Project.pdf` — Static PDF export of the notebook and its outputs.
* `Group 4 Project Presentation.pdf` — Summary presentation slides for the project.
* `ciciot2023_subset.csv` — 1% stratified/random working sample (466,864 flows) derived from CICIoT2023.

---

## Dataset & Preprocessing

### Source
The data comes from the **CICIoT2023** dataset published by the Canadian Institute for Cybersecurity (University of New Brunswick), which captures real cyberattacks executed against an IoT network topology alongside normal background device traffic.

Because the full dataset spans ~13 GB across 168 CSV files (~46.7 million flows), this project uses a 1% random sample (`frac=0.01`) combined into **`ciciot2023_subset.csv`** (**466,864 rows × 48 columns**, with zero missing values). Each row represents summary statistics aggregated over a burst of network packets.

### Attack Categories & Class Imbalance
Granular labels (`attack_type`) are preserved alongside 8 consolidated categories (`attack_category`):

| Attack Category | Flow Count | Share (%) |
| :--- | ---: | ---: |
| **DDoS** | 339,835 | 72.79% |
| **DoS** | 80,888 | 17.33% |
| **Mirai** | 26,424 | 5.66% |
| **Benign** | 10,856 | 2.33% |
| **Spoofing** | 4,948 | 1.06% |
| **Recon** | 3,551 | 0.76% |
| **Web-Based** | 227 | 0.05% |
| **BruteForce** | 135 | 0.03% |

Because `DDoS` accounts for ~73% of all records, accuracy alone is misleading. Models are evaluated primarily using **Macro F1** (weighting all classes equally) and **per-class recall**.

### Feature Engineering
* **Dropped redundant/near-constant features:** `Srate` (duplicate of `Rate`), `IAT`, `Number`, and `Weight` (alongside label columns `attack_type` and `attack_category`), leaving **42 traffic features**.
* **Skew reduction & scaling:** Highly right-skewed features (such as `Rate`, `Header_Length`, and `Covariance`) are transformed with `log1p` and standardized using `StandardScaler` fit strictly on training splits to prevent data leakage.

---

## Methodology & Key Findings

### 1. Unsupervised Anomaly Detection (PCA)
* **Baseline Pitfall:** Fitting PCA (80% variance retained) on the full dataset causes the model to treat dominant DDoS/DoS floods as normal traffic and flag 100% of `Benign` flows as anomalies.
* **Benign-Only PCA:** Training PCA exclusively on 70% of `Benign` flows and setting the anomaly cutoff at the 95th percentile of benign test reconstruction error (5% false-positive rate) achieves:
  * **High detection on volumetric attacks:** Catches **98.1%** of `DDoS`, **96.1%** of `Mirai`, and **91.2%** of `DoS`.
  * **Low detection on subtle attacks:** Catches **44.0%** of `Recon`, **32.2%** of `Spoofing`, **25.2%** of `BruteForce`, and **23.8%** of `Web-Based`.

### 2. Supervised Multi-Class Classification
* **Data Splitting:** Stratified 80/20 train/test split (373,491 train / 93,373 test), with the training set split 80/20 again into 298,792 fitting flows and 74,699 validation flows.
* **Neural Network (`266 → 128 → 8`):** Feedforward network with ReLU hidden layers, softmax output, Adam optimizer (batch size 512), and `EarlyStopping` (`patience=5` on validation loss).
  * **Strong classes:** Reaches **~90.3%–90.6%** overall validation accuracy with strong F1-scores on `Mirai` (~0.99), `DDoS` (~0.94), and `Benign` (~0.85–0.86).
  * **Hardest classes:** `BruteForce` and `Web-Based` remain the hardest attacks to identify due to extreme sample scarcity (0.03% and 0.05% of the dataset) and packet-level similarity to normal and reconnaissance traffic.

---

## How to Run
1. Clone the repository and navigate to the project folder:
   ```bash
   git clone <your-repo-url>
   cd Group-4
