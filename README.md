# ApexPlanet Data Analyst Internship Portfolio

**A single-point portfolio of my complete ApexPlanet Data Analytics Internship**

This repository consolidates the full internship journey: from initial data exploration and SQL analysis to an interactive dashboard, statistical hypothesis testing, executive reporting, and professional presentation.

## Portfolio at a glance

| Area | Outcome |
|---|---|
| Dataset | 1,000 sales records across 12 source fields |
| Reporting period | January 2025–January 2026 |
| Core tools | Python, pandas, SQL, Excel, JavaScript, PowerPoint |
| Core deliverables | Exploratory notebook, dashboard, deep-dive report, presentation |
| Key outcome | Converted sales data into decision-ready insights and testable recommendations |

> The source analysis contains 992 distinct orders, ₹139.4 million in recorded gross sales, 947 unique customers, and 5,435 units sold.

## Internship journey

### Task 1 — Sales Data Exploration

The foundation: cleaning the sales dataset, validating data quality, producing descriptive statistics, and identifying relationships in the data.

- [View Task 1 repository](https://github.com/SayantikaDey2004/ApexPlanetInternship)
- [Open the source dataset](https://github.com/SayantikaDey2004/ApexPlanetInternship/blob/main/ApexPlanet_DataAnalytics_Dataset.xlsx)

**Key work**
- Loaded and inspected 1,000 records
- Identified missing values and data-quality limitations
- Used pandas and NumPy for cleaning and summary analysis
- Used Matplotlib and Seaborn for exploratory visualization
- Applied SQLite for structured SQL queries

### Task 2 — Interactive Excel Dashboard

The first polished business deliverable: an Excel dashboard that summarizes sales performance and makes the key findings accessible to stakeholders.

- [View Task 2 repository](https://github.com/SayantikaDey2004/ApexPlanetInternshipTask2)
- [Open the dashboard workbook](https://github.com/SayantikaDey2004/ApexPlanetInternshipTask2/blob/main/ApexPlanet_Dashboard.xlsx)

**Key work**
- Built KPI views for revenue, orders, customers, and units
- Designed pivot-based summaries and charts
- Used Excel to turn exploratory findings into a stakeholder-friendly report
- Added structured filters and visual analysis

### Task 3 — Web Dashboard and Deep-Dive Report

A product-style sales intelligence experience built for browser use, combining dynamic filtering, clear visual design, pre-aggregated reporting, and an age-segment deep dive.

- [View Task 3 repository](https://github.com/SayantikaDey2004/ApexPlanetInternshipTask3)
- [Open the dashboard source](https://github.com/SayantikaDey2004/ApexPlanetInternshipTask3/blob/main/ApexPlanet_Submission/index.html)
- [Read the deep-dive report](https://github.com/SayantikaDey2004/ApexPlanetInternshipTask3/blob/main/ApexPlanet_Submission/deep_dive_report.md)

**Key work**
- Built the dashboard with semantic HTML, CSS, and JavaScript
- Added category, city, age-band, and gender filters
- Created revenue, product, category, geography, and monthly visualizations
- Published privacy-safe, pre-aggregated data only
- Documented KPI definitions, findings, limitations, and partial-period risks

### Task 4 — Statistical Analysis and Executive Presentation

The final analysis stage: defining and testing hypotheses, checking segment differences, documenting limitations, and presenting recommendations.

- [View Task 4 repository](https://github.com/SayantikaDey2004/ApexPlanetInternshipTask4)
- [Download the final presentation](./Apex_Planet_Final_Presentation.pptx)
- [Read the hypothesis testing summary](./hypothesis_testing_summary.md)

**Key findings**
- Electronics is the largest revenue category
- The 26–35 band has the highest recorded revenue
- The 18–25 band has the highest average order value
- Gender has no statistically significant observed effect on average transaction value
- Age-band revenue differences do not provide sufficient evidence for demographic budget allocation

**Statistical conclusion**

At **α = 0.05**, Welch's t-tests showed no statistically significant difference between male and female transaction values or between the 18–25 and 26–35 age bands. A chi-square test also did not establish a significant relationship between gender and category choice.

## Master portfolio website

This repository includes a responsive portfolio landing page:

- [index.html](./index.html) — portfolio homepage
- [styles.css](./styles.css) — responsive visual system

Open `index.html` in a browser, or publish this repository using GitHub Pages.

## Technical skills demonstrated

| Skill area | Technologies and techniques |
|---|---|
| Data preparation | Missing-value assessment, cleaning, type conversion, validation |
| Data analysis | Python, pandas, NumPy, descriptive statistics, SQL, SQLite |
| Visualization | Excel pivot reports, Matplotlib, Seaborn, custom web charts |
| Statistical analysis | Hypothesis design, Welch t-tests, chi-square testing, p-values |
| Web development | HTML5, CSS3, JavaScript, responsive layouts |
| Business reporting | KPI design, dashboard storytelling, executive summaries, limitations |
| Presentation | PowerPoint, final deck design, recommendations, reproducible deliverables |
| Version control | Git, GitHub repositories, README documentation, GitHub Pages |

## Key learnings

- Reliable analysis begins with understanding data quality, missing values, and source limitations.
- Descriptive metrics are useful, but they do not automatically establish cause or business impact.
- Dashboards should answer operational questions without exposing unnecessary row-level data.
- KPI definitions must be explicit: gross revenue is not profit, and AOV does not measure customer profitability.
- Statistical results should be communicated with uncertainty, test assumptions, and business context.
- A strong portfolio connects analysis, evidence, visualization, and action rather than repeating raw results.
- A final recommendation should be specific and measurable, while identifying the data still required.

## Business recommendations

1. Prioritize category-led growth, especially Electronics, while maintaining a diversified offer mix.
2. Use 18–25 for premium-value experiments and 26–35 for broader reach or retention experiments.
3. Run controlled A/B tests before allocating budgets by demographic segment.
4. Add profit, customer acquisition, conversion, and repeat-purchase fields for stronger commercial analysis.
5. Establish reporting controls for missing ages and cities and distinguish partial-period data from full periods.

## Repository structure

```text
.
├── index.html                             # Portfolio landing page
├── styles.css                             # Responsive website styles
├── Apex_Planet_Final_Presentation.pptx    # Final refined presentation deck
├── hypothesis_testing_summary.md          # Statistical test design and conclusions
└── README.md                              # Internship project homepage
```

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/ (root)`.
4. Save. GitHub will publish `index.html` as the portfolio homepage.
