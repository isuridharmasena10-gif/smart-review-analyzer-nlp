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
<img width="803" height="349" alt="image" src="https://github.com/user-attachments/assets/a17987ff-1e8a-4899-bae7-6f1efcc49821" />
<img width="582" height="311" alt="image" src="https://github.com/user-attachments/assets/806f411f-34bf-48a2-b7ca-513711f9fcc3" />
<img width="815" height="538" alt="image" src="https://github.com/user-attachments/assets/381a523f-c0e1-4e9e-8bc0-7aa66d77444b" />

### Confusion Matrix
<img width="211" height="86" alt="image" src="https://github.com/user-attachments/assets/276e399a-6390-4c1d-b828-2ee32d509369" />


### Key Findings
- Service quality is the most critical factor influencing customer satisfaction  
- Positive reviews highlight:
  - Food quality  
  - Friendly staff  
  - Overall experience  
- Negative reviews highlight:
  - Service delays  
  - Staff behavior issues  
  - Pricing concerns  

---

## 📊 Visualizations
- Word Cloud for all reviews  
- Word Cloud for positive vs negative reviews  
- Issue distribution charts  

---

## 🛠️ Tools & Technologies
- Python  
- Pandas  
- Scikit-learn  
- Matplotlib  
- WordCloud  

---

## 💡 Business Impact
This project demonstrates how NLP can be used to:
- Understand customer feedback at scale  
- Identify service issues  
- Support data-driven decision making in service industries  

---

## 🚀 Future Improvements
- Implement deep learning models (BERT, LSTM)
- Add real-time review analysis system
- Deploy as a web application

---

## 🔗 Author
BSc (Hons) Applied Statistics Student  
Aspiring Data Scientist | NLP Enthusiast
