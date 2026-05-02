# Job-Recommendation-System
Ensemble Models and Feature Engineering Course Project

# 💼 Job Recommendation System

A content-based job recommendation system that matches candidates to the top 5 most relevant job openings based on their skills, using **TF-IDF vectorization** and **Cosine Similarity**.

---

## 📌 Objective

Recommend the top 5 jobs from a real-world dataset based on user-provided skills, and perform a **Skill Gap Analysis** to suggest missing skills for career improvement.

---

## 📂 Project Structure

```
JobRecoSV/
├── JobRecoSV.ipynb          # Main Jupyter Notebook
├── naukri_com-job_sample.csv  # Dataset (upload manually in Colab)
└── README.md                # Project documentation
```

---

## 🗂️ Dataset

- **Source:** Naukri.com Job Sample (CSV)
- **Columns used:**
  - `company` — Hiring organization name
  - `industry` — Job sector/domain
  - `jobdescription` — Full text of the job posting

---

## ⚙️ How It Works

### 1. Data Preprocessing
- Selects only relevant columns (`company`, `industry`, `jobdescription`)
- Drops rows with missing values
- Converts all job description text to lowercase

### 2. Feature Engineering — TF-IDF
- Uses `TfidfVectorizer` from scikit-learn
- Parameters: `stop_words='english'`, `max_features=5000`
- Transforms all job descriptions into a numerical matrix

### 3. User Input
- User provides a list of skills, e.g.:
  ```python
  user_skills = ["python", "sql", "coding"]
  ```
- Skills are joined into a string and transformed using the same TF-IDF vectorizer

### 4. Cosine Similarity
- Computes similarity between the user skill vector and every job in the dataset
- Higher score = better match

### 5. Top-5 Recommendation
- Sorts scores in descending order
- Returns the top 5 matching companies and industries with their scores

### 6. Skill Gap Analysis
- Tokenizes the top job's description
- Compares against user skills
- Outputs up to 10 suggested skills the user should learn

---

## 📊 Visualizations

| Chart | Description |
|-------|-------------|
| Top 10 Industries | Bar chart of most represented job sectors |
| Top 10 Companies | Bar chart of companies with most listings |
| Word Cloud | Most frequent skills across all job descriptions |
| Similarity Scores | Bar chart of top 5 job match scores |
| Cross-Profile Comparison | Avg. scores for Data / ML / Web skill sets |

---

## 🚀 Getting Started

### Run on Google Colab

1. Open `JobRecoSV.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Upload `naukri_com-job_sample.csv` when prompted
3. Run all cells in order

### Install dependencies (if running locally)

```bash
pip install pandas numpy scikit-learn matplotlib wordcloud
```

---

## 🧪 Test Cases

| Skill Set | Avg. Similarity Score |
|-----------|----------------------|
| Python, SQL, Coding | ~0.12 |
| Machine Learning, Deep Learning | ~0.09 |
| HTML, CSS, JavaScript | ~0.07 |

---

## 🛠️ Tech Stack

| Component | Tool / Library |
|-----------|---------------|
| Language | Python 3.x |
| Environment | Google Colab |
| Data Handling | pandas, numpy |
| NLP / Feature Extraction | scikit-learn (TfidfVectorizer) |
| Similarity Computation | scikit-learn (cosine_similarity) |
| Visualization | matplotlib, WordCloud |

---

## 📈 Future Improvements

- Integrate **collaborative filtering** using user interaction history
- Use **BERT / Sentence-BERT** embeddings for richer semantic matching
- Add **resume parsing** to auto-extract skills from uploaded PDFs
- Deploy as a **web app** with live job board integration

---

## 📄 License

This project is for academic purposes only.
