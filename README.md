<div align="center">

# 🚲 Bike Sharing Dataset Analysis

### Dicoding submission — *Belajar Analisis Data dengan Python*

An exploratory data analysis of the Bike Sharing dataset (2011–2012), answering two business questions about seasonal temperature patterns and time-of-day rental trends — with an interactive Streamlit dashboard.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.1.3-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.32.0-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)

**🌐 [Live Dashboard](https://dicodingsubmission-6zbamrudgnaj6kofktr4dp.streamlit.app/)**

</div>

---

## 📌 Overview

This project is a submission for Dicoding's **"Belajar Analisis Data dengan Python"** (Learning Data Analysis with Python) course. It analyzes the **Bike Sharing** dataset — daily and hourly bike rental counts from 2011–2012, enriched with weather and seasonal information — through data wrangling, exploratory data analysis (EDA), and visualization in a Jupyter notebook, then presents the findings in a Streamlit dashboard.

## ❓ Business Questions

1. **How does season affect the relationship between normalized temperature and feeling temperature?**
2. **How do bike rental patterns differ by time of day — morning vs. night?**

## 🔍 Key Findings

- **Seasonal temperature patterns** — The gap between normalized temperature and feeling temperature varies by season, visualized per season in the notebook and dashboard. *(Note: the dataset's temperature values are normalized, not raw °C.)*
- **Morning rentals are higher than night rentals** — The analysis records a morning total of **9,364** rentals compared with **8,015** at night, suggesting rentals peak around morning commuting hours.

> Full visualizations and written conclusions (in Indonesian) are in [`notebook.ipynb`](notebook.ipynb) and in the dashboard's "Show Conclusion" sections.

## 📊 Dashboard

The Streamlit dashboard presents the analysis interactively:

- Two visualization tabs, one for each business question
- Charts built from the daily rental data
- Expandable conclusion sections explaining each finding

Try it live: **[Bike Sharing Dataset Analysis Dashboard](https://dicodingsubmission-6zbamrudgnaj6kofktr4dp.streamlit.app/)**

> The free Streamlit deployment may sleep when idle — if it shows a wake-up screen, click to wake it and give it a few seconds.

## 🛠️ Tech Stack

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| Python | 3.x | Analysis and dashboard |
| pandas | 2.1.3 | Data wrangling |
| NumPy | 1.26.1 | Numerical operations |
| Matplotlib | 3.8.0 | Visualization |
| Seaborn | 0.13.0 | Statistical visualization |
| Streamlit | 1.32.0 | Interactive dashboard |
| Babel | 2.12.1 | Formatting support |

## 🗂️ Project Structure

```text
dicoding-submission/
├── notebook.ipynb          # Full analysis: wrangling, EDA, visualization, conclusions
├── data/
│   ├── day.csv             # Daily bike rental data (2011–2012)
│   └── hour.csv            # Hourly bike rental data
├── dashboard/
│   ├── dashboard.py        # Streamlit dashboard app
│   ├── day.csv             # Copy of the daily data used by the dashboard
│   └── requirements.txt
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### 1. Clone and install

```bash
git clone https://github.com/AlicelieseLou/dicoding-submission.git
cd dicoding-submission
pip install -r requirements.txt
```

> Using Anaconda? Create an environment first: `conda create --name main-ds python=3.11`, then `conda activate main-ds`.

### 2. Run the dashboard

```bash
streamlit run dashboard/dashboard.py
```

Then open the local URL Streamlit prints (usually `http://localhost:8501`).

### 3. Explore the notebook

Open [`notebook.ipynb`](notebook.ipynb) in Jupyter and run it top to bottom to reproduce the full analysis.

## 📄 License

For educational purposes.

---

<div align="center">

Built by [Wilson Leonardo](https://github.com/AlicelieseLou) for Dicoding's Data Analysis with Python course 🇮🇩

</div>
