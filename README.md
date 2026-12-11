# Global AI & Technology Jobs Dashboard

An interactive, multi-page Power BI dashboard analyzing global AI and technology jobs: compensation, workforce demographics, remote work, AI adoption and job satisfaction across countries, industries and experience levels.

## 📌 Overview
This project turns a global AI and tech salaries dataset into a three-page report that helps answer questions such as:
- How do salaries and total compensation differ across continents and job categories?
- Which job titles earn the highest base salary?
- How does compensation change with experience level?
- How common are remote work and AI adoption, and how satisfied are employees?
- What does the workforce look like by gender, company size and experience?

## 📂 Dataset
- **File:** `global_ai_tech_salaries_2020_2025`
- **Source:** [add the dataset source and link, e.g. Kaggle]
- **Key fields used:** country, continent, job_title, job_category, industry, experience_level, company_size, work_setting, gender, ai_adoption_level, job_satisfaction, base salary, bonus, stock grant, variable compensation, years at company

## 🛠 Tools Used
- **Power BI Desktop**: data modeling, DAX measures, report design
- **Power Query**: [describe any cleaning you did, e.g. fixed data types, removed duplicates]

## 📊 Report Pages

The report has three main pages (Report 1 to 3), plus a supporting KPI summary page.

### Supporting Page: KPI Summary
A summary page of headline KPI cards, including:
- Total employees, total countries, total job categories
- Average base salary, average bonus, average variable compensation, average stock grant
- Average and highest total compensation
- Remote employees and remote %
- AI-first, significant-AI-adoption and experimenting employees
- Average job satisfaction and average years at company

### Page 2: Global AI & Technology Jobs Overview
- Country slicer for filtering the whole page
- Cards for total employees, average base salary, average total compensation and average job satisfaction
- Bar chart: average total compensation by continent
- Donut chart: employees by AI adoption level, continent and job category
- Treemap: average base salary by job title
- Column chart: total employees by job category

### Page 3: Compensation Analysis
- Industry slicer
- Cards for average total compensation, bonus, variable compensation and stock grant
- Bar chart: average total compensation by continent and job category
- Line chart: average total compensation by experience level
- Column chart: average bonus by continent and job category
- Donut chart: average stock grant by continent and job category

### Page 4: Workforce & Demographics
- Company size slicer
- Cards for total employees, remote %, average job satisfaction and average years at company
- Pie chart: employees by work setting (remote, hybrid, on-site)
- Donut chart: employees by gender
- Column and bar charts: employees and job satisfaction by experience level, continent and job category
- Table: employees by experience level

### Navigation & Interactivity
- Page navigator and action buttons to move between pages
- Slicers for country, industry and company size
- Bookmarks, including an "Original View" to reset filters
- Custom background images on each page

## 🧮 DAX Measures
The report uses custom measures such as:
- `TOTAL EMPLOYEES`, `TOTAL COUNTRIES`, `TOTAL JOB CATEGORY`
- `AVG BASE SALARY`, `AVG TOTAL COMPENSATION`, `HIGHEST TOTAL COMPENSATION`
- `AVG BONUS`, `AVG VARIABLE COMPENSATION`, `AVG STOCK GRANT`
- `REMOTE EMPLOYEES`, `REMOTE %`
- `AI FIRST EMPLOYEES`, `SIGNIFICANT AI ADOPTION`, `EXPERIMENTING EMPLOYEES`
- `AVG JOB SATISFACTION`, `AVG YEARS AT COMPANY`

## 🔍 Key Insights
> Replace these with your own findings from the dashboard, using real numbers.

- [e.g. Continent X has the highest average total compensation at $___]
- [e.g. Job title Y has the highest average base salary]
- [e.g. Compensation rises by ___% from entry level to senior]
- [e.g. ___% of employees work remotely]
- [e.g. Job satisfaction is highest in ___ and lowest in ___]

## 🖼 Screenshots
Add one screenshot per page in a `screenshots/` folder.

![KPI Summary](screenshots/page-1-kpi-summary.png)
![Global Overview](screenshots/page-2-global-overview.png)
![Compensation Analysis](screenshots/page-3-compensation-analysis.png)
![Workforce & Demographics](screenshots/page-4-workforce-demographics.png)

## 📁 Repository Structure
```
├── README.md
├── powerbi_FINAL_PROJECT.pbix
├── data/
│   └── global_ai_tech_salaries_2020_2025.csv
└── screenshots/
```

## ▶️ How to Open
1. Download the `.pbix` file from this repository.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free for Windows).
3. Use the slicers and page buttons to explore.

## 👤 Author
**Nandana C K**
[LinkedIn](https://www.linkedin.com/in/nandana-c-k-) • [GitHub](https://github.com/Nandana-C-K)
