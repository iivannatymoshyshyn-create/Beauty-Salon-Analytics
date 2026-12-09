# Beauty Studio Customer Segmentation & Loyalty Analytics

🔗 **[View Interactive Google Sheets Project](https://docs.google.com/spreadsheets/d/1N7BseX_32_P9PIgPA8d9tQbpzDtCYNuZIaQk6qnW_tU/edit?usp=sharing)**

## 📌 Project Overview
This project focuses on customer segmentation, retention analysis, and loyalty program modeling for a beauty salon operations dataset (analyzing the top 150 most frequent clients generating **4,707,490 UAH** in total revenue). The goal is to evaluate visit frequency, average check, and recency to group clients into actionable loyalty tiers and build data-driven retention strategies.

## 🎯 Business Problems & Objectives
- **Customer Segmentation:** Categorize repeat clients based on monetary value, visit frequency, and visit recency using a custom 4-tier loyalty framework.
- **Revenue Drivers:** Identify which client segments generate the largest share of total revenue and compare high-ticket VIPs against high-frequency routine visitors.
- **Churn & Reactivation:** Define clear inactivity thresholds to detect churned clients early and design targeted win-back campaigns.

## 📐 Segmentation Methodology & Tier Criteria
Clients are segmented into four loyalty tiers based on **average check**, **visit frequency**, and **recency (time since last visit)**:

| Loyalty Tier | Segment Profile & Thresholds | Clients | Total Revenue | Avg Revenue / Client | Strategic Goal |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Tier 1 (VIP)** | Highest monetary value (**Avg Check ≥ 800 UAH**) + high visit frequency | 12 (8.0%) | 712,310 UAH (15.1%) | 59,359 UAH | Priority service, exclusive perks, retention |
| **Tier 2 (Core Loyal)** | Consistent repeat visits with a mid-range average check (**500–799 UAH**) | 47 (31.3%) | 1,726,480 UAH (36.7%) | 36,734 UAH | Retention & frequency-based loyalty bonuses |
| **Tier 3 (Routine / Mono-Service)** | High visit frequency for lower-ticket mono-services (**Avg Check < 500 UAH**) | 69 (46.0%) | 1,754,060 UAH (37.3%) | 25,421 UAH | Cross-selling & upselling higher-margin procedures |
| **Tier 4 (Churned / Lost)** | **Inactivity > 6 months** since last recorded visit (regardless of historical spend) | 22 (14.7%) | 514,640 UAH (10.9%) | 23,393 UAH | Win-back campaigns & reactivation offers |

> **Churn Definition:** A client is classified as **Lost (Tier 4)** if they have not visited the studio for **more than 6 months** from the dataset cutoff date.

## 🛠️ Tech Stack & Tools
- **Google Sheets:** Data cleaning, customer ID anonymization, cohort grouping by first visit period (`Pre-2022`, `2022–2023`, `2024+`), and automated tier assignment formulas.
- **Power BI:** Interactive dashboards, DAX measures, and visual distribution of revenue across loyalty tiers and tenure cohorts.
- **Beauty Salon CRM / POS Data:** Transactional visit history, service revenue tracking, and client retention logs.

## 📊 Key Findings & Business Insights
- **High-Frequency Mono-Service Clients Lead Total Revenue:** **Tier 3** is the single largest revenue driver, generating **1,754,060 UAH (37.3% of total revenue)** across **69 clients (46.0% of the base)**. Despite a lower average check (< 500 UAH), regular repeat visits for routine services create the studio's most stable cash flow—making cross-selling a high-leverage growth opportunity.
- **Core & VIP Tiers Concentrate High Per-Client Value:** **Tier 2** contributes **1,726,480 UAH (36.7%)**, while **Tier 1 (VIP)** accounts for **15.1% of revenue (712,310 UAH)** from just **8.0% of clients (12 people)**—averaging **59,359 UAH per client**, more than double the Tier 3 average.
- **Top-20 Revenue Concentration:** The top 20 clients alone generate **1,592,960 UAH (33.84% of total revenue)**, with individual lifetime totals reaching up to **183,200 UAH** (371 visits).
- **Churn Risk Among Long-Term Clients:** **22 clients (14.7%)** fall into the **Churned (Tier 4)** segment (> 6 months inactive), representing **514,640 UAH** in historical revenue—including long-tenured clients acquired before 2022 with up to 329 visits.
- **Cross-Platform Consistency:** Verified exact alignment of segment counts, average checks, and total revenue (**4,707,490 UAH**) between Google Sheets and Power BI reports.
