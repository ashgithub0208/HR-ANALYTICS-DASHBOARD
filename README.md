# HR Analytics Dashboard 📊

An interactive Power BI dashboard that analyzes employee attrition patterns across an organization, uncovering the key drivers behind why employees leave and helping HR teams make data-backed retention decisions.

![HR Analytics Dashboard](HRANALYTICSDASHBOARD.png)

## 🎯 Objective

Help an organization improve employee performance and retention by building an HR Analytics dashboard that identifies the key factors driving attrition — and turns that insight into action.

## 📁 Dataset

- **Source file:** `HR_Analytics.csv`
- **Records:** 1,470 employees
- **Columns:** 37, including demographics (Age, Gender, Education), job details (Department, JobRole, JobLevel), compensation (MonthlyIncome, SalarySlab, DailyRate), satisfaction metrics (JobSatisfaction, EnvironmentSatisfaction, WorkLifeBalance), and tenure (YearsAtCompany, YearsInCurrentRole, YearsSinceLastPromotion)

## 🛠️ Tools & Tech Stack

- **Power BI Desktop** — dashboard design & DAX measures
- **Power Query** — data cleaning and transformation
- **DAX** — calculated measures (Attrition Rate, Average Age, Average Salary, Average Years)

## 📌 Key Features

- **KPI Cards:** Count of Employees, Attrition Count, Attrition Rate, Average Age, Average Salary, Average Years at Company
- **Attrition by Age** — bar chart breaking down attrition across age bands (18–25, 26–35, 36–45, 46–55, 55+)
- **Attrition by Education Field** — donut chart showing attrition share by educational background (Life Sciences, Medical, Marketing, Technical Degree, Other)
- **Attrition by Job Role** — matrix and bar chart highlighting which roles (Laboratory Technician, Sales Executive, Research Scientist, etc.) see the highest attrition, broken down by Job Satisfaction rating
- **Attrition by Years at Company** — area chart tracking attrition against tenure, revealing a sharp spike in early-tenure attrition
- **Attrition by Gender** — comparison of male vs. female attrition counts
- **Salary Slab Distribution** — employee count by income bracket
- **Department Filters** — slicers for Human Resources, Research & Development, and Sales

## 📈 Key Insights

- Overall attrition rate stands at **16.1%** (237 out of 1,470 employees)
- Employees aged **26–35** show the highest attrition volume (116 cases)
- Attrition spikes sharply within the **first year** of employment before tapering off with tenure
- **Laboratory Technician** and **Sales Executive** roles report the highest attrition counts
- Employees with **Life Sciences** and **Medical** educational backgrounds make up the largest share of attrition
- Male employees show a notably higher attrition count than female employees

## 💡 Project Learnings

- Identified key factors contributing to employee attrition
- Surfaced insights to help improve the hiring process
- Highlighted opportunities to improve employee experience
- Connected engagement metrics to a more productive workforce
- Reinforced the link between transparency and employee trust

## 📂 Repository Structure

```
HR-Analytics-Dashboard/
│
├── HR_ANALYTICS_DASHBOARD.pbix   # Power BI dashboard file
├── HR_Analytics.csv              # Source dataset
├── HRANALYTICSDASHBOARD.png      # Dashboard screenshot
└── README.md                     # Project documentation
```

## 🚀 How to Use

1. Clone this repository
2. Open `HR_ANALYTICS_DASHBOARD.pbix` in Power BI Desktop
3. Use the department slicers (Human Resources / R&D / Sales) to filter the view
4. Explore attrition patterns by age, education, job role, and tenure

## 👤 Author

**Ashmit Srivastava**
- GitHub: [@ashgithub0208](https://github.com/ashgithub0208)
- LinkedIn: [ashmit-srivastava0208](https://linkedin.com/in/ashmit-srivastava0208)
- Email: ashmitsrivastava0208@gmail.com

---
⭐ If you found this project useful, consider giving it a star!
