# 📰 AG News Classification using CNN (NLP Project)

## 🚀 Project Overview
This project implements a **Text Classification model** using a **Convolutional Neural Network (CNN)** to classify news articles into 4 categories:

- 🌍 World  
- 🏅 Sports  
- 💼 Business  
- 🔬 Sci/Tech  

The model is trained on the **AG News dataset** from Kaggle.

---

## 📊 Dataset
- Source: AG News Dataset (Kaggle)
- Size: ~120,000 training samples + 7,600 test samples
- Features:
  - Title
  - Description
  - Label (4 classes)

---

## 🧠 Model Architecture

The CNN model includes:

- Embedding Layer (Word representation)
- 1D Convolution Layer (Feature extraction)
- Global Max Pooling
- Fully Connected Dense Layer
- Dropout (to reduce overfitting)
- Softmax Output Layer

---

## ⚙️ Tech Stack

- Python 🐍
- TensorFlow / Keras
- Pandas / NumPy
- Scikit-learn
- Google Colab

---

## 📈 Performance

| Metric | Score |
|------|--------|
| Training Accuracy | ~96% |
| Validation Accuracy | ~90% |
| Test Accuracy | ~89–91% |

---

## 🔥 Key Features

- End-to-End NLP pipeline
- Text preprocessing & tokenization
- CNN-based text classification
- Multi-class classification (4 classes)
- Overfitting control using Dropout + EarlyStopping

---

## 📌 How to Run

```bash
pip install -r requirements.txt
