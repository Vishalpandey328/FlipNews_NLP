<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=220&section=header&text=FlipItNews%20NLP&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI-powered%20News%20Article%20Classification&descAlignY=60&descSize=18" width="100%" alt="FlipItNews NLP project banner"/>

<h1>📰 FlipItNews | News Article Classification</h1>

<p>
  <b>Natural Language Processing • Text Mining • Multi-Class Machine Learning</b>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/NLP-Text%20Classification-8A2BE2?style=for-the-badge" alt="NLP"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/Project-Scaler%20Case%20Study-00A86B?style=for-the-badge" alt="Scaler Case Study"/>
</p>

<p>
  <a href="#-project-overview">Overview</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-models">Models</a> •
  <a href="#-how-to-run">Run Project</a> •
  <a href="#-results">Results</a> •
  <a href="#-future-improvements">Future Work</a>
</p>

</div>

---

## 🎯 Project Overview

**FlipItNews** is a Gurugram-based content discovery concept focused on making business, finance, and investment news easier to explore. This NLP case study builds a machine learning workflow that automatically classifies news articles based on their text.

The classifier predicts one of five news topics:

| 🏷️ Category | 🧭 Description |
|---|---|
| 💼 **Business** | Companies, markets, economy and commerce |
| 🎬 **Entertainment** | Film, television, celebrities and culture |
| 🏛️ **Politics** | Political parties, government and public affairs |
| 🏆 **Sports** | Sports events, teams, players and results |
| 💻 **Technology** | Tech products, digital innovation and science |

### 💡 Business Goal

Help users discover relevant content more efficiently through automated topic categorization—supporting personalized feeds, content organization, and smarter information discovery.

---

## 📊 Dataset at a Glance

<div align="center">

<img src="https://img.shields.io/badge/Total%20Articles-2%2C225-1565C0?style=for-the-badge&logo=readthedocs&logoColor=white" alt="2,225 articles"/>
<img src="https://img.shields.io/badge/Target%20Classes-5-6A1B9A?style=for-the-badge&logo=databricks&logoColor=white" alt="5 categories"/>
<img src="https://img.shields.io/badge/Text%20Feature-Article-00897B?style=for-the-badge" alt="Article text"/>
<img src="https://img.shields.io/badge/Label-Category-EF6C00?style=for-the-badge" alt="Category label"/>

</div>

**Dataset fields**

- `Article` — full news article text
- `Category` — article's topic label

The uploaded dataset has **2,225 rows** across five categories. The notebook performs a data-quality audit and plots the class distribution at runtime.

---

## 🧠 NLP & Machine Learning Workflow

```mermaid
flowchart TD
    A[📥 Load News Dataset] --> B[🔍 Explore & Audit]
    B --> C[🧹 Clean Article Text]
    C --> D[✂️ Tokenize + Stopwords]
    D --> E[🏷️ POS-aware Lemmatization]
    E --> F[🧪 Stratified 75:25 Split]
    F --> G{🧮 Vectorization}
    G --> H[Bag of Words]
    G --> I[TF-IDF]
    H --> J[🤖 Train Classifiers]
    I --> J
    J --> K[📊 Evaluate Metrics]
    K --> L[🏆 Compare Models]
```

| Step | 🔧 Stage | 📝 Approach |
|---:|---|---|
| 01 | 📥 Load & audit | Read CSV, inspect shape, columns, nulls and duplicates |
| 02 | 🔍 Explore | Count and visualize articles by category |
| 03 | 🧹 Text cleaning | Remove non-letters, lowercase and normalize text |
| 04 | ✂️ NLP processing | Tokenization, stopword removal and POS-aware lemmatization |
| 05 | 🏷️ Target encoding | Convert category labels using `LabelEncoder` |
| 06 | 🧪 Split data | Stratified 75:25 train-test split with fixed `random_state` |
| 07 | 🧮 Vectorize | Select Bag of Words or TF-IDF |
| 08 | 🤖 Train models | Train four multi-class classifiers |
| 09 | 📈 Evaluate | Accuracy, precision, recall, F1, classification reports and confusion matrices |
| 10 | 🏁 Compare | Compare model metrics and inspect category-level errors |

---

## 🧰 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,sklearn,numpy,pandas,matplotlib,jupyter,git,github" alt="Python, data science and GitHub technology icons"/>

</div>

- 🐍 **Python** — project implementation
- 📚 **Pandas & NumPy** — data handling
- 🧠 **NLTK** — tokenization, stopwords, POS tagging and lemmatization
- 🧮 **Scikit-learn** — vectorization, splitting, models and metrics
- 📊 **Matplotlib & Seaborn** — EDA charts and confusion matrices
- 📓 **Jupyter Notebook** — interactive workflow and documentation
- 🐙 **Git & GitHub** — version control and project showcase

---

## 🤖 Models

The notebook trains and evaluates these four classifiers on the same held-out test data:

| Model | 🧩 Why included |
|---|---|
| **Multinomial Naive Bayes** | Fast and strong classical baseline for sparse word features |
| **Decision Tree** | Interpretable rule-based classifier |
| **K-Nearest Neighbors (KNN)** | Predicts based on similarity to nearby training examples |
| **Random Forest** | Ensemble of decision trees for a more robust tree-based comparison |

### 📏 Evaluation Metrics

- 🎯 **Accuracy** — overall fraction of correctly classified articles
- 🔎 **Precision** — how many predicted articles in a class are correct
- 📬 **Recall** — how many actual articles in a class are found
- ⚖️ **F1-score** — balance between precision and recall
- 🧾 **Confusion Matrix** — actual vs predicted category counts
- 🧪 **Macro / Weighted F1** — class-balanced and support-weighted summaries

---

## 📈 Results

> **Run the notebook to populate this section with actual test-set scores.** Do not publish made-up metrics or declare a winning model before executing the final notebook.

Suggested result table after execution:

| Model | Accuracy | Weighted Precision | Weighted Recall | Weighted F1 | Macro F1 |
|---|---:|---:|---:|---:|---:|
| Naive Bayes | — | — | — | — | — |
| Decision Tree | — | — | — | — | — |
| KNN | — | — | — | — | — |
| Random Forest | — | — | — | — | — |

🏆 **Best model:** To be determined from the notebook's measured test metrics.

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/FlipItNews-NLP.git
cd FlipItNews-NLP
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter

```bash
jupyter notebook
```

### 4. Open the notebook

Open:

`notebooks/FlipItNews_NLP_Professional_Notebook.ipynb`

Run all cells from top to bottom. The CSV is included in `data/`; update the notebook's `DATA_PATH` to:

```python
DATA_PATH = "data/flipitnews-data.csv"
```

---

## 📁 Repository Structure

```text
FlipItNews-NLP/
├── 📂 data/
│   └── flipitnews-data.csv
├── 📂 notebooks/
│   └── FlipItNews_NLP_Professional_Notebook.ipynb
├── 📂 assets/
├── 📄 README.md
├── 📄 requirements.txt
└── 📄 .gitignore
```

---

## 🔐 Reproducibility & Good Practices

- 🌱 Fixed `random_state` for reproducible splitting
- ⚖️ Stratified train-test split to preserve class distribution
- 🧼 Keep raw article text and processed text separately
- 🚫 Fit the vectorizer on training data only to avoid test-set vocabulary / IDF leakage
- 📊 Evaluate every model on the same held-out test set
- 🧾 Report per-category performance and inspect misclassifications

---

## ⚠️ Limitations

- Dataset size and source coverage may limit generalization to new news sources.
- Preprocessing uses an English stopword list.
- Simple lemmatization and bag-of-words features do not capture full semantic context.
- Model results may vary with feature representation and hyperparameters.
- This is an educational case study, not a production-ready moderation or recommendation system.

---

## 🔭 Future Improvements

- 🧪 Compare BoW and TF-IDF systematically across all classifiers
- 🚀 Test Logistic Regression and Linear SVM as text-classification baselines
- 🎛️ Tune hyperparameters with cross-validation
- 🧠 Explore n-grams, word embeddings, and transformer-based models
- 🌐 Test generalization on newly collected articles
- 📦 Package the best model into a simple prediction API or Streamlit demo

---

## 🙌 Acknowledgements

📘 Scaler NLP case study  
📰 FlipItNews business context  
🐍 Python open-source data science ecosystem

<div align="center">

### ⭐ If you find this project useful, feel free to star the repository!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=110&section=footer" width="100%" alt="Footer banner"/>

</div>
