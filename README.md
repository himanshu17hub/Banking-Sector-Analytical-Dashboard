# Banking Sector Analytics Dashboard

## Introduction
An interactive, multi-page **Power BI** business intelligence solution backed by **SQL** and custom **DAX** measures to analyze retail and commercial banking portfolios[cite: 1, 2, 3, 4]. Built with seamless cross-page navigation buttons (`Home`, `Loan Deposit`, `Deposit Analysis`, and `Summary`) and synchronized slicers, this dashboard tracks **$4.38B in total loans** and **$3.84B in total deposits** across **3,000+ banking clients**, enabling executives to evaluate lending distribution, deposit behavior, client demographics, and portfolio risk

## Power BI Dashboard Snapshots

### 1. Home Overview
<img width="1158" height="647" alt="Screenshot 2026-12-04 233359" src="https://github.com/user-attachments/assets/006d92fd-dbcd-4006-b3c4-fc5d73229cd5" />

Serves as the central landing page featuring quick navigation buttons to all analytical views alongside high-level portfolio KPI cards (`3K` Total Clients, `$4,383.97M` Total Loans, `$3,842.93M` Total Deposits, Checking, Savings, and Business Lending). Includes interactive slicers for **Joining Year (1995–2021)** and **Gender** for instant top-level filtering

### 2. Loan Analysis (`Loan Deposit`)
<img width="1162" height="650" alt="Screenshot 2026-12-04 233236" src="https://github.com/user-attachments/assets/4cf59207-cfb4-4931-849a-a4533fc3fd60" />

Breaks down the **$4.38B loan portfolio** across Bank Loans (`$1.77B`), Business Lending (`$2.60B`), and Credit Card Balances (`$9.53M`)[cite: 1]. Visualizes loan distribution by **Nationality** (led by European clients at `$0.78B`), **Income Bands**, **Business Relationship ID** (`Private`, `Retail`, `Commercial`, `Institutional`), and **Occupation**, filterable by relationship type, gender, and institutional advisory

### 3. Deposit Analysis
<img width="1157" height="650" alt="Screenshot 2026-12-04 233256" src="https://github.com/user-attachments/assets/733fc369-b040-48cc-8d3a-2fdbcb2b5868" />

Tracks **$3.84B in total deposits** split across Bank Deposits (`$2.01B`), Checking Accounts (`$0.96B`), and Savings Accounts (`$0.70B`). Highlights deposit concentration across customer nationalities, income tiers (with Average income clients contributing `$1.09B`), occupations, and business relationship segments (`Private` leading at `$0.93B`)

### 4. Executive Summary (`Summary`)
<img width="1192" height="667" alt="Screenshot 2026-12-04 233338" src="https://github.com/user-attachments/assets/61d7c791-f8d8-4e38-93d2-8dd783cbee45" />

Consolidates portfolio health into an executive scorecard featuring custom DAX KPIs such as **Loan-to-Deposit Ratio (`1.14`)**, **Average Loan per Customer (`$1.46M`)**, **Average Deposit per Customer (`$1.28M`)**, and **Average Client Income (`$171.31K`)**. Pairs demographic distributions with **Average Risk by Nationality**, **Properties Owned vs. Income**, and **Loyalty Classification** (`Jade`, `Silver`, `Gold`, `Platinum`)


## Dataset Details

* **Scope & Scale:** 3,000+ banking client records spanning customer onboarding years from **1995 onwards**
* **Financial Metrics:** Total Loans, Bank Loans, Business Lending, Credit Card Balances, Total Deposits, Bank Deposits, Checking Accounts, Savings Accounts, and Estimated Income
* **Client & Risk Attributes:** Gender, Nationality (`European`, `Asian`, `American`, `Australian`, `African`), Occupation, Income Bands (`Low`, `Average`, `High`), Business Relationship Category (`Private`, `Retail`, `Commercial`, `Institutional`), Loyalty Tier (`Jade`, `Silver`, `Gold`, `Platinum`), Properties Owned, Institutional Advisor, and Risk Score
* **Data Pipeline:** Cleaned, validated, and aggregated using **SQL** queries prior to modeling in **Power BI** with custom **DAX** measures (e.g., Loan-to-Deposit Ratio, Average Loan/Deposit per Client)

* ## Conclusion
This project demonstrates end-to-end financial analytics—transforming raw multi-dimensional banking data into an intuitive, interconnected executive reporting suite[cite: 1, 2, 3, 4]. By uniting loan exposure, deposit liquidity, and customer risk profiling under a single interactive interface, the dashboard equips banking stakeholders to spot high-value customer segments (such as Private banking and Jade loyalty clients) and monitor liquidity ratios (`1.14` Loan-to-Deposit) with clarity
