# 📊 DVA Team 9 – Outreach Performance & Connectivity Analysis
### Full Project Documentation | Weeks 1–3

> **Data Validation, Analysis & Strategic Recommendations for Student Outreach Campaigns**
> Prepared by DVA Team 9 | Excelerate DVA Programme | 2025

---

## 👥 Team Members

| Name | Role |
|------|------|
| Purity Musambi | Data Analyst |
| Angela Mokhele | Data Analyst |
| Mercy Wanjiku Muigai | Data Analyst |

---

## 🗂️ Project Overview

This repository documents the full three-week deliverable for the **Data Visualisation Associates (DVA) Programme**, focused on analysing outreach call data for a university's student recruitment campaigns.

The project follows the complete data analytics pipeline — from raw data exploration and cleaning, through database modelling and dashboard creation, to SQL validation and strategic insight presentation.

**Key Business Question:**
> *How can outreach performance be improved without increasing call volume?*

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Excel / Google Sheets** | Initial data exploration, cleaning & intermediate hosting |
| **PostgreSQL (pgAdmin 4)** | Database modelling, master table creation & SQL validation |
| **Looker Studio** | Interactive dashboard & visual reporting |
| **Google Sheets Connector** | Bridge between PostgreSQL exports and Looker Studio |

---

## 📁 Repository Structure

```
DVA_TEAM_9_Full_Project/
│
├── Week_1/
│   ├── EDA_Report.pdf
│   ├── Data_Cleaning_Summary.pdf
│   └── SQL_Imports/
│       ├── ApplicationData_import.sql
│       ├── CampaignData_import.sql
│       ├── OutreachData_import.sql
│       └── MasterTable_creation.sql
│
├── Week_2/
│   ├── Looker_Dashboard_Screenshot.png
│   ├── Data_Connection_Proof.pdf
│   └── Design_Documentation/
│
└── Week_3/
    ├── SQL_Validation_Scripts/    (15 queries)
    ├── Data_Validation_Report/
    ├── Visual_Representations/    (14 charts)
    ├── Insight_Summary/
    └── Stakeholder_Presentation.pptx
```

---

## 📅 WEEK 1 — Exploratory Data Analysis (EDA) & Data Cleaning

### Dataset Overview

Three interrelated datasets were used across the project:

| Dataset | Description | Key Field |
|---------|-------------|-----------|
| **Applicant Data** | Demographics, application status | `App_ID` |
| **Outreach Data** | Communication logs, call outcomes | `Reference_ID` |
| **Campaign Data** | Campaign metadata, performance metrics | `Campaign_ID` |

These datasets are linked via shared identifiers: `App_ID` connects Applicant ↔ Outreach, and `Campaign_ID` connects Outreach ↔ Campaign.

---

### 🔍 EDA Findings

#### Data Quality Issues Identified

| Dataset | Field | Issue | Impact |
|---------|-------|--------|--------|
| Applicant Data | `App_ID` | 3,234 corrupted values; 4,321 converted to NaN | Primary key integrity compromised |
| Applicant Data | `Country` | ~5,831 placeholder (`_`) entries; 817 contaminated with email IDs | Required imputation to 'Unknown' |
| Outreach Data | `Reference_ID` | 4,321 NaN/missing values | Orphaned records break relational joins |
| Outreach Data | `Received_At` | Mixed date formats (MM-DD-YYYY vs YYYY-MM-DD) | Standardisation required for time-series |
| Campaign Data | `Start_Date` | Mixed formats (`3/20/2024 0:00` vs `2024-11-09 00:00:00`) | Must standardise for performance analysis |

#### Distribution & Anomaly Analysis

| Finding | Insight |
|---------|---------|
| Total records (37,882) far exceed unique applicants (15,347) | Data is **denormalized** — aggregation by `App_ID` required for accurate counts |
| Volume heavily concentrated in India, Ghana, Nigeria | Casing inconsistencies must be resolved before plotting |
| 24,498 of 37,881 outreach outcomes = "Not connected" | Critical operational bottleneck skewing communication efficiency metrics |

#### Preliminary Visualisations (Week 1)
- **Chart 1:** Geographic Concentration of Applicants — India dominates, followed by Unknown/Ghana/Nigeria
- **Chart 2:** Applicant Data Structural Complexity — total records (37,882) vs unique App_IDs (15,347)
- **Chart 3:** Missing and Corrupted Critical Data — valid vs total records comparison
- **Chart 4:** Outreach Trend Visualisation — "Not connected" overwhelmingly dominates all outcome categories

---

### 🧹 Data Cleaning Summary

| Issue | Dataset & Field | Quantity Affected | Solution Applied |
|-------|----------------|-------------------|-----------------|
| Corrupted/Missing Primary Keys | Applicant: `App_ID` / Outreach: `Reference_ID` | 4,321 records | Records removed entirely — core dataset: 33,561 rows |
| Date Format Inconsistency | Outreach: `Received_At` / Campaign: `Start_Date` | All entries | Standardised to `YYYY-MM-DD` SQL format |
| Text Casing Inconsistency | Applicant: `Country` | Varies (e.g., 'nigeria' vs 'India') | Standardised to Title Case |
| Missing Country Data | Applicant: `Country` | 5,831 (`-` placeholders) | Imputed to `'Unknown'` |
| Country Field Contamination | Applicant: `Country` | Varies (email IDs with `@`) | Identified via regex; flagged as `'Unknown'` |
| Structural Duplication | Applicant: `App_ID` | 37,882 records / 15,347 unique | Denormalization retained; distinct counts used in analysis |

#### Key Outcomes of Cleaning
- ✅ **Relational:** `App_ID` / `Reference_ID` primary keys reliable for joining tables
- ✅ **Consistent:** All date and categorical fields standardised for accurate aggregation
- ✅ **Integrity:** Corrupted and unjoinable records removed — reliable foundation for Master Table

---

### 🗄️ Database Imports (PostgreSQL)

All three cleaned datasets were imported into PostgreSQL (`excelerate week1` database):

```sql
-- ApplicantData Table
CREATE TABLE ApplicantData (
  App_ID VARCHAR, Country VARCHAR,
  University VARCHAR, Phone_Number VARCHAR
);

-- CampaignData Table (23 rows)
-- Fields: ID, Name, Category, Intake, University, Status, Start_Date

-- OutreachData Table (37,880 rows)
-- Fields: Reference_ID, Received_At_date, Received_At_time, University,
--         Caller_Name, Outcome_1, Remark, Campaign_ID, Escalation_Required

-- MasterTable — joins all three datasets (37,880 rows)
CREATE TABLE MasterTable AS
SELECT
  a.App_ID, a.Country, a.University AS Applicant_University,
  a.Phone_Number, c."ID" AS Campaign_ID,
  c."Name" AS Campaign_Name, c.Category, c.Intake,
  c.Status AS Campaign_Status, c.Start_Date AS Campaign_Start_Date,
  o.Reference_ID, o.Received_At_date, o.Received_At_time,
  o.Caller_Name, o.Outcome_1, o.Remark
FROM ApplicantData a
JOIN OutreachData o ON a.App_ID = o.Reference_ID
JOIN CampaignData c ON o.Campaign_ID = c."ID";
```

---

## 📅 WEEK 2 — Dashboard Development (Looker Studio)

### 🖥️ Live Dashboard

**Title:** Outreach Performance and Connectivity Dashboard
**Record Count:** 37,795

> 🔗 **[View Live Dashboard](https://lookerstudio.google.com/reporting/ea099438-ba43-4175-be89-b88d114ba748?s=q5xiu8uy0DU)**

#### Dashboard Components

| Visualisation | Type | Key Insight |
|---------------|------|-------------|
| Connectivity Rate | Pie chart | 23.6% Connected vs 76.4% Not Connected |
| Connectivity Rate by Agent | Grouped bar chart | Agent-level performance comparison |
| Connectivity Rate by Campaign | Horizontal bar chart | Campaign connected vs not-connected |
| Calls Record per Campaign | Bar chart | FA24IP leads with ~9.5K records |
| Record Count by Country | Bar chart | India dominates; Ghana & Nigeria follow |
| Need for Escalation | Donut chart | ~98% require no escalation |
| Record Count over Time | Line chart | Call volume trends Jan 2023 – Nov 2024 |

**Interactive Filters:** Country · Caller_Name · Campaign_ID · Date Range

---

### 🔗 Data Connection Pipeline

```
Raw Data (Excel/CSV)
       ↓
Data Cleaning (Google Sheets)
       ↓
PostgreSQL Master Table
       ↓
CSV Export
       ↓
Google Sheets  ←  Cleaned_Master_Table (25 fields)
       ↓
Looker Studio  ←  Google Sheets native connector
```

**Steps Followed:**
1. Structured master table built and validated in PostgreSQL
2. Master table exported from PostgreSQL as CSV
3. CSV imported into Google Sheets for hosting
4. Google Sheets connected to Looker Studio via native connector
5. Field types, metrics, and data integrity verified in Looker Studio

**Validation Checks:**
- ✅ Record counts matched across PostgreSQL, Google Sheets, and Looker Studio (37,795)
- ✅ Key metrics validated: total calls, connected calls, disconnected calls
- ✅ Filters, date fields, and interactive elements tested for responsiveness

---

## 📅 WEEK 3 — SQL Validation, Analysis & Stakeholder Presentation

### 🧹 Final Data Validation Summary

| Metric | Value |
|--------|-------|
| Original Records | 37,882 |
| Clean Records (Master Dataset) | **37,795** |
| Records Removed | 87 |
| Duplicate Records Deleted | 77 |
| Error Records Deleted | 10 |
| Missing App_IDs (flagged N/A) | 4,318 |
| Missing Phone Numbers | 11 |
| Unknown Countries | 693 |

> ⚠️ **Anomaly Flagged:** 5 records with `Phone_Number = N/A` show `Connectivity = Connected` — retained with flag for stakeholder review.

---

### 📋 SQL Validation Scripts (15 Queries)

| # | Query | Key Result |
|---|-------|-----------|
| 1 | Total Record Count | **37,795** |
| 2 | Total Missing Values | 4,318 App_IDs; 11 phone numbers; 693 unknown countries |
| 3 | Duplicate Detection | 11 duplicate sets identified |
| 4 | Calls Connectivity Rate | 8,928 Connected / 28,867 Not Connected |
| 5 | Record Count per Country | India: 17,424 · Ghana: 4,212 · Nigeria: 4,130 |
| 6 | Agent Performance (Volume) | Rudra: ~14,807 · Prajwal: 7,224 · Jyoti: 5,911 |
| 7 | Agent Connectivity Rate (%) | Pranjal: 53.85% · Namrata: 37.50% · Rudra: 18.68% |
| 8 | Agent Calls by Country | 475 country-agent combinations |
| 9 | Campaign by Record Count | FA24IP: 9,563 · FA24SIC: 5,623 · SP25NIQ: 4,367 |
| 10 | Campaign by Connectivity | FA24IP highest volume; AND23 best rate |
| 11 | Campaign Connectivity Rate (%) | AND23: 52% · AANF23: 44.89% · SP25DN1: 5% |
| 12 | Campaign by Escalation | 98% of records: No escalation required |
| 13 | Admission Category by Connectivity | Post Admission: 81.1% of volume; Pre: 18.9% |
| 14 | Category by Connectivity & Campaign | Top: FA24IP Post Admission Not Connected (7,088) |
| 15 | Calls by Hour + Monthly Trends | Peak hour: 19:00 (30.36%) · Peak month: June 2024 |

---

### 📊 Key Metrics & Insights

#### Overall Performance

| Metric | Value |
|--------|-------|
| Overall Connectivity Rate | **23.6%** |
| Conversion Rate | **3.33%** |
| Post Admission Volume | **81.1%** |
| Connected Calls | 8,928 |
| Not Connected Calls | 28,867 |

---

#### 🔎 Insight 1 — The Funnel Breaks AFTER Contact
The gap between connection rate (23.62%) and conversion rate (3.33%) shows the strategy fails **post-contact**. Getting through is not the bottleneck — the conversation and follow-up process is.

---

#### ⏰ Insight 2 — Optimal Contact Timing

| Hour | Connectivity Rate |
|------|-----------------|
| 09:00 | 5.26% ⬇️ Worst |
| 10:00 | 18.96% |
| 15:00 | 26.84% |
| 19:00 | **30.36%** ⬆️ Peak |
| 22:00 | ~32% |

> **Recommendation:** Shift call volume to **17:00–21:00** windows. Morning calls before 10:00 are highly inefficient.

---

#### 👤 Insight 3 — Agent Disparity

| Agent | Total Calls | Connectivity Rate |
|-------|------------|-----------------|
| Pranjal | 26 | **53.85%** 🏆 |
| Namrata | 112 | 37.50% |
| Shailja | 1,170 | 35.56% |
| Prajwal | 7,224 | 31.40% |
| Isha | 1,718 | 29.86% |
| Poppy | 1,345 | 27.96% |
| Jyoti | 5,911 | ~23% |
| Rudra | ~14,807 | **18.68%** ⬇️ Lowest |

> **Finding:** Rudra handles the largest call volume yet achieves the lowest connectivity rate — significantly pulling down the team average.

---

#### 📣 Insight 4 — Campaign Efficiency

| Campaign | Records | Connectivity Rate |
|----------|---------|-----------------|
| AND23 | 75 | **52.00%** ✅ Best |
| AANF23 | 401 | 44.89% |
| BPNND23 | 113 | 33.63% |
| IANF23 | 2,695 | 31.76% |
| FA24IP | 9,563 | ~25% |
| SP25DN1 | Low | **5.00%** ❌ Worst |

> **Recommendation:** Pause **SP25DN1** immediately. Reallocate resources to **AND23** and other high-performing targeted campaigns.

---

#### 🌍 Insight 5 — Geographic Disparity

| Country | Connectivity Rate |
|---------|-----------------|
| South Africa | **45.24%** 🏆 |
| Qatar | ~40% |
| Ghana | 29.06% |
| Pakistan | 18.03% |
| Iran | **13.29%** ⚠️ |

> **Finding:** South Africa proves 45%+ is achievable. Iran and Pakistan suggest operational blocks (dialing issues or time zone misalignment).

---

#### 📅 Insight 6 — Connectivity Declining Over Time

Monthly connectivity dropped from ~47% (Nov 2023) to ~12% (Dec 2024) while call volume grew. This **inverse relationship** confirms that more volume alone is not the solution.

---

#### 🎓 Admission Category Performance

| Category | Record Count | Connectivity Rate |
|----------|-------------|-----------------|
| Post Admission | 30,636 | 23.88% |
| Pre Admission | 7,159 | 22.52% |

---

### 💡 Strategic Recommendations

| # | Recommendation | Expected Impact |
|---|---------------|-----------------|
| 1 | **Improve Post-Connection Workflows** — Revise scripts and follow-up processes | Boost conversion beyond 3.33% |
| 2 | **Optimize Call Timing** — Focus on 17:00–21:00 per time zone | +5–10% connectivity gain |
| 3 | **Agent Training & Rebalancing** — Coach Rudra; redistribute high-volume workload | Raise average team rate toward 30%+ |
| 4 | **Campaign Optimization** — Pause SP25DN1; scale AND23 | Better ROI per call |
| 5 | **Regional Strategy** — Resolve Iran/Pakistan blocks; replicate South Africa model | Unlock underperforming markets |

**Projected Outcome:** 10–15% increase in connectivity rates **without increasing call volume**.

---

## 🚩 Data Anomalies & Notes

- 5 records with `Phone_Number = N/A` show `Connectivity = Connected` — possible source system entry error
- 693 records have unknown country values — reduces geographic analysis precision
- Connectivity rate shows a consistent 14-month downward trend despite rising call volume
- Dataset is denormalized (37,882 records / 15,347 unique applicants) — all applicant-level analysis uses distinct `App_ID` counts

---

## ✅ Full Deliverables Checklist

### Week 1 — EDA & Data Cleaning
- [x] EDA Report (dataset understanding, quality findings, anomaly analysis)
- [x] Preliminary Visualisations (4 charts)
- [x] Data Cleaning Summary (6 issues identified and resolved)
- [x] PostgreSQL imports (ApplicantData, CampaignData, OutreachData, MasterTable)

### Week 2 — Dashboard Development
- [x] Looker Studio Dashboard (7 interactive visualisations)
- [x] Live Dashboard Link
- [x] Proof of Data Connection (PostgreSQL → Google Sheets → Looker Studio)
- [x] Design Documentation (25 fields, field types, connector setup)

### Week 3 — Validation, Insights & Presentation
- [x] SQL Validation Scripts (15 queries)
- [x] Data Validation Report (original vs clean dataset comparison)
- [x] Visual Representations (14 charts/dashboards)
- [x] Insight Summary (6 key insights with actionable recommendations)
- [x] Stakeholder Presentation (PPT — December 22, 2025)

---

## 📬 Contact

For questions about this project, please reach out to DVA Team 9 via the Excelerate programme channels.

---

*This project was completed as part of the **Data Visualisation Associates (DVA) Programme** — Full 3-Week Deliverable.*
