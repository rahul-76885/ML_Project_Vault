# 📊 Netflix Movie Data Analysis Project

## 📌 Project Overview

This project focuses on analyzing a Netflix movie dataset of over **9,000 movies** to extract insights that support better recommendation strategies and data-driven decision-making. Netflix heavily relies on Data Science, AI, and ML to understand customer behavior, and this project simulates a real data-driven role where you solve key business questions through data cleaning, EDA, and visualization.

---

## 🎯 Objectives

You are given a raw dataset containing movie details such as genre, ratings, votes, popularity, and release date. Your goal is to answer the following business questions:

1. **What is the most frequent genre of movies released on Netflix?**
2. **Which genres have the highest votes?**
3. **What movie got the highest popularity and what is its genre?**
4. **What movie got the lowest popularity and what is its genre?**
5. **Which release year has the most filmed movies?**

---

## 🧹 Data Cleaning

Key cleaning steps performed:

* Removed missing and inconsistent values
* Converted `Release_Date` column to proper datetime format
* Extracted `Release_Year` from the date
* Split and exploded `Genre` column for accurate counting
* Converted categorical fields to appropriate datatypes

---

## 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed:

* Genre frequency distribution
* Votes distribution by genre
* Highest & lowest popularity movie analysis
* Release year trend analysis
* Correlation checks (optional)

---

## 📈 Visualizations

Included charts:

* Bar chart of most frequent genres
* Top genres by highest votes
* Movie popularity comparison
* Release year trend line/bar chart

---

## 💡 Key Insights

* Identified the **most common genre** on Netflix
* Found which **genres attract the highest number of votes**
* Discovered the **highest and lowest popularity movies** and their genres
* Determined which **year produced the most movies** in the dataset

(#output)

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn
* Jupyter Notebook

---

## 📁 Project Structure

```
📦 netflix-movie-analysis
├── data/
│   └── netflix_titles.csv
├── notebook/
│   └── netflix_analysis.ipynb
├── README.md
└── requirements.txt
```

---

## 🚀 Future Scope

* Build a recommendation engine using the cleaned dataset
* Add collaborative/content-based filtering
* Deploy interactive dashboard using Streamlit
* Expand dataset with more metadata

---

## 📜 Conclusion

This project demonstrates a complete Data Science workflow including cleaning, EDA, and insight generation. The extracted patterns support content recommendations and help understand audience preferences more effectively.
