# 🦠 COVID-19 Data Analysis (EDA)

An exploratory data analysis of COVID-19 cases and deaths across **225 countries**, built with Python, Pandas, Seaborn and Matplotlib.

## 📌 Overview
This project answers 25 analytical questions about how COVID-19 spread and affected different countries. It covers data cleaning, exploration, feature engineering and visualisation.

## 📂 Files
| File | Description |
|------|-------------|
| `CORONAVIRUS.ipynb` | Jupyter Notebook with the full analysis |
| `COVID-19 Coronavirus.csv` | Dataset (225 rows × 10 columns) |

## 🗂️ Dataset columns
Country, Other names, ISO 3166-1 alpha-3 code, Population, Continent, Total Cases, Total Deaths, Total Cases per 1M population, Total Deaths per 1M population, Death percentage

## 🔍 Key findings
- 🇺🇸 The USA has the most cases (~81.8M) and deaths (~1.01M).
- 🇮🇳 India is second in cases (~43M) and third in deaths (~521K).
- 📈 Total cases and total deaths have a correlation of **0.92**.
- ⚠️ Death percentage is highest in Yemen (18.15%), but low testing can inflate this rate.
- 🇵🇪 Peru has the highest deaths per million people (6,286).

## 🖼️ Visuals
![Top cases](images/1_top_cases.png)
![Cases vs deaths](images/4_cases_vs_deaths.png)
![Correlation heatmap](images/5_correlation_heatmap.png)

## 🛠️ Tech stack
- Python 3
- Pandas
- Seaborn
- Matplotlib
- Jupyter Notebook

## 🧠 Skills practised
- Data cleaning (`isnull`, `fillna`, `rename`)
- Exploration (`describe`, `nlargest`, `nsmallest`, `loc`)
- Creating a new column: Death percentage = (Total Deaths / Total Cases) × 100
- Bar plots, scatter plots and a correlation heatmap

## ▶️ How to run
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install pandas seaborn matplotlib jupyter
jupyter notebook CORONAVIRUS.ipynb
```
Keep the CSV in the same folder as the notebook.

## 👤 Author
Baldeep Singh, BTech CSE (AI/ML)
[LinkedIn](https://linkedin.com/in/your-profile)

⭐ If you found this useful, consider giving the repo a star!
