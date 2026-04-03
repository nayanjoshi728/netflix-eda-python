# 🎬 Netflix Content Analysis — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-1.3%2B-150458?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> An end-to-end Exploratory Data Analysis project on Netflix's content library to uncover trends, patterns, and insights that can drive data-informed content strategies.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Technologies Used](#-technologies-used)
- [Key Findings](#-key-findings)
- [How to Run](#-how-to-run)
- [Visualizations](#-visualizations)
- [Limitations](#-limitations)
- [Author](#-author)

---

## 📖 Project Overview

Netflix is one of the world's leading video streaming platforms with over **200 million subscribers** and **8,000+ titles**. This project analyzes Netflix's content dataset to answer key business questions around content strategy, release timing, geographic trends, and genre popularity — using Python-based EDA techniques.

---

## ❓ Problem Statement

Netflix needs to understand:
- What types of content dominate its library (Movies vs. TV Shows)?
- Which countries produce the most content?
- What genres are most popular?
- Who are the most featured actors and directors?
- When is the optimal time to release new content?
- How long does it take for movies to appear on Netflix after their theatrical release?

---

## 🎯 Objectives

| # | Objective |
|---|-----------|
| 1 | Analyze content categorization — Movies vs. TV Shows |
| 2 | Perform geographic analysis of content production |
| 3 | Identify most popular genres using frequency distribution |
| 4 | Discover top cast and director trends |
| 5 | Find the optimal release month/week for new content |
| 6 | Calculate average Time-to-Netflix after theatrical release |

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| **File** | `netflix_titles.csv` |
| **Source** | [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **Records** | ~8,800 titles |
| **Features** | 12 columns |

### Columns Description

| Column | Description |
|--------|-------------|
| `show_id` | Unique ID for each title |
| `type` | Movie or TV Show |
| `title` | Name of the content |
| `director` | Director(s) of the content |
| `cast` | Main cast members |
| `country` | Country of production |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating (PG, R, TV-MA, etc.) |
| `duration` | Duration in minutes or seasons |
| `listed_in` | Genre(s) |
| `description` | Brief synopsis |

---

## 📁 Project Structure

```
netflix-eda/
│
├── 📓 Netflix_EDA.ipynb          # Main Jupyter Notebook with full analysis
├── 📄 netflix_titles.csv         # Dataset (Netflix content library)
├── 📄 README.md                  # Project documentation (this file)
├── 📄 requirements.txt           # Python dependencies
└── 📁 images/                    # (Optional) Exported charts/visualizations
```

---

## 🛠️ Technologies Used

| Tool / Library | Purpose |
|----------------|---------|
| **Python 3.8+** | Core programming language |
| **Pandas** | Data loading, cleaning, and manipulation |
| **NumPy** | Numerical operations and array handling |
| **Matplotlib** | Static data visualizations |
| **Seaborn** | Statistical and styled visualizations |
| **Jupyter Notebook** | Interactive development and documentation |

---

## 🔍 Key Findings

- 📽️ **Movies dominate** Netflix's library, making up ~70% of all content
- 🌎 **United States, India, and UK** are the top content-producing countries
- 🎭 **International Movies, Dramas, and Comedies** are the most common genres
- 📅 **July and December** are the most popular months for new content releases
- ⏱️ The average **Time-to-Netflix** for movies is approximately **1–2 years** after theatrical release
- 🎬 A small set of directors and actors appear repeatedly, indicating Netflix's preferred collaborators

---

## ▶️ How to Run

### Prerequisites

Make sure you have **Python 3.8+** installed. Then install the required libraries:

```bash
pip install -r requirements.txt
```

### Steps

```bash
# 1. Clone this repository
git clone https://github.com/nayanjoshi728/netflix-eda.git

# 2. Navigate into the project folder
cd netflix-eda

# 3. Launch Jupyter Notebook
jupyter notebook

# 4. Open and run Netflix_EDA.ipynb
```

> ✅ Make sure `netflix_titles.csv` is in the **same folder** as the notebook before running.

---

## 📈 Visualizations

The notebook includes the following charts and plots:

- 📊 Bar chart — Movies vs. TV Shows count
- 🌍 Bar chart — Top 10 content-producing countries
- 🎭 Horizontal bar chart — Top genres by frequency
- 🔥 Heatmap — Content added per month/year
- 📦 Box plots — Duration distribution by content type
- 📉 Line chart — Content additions trend over the years
- ☁️ Word cloud — Most common genres and descriptions

---

## ⚠️ Limitations

- The dataset is **static** — it does not reflect Netflix's real-time library
- **No viewership or engagement data** is available (watch time, ratings)
- Analysis is **limited to Netflix** — no cross-platform comparison
- No predictive modeling — this is purely **descriptive/exploratory** analysis

---

## 👨‍💻 Author

**Nayan Mahesh Joshi**
BBA (Computer Applications) | BYK College of Commerce, Nashik

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/nayan-joshi-669b11260/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/nayanjoshi728)
[![Email](https://img.shields.io/badge/Email-Contact-red?logo=gmail)](mailto:nayanjoshi728@gmail.com)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, share, and build upon it with attribution.

---

> ⭐ If you found this project helpful, consider giving it a **star** on GitHub!
