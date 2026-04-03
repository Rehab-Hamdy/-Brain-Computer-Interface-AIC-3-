# 🧠 Brain-Computer Interface (BCI) using EEG Signals

🚀 AI-powered Brain–Computer Interface system for classifying EEG signals using Motor Imagery (MI) and Steady-State Visual Evoked Potentials (SSVEP).

🏆 **Achievement:** Ranked **7th place out of 215 teams** in **MTC–AIC-3 Competition (2025)**

---

## 📌 Overview

Brain-Computer Interfaces (BCIs) enable direct communication between the human brain and external devices without physical movement.

In this project, we developed a complete pipeline to:
- Process raw EEG signals
- Extract meaningful features
- Classify brain activity
- Enable real-time control applications

---

## 🧠 BCI Paradigms

### 1. Motor Imagery (MI)
- Users imagine movements (e.g., left vs right hand)
- EEG patterns are classified into:
  - Left Hand
  - Right Hand

### 2. SSVEP (Steady-State Visual Evoked Potentials)
- Users focus on flickering stimuli
- Brain signals synchronize with stimulus frequency
- Used for multi-class control:
  - Forward / Backward / Left / Right

---

## ⚙️ Methodology

### 🔹 Motor Imagery Pipeline
- Bandpass Filter: 8–30 Hz (Butterworth)
- Feature Extraction: Common Spatial Patterns (CSP)
- Normalization: StandardScaler
- Classifier: K-Nearest Neighbors (KNN)

### 🔹 SSVEP Pipeline
- Bandpass Filter: 6–15 Hz
- Channel Selection: PZ, PO7, OZ, PO8
- Feature Extraction: Canonical Correlation Analysis (CCA)
- Classifier: Random Forest

---

## 🤖 Models & Experiments

### Motor Imagery Results

| Model | Type | Accuracy |
|------|------|---------|
| CNN | Deep Learning | 50% |
| EEGNet | Deep Learning | 55% |
| LSTM | Deep Learning | 57% |
| CNN + GRU | Deep Learning | 56% |
| XGBoost | ML | 72% |
| **KNN (Best)** | ML | **72%** |

---

### SSVEP Results

| Model | Type | Accuracy |
|------|------|---------|
| Logistic Regression | ML | 40% |
| SVM | ML | 40% |
| XGBoost | ML | 42% |
| **Random Forest (Best)** | ML | **52%** |

---

## 📊 Key Results

- ✅ Best MI Model: **KNN → 72% Accuracy**
- ✅ Best SSVEP Model: **Random Forest → 52% Accuracy**
- 🔍 Traditional ML outperformed deep learning due to:
  - Small dataset
  - Noisy EEG signals

---

## ⚠️ Challenges

- EEG signals are:
  - Noisy
  - High-dimensional
  - Subject-dependent
- Limited dataset size
- Real-time constraints
- Variability across users and sessions

---

## 💡 Key Insights

- Lightweight models (KNN, RF) perform better on small datasets
- Deep learning requires:
  - More data
  - Better preprocessing
- Feature engineering is critical in EEG tasks

---

## 🚀 Future Work

- Improve preprocessing (artifact removal)
- Apply data augmentation
- Use transfer learning
- Deploy real-time BCI system
- Build user-friendly interface (Web / App)

---

## 🛠️ Tech Stack

- Python
- NumPy / Pandas
- Scikit-learn
- MNE (EEG processing)
- Deep Learning (CNN, LSTM, EEGNet)

---

## 👥 Team

- Rehab Hamdy  
- Mahmoud Osama  
- Aya Mohamed  
- Abdelrahman Emam  
- Rawan Hesham  

👨‍🏫 Supervised by: Dr. Amr S. Ghoneim  

---

## 📚 Reference

This project is based on EEG signal analysis for BCI systems using MI and SSVEP paradigms. :contentReference[oaicite:0]{index=0}

---

## ⭐ Why This Project Matters

This project demonstrates:
- Real-world AI application (BCI systems)
- Signal processing + Machine Learning integration
- Handling noisy, complex data
- Research + engineering mindset
