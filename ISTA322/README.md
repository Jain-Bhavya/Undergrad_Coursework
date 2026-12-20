# Project Title: "The Price of Performance: NBA Performance and Salary Analysis"

- **Course**: ISTA322 (Data Engineering)
- **Deliverables**: Final Report, Video Presentation, Raw Code, Streamlit Dashboard (bonus points)
- **Tools Used**: Python (Numpy, Pandas, Plotly), SQL (SQLite), ngrok

## Overview

This was an individual project where I built an ETL pipeline (extraction, transformation, and loading) to analyze NBA players' performance with respect to their salaries. The data was extracted through web scraping ESPN's website and using the NBA API. The extracted data was then transformed by aggregating player stats, dropping duplicates, and defining stats like "TOTAL_PROD." The data was then loaded into a SQLite database with three tables: players, salaries, and game logs. Finally, I created a Streamlit dashboard to visualize the ROI analytics and individual game logs.

## Project Images

![Database schema diagram](https://github.com/user-attachments/assets/adc006b0-21a0-4d8f-86ef-0c4eff33500f)\
*Figure 1: Diagram showing the SQLite database schema.*

![NBA team salary chart](https://github.com/user-attachments/assets/9ec3c83d-3f7d-42e8-87b7-605b6857ed11)\
*Figure 2: Chart showing the aggregated team salaries.*

![Streamlit dashboard screenshot](https://github.com/user-attachments/assets/a3464651-4682-4fd6-9e1e-aa5bc54af16d)\
*Figure 3: Streamlit dashboard showing the sidebar and the pages.*
