# 🚇 Metro Transit Analytics — SQL & Power BI Business Intelligence Case Study

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=flat)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

An end-to-end business intelligence project for a simulated metro rail operator — from a normalized MySQL database, through SQL-based analysis, to an interactive Power BI executive dashboard.

📊 **[View the full write-up (PDF)](docs/Metro_Transit_Analytics_Report.pdf)** • 📁 [SQL Scripts](sql/) • 📈 [Power BI File](powerbi/) • 📄 [Project Brief](docs/project-brief.pdf)

---

## Dashboard Preview

![Metro Transit Analytics Dashboard](assets/dashboard-overview.png)

---

## Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Database Design](#database-design)
- [SQL Analysis Highlights](#sql-analysis-highlights)
- [Power BI Data Model](#power-bi-data-model)
- [Key DAX Measures](#key-dax-measures)
- [Dashboard Features](#dashboard-features)
- [Business Insights](#business-insights)
- [Recommendations](#recommendations)
- [How to Reproduce](#how-to-reproduce)
- [Author](#author)

---

## Overview

This project simulates a metro rail operator's ticketing system and builds a complete analytics pipeline on top of it: a normalized MySQL database (~1,490 bookings across 465 passengers, 20 trains and 25 stations in 6 cities), SQL-based validation and analysis, and a single-page interactive Power BI dashboard for executive reporting.

The goal was to give transit management a consolidated, filterable view of revenue, ridership, route performance and seat class adoption — so that scheduling, pricing and station investment decisions can be made from evidence rather than intuition.

## Business Problem

Metro rail operators generate large volumes of transactional data through ticketing systems, but it's often siloed inside operational databases and inaccessible to planning and revenue teams. Without a consolidated reporting layer, questions about route profitability, peak booking periods, or seat class mix require ad hoc queries and manual spreadsheet work.

**Objectives:**
- Design a normalized relational database representing passengers, stations, trains and bookings
- Validate data integrity using SQL constraints, joins and aggregate analysis
- Build a Power BI data model supporting fast, cross-filterable reporting
- Deliver an executive dashboard summarizing revenue, bookings and network performance
- Translate the analysis into actionable business recommendations

## Tech Stack

| Tool | Purpose |
|---|---|
| MySQL | Database |
| SQL | Analysis |
| Power Query (M) | Data Preparation |
| Power BI | Visualization |
| DAX | Calculations |

## Dataset

| Attribute | Detail |
|---|---|
| Database Engine | MySQL |
| Tables | 4 (Passengers, Stations, Trains, TicketBookings) |
| Booking Records | 1,490 ticket transactions |
| Passenger Records | 465 |
| Station Records | 25 stations across 6 cities |
| Train Records | 20 trains |

**Entity Relationship Diagram:**

![ER Diagram](assets/er-diagram.jpg)

## Repository Structure

```
metro-transit-analytics/
├── README.md
├── LICENSE
├── assets/                 # Screenshots used in this README
├── sql/                    # All .sql scripts (schema, constraints, analysis queries)
│   ├── 01_schema.sql
│   ├── 02_constraints.sql
│   └── 03_analysis_queries.sql
├── powerbi/                 # .pbix file (and/or a link if too large for GitHub)
│   └── Metro_Transit_Analytics.pbix
├── docs/                     # Full written report + original assignment
│   ├── Metro_Transit_Analytics_Report.pdf
│   └── project-brief.pdf     # Original schema, seed data & 34 practice questions
└── data/                     # Sample/simulated dataset (CSV exports), if shareable
```

## Database Design

The schema follows Third Normal Form (3NF): passenger, station and train attributes are stored once in their own tables, and `TicketBookings` stores only foreign keys plus transaction-specific attributes (fare, seat class, booking date, travel time).

`TicketBookings` is the central fact table with relationships to `Passengers`, `Trains`, and two separate relationships to `Stations` (boarding and destination). Integrity is enforced with primary/foreign keys, a `CHECK` constraint on minimum passenger age, a `CHECK` constraint on positive fare/travel time, and `UNIQUE` constraints on passenger email and station name.

## SQL Analysis Highlights

Example — revenue by train, using an inner join with `GROUP BY` and `HAVING`:

```sql
SELECT t.train_name, SUM(tb.fare) AS total_revenue
FROM Trains t
INNER JOIN TicketBookings tb ON t.train_id = tb.train_id
GROUP BY t.train_name
ORDER BY total_revenue DESC;
```

The project also demonstrates window functions (`RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`), a running total using `SUM() OVER`, CTEs, a reusable SQL `VIEW`, composite indexing, and transaction testing with `START TRANSACTION` / `ROLLBACK`.

See [`sql/03_analysis_queries.sql`](sql/03_analysis_queries.sql) for the complete set of queries.

## Power BI Data Model

![Power BI Model View](assets/power-bi-model-view.png)

The semantic model follows a star schema: `TicketBookings` as the fact table, with `Passengers`, `Trains`, `Stations` (role-played twice, for boarding and destination), and a `Calendar` table as dimensions. All relationships filter in a single direction from dimensions into the fact table.

## Key DAX Measures

```dax
Total Revenue = SUM('TicketBookings'[fare])
Total Bookings = COUNTROWS('TicketBookings')
Total Passengers = DISTINCTCOUNT('TicketBookings'[passenger_id])
Average Fare = DIVIDE([Total Revenue], [Total Bookings])
Total Trains = DISTINCTCOUNT('Trains'[train_id])
```

## Dashboard Features

- **Interactive slicers** — filter by Booking Date, Seat Class, Route, Boarding Station and Destination Station
- **Cross-filtering** — click any chart segment to filter every other visual on the page
- **Dynamic KPI cards** — Total Revenue, Total Bookings, Total Passengers, Average Fare, Avg Travel Time, Total Trains
- **Trend and distribution visuals** — revenue trend, monthly bookings, seat class split, top routes/trains/stations

![Dashboard Filtered View](assets/dashboard-filtered.png)

## Business Insights

- Total revenue reached ₹146.09K from 1,490 bookings, averaging ₹98.05 per ticket
- Revenue declined ~27% from April to July, driven mainly by fewer bookings rather than lower fares
- General class accounts for 80.5% of bookings vs. 19.5% for Premium
- A small number of routes, trains and stations account for a disproportionate share of revenue and volume
- 448 of 465 registered passengers are actively booking — a small but addressable dormant segment

## Recommendations

- Investigate the April–July decline to separate seasonality from a genuine demand issue
- Prioritize capacity on the top-performing routes and trains
- Build a structured upgrade path from General to Premium class
- Use top boarding stations as anchors for customer-facing initiatives
- Establish a recurring monthly refresh of the dashboard

## How to Reproduce

1. Run the scripts in [`sql/`](sql/) against a MySQL instance to create and populate the schema
2. Open [`powerbi/Metro_Transit_Analytics.pbix`](powerbi/) in Power BI Desktop
3. Update the MySQL connection details in Power Query to point at your local database
4. Refresh the model

## Author

**Soumyaranjan Das**
[LinkedIn](#) • [Portfolio](#) • [Email](#)

---

⭐ If you found this project useful, consider giving it a star.
