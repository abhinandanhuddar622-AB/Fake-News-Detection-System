# 📰 Fake News Detection System

A Machine Learning + NLP system that automatically classifies news articles as **Real** or **Fake** with up to **99.58% accuracy**.

![Results Dashboard](results_dashboard.png)

---

## 🎯 What It Does

- Takes a news article as input (title + body text)
- Cleans and processes the text using NLP
- Converts text into numbers using **TF-IDF**
- Runs through **4 ML models** and picks the best one
- Outputs: ✅ **REAL NEWS** or ❌ **FAKE NEWS**

---

## 📊 Model Results

| Model | Accuracy |
|---|---|
| Naive Bayes | 93.73% |
| Logistic Regression | 98.44% |
| SVM | 99.31% |
| **Random Forest** 🏆 | **99.49%** |

---

## 📁 Project Structure

```
fake-news-detection/
│
├── fake_news_detection.py        ← Main Python script
├── Fake_News_Detection_System.ipynb  ← Jupyter Notebook version
├── requirements.txt              ← Python libraries needed
├── results_dashboard.png         ← Output chart (auto-generated)
├── .gitignore                    ← Files Git should ignore
└── README.md                     ← This file
```

> ⚠️ **`Fake.csv` and `True.csv` are NOT included in this repo** (files are too large for GitHub).  
> Download using one of the options below, then place both files in the project root folder.

### 📥 Download the Dataset

| Option | Link | Note |
|---|---|---|
| ✅ **Kaggle (this project)** | [lufidk4674 – Fake News Detection Input](https://www.kaggle.com/code/lufidk4674/fake-news-detection-system/input) | Exact dataset used here |
| 🔁 **Original Kaggle source** | [clmentbisaillon – Fake and Real News](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset) | Original upload |

> 💡 A **free Kaggle account** is required to download. Sign up at [kaggle.com](https://www.kaggle.com).

---

## ⚙️ How to Run

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/fake-news-detection.git
cd fake-news-detection
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add the dataset
Download `Fake.csv` and `True.csv` from Kaggle:
- 👉 [https://www.kaggle.com/code/lufidk4674/fake-news-detection-system/input](https://www.kaggle.com/code/lufidk4674/fake-news-detection-system/input)

Place both files in the project folder.

### 4. Run the script
```bash
python fake_news_detection.py
```

Or open the notebook:
```bash
jupyter notebook Fake_News_Detection_System.ipynb
```

---

## 🔍 How It Works — Step by Step

```
1. Load Data          →  Read Fake.csv + True.csv, add labels (0/1)
2. Preprocess         →  Merge title+text, drop duplicates
3. Clean Text (NLP)   →  Lowercase → Remove URLs/punctuation → Remove stopwords → Stem words
4. TF-IDF             →  Convert words into numerical features (top 10,000 words)
5. Train/Test Split   →  80% training, 20% testing
6. Train 4 Models     →  Naive Bayes, Logistic Regression, SVM, Random Forest
7. Evaluate           →  Accuracy, Precision, Recall, F1-Score, Confusion Matrix
8. Predict            →  predict_news("paste any article here") → FAKE or REAL
```

---

## 🧪 Quick Prediction Example

```python
# After running the script, use the predict function:
result = predict_news("Scientists discover secret government plan using 5G towers.")
print(result)   # → ❌ FAKE NEWS
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core language |
| Pandas | Data loading & manipulation |
| NumPy | Numerical operations |
| Scikit-learn | ML models + TF-IDF |
| Matplotlib / Seaborn | Visualizations |
| Regex (re) | Text cleaning |

---

## 📋 Dataset Info

| Column | Description |
|---|---|
| `title` | News headline |
| `text` | Full article body |
| `subject` | News category |
| `date` | Publication date |
| `label` | 0 = Fake, 1 = Real *(added by code)* |

- **Source:** [Kaggle – This Project's Input Data](https://www.kaggle.com/code/lufidk4674/fake-news-detection-system/input) · [Original Dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)
- **Total articles:** ~44,000 (23,481 fake + 21,417 real)

---

## 🚀 Future Improvements

- [ ] LSTM / BERT deep learning model
- [ ] Real-time browser extension
- [ ] Web app with Flask / Streamlit
- [ ] Multilingual fake news detection

---

## 👤 Author

**Abhiinandan V Huddar**  
📧 abhinandanhuddar622@gmail.com
🔗 [GitHub](https://github.com/abhinandanhuddar622-AB)
🔗 [LinkedIn](https://www.linkedin.com/in/abhinandan-v-huddar-79a29937a)



> ⭐ If you found this project helpful, please give it a star on GitHub!

---
