# Urban Mobility vs. Economic Productivity in Latin American Cities (2024)

> **TL;DR:** I combined 1M+ TomTom traffic records with OECD city economic data to test whether congestion is linked to GDP per capita in 15 Latin American cities. **No clear relationship was found.** Mexico City had the highest average congestion delay of all 387 cities in the dataset worldwide, while also ranking among the highest in GDP per capita.

📝 *Notebook written in Spanish. Educational project (TripleTen Data Analyst Bootcamp) using TomTom Traffic Index and OECD Cities data.*

## 🎯 Business problem
Identify how urban mobility relates to economic productivity, to inform where transport-infrastructure investment could matter most.

## 📊 Data
- **TomTom Traffic Index:** 1,004,464 time-stamped records for 387 cities (delay, jam length, traffic index, travel times).
- **OECD City Economy:** 30 rows covering GDP per capita, unemployment, PM2.5 and population for LATAM cities (2023–2024).

## 🔧 Approach
1. Standardized column names (snake_case) and converted dates to `datetime`.
2. Cleaned numbers stored in local formats (thousand separators, decimal commas and `%` symbols) and converted them to numeric.
3. Filtered both tables to 2024 and aggregated traffic metrics by city and year.
4. Joined the traffic and economic data with an **inner join** on city and year, leaving 15 cities in 7 countries.
5. Built a boxplot of congestion delay, a GDP-per-capita histogram and a side-by-side comparison by city.
6. Exported a clean CSV for further analysis.

## 💡 Key findings
- **No direct correlation** between congestion and GDP per capita in the cities analyzed.
- **Mexico City** is a clear outlier: average jam delay of ~2,833 min (worldwide #1 in the dataset, ahead of Tokyo, New York and London).
- Low-congestion cities don't consistently show higher GDP per capita.

## ✅ Recommendations
- Validate the economic figures for the extreme cities before making investment decisions.
- Extend the analysis with more years and control variables (population, density) and compute correlation coefficients.

## 🛠️ Tools
Python · pandas · NumPy · seaborn · matplotlib

---
**Author:** Marcos Sánchez · [LinkedIn](https://www.linkedin.com/in/marc-sanchez-moreno/)
