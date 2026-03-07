# Dashboard Folder

This folder contains the **web-based dashboard** for visualizing 2020 A/L student performance.

## Contents

- `student_performance_dashboard.html` – Main dashboard page  
  All CSS and JavaScript are included internally within the HTML file. No separate style or script files are required.

## Features

- Interactive visualizations for:
  - Pass/Fail Distribution
  - Performance Levels
  - Stream & Gender Comparisons
  - Average Z-Score by Stream
  - Syllabus Type Distribution
  - Top 10 Grade Combinations
- KPI stats and performance bars provide summary insights
- Fully responsive design with grids, cards, and gradients

## Usage

1. Open the `student_performance_dashboard.html` file in a web browser.  
2. When prompted, **upload your processed CSV file** (e.g., `2020_AL_student_performance.csv`).  
   - The CSV file should include cleaned and processed student performance data with fields such as Z-scores, grades, stream, gender, and pass/fail status.  
3. After uploading, all charts and statistics are automatically generated.

> **Note:** Since the HTML reads the CSV from the user upload, no CSV file is included in this folder. Ensure your processed CSV is ready before opening the dashboard.
