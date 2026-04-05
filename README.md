# 🧠 Smart Review Analyzer using NLP

## 📌 Overview
This project applies Natural Language Processing (NLP) techniques to analyze customer reviews from the restaurant industry. The goal is to understand customer satisfaction and extract meaningful business insights from textual data.

---

## 🎯 Objectives
- Classify customer reviews into **positive** and **negative** sentiment
- Identify key factors influencing customer satisfaction
- Extract actionable insights for business improvement

---

## 📊 Dataset
- Source: European Restaurant Reviews dataset  
- Size: 1500+ customer reviews  
- Features used:
  - Review (text)
  - Sentiment (positive/negative)

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Text cleaning (lowercasing, removing punctuation)
- Removing unnecessary characters
- Handling missing values

### 2. Feature Engineering
- Converted text into numerical features using **TF-IDF vectorization**

### 3. Model Building
- Logistic Regression classifier
- Used **class_weight='balanced'** to handle imbalanced dataset

### 4. Evaluation
- Accuracy: **95.6%**
- F1-score:
  - Negative: **0.87**
  - Positive: **0.97**

---

## 📈 Results

### Confusion Matrix
