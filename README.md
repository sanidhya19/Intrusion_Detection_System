# Intrusion Detection System (NSL-KDD)

Binary intrusion detection on the **NSL-KDD** dataset: each network connection is classified as **normal** or **attack**. Four models are trained on the official training set and evaluated on the official test set, which contains **17 attack types that never appear in training**. The main question is how well supervised models detect attacks they have never seen.

## Key findings

- **The best model, a Decision Tree, reaches 81.4% accuracy and catches 70.3% of attacks with a 3.9% false-alarm rate.**
- **Every model catches far fewer unseen attack types than known ones:** 30–44% recall on unseen types vs. 75–81% on known types.
- **Validation accuracy is misleading here.** The LSTM scores 99.6% on a validation set drawn from the training file, but 79.2% on the test set. The gap reflects the unseen attack types, not a training bug.
- **The Random Forest ranks attacks best (ROC-AUC 0.960) but catches the fewest at the default 0.5 threshold (63.1%).** Its scores order connections well; its threshold is too cautious for new attacks.
- **Three unseen attack types are never detected by the Decision Tree:** `snmpguess`, `mailbomb` and `snmpgetattack` (802 test rows). Their connection features look like normal SNMP and SMTP traffic.

## Dataset

[NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html), a cleaned version of KDD Cup 1999 (built from 1998 DARPA traffic). Each row is one connection with 43 columns:

| Columns | Meaning |
|---|---|
| 41 features | duration, protocol_type, service, flag, byte counts, error rates, host-based counts… |
| `label` | `normal` or an attack name (`neptune`, `guess_passwd`, `mscan`…) |
| `difficulty` | how many of 21 reference classifiers got the row right. **Not used as a feature or target.** |

| File | Rows | Use |
|---|---|---|
| `KDDTrain+.csv` | 125,973 | training |
| `KDDTest+.csv` | 22,543 | testing (12,833 attacks: 9,083 of known types, 3,750 of 17 unseen types) |

> The official `KDDTest+` has 22,544 rows. The copy in this repo has 22,543 (one `normal` row is missing), so test-set figures may differ very slightly from published results.

## Method

**Target:** `0` = normal, `1` = any attack.

**Preprocessing** (fitted on the training set only, then applied to the test set):
- `protocol_type`, `service` and `flag` are one-hot encoded (`handle_unknown="ignore"`).
- The 38 numeric features are standardized.
- This gives 122 features. `label` and `difficulty` are dropped from the inputs.

**Models:**

| Model | Setup |
|---|---|
| Decision Tree | scikit-learn, unrestricted depth |
| Random Forest | 100 trees |
| SVM | RBF kernel, C=10, balanced class weights, trained on a stratified 20,000-row sample of the training set (RBF training time grows quickly with data size) |
| LSTM | Keras: LSTM(64) → Dropout(0.2) → sigmoid output; balanced class weights; early stopping on a stratified 10% validation split from the training set; up to 20 epochs |

> Each connection is fed to the LSTM as a single timestep, so it does not model sequences. It behaves like a small gated feed-forward network. NSL-KDD does not provide connections as ordered per-host sequences.

**Evaluation:** the test set is used once, for final scoring only. Metrics are accuracy, attack recall (detection rate), false-alarm rate, attack precision, F1 for the attack class, ROC-AUC, and recall split by known vs. unseen attack types.

## Results (KDDTest+)

| Model | Accuracy | Attack recall | False-alarm rate | Attack precision | F1 (attack) | ROC-AUC | Missed attacks |
|---|---|---|---|---|---|---|---|
| Decision Tree | **0.814** | **0.703** | 0.039 | 0.960 | **0.811** | 0.832 | **3,813** |
| Random Forest | 0.779 | 0.631 | **0.027** | **0.969** | 0.765 | **0.960** | 4,730 |
| SVM | 0.780 | 0.639 | 0.033 | 0.962 | 0.768 | 0.882 | 4,633 |
| LSTM | 0.792 | 0.665 | 0.040 | 0.957 | 0.785 | 0.900 | 4,295 |

All models are precise (when they flag an attack, it is real about 96% of the time) but miss 30–37% of attacks. The Decision Tree's ROC-AUC is low relative to its accuracy because a fully grown tree outputs almost only 0/1 probabilities.

### Known vs. unseen attack types

| Model | Recall on known types (9,083 rows) | Recall on unseen types (3,750 rows) |
|---|---|---|
| Decision Tree | **0.811** | **0.442** |
| Random Forest | 0.770 | 0.295 |
| SVM | 0.752 | 0.366 |
| LSTM | 0.771 | 0.409 |

### Unseen attack types: Decision Tree recall

| Attack type | Test rows | Recall |
|---|---|---|
| mscan | 996 | 0.555 |
| apache2 | 737 | 0.672 |
| processtable | 685 | 0.236 |
| snmpguess | 331 | 0.000 |
| saint | 319 | 0.991 |
| mailbomb | 293 | 0.000 |
| snmpgetattack | 178 | 0.000 |
| httptunnel | 133 | 0.820 |
| named | 17 | 0.294 |
| ps | 15 | 0.400 |
| sendmail | 14 | 0.000 |
| xterm | 13 | 0.385 |
| xlock | 9 | 0.111 |
| xsnoop | 4 | 0.250 |
| sqlattack | 2 | 1.000 |
| udpstorm | 2 | 1.000 |
| worm | 2 | 0.000 |

Unseen attacks that resemble a known one are caught: `saint` is a scanner much like the known `satan` (99.1% recall). Attacks whose features look like ordinary traffic are missed entirely: `snmpguess`, `snmpgetattack` (SNMP requests) and `mailbomb` (SMTP volume).

Even among known types, two attacks are rare in training but common in test: `guess_passwd` (53 training rows vs. 1,231 test rows) and `warezmaster` (20 vs. 944). This limits known-type recall too.

## Limitations

- NSL-KDD is built from 1998 traffic. Attack types and traffic patterns are outdated, so results don't transfer directly to modern networks.
- The SVM is trained on a 20,000-row sample, not the full training set.
- The LSTM sees single connections, not sequences.
- All results use the default 0.5 decision threshold and a single random seed.

## How to run

1. Download `IDS1.ipynb`, `KDDTrain+.csv` and `KDDTest+.csv` from this repo.
2. Open the notebook in Google Colab or Jupyter, and put both CSV files in the same folder (in Colab, upload them in the Files panel).
3. Install the dependencies if needed:
   ```bash
   pip install pandas numpy scikit-learn tensorflow matplotlib seaborn
   ```
4. Run all cells in order.

## Possible extensions

- **Anomaly detection for unseen attacks:** train on normal traffic only (Isolation Forest, autoencoder) and compare unseen-attack recall with the supervised models.
- **Threshold tuning:** the Random Forest's ROC-AUC of 0.960 suggests a lower threshold could catch many more attacks for a small rise in false alarms.
- **Per-category results:** report recall for DoS, Probe, R2L and U2R separately.
- **Gradient boosting and cross-validated tuning** on the training set.
- **Explainability:** feature importance or SHAP, to show which features drive detection.
- **A modern dataset:** repeat the pipeline on CIC-IDS2017 or UNSW-NB15 using flow-based features.

## Tech stack

Python, pandas, NumPy, scikit-learn, TensorFlow/Keras, Matplotlib, seaborn
