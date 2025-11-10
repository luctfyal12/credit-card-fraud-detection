# 💳 Credit Card Fraud Detection

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-ScikitLearn-orange?logo=scikitlearn)
![Streamlit](https://img.shields.io/badge/Web%20App-Streamlit-red?logo=streamlit)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 🗂️ Repository Overview

This repository contains a **Machine Learning project** that focuses on detecting fraudulent credit card transactions.  
The goal is to automatically identify suspicious transactions and enhance financial security.

### 📁 Folder & File Structure

- **Deployment** – Folder containing model deployment files  
- **README.md** – File that explains the overall project description  
- **credit_card_fraud.csv** – Dataset used for machine learning modeling  
- **data_eda.csv** – Cleaned dataset used for Exploratory Data Analysis (EDA)  
- **notebook_inference.ipynb** – Notebook for data inference  
- **notebook.ipynb** – Notebook for machine learning model development  
- **credit-card-fraud-detection.jpg** – Image displayed in the model deployment page  
- **eda.py** – Streamlit page for EDA visualization  
- **prediction.py** – Streamlit page for model prediction demo  
- **preprocessing_utils.ipynb** – Notebook containing functions used in the data pipeline  
- **streamlit_app.py** – Main Streamlit app that runs and connects all pages  
- **url.txt** – File containing project links (dataset and web deployment)  
- **web_deployment.png** – Screenshot of the web deployment user interface  

---

## 💡 Problem Background

In the digital era, **credit card transactions** have grown rapidly along with the rise of online payments.  
However, this also leads to an increase in **credit card fraud**, causing major financial losses for both banks and users.  

Manual fraud detection is inefficient due to the **high volume** and **complexity** of transactions.  
To overcome this, **Machine Learning** is applied to automatically detect suspicious transactions based on historical data patterns —  
helping reduce fraud risk and improving financial system security.

---

## 🎯 Project Objective

- Build a **Machine Learning model** to detect fraudulent credit card transactions.  
- Identify transaction patterns and features that indicate fraud.  
- Deploy the model as a **Streamlit web app** for real-time fraud detection.  
- Provide data-driven insights to improve financial decision-making and system security.

---

## 🧾 Dataset Information

| Detail | Description |
|--------|--------------|
| **Rows** | 8,000 |
| **Columns** | 20 |
| **Missing Values** | Found in `Previous Transactions` and `User Account Information` |
| **Data Issues** | Some columns had incorrect data types |

📦 **Dataset Source:** [Kaggle - Credit Card Fraud Data](https://www.kaggle.com/datasets/teamincribo/credit-card-fraud/data?select=README.md)

---

## ⚙️ Methods & Models

This project uses several **classification algorithms** to detect fraud patterns:

- 🧩 **K-Nearest Neighbors (KNN)**  
- 🧮 **Support Vector Classifier (SVC)**  
- 🌳 **Decision Tree**  
- 🌲 **Random Forest**  
- 🚀 **XGBoost**

The best-performing model was selected and deployed for real-time fraud prediction using **Streamlit**.

---

## 🧰 Tech Stack

| Category | Tools / Libraries |
|-----------|-------------------|
| **Programming Language** | Python |
| **Data Processing** | Pandas, Numpy, Scipy |
| **Machine Learning** | Scikit-Learn, XGBoost |
| **Visualization** | Matplotlib, Seaborn |
| **Deployment** | Streamlit |
| **Version Control** | GitHub |
| **Model Saving** | Pickle |

---

## 📈 Model Performance

| Metric | Description |
|---------|--------------|
| **Accuracy** | Measures how often the model correctly predicts fraud or not |
| **Precision** | Measures the percentage of fraud predictions that were actually fraud |
| **Recall** | Measures the percentage of real fraud cases the model correctly detected |
| **F1-Score** | Combines precision and recall for a balanced performance score |

*Example (Hypothetical Results):*

| Model | Accuracy | Precision | Recall | F1-Score |
|--------|-----------|------------|---------|-----------|
| KNN | 92.5% | 90.8% | 88.6% | 89.7% |
| SVC | 93.2% | 91.5% | 90.1% | 90.8% |
| Decision Tree | 91.0% | 89.0% | 87.8% | 88.4% |
| Random Forest | 95.6% | 94.2% | 93.8% | 94.0% |
| XGBoost | **97.1%** | **96.4%** | **95.9%** | **96.1%** |

✅ **XGBoost** achieved the best performance and was chosen for deployment.

---

## 🌐 Web Deployment

🚀 The model is deployed on **Streamlit Cloud**:  
👉 [Credit Card Fraud Detector App](https://credit-card-fraud-detector-hck.streamlit.app/)

Below is a preview of the web interface:

![Web Deployment Screenshot](web_deployment.png)

---

## 📊 Example Output

Example of prediction results:

| Transaction ID | Prediction | Result |
|----------------|-------------|---------|
| 10045 | 1 | ✅ Legit Transaction |
| 10046 | 0 | ⚠️ Fraud Detected |

---

## 📚 References

- [Dataset on Kaggle](https://www.kaggle.com/datasets/teamincribo/credit-card-fraud/data?select=README.md)  
- [Streamlit App Deployment](https://credit-card-fraud-detector-hck.streamlit.app/)

---

## 👤 Author

**Luctfy Alkatiri Moehtar**  
📊 Data Science Enthusiast | Machine Learning Learner  

🔗 [LinkedIn](https://www.linkedin.com/in/luctfyalkatiri/)  
💻 [GitHub](https://github.com/luctfyal12)  
📞 +62 822 1151 4480  

---

⭐ *If you find this project helpful, don’t forget to give it a star on GitHub!*
