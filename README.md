# 2020 Advanced Level (A/L) Student Performance Analysis

## Project Overview

This project explores the **2020 Advanced Level (A/L) examination results** in detail. The goal is to clean, analyze, and visualize student performance data to uncover meaningful patterns and insights across subjects, streams, and demographic factors.

The project consists of two main components: 

1. **Data Analysis (Jupyter Notebook)** – Cleaning, EDA, and advanced performance analysis.
2. **Web-based Dashboard (HTML/CSS/JS)** – Interactive frontend to visualize performance metrics and trends.

---

## Objectives

- Clean and preprocess the raw dataset, handling missing, inconsistent, or invalid values.
- Analyze subject-wise results and ranking (sub1, sub2, sub3, district rank, island rank).
- Examine trends by **syllabus type**, **gender**, **stream**, and other demographic factors.
- Visualize distributions, trends, and relationships across subjects, ranks, and categories.
- Provide insights into factors influencing student performance in the 2020 A/L exams.

---

## Tools and Libraries

### Data Analysis
- **Python (Jupyter Notebook)**
- **Pandas** & **NumPy** for data manipulation
- **Matplotlib** & **Seaborn** for visualization

### Frontend Dashboard
- **HTML, CSS, JavaScript**
- **Chart.js** for interactive charts
- **PapaParse** for reading CSV files in the browser

---

## Data Analysis Workflow

### Stage 1 — Data Cleaning
- Standardized categorical columns (gender, stream, syllabus)
- Cleaned and extracted numeric ranks for district and island ranks
- Validated and corrected **Date of Birth** fields
- Calculated age from cleaned DOBs
- Removed students marked “Absent” for any subject
- **Result:** Clean, consistent dataset ready for exploratory analysis

### Stage 2 — Exploratory Analysis (EDA)
- Examined distributions of numeric columns (subject scores, Z-scores, ranks)
- Compared performance across categorical factors (gender, stream, syllabus)
- Visualized patterns, clusters, and outliers to understand trends
- Insights informed deeper performance analysis

### Stage 3 — Performance Insights & Advanced Analysis
- **Pass/Fail Analysis:** Identified students who passed all, failed at least one, or failed all subjects
- **Grade Distribution:** Counted students achieving A, B, C, S, and F grades
- **Stream Performance Comparison:** Compared average Z-scores across streams: Arts, Commerce, Bio Science, Physical Science, Technology, Non-Stream

#### Key Findings

1. **Pass/Fail Analysis**
   - Majority passed all subjects
   - Some students failed one or more subjects; non-stream and technology streams had higher failure rates

2. **Grade Distribution**
   - Most grades were **C** and **S** (moderate performance)
   - Few students achieved **A** or **B**
   - **F grades** exceeded combined A and B grades, highlighting a notable failure proportion

3. **Stream Performance**
   - **Physical Science:** Highest average Z-scores
   - **Art & Engineering Technology:** Lower average Z-scores but higher pass rates for Art
   - **Non-Stream:** Lowest Z-scores and highest failure rates

**Overall Insight:** Students mostly passed all subjects with moderate performance. Stream type influences performance, with Physical Science students performing best in Z-scores and Art students having the highest pass rates.

---

## Processed Dataset

After analysis, the processed student performance data was exported to:
data/processed_data/2020_AL_student_performance.csv


This dataset includes cleaned and standardized fields, Z-scores, performance levels, pass/fail status, and other relevant metrics.

---

## Web-based Dashboard

An interactive **frontend dashboard** was developed using **HTML, CSS, and JavaScript**:

- Users are prompted to **upload a CSV file** (processed data)
- Visualizations are dynamically generated using **Chart.js**:
  - Pass/Fail Distribution
  - Performance Levels
  - Stream & Gender Comparisons
  - Average Z-Score by Stream
  - Syllabus Type Distribution
  - Top 10 Grade Combinations
- KPI stats and performance bars provide summary insights
- Fully responsive and visually styled with CSS gradients, cards, and grids

---

## License

This project is licensed under the Creative Commons Attribution-NonCommercial 4.0 International License.

You are free to view and learn from the code, but you may not use this project for commercial purposes.

See the [LICENSE](LICENSE.md) file for full details.
