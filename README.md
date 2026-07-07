# 🎬 Netflix OTT Platform Analysis

An end-to-end data analysis project on Netflix's global content catalog, built using **Microsoft Excel** and **Power Query**. The project covers data cleaning, pivot table analysis, and an interactive dashboard, along with a business insight summary.

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Tool-Power%20Query-0078D4)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📊 Project Overview

| Metric | Value |
|---|---|
| Total Titles | 8,807 |
| Movies | 6,131 (69.6%) |
| TV Shows | 2,676 (30.4%) |
| Countries | 122 |
| Year Range | 1925 – 2021 |

This project analyzes Netflix's global content catalog to understand content strategy, genre distribution, geographic concentration, and growth trends over time. Raw data was cleaned and transformed in Power Query, then structured into 11 pivot tables and 7 charts, all tied together in a fully interactive Excel dashboard with dynamic slicers.

---

## 🧹 Data Cleaning Steps

- Identified and documented missing values — 2,634 missing director entries, 825 missing cast entries, 831 missing country entries
- Fixed inconsistent date formats in the `date_added` column
- Split `duration` into `duration_value` (numeric) and `duration_type` (min / season)
- Created `year_added` column by extracting the year from `date_added`
- Created `lag_year` column — difference between `release_year` and `year_added`
- Created `content_freshness` column — categorized titles as **Fresh** (lag ≤ 3 years) or **Old** (lag > 3 years)
- Split `listed_in` into `genre_1`, `genre_2`, and `genre_3` for cleaner genre analysis
- Used Power Query to extract 122 distinct countries from multi-value country entries

---

## 📈 Analysis Structure

All analysis is organized across **3 sections** in the Analysis sheet, using **11 pivot tables** and **7 charts**, with a dashboard featuring **3 dynamic slicers**.

| Section | Focus Area | Analysis Performed |
|---|---|---|
| Section 1 | Content Overview | Content type split, freshness ratio, ratings distribution, avg duration by rating |
| Section 2 | Country & Growth | Top 10 countries, yearly additions (2008–2021), release year spread, content lag distribution |
| Section 3 | Genre Analysis | Top 5 genres, Movie vs TV Show genre split, genre dominance trends over years |

---

## 💡 Key Insights

- **Content Mix:** Netflix is a movie-heavy platform — 69.6% Movies vs 30.4% TV Shows.
- **Content Freshness:** 61.2% of content is fresh (added within 3 years of release).
- **Genre Concentration:** International Movies, Dramas, and Comedies account for 75.8% of all genre tags.
- **Geographic Concentration:** USA (32%), India (11%), and UK together make up 41.8% of the catalog.
- **Growth Trend:** Content additions grew from 2 titles in 2008 to a peak of 2,016 in 2019, then declined in 2020–2021, likely due to COVID-19 production disruptions.
- **Ratings:** TV-MA dominates at 36% of all titles, confirming Netflix primarily targets adult audiences.
- **Genre vs Format:** Crime, Anime, and Reality TV are almost exclusively TV Shows; Action, Horror, and Documentaries lean Movie; Dramas span both.
- **Content Length:** PG-13 and R-rated movies average 106–108 minutes; Kids-rated content averages 21–28 minutes.

---

## 🧭 Executive Insight Simulation

**Strengths**
1. Large and varied content library — 8,807 titles from 122 countries spanning nearly 100 years.
2. Focus on fresh content — over 61% added within 3 years of release.
3. Strong international presence, led by the International Movies genre.

**Risks / Gaps**
1. Over-dependence on 3 countries (USA, India, UK) for 42% of content.
2. Limited genre variety — 76% of content falls under just 3 genre types.
3. Poor metadata quality — 30% of titles missing director info, 9% missing cast/country data.

**Recommendations**
1. Invest in underrepresented regions — Africa, Middle East, Southeast Asia.
2. Improve metadata completeness and diversify into niche genres (Sports, Sci-Fi, LGBTQ).

---

## 🛠️ Tools & Techniques

**Tools:** Microsoft Excel, Power Query Editor
**Techniques:** Data Cleaning, Pivot Tables, Charts, Slicers, Conditional Formatting, Dashboard Design

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `Netflix_OTT_Analysis_Alfiya_Sayyed.xlsx` | Full Excel workbook — data cleaning, pivot tables, charts, and interactive dashboard |
| `Netflix_OTT_Report_Alfiya_Sayyed.pdf` | Executive summary report with insights and recommendations |
| `netflix_titles.csv` | Raw source dataset (8,807 titles) |
| `Netflix_Dashboard.png` | Dashboard preview (full view) |
| `Netflix_Dashboard_Top.png` | Dashboard preview (top section) |
| `Netflix_Dashboard_Bottom.png` | Dashboard preview (bottom section) |

---

## 🖼️ Dashboard Preview

![Netflix Dashboard](Netflix_Dashboard.png)

---

## 👩‍💻 Author

**Alfiya Sayyed**
Aspiring Data Analyst | Excel · Power Query · SQL · Power BI (in progress)
