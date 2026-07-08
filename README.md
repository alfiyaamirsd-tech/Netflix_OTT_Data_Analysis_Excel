# 🎬 Netflix OTT Platform Analysis

An end-to-end data analysis project on Netflix's global content catalog, built using **Microsoft Excel** and **Power Query**.

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Tool-Power%20Query-0078D4)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 🖼️ Dashboard Preview

![Netflix Dashboard](Netflix_Dashboard.png)

**Closer look:**

![Dashboard Top](Netflix_Dashboard_Top.png)
![Dashboard Bottom](Netflix_Dashboard_Bottom.png)

---

## 📊 Project Overview

| Metric | Value |
|---|---|
| Total Titles | 8,807 |
| Movies | 6,131 (69.6%) |
| TV Shows | 2,676 (30.4%) |
| Countries | 122 |
| Year Range | 1925 – 2021 |

Raw data was cleaned and transformed in Power Query, then structured into **11 pivot tables** and **7 charts**, tied together in an interactive dashboard with **3 dynamic slicers**.

## 🧹 Data Cleaning Steps

- Handled missing values — 2,634 missing directors, 825 missing cast, 831 missing country entries
- Fixed inconsistent `date_added` formats
- Split `duration` into `duration_value` and `duration_type`
- Created `year_added`, `lag_year`, and `content_freshness` (Fresh/Old) columns
- Split `listed_in` into `genre_1`, `genre_2`, `genre_3`
- Extracted 122 distinct countries from multi-value entries using Power Query

## 📈 Analysis Structure

| Section | Focus Area |
|---|---|
| Section 1 | Content type split, freshness ratio, ratings distribution, avg duration by rating |
| Section 2 | Top 10 countries, yearly additions (2008–2021), release year spread, content lag |
| Section 3 | Top 5 genres, Movie vs TV Show genre split, genre trends over years |

## 💡 Key Insights

- **Content Mix:** 69.6% Movies vs 30.4% TV Shows
- **Freshness:** 61.2% of content added within 3 years of release
- **Genre Concentration:** International Movies, Dramas, Comedies = 75.8% of genre tags
- **Geographic Concentration:** USA, India, UK together = 41.8% of catalog
- **Growth Trend:** Additions grew from 2 (2008) to 2,016 (2019), declined 2020–21 (COVID-19 impact)
- **Ratings:** TV-MA dominates at 36% — adult-focused audience

## 🧭 Executive Insight Simulation

**Strengths:** Large, varied library (122 countries) · Focus on fresh content (61%+) · Strong international genre presence

**Risks:** Over-dependence on 3 countries (42%) · Limited genre variety (76% in 3 genres) · Metadata gaps (30% missing directors)

**Recommendations:** Invest in underrepresented regions (Africa, Middle East, SE Asia) · Improve metadata completeness · Diversify niche genres (Sci-Fi, Sports, LGBTQ)

## 🛠️ Tools & Techniques

**Tools:** Microsoft Excel, Power Query Editor
**Techniques:** Data Cleaning, Pivot Tables, Charts, Slicers, Conditional Formatting, Dashboard Design

## 📁 Repository Contents

| File | Description |
|---|---|
| `Netflix_OTT_Analysis.xlsx` | Full Excel workbook — cleaning, pivot tables, charts, dashboard |
| `Netflix_OTT_Report.pdf` | Executive summary report |
| `netflix_titles.csv` | Raw source dataset (8,807 titles) |
| `Netflix_Dashboard.png` | Dashboard previews |

## 👩‍💻 Author

**Alfiya Sayyed**
Aspiring Data Analyst | Excel · Power Query · SQL · Power BI (in progress)
