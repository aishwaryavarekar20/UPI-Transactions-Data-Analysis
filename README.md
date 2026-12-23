# UPI-Transactions-Data-Analysis

## Project Title

UPI Transactions Data Analysis

## Description

A Power BI dashboard that analyses UPI transactions by month, city, currency, payment method, device, and customer group. It shows transaction amounts, remaining balances, and how activity changes over the year, with slicers and bookmarks for quick filtering.

## Motivation

UPI payments generate large volumes of transaction data across many banks, cities, and payment types. This project brings that data together so users can see spending patterns, compare cities and currencies, and track balances month by month.

## Overview

The project has one main dashboard page with filters:

1. **Monthly Balance Trend:** Line and column charts of balance by month for 2024, with switchable views for amounts and balance.
2. **City and Currency Breakdown:** A matrix showing transaction amounts and remaining balances by month, city, and currency.
3. **Filter Panel:** Slicers for bank, city, device type, gender, age group, merchant, payment method, purpose, and transaction type.

## Data Collection

- **Source:** Add the source of the UPI transaction data (e.g. sample dataset, internal test records)
- **Storage:** Add where the data is stored (e.g. Excel, CSV, SQL database)
- **Time coverage:** Add the months and years covered
- **Data profiling:** Checked column types, missing values, and distinct values before building visuals

DASHBOARD 1 
<img width="1292" height="710" alt="UPI Data1" src="https://github.com/user-attachments/assets/98d6f50d-e65a-4064-bc3c-b629295346da" />

DASHBOARD 2
<img width="1284" height="709" alt="UPI Data 2" src="https://github.com/user-attachments/assets/4d5dd6e9-fa40-4c0d-b7a0-1fff090c5dca" />

## Tools Used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Builds the dashboard, visuals, slicers, and bookmarks |
| Data profiling | Checks data quality, such as missing values, data types, and value distribution |
| Slicers | Filter the dashboard by bank, city, device, customer group, and payment details |
| Bookmarks | Save and switch between dashboard views, such as line chart and column chart views |

## Features

- Monthly balance trend for 2024 with line and column chart views
- Amounts and remaining balances by month, city, and currency
- Ten slicers to filter by bank, city, device, gender, age group, merchant, payment method, purpose, and transaction type
- Bookmarks to switch between chart views in one click
- Matrix view with drill-down by city and currency
