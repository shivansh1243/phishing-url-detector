# 🛡️ Phishing Website Detection using Machine Learning — by Arnav Gupta

## 🎯 Objective
Phishing websites are designed to steal sensitive information by mimicking legitimate sites. This project uses machine learning to classify whether a URL is **phishing** or **legitimate** based on its structure and content.

---

## 📁 Project Contents

| File/Notebook                             | Purpose                                  |
|------------------------------------------|------------------------------------------|
| `Phishing Website Detection_Models & Training.ipynb` | Main notebook for training and testing models |
| `URL Feature Extraction.ipynb`           | Extracts 17 features from raw URLs       |
| `XGBoostClassifier.pickle.dat`           | Trained XGBoost model (saved)            |
| `DataFiles/`                              | Raw and processed datasets               |

---

## 📥 Dataset Info

### ✅ Legitimate URLs
- Source: [University of New Brunswick Dataset](https://www.unb.ca/cic/datasets/url-2016.html)
- File: `1.Benign_list_big_final.csv` → filtered into `3.legitimate.csv`

### 🚨 Phishing URLs
- Source: [PhishTank](https://www.phishtank.com/developer_info.php)
- File: `2.online-valid.csv` → filtered into `4.phishing.csv`

### 🧠 Combined Feature Dataset
- File: `5.urldata.csv`
- 10,000 URLs (5k legitimate + 5k phishing) with 17 extracted features and labels.

---

## 🧪 Feature Extraction

| Category         | Features                                                                 |
|------------------|--------------------------------------------------------------------------|
| Address Bar Based| URL length, '@' symbol, redirection, shortening services, IP, etc.       |
| Domain Based     | DNS record, domain age, domain expiry, Alexa traffic                     |
| HTML/JS Based    | iframe, onmouseover, right-click disabled, redirection count             |

Features are implemented and extracted in `URL Feature Extraction.ipynb`.

---

## 🤖 ML Models & Accuracy

| Model                  | Train Accuracy | Test Accuracy |
|------------------------|----------------|---------------|
| ✅ XGBoost             | 87.0%          | 85.1%         |
| Multilayer Perceptron  | 86.8%          | 85.0%         |
| Random Forest          | 82.0%          | 80.1%         |
| Decision Tree          | 81.7%          | 80.0%         |
| SVM                    | 80.5%          | 78.8%         |
| AutoEncoder            | 55.3%          | 54.9%         |

## 🔧 How to Run (Jupyter)

1. Open both notebooks:
   - `URL Feature Extraction.ipynb`
   - `Phishing Website Detection_Models & Training.ipynb`
2. Run all cells in order.
3. Trained model will be saved as `XGBoostClassifier.pickle.dat`.

---

## 👨‍💻 Author

**Arnav Gupta**  
B.Tech CSE @ Graphic Era Hill University  
🔗 [GitHub](https://github.com/arnavgupta007) • [LinkedIn](https://www.linkedin.com/in/arnav-gupta-42a376258)

