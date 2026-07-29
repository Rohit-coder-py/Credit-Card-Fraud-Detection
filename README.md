<div align="center">

# 🛡️ Fraud Sentinel
### *AI-Powered Credit Card Fraud Detection, Built on PyTorch*

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=C9A227&center=true&vCenter=true&width=650&lines=Neural+Network+Fraud+Scoring+%F0%9F%A7%A0;99.6%25+Accuracy+%C2%B7+0.907+ROC-AUC+%F0%9F%93%88;Real-Time+Streamlit+Dashboard+%E2%9A%A1;Built+with+PyTorch+%2B+Scikit-Learn+%F0%9F%94%A5" alt="Typing SVG" />

<br>

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.30+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-Portfolio_Project-8A2BE2?style=for-the-badge)](#-disclaimer)

<br>

### 🚀 [**LIVE DEMO — Try It Out Now →**](https://credit-card-fraud-detection-pytorch.streamlit.app/)

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="500">

</div>

---

## ✨ What Is This?

**Fraud Sentinel** is an end-to-end machine learning project that detects fraudulent credit card transactions using a **custom PyTorch neural network**, wrapped in a sleek, dark-themed, animated **Streamlit** web app. From raw transaction data to a live-scoring dashboard — this repo covers the *entire* ML lifecycle: EDA → preprocessing → training → evaluation → deployment.

> 💡 **TL;DR** — Feed it a transaction, it tells you the fraud probability in real time, with a full analytics + model-performance suite baked in.

<br>

## 🎯 Key Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🧠 Smart Modeling
- Custom **PyTorch** feed-forward neural network
- `11 → 16 → 8 → 1` architecture with ReLU activations
- Trained on real-world imbalanced fraud data
- Full `scikit-learn` preprocessing pipeline (encoding + scaling)

</td>
<td width="50%" valign="top">

### 🎨 Immersive Dashboard
- 5-page **Streamlit** app: `Overview · Predict · Analytics · Model Performance · About`
- Custom dark "vault" theme with gold / emerald / oxblood accents
- Animated live-transaction ticker & glowing metric cards
- Google Fonts: *Cormorant Garamond* + *JetBrains Mono* + *Inter*

</td>
</tr>
</table>

<br>

## 📊 Model Performance

<div align="center">

| Metric | 🟢 Legitimate | 🔴 Fraud |
|:---:|:---:|:---:|
| **Precision** | `99.65%` | `73.33%` |
| **Recall** | `99.94%` | `32.84%` |

### 🏆 `Accuracy: 99.58%`  ·  `ROC-AUC: 0.907`  ·  `F1 (Fraud): 0.454`

</div>

> ⚠️ **Honest read:** Fraud makes up only **0.52%** of transactions in the test set (268 of 50,942). On such a heavily imbalanced dataset, raw accuracy is a vanity metric — **ROC-AUC and fraud-class recall/precision are what actually matter.** Full breakdown lives on the app's **Model Performance** page.

<br>

<div align="center">
<img src="images/07_roc_curve.png" width="45%">
<img src="images/06_confusion_matrix.png" width="45%">
</div>

<br>

## 🖼️ Exploratory Data Analysis

<div align="center">
<img src="images/01_target_distribution.png" width="45%">
<img src="images/02_amount_distribution.png" width="45%">
<img src="images/03_category_fraud_rate.png" width="45%">
<img src="images/04_state_fraud_rate.png" width="45%">
<img src="images/05_correlation_heatmap.png" width="70%">
</div>

<br>

## 🧩 Architecture

```
Input (11 features)
        │
   ┌────▼────┐
   │ Linear  │  11 → 16
   │  ReLU   │
   └────┬────┘
   ┌────▼────┐
   │ Linear  │  16 → 8
   │  ReLU   │
   └────┬────┘
   ┌────▼────┐
   │ Linear  │  8 → 1  (fraud logit)
   └─────────┘
```

**Input features:** `merchant` · `category` · `amt` · `city` · `state` · `lat` · `long` · `city_pop` · `job` · `merch_lat` · `merch_long`

<br>

## ⚡ Quick Start

### 🔧 Run Locally

```bash
git clone <this-repo-url>
cd "Credit Card Fraud Detection"
pip install -r requirements.txt
streamlit run app.py
```

Then open **`http://localhost:8501`** in your browser 🎉

### ☁️ Deploy on Streamlit Community Cloud

1. Push this folder to a GitHub repo
2. Go to [share.streamlit.io](https://share.streamlit.io) → **New app**
3. Point it at your repo/branch, set main file to `app.py`
4. Hit **Deploy** — `requirements.txt` and `.streamlit/config.toml` are already configured ✅

<br>

## 📁 Project Structure

```
Credit Card Fraud Detection/
├── app.py                  # 🎛️  Full app — UI, model loading, inference logic
├── requirements.txt        # 📦  Dependencies
├── .streamlit/config.toml  # 🌑  Dark theme config
├── data/                   # 🗃️  Cleaned dataset + source link
├── models/                 # 🧠  Trained weights + encoder/scaler artifacts
├── images/                 # 📊  EDA & evaluation charts
└── notebooks/              # 📓  Full training notebook (EDA + train + eval)
```

<br>

## 🛠️ Tech Stack

<div align="center">

`PyTorch` &nbsp;·&nbsp; `Scikit-learn` &nbsp;·&nbsp; `Pandas` &nbsp;·&nbsp; `NumPy` &nbsp;·&nbsp; `Streamlit` &nbsp;·&nbsp; `Matplotlib` &nbsp;·&nbsp; `Seaborn` &nbsp;·&nbsp; `Joblib`

</div>

<br>

## 📚 Dataset

Sourced from Kaggle: **[Credit Card Fraud Dataset](https://www.kaggle.com/datasets/dhruvb2028/credit-card-fraud-dataset)** — see `data/data.md` for details.

<br>

## ⚠️ Disclaimer

> This is a **portfolio / educational project**, not a certified or production-grade fraud-detection system. Do not use it to make real financial or security decisions.

<br>

---

<div align="center">

### 🌟 If you found this project interesting, consider giving it a star!

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="100">

**Made with 🧠 PyTorch, ☕ persistence, and a lot of 📉 imbalanced data**

</div>
