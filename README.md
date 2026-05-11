# 🎯 Resume Matching Engine

> Built for the **Redrob AI Campus Hackathon** — powered by McKinley Rice

A lightweight, zero-dependency resume matching engine written in pure Python. Given a set of candidate resumes and job descriptions, it normalizes noisy skill data, computes TF-IDF vectors from scratch, and ranks the top 3 candidates per JD using cosine similarity.

---

## ✨ Features

- 🧹 **Skill Normalization** — handles typos, casing, hyphens, multi-word phrases
- 🔁 **Alias Mapping** — 80+ skill aliases mapped to canonical forms (`pyhton` → `python`, `deep-learning` → `deep_learning`)
- 📐 **TF-IDF from scratch** — no sklearn, no numpy, just `math`
- 📊 **Cosine Similarity ranking** — resumes ranked against each JD
- 📄 **Dynamic JD input** — pass any CSV, not locked to hardcoded JDs
- ⚡ **Single file** — everything in `resume_matcher.py`

---

## 🚀 Quick Start

**No installs needed.** Just Python 3.6+

```bash
# clone the repo
git clone https://github.com/yourusername/resume-matching-engine.git
cd resume-matching-engine

# run with default JDs
python resume_matcher.py

# run with your own JDs
python resume_matcher.py jds.csv
```

---

## 📁 Project Structure

```
resume-matching-engine/
├── resume_matcher.py   # full engine — normalization, TF-IDF, cosine similarity, ranking
├── jds.csv             # sample JD input file
└── README.md
```

---

## 📄 JD CSV Format

The CSV columns must match exactly:

```
JD, Company, Role, Required Skills, Preferred Skills
```

```csv
JD,Company,Role,Required Skills,Preferred Skills
JD-1,Kakao (Seoul),ML Engineer,"Python, Machine Learning, Deep Learning, TensorFlow, PyTorch, SQL, Data Visualization","NLP, BERT, Feature Engineering, Statistics"
JD-2,Naver (Seongnam),Backend Engineer,"Java, Spring Boot, MySQL, PostgreSQL, Microservices, Docker, Kubernetes","REST API, CI/CD, Redis"
JD-3,Line (Seoul),Frontend Engineer,"JavaScript, React, Vue, TypeScript, REST API, HTML/CSS","Node.js, GraphQL, Redux, Jest, AWS"
```

Both Required and Preferred skills are used for matching. To test new JDs just add or swap rows — no code changes needed.

---

## 📤 Output

```
JD-1 — Kakao (ML Engineer)
Sneha Patel(0.57), Karan Mehta(0.53), Arjun Sharma(0.40)

JD-2 — Naver (Backend Engineer)
Rahul Gupta(0.81), Ananya Krishnan(0.28), Deepika Rao(0.19)

JD-3 — Line (Frontend Engineer)
Aditya Kumar(0.67), Priya Nair(0.58), Ananya Krishnan(0.35)
```

- Top 3 candidates per JD with cosine similarity scores
- Scores rounded to 2 decimal places
- Ties broken alphabetically

---

## 🧮 How It Works

### Step 1 — Normalize Skills
Each resume's raw skill string is split on commas, lowercased, and mapped through `SKILL_ALIASES`. Multi-word phrases like `"spring boot"` or `"feature engineering"` are matched before single tokens. Anything not in the alias map is discarded. Duplicates are removed.

```
"Pyhton, MachineLearning, Deep-learning, matplotlib"
        ↓
['python', 'machine_learning', 'deep_learning', 'data_visualization']
```

### Step 2 — Build Vocabulary
All canonical skills across all 10 resumes are collected and sorted alphabetically into a shared vocabulary. This same order is used for every resume and JD vector.

### Step 3 — Compute TF-IDF

Since each skill appears at most once per resume after deduplication:

$$TF = \frac{1}{N}$$

$$IDF = \ln\left(\frac{10}{df(skill)}\right)$$

$$TF\text{-}IDF = TF \times IDF$$

where $N$ = unique skills in the resume, $df$ = number of resumes containing the skill, natural log, no smoothing.

### Step 4 — Build JD Vectors
JD skills (Required + Preferred) are normalized through the same alias map and represented as a **binary vector** over the shared vocabulary — `1` if the skill is required, `0` otherwise.

### Step 5 — Cosine Similarity & Ranking

$$\text{Cosine}(A, B) = \frac{A \cdot B}{|A| \times |B|}$$

where $A$ is the resume TF-IDF vector and $B$ is the JD binary vector. Top 3 candidates per JD are returned.

---

## 🗂️ Resume Dataset

| ID | Candidate | Background |
|----|-----------|------------|
| 01 | Arjun Sharma | TCS Intern · BITS Pilani CSE 2024 |
| 02 | Priya Nair | Freelance Web Developer · VIT IT 2024 |
| 03 | Rahul Gupta | Infosys SDE Intern · IIT Delhi 2023 |
| 04 | Sneha Patel | IISc Research Assistant · IIIT Hyderabad AI 2024 |
| 05 | Vikram Singh | Google SWE Intern · IIT Bombay 2024 |
| 06 | Ananya Krishnan | Full Stack Developer · NIT Trichy 2022 |
| 07 | Karan Mehta | Data Analyst · Delhi University 2023 |
| 08 | Deepika Rao | Samsung Android Intern · NSIT 2024 |
| 09 | Aditya Kumar | Frontend SDE · Flipkart / IIIT Bangalore |
| 10 | Meera Iyer | Data Science Intern · Wipro 2024 |

---

## 🔒 Constraints Followed

| Rule | Status |
|------|--------|
| No external libraries (numpy, pandas, sklearn) | ✅ |
| SKILL_ALIASES used exactly as provided | ✅ |
| TF-IDF computed only for resumes, not JDs | ✅ |
| JD vectors are binary | ✅ |
| Vocabulary from resume skills only, sorted alphabetically | ✅ |
| Natural log, no smoothing | ✅ |
| Multi-word phrases matched before single tokens | ✅ |

---

## 🛠️ Built With

![Python](https://img.shields.io/badge/Python-3.6+-blue?style=flat&logo=python)
![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat)
![Hackathon](https://img.shields.io/badge/Redrob-AI%20Hackathon-orange?style=flat)

---

*Redrob AI Campus Hackathon · Powered by McKinley Rice*
