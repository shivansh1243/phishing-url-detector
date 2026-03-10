## 📁 DataFiles — Phishing Website Detection (ArnavGupta007)

This folder contains all the datasets used for feature extraction and training machine learning models to detect phishing websites. Data was collected from **PhishTank** and **University of New Brunswick (UNB)**, and then processed to create training-ready files.

---

### 📄 File Descriptions

#### ✅ `1.Benign_list_big_final.csv`
- **Type:** Raw legitimate URLs  
- **Count:** ~35,300 URLs  
- **Source:** [UNB URL Dataset](https://www.unb.ca/cic/datasets/url-2016.html)  
- **Use:** Raw data to generate legitimate features

---

#### 🚨 `2.online-valid.csv`
- **Type:** Raw phishing URLs  
- **Count:** Continuously updated  
- **Source:** [PhishTank](https://www.phishtank.com/developer_info.php)  
- **Use:** Raw data to generate phishing features

---

#### ✅ `3.legitimate.csv`
- **Type:** Extracted features from legitimate URLs  
- **Count:** 5,000 samples  
- **Source:** Selected randomly from file `1.Benign_list_big_final.csv`  
- **Use:** Input to machine learning model

---

#### 🚨 `4.phishing.csv`
- **Type:** Extracted features from phishing URLs  
- **Count:** 5,000 samples  
- **Source:** Selected randomly from file `2.online-valid.csv`  
- **Use:** Input to machine learning model

---

#### 🧠 `5.urldata.csv`
- **Type:** Final dataset with extracted features  
- **Count:** 10,000 URLs (5k phishing + 5k legitimate)  
- **Format:** 17 features + label column  
- **Use:** Used to train and evaluate all ML models (XGBoost, MLP, SVM, etc.)

---

### 📌 Maintained by:
**Arnav Gupta**  
🎓 B.Tech CSE @ Graphic Era Hill University  
🔗 [GitHub](https://github.com/arnavgupta007) | [LinkedIn](https://www.linkedin.com/in/arnav-gupta-42a376258)
