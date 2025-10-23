# Android Malware Detection

A machine learning project that classifies Android applications as **benign** or **malicious** using a partial DrebinRed feature set (55 selected features).  
Implements adversarial-ML evaluation with the **SecML** framework, focusing on model robustness and explainability.

---

## 🧠 Overview
This project evaluates classical classifiers on a **trimmed DrebinRed dataset** for Android malware detection.  
It demonstrates the use of **SecML** for feature selection, robustness testing, and explainability visualization.  
The work simulates real-world malware classification and adversarial attack evaluation under resource constraints.

---

## ⚙️ Tech Stack
- **Python 3.10**
- **pandas**, **numpy**
- **scikit-learn**
- **SecML**
- **matplotlib**, **seaborn**
- **Jupyter Notebook**

---

## 📈 Key Steps
1. **Data Preparation** – loaded and cleaned the DrebinRed dataset (`drebinred.csv`) with 55 selected features.  
2. **Model Training** – implemented baseline classifiers using scikit-learn.  
3. **Evaluation** – generated **ROC curves** and **robustness plots** to assess model performance.  
4. **Explainability** – visualized key contributing features and tested model stability under noisy input conditions.

---

## 📊 Results
Achieved balanced performance across classes, with clear visualization of feature-level contributions and model robustness under adversarial conditions.  
Demonstrated how explainable AI can enhance malware detection reliability.

---

## ⚠️ Limitations
- Due to **limited computing power (laptop environment)**, this project uses a **partial DrebinRed feature set (55 features)** rather than the full dataset.  
- The reduced feature space was selected to preserve class balance and representative variety while keeping execution time manageable.  
- Results should be interpreted as proof-of-concept rather than production-level performance.

---

## 🚀 Usage
```bash
git clone https://github.com/glconde/itsc320-drebinred.git
cd itsc320-drebinred
jupyter notebook Finals.ipynb
```

Refer to [`MALWARELAB.md`](./MALWARELAB.md) for full environment setup instructions.

---

## 👤 Author
**George Louie Conde**  
[LinkedIn](https://www.linkedin.com/in/glconde) • [GitHub](https://github.com/glconde)
