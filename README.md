# AI Job Market Analysis Dashboard

## Project Overview
This project is an interactive Tableau dashboard built using an AI Job Market dataset. The dashboard provides insights into AI job salaries, required skills, remote work trends, hiring industries, company sizes, and experience-level salary comparisons.

The project demonstrates:
- Data visualization
- Dashboard design
- KPI creation
- Geographic analysis
- Interactive filtering
- Business intelligence reporting

---

# Dashboard Features

## KPIs
- Total Job Postings
- Average Salary
- Total Countries
- Remote Jobs Percentage

## Visualizations
1. Highest Average Salary by Job Title
2. Country-wise AI Salary Map
3. Experience Level vs Salary
4. Most Frequently Required Skills
5. Remote vs Onsite Salary Comparison
6. Industry Hiring Analysis
7. Education Level vs Salary
8. Company Size vs Salary

---

# Tools Used

- Tableau
- CSV Dataset
- GitHub

---

# Dataset Information

Dataset includes:
- Job Titles
- Salaries
- Company Locations
- Experience Levels
- Required Skills
- Company Size
- Industry
- Remote Work Ratio
- Education Requirements

---

# Dashboard Layout

The dashboard contains:
- KPI cards
- Interactive dropdown filters
- Map visualizations
- Horizontal bar charts
- Salary comparison charts
- Skill analysis charts

---

# Project Workflow

## Step 1 — Data Import
Imported CSV dataset into Tableau.

## Step 2 — Data Cleaning
- Verified data types
- Split skills columns
- Created calculated fields

## Step 3 — Dashboard Development
Created:
- KPI cards
- Salary charts
- Geographic map
- Skill frequency analysis
- Remote work analysis

## Step 4 — Dashboard Design
- Added filters
- Added logo
- Used responsive layout containers
- Applied consistent color palette

---

# Calculated Fields Used

## Remote Work Type

```tableau
IF [remote_ratio] = 100 THEN "Remote"
ELSEIF [remote_ratio] = 0 THEN "Onsite"
ELSE "Hybrid"
END
Remote Job %
SUM(
IF [remote_ratio] = 100 THEN 1
ELSE 0
END
)
/ COUNT([job_title])
Key Insights
Executive AI roles receive highest salaries
Remote jobs represent a major share of AI hiring
Python and SQL are highly demanded skills
Large companies generally offer higher salaries
Experience level strongly affects compensation
Dashboard Preview


Ashwin Pillai