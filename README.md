# Data Science Salary Insights: Power BI & Tableau Dashboards

Interactive dashboards that explore global data-science salaries from **2020 to 2025**. The same analysis is built in **both Power BI and Tableau**, to compare the two tools and present the findings in each. The dashboards answer:

1. Which data-science roles pay the most?
2. How have salaries changed over time for each experience level?
3. How spread out are salaries within each level?
4. Which roles have grown fastest?

Built for the MSc Artificial Intelligence module CS5803 at Brunel University London (2026).

| Power BI | Tableau |
|---|---|
| ![Power BI dashboard](screenshots/powerbi_dashboard.png) | ![Tableau dashboard](screenshots/tableau_dashboard.png) |

> **Tableau Public (live):** *add your Tableau Public link here*

## Files

```
data_science_salary_dashboard.pbix    Power BI report (5 pages)
data_science_salary_dashboard.twbx    Tableau workbook (sheets, dashboard, story; data included)
powerbi_dashboard.png                 Power BI dashboard screenshot
tableau_dashboard.png                 Tableau dashboard screenshot
```

## Dataset

- **Data Science Salaries 2025**: 93,597 salary records, 317 job titles, companies in 90 countries, 2020–2025
- **Fields:** work year, experience level, employment type, job title, salary in USD, employee residence, remote %, company location and company size
- Most records are from 2023–2025. 2020 has only 75 records, so early-year figures should be read with care.

## Power BI report

| Page | Visual |
|---|---|
| Top 15 Highest Paying Roles | Clustered bar chart |
| Salary Trend by Experience Level (2020–2025) | Line chart |
| Salary Distribution by Experience Level | Box-and-whisker (MAQ custom visual) |
| Salary by Role and Experience Level | Matrix |
| **Dashboard** | All visuals plus a KPI card and slicers for year range, job role, company location and experience level |

**DAX measures:** Avg Salary, Median Salary, Salary Growth (2025 vs 2020) and Experience Salary Range KPI.

## Tableau workbook

| Sheet | Chart |
|---|---|
| SQ1: Top 15 Highest-Paying Roles | Bar |
| SQ2: Salary Trend by Experience Level | Line |
| SQ3: Salary Distribution by Experience Level | Distribution |
| CQ: Average Salary by Role and Experience | Highlight table |
| Salary Growth Clusters by Job Role | Scatter / clusters |
| KPI tiles | Average, Median, Salary Growth, Salary Range |

The sheets come together in an interactive **Dashboard** and a **Story** that walks through the findings.

**Calculated fields:**

- **Experience Type:** maps the codes EN, MI, SE and EX to Entry, Mid, Senior and Executive
- **Country Name:** maps country codes to full names, so labels are the same on every sheet
- **Salary Growth:** average 2025 salary minus average 2020 salary
- **Experience Salary Range KPI:** a `{ FIXED }` LOD expression, so the tile stays the same whatever filters are applied
- **Min Count Filter:** `COUNT([Job Title]) >= 10`, which hides roles with too few records to be reliable

## Key insights

- **Overall:** average salary **$157.5k**, median **$146.2k**
- **Median salary by level:** **Entry $87.6k → Mid $130k → Senior $160.7k → Executive $190k**
- **Growth:** average salary rose by about **$53k (+52%)** from 2020 to 2025. The 2020 sample is small.
- **Recent change:** Entry and Senior averages dipped slightly in 2025, while Executive pay kept rising.
- **Highest-paying roles:** the top-15 chart is led by Analytics Engineering Manager (~$400k) and Data Science Tech Lead ($375k), but these have few records. Among roles with at least 10 records, leadership roles lead: Head of Machine Learning, Engineering Manager, Director of Machine Learning and Head of AI.

## Power BI vs Tableau: what I noticed

- **Power BI:** DAX measures make reusable metrics easy, and slicers give fast filtering. It needed a custom visual for box plots.
- **Tableau:** LOD expressions give precise control over how a level-of-detail metric is calculated, and Story points make it easy to present findings in order.

## How to open

- **Power BI:** open `data_science_salary_dashboard.pbix` in [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows).
- **Tableau:** open `data_science_salary_dashboard.twbx` in Tableau Desktop or the free [Tableau Public](https://public.tableau.com/app/discover) app.

## Skills shown

Power BI · DAX · Tableau · calculated fields · LOD expressions · KPI design · slicers and filters · data mapping rules · dashboards and data stories · exploratory data analysis

## Author

**Vigneshwaran Vijayan**, MSc Artificial Intelligence, Brunel University London
