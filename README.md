# UPI Transactions Dashboard — Power BI

A Power BI dashboard analyzing 20,000 UPI (digital payments) transactions across four Indian cities, tracking transaction volume, success/failure patterns, payment method mix, and customer demographics.

![Dashboard banner](<img width="1312" height="734" alt="Screenshot 2026-08-17 071126" src="https://github.com/user-attachments/assets/8080ba05-3acc-44ca-b89f-d0983a42329b" />
)

## Objective

Build a monitoring dashboard that answers: *where is transaction volume coming from, is it healthy, and where should the team look first if something breaks?*

## Dataset

- **Source:** `PQE_UPI_Data.xlsx` (synthetic transaction data), loaded and extended via Power Query
- **Size:** 20,000 transactions, Jan–Dec 2024
- **Fields:** transaction date/time, amount, sender bank, receiver bank, city, customer age/gender, remaining balance, merchant name, payment method (Phone Number / QR Code / UPI ID), payment mode (Instant / Scheduled), device type, transaction status, currency, transaction type, purpose

## Tools

- Power BI Desktop (data modeling, DAX, report design)
- Power Query (data load and transformation)

## Dashboard Pages

### Page 1 — Trends
Monthly transaction amount and remaining balance, as line and column charts, with slicers for bank, city, device type, gender, age group, merchant, payment mode, purpose, and transaction type.

![Page 1 — Trends](<img width="1286" height="718" alt="WhatsApp Image 2026-08-17 at 7 17 15 AM" src="https://github.com/user-attachments/assets/a87b5be5-05a6-4253-b70a-a71485a858b9" />
)

### Page 2 — City & Currency Breakdown
Pivot table of transaction amount and remaining balance by city and currency, with the same filter set.

![Page 2 — City & Currency Breakdown](<img width="1312" height="735" alt="image" src="https://github.com/user-attachments/assets/584d1d10-0c5d-4fb7-bc7f-14da515ecb60" />
)

## Key Findings

- **Flipkart / Shopping transactions have a 0% success rate.** All 4,000 transactions tagged "Shopping" route through Flipkart, and all 4,000 failed — while every other merchant (Amazon, Swiggy, Zomato, IRCTC) sits at 100% success. Device type, payment mode, city, and bank show no variance in failure rate, which isolates the issue to the Flipkart integration rather than a platform-wide problem.
- **Overall success rate holds steady at 80%** across every month of 2024 — no seasonal drift.
- **Data quality flag:** transactions are recorded in USD, GBP, and EUR in addition to INR. UPI is an India-domestic rail settled only in INR, so non-INR entries likely reflect a data generation artifact rather than real transaction behavior — noted here rather than presented as a genuine multi-currency finding.

## Data Model

Single flat fact table (`UPI Transaction`), auto date tables for time intelligence. No explicit DAX measures are defined yet — current visuals use implicit aggregation.

## Planned Enhancements

- **Executive Summary page** — KPI cards (Total Transactions, Total Amount, Success Rate %, Avg Transaction Value) and a monthly trend line
- **Transaction Health page** — success/failure breakdown by merchant and by month, to surface the Flipkart pattern directly
- **Geography & Payments page** — map visual by city, currency mix, payment method and device type breakdown
- Explicit DAX measures to replace implicit aggregation:
  ```
  Total Transactions = COUNTROWS('UPI Transaction')
  Total Amount = SUM('UPI Transaction'[Amount])
  Success Rate % = DIVIDE(CALCULATE(COUNTROWS('UPI Transaction'), 'UPI Transaction'[Status]="Success"), [Total Transactions])
  Avg Transaction Value = AVERAGE('UPI Transaction'[Amount])
  ```
- Consolidate the 10 repeated slicers into a single filter pane to free up canvas space

## Files

- `pr01.pbix` — Power BI report
- `PQE_UPI_Data.xlsx` — source dataset

## Author

Aman Kumar
