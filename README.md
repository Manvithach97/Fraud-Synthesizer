#  Fraud Data Generation using GANs  
![GAN Illustration](gan.png)

![Python](https://img.shields.io/badge/Python-3.7+-blue?logo=python)  
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)  
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red?logo=keras)  
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)  
![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)

---

##  Overview  
Fraudulent transactions are **rare, sensitive, and difficult to collect** — making fraud detection a huge challenge in finance & banking.  

This project leverages **Generative Adversarial Networks (GANs)** 🤖 to **generate synthetic fraud data** that mimics real-world fraudulent transactions.  
 The synthetic data can be used to **train and test fraud detection models** more effectively.  

---

## Dataset  
We used the **[Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/sowmyakuruba/credit-card-fraud-detection/data)** from Kaggle.  
- File included: `Creditcard_dataset.csv`  

---

## Motivation  
- Fraud data is **highly imbalanced** (fraud cases are extremely rare).  
- GANs can **augment data** by generating realistic fraud samples.  
- Helps build **robust fraud detection models** with better generalization.  

---
## Steps to Run the Project

1 . Clone or download the repository and open it in VS Code.

2 . Create a virtual environment using python -m venv venv.

3 . Activate the environment (venv\Scripts\activate on Windows).

4 . Install dependencies: pip install tensorflow keras numpy pandas matplotlib scikit-learn xgboost.

5 . Download the Kaggle credit card fraud dataset.

6 . Place Creditcard_dataset.csv in the project root folder.

7 . Run data preprocessing using python data.py.

8 . Train the GAN model using python GAN_train.py.

9 . Generate synthetic fraud data using python synthetic_data.py.

10 . View outputs in synthetic_data.csv, synthetic_data_plot.html, and image folders.

---
## ⚙️ Requirements  
Make sure you have the following dependencies installed:  

```bash
Python >= 3.7
TensorFlow
Keras
NumPy
Pandas
Matplotlib
Scikit-learn
XGBoost


