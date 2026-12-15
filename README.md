# 📊 Job Board Application Analytics

### Data Analytics | Python | Google Colab | Power BI

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</p>

---

## 📌 Project Overview

This project analyses job application data from **July to September 2026** to evaluate recruitment performance, applicant engagement, and employer responsiveness.

The objective is to transform application-level data into actionable business insights that help understand:

- 🎯 Which acquisition channels generate the highest hiring conversion?
- 📋 Whether completing all four application steps is associated with a higher shortlisting rate.
- ⏱️ How employer response times differ between paid and unpaid job postings.

**Technology:** Python and Pandas for data analysis, Google Colab for development, and Power BI for interactive visualisation.

---

## 🎯 Business Objectives

The analysis focuses on three key business questions:

| # | Business Question | Analytical Focus |
|---|---|---|
| 01 | Which source brings the most hires per 100 applications? | Hiring Source Performance |
| 02 | Are applicants completing all four steps shortlisted more often? | Application Completion Analysis |
| 03 | How quickly do applicants hear back for paid vs unpaid roles? | Employer Responsiveness |

---

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| 🐍 Python | Data processing and analysis |
| 🐼 Pandas | Data cleaning and manipulation |
| 🔢 NumPy | Numerical operations |
| 📈 Matplotlib / Seaborn | Exploratory data visualisation |
| ☁️ Google Colab | Notebook development |
| 📊 Power BI | Interactive dashboard |
| 🔗 Git & GitHub | Version control and documentation |

---

## 📂 Dataset Overview

- 📅 **Data Period:** July–September 2026
- 📥 **Original Records:** 1,206
- ✅ **Cleaned Records:** 1,200
- 🧾 **Original Columns:** 11
- ➕ **Cleaned Columns:** 12

The dataset contains application-level information, including application sources, job categories, completion status, shortlisting, hiring outcomes, stipend information, and first-response time.

### 🧹 Data Preparation

The following data preparation steps were performed:

- Removed 6 exact duplicate records.
- Handled missing application-source values by categorising them as `unknown`.
- Standardised work-mode and categorical labels.
- Converted date and numeric columns into appropriate data types.
- Derived a `job_type` column using stipend information.
- Preserved missing response-time values to identify applications without a recorded response.

---

## 📊 Analysis & Key Findings

### 1️⃣ Hiring Source Performance

Hiring efficiency was measured using:

\[
\text{Hires per 100 Applications} =
\frac{\text{Total Hires}}{\text{Total Applications}}\times100
\]

| Application Source | Applications | Hires | Hires per 100 |
|---|---:|---:|---:|
| 🏆 Referral | 121 | 13 | **10.74** |
| Email | 160 | 13 | 8.13 |
| Search | 439 | 25 | 5.69 |
| College | 208 | 7 | 3.37 |
| Social | 257 | 6 | 2.33 |
| Unknown | 15 | 0 | 0.00 |

**💡 Key Insights**

- Referral has the highest hiring conversion rate at **10.74 hires per 100 applications**.
- Search generates the highest absolute number of hires, with **25 hires**.
- Source performance was also compared across different job categories.

### 2️⃣ Application Completion & Shortlisting

Applicants were divided into two groups based on completion of the four application steps.

| Completion Group | Applications | Shortlisted | Shortlisting Rate |
|---|---:|---:|---:|
| ✅ Completed all 4 steps | 403 | 195 | **48.39%** |
| ⚠️ Completed fewer than 4 steps | 797 | 74 | **9.28%** |

**💡 Key Insights**

- Applicants completing all four steps have a **48.39%** shortlisting rate.
- Applicants completing fewer steps have a **9.28%** shortlisting rate.
- The difference is **39.10 percentage points**.
- The same direction of association was observed across all six job categories.

### 3️⃣ Paid vs Unpaid Job Response Analysis

Employer responsiveness was evaluated using average response time, median response time, and the proportion of applications without a recorded response.

| Metric | 💰 Paid Jobs | Unpaid Jobs |
|---|---:|---:|
| Applications | 734 | 466 |
| Recorded Responses | 638 | 328 |
| Average Response Time | **3.22 days** | **7.62 days** |
| Median Response Time | 3 days | 7 days |
| No Recorded Response | **13.08%** | **29.61%** |

**💡 Key Insights**

- Unpaid job applications take approximately **4.40 days longer** to receive a response on average.
- The no-response rate for unpaid postings is **16.53 percentage points higher**.
- Employer responsiveness is an area for potential operational improvement.

---

## 📈 Power BI Dashboard

An interactive Power BI dashboard is being developed to present the key findings through visualisations and KPI cards.

### Dashboard Components

- 📌 Total Applications
- 🎯 Total Hires
- 📊 Hiring Conversion Rate
- ⏱️ Average Response Time
- 📈 Hiring Performance by Application Source
- 📋 Shortlisting Rate by Completion Group
- 💰 Paid vs Unpaid Response-Time Comparison
- ⚠️ No-Response Rate Comparison
- 🔎 Interactive filters for job category, source, and work mode

**Dashboard screenshots:** `powerbi/screenshots/`

---

## 📁 Repository Structure

```text
job-board-application-analytics/
│
├── 📂 data/
│   └── job_board_applications_cleaned.csv
│
├── 📂 notebooks/
│   └── Job.ipynb
│
├── 📂 analysis_exports/
│   ├── source_hiring_performance.csv
│   ├── role_source_hiring_performance.csv
│   ├── completion_shortlisting_analysis.csv
│   ├── role_completion_shortlisting_analysis.csv
│   ├── paid_unpaid_response_analysis.csv
│   └── role_wise_response_analysis.csv
│
├── 📂 powerbi/
│   ├── Job_Board_Analytics.pbix
│   └── 📂 screenshots/
│
├── 📂 report/
│   └── Manager_Note.docx
│
├── 📄 README.md
└── 📄 .gitignore
```

---

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open `notebooks/Job_Board_Analysis.ipynb` in Google Colab.
3. Upload or mount the cleaned dataset from the `data/` directory.
4. Install any missing dependencies.
5. Execute the notebook cells sequentially.
6. Review the generated analysis exports.
7. Open `powerbi/Job_Board_Analytics.pbix` using Power BI Desktop.

---

## 💼 Business Recommendations

Based on the analysis:

- 🏆 Prioritise referral channels while continuing to monitor Search as a high-volume acquisition source.
- 📋 Simplify the application journey and investigate where applicants drop off before completing all four steps.
- ⏱️ Introduce a response-time monitoring process for unpaid postings.
- 🔔 Pilot automated employer reminders for applications that remain unanswered.

The impact of these actions can be evaluated by monitoring hiring conversion, application completion, and employer response metrics in the following month.

---

## ⚠️ Data Limitations

- The dataset is synthetic and covers a limited three-month period.
- Missing response-time values indicate no response recorded in the available dataset, not necessarily permanent non-response.
- Average and median response times are calculated only for applications with recorded response times.
- Small sample sizes for certain source and job-category combinations may produce unstable conversion rates.
- The observed relationships are descriptive and do not establish causation.

---

## 📝 Tools & Assistance Disclosure

Python and Pandas were used for data cleaning, processing, and analysis. Power BI was used for dashboard development. AI assistance was used for analytical guidance, interpretation, and project documentation.

---

<p align="center">
  <b>📊 Turning Recruitment Data into Actionable Business Insights</b>
</p>
