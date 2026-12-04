# Airline Management System — Data Analysis

**Student:** Abdur Rehman
**Roll No:** FA2026/BSDS/041
**Course:** AICT (Application of Information and Communication Technology) — Open-Ended Lab
**University:** Lahore Garrison University

## About this project

In this project I analysed one month of data (1 to 20 December 2026) of a domestic airline. The data is in an Excel workbook with three sheets: **Flights**, **Bookings** and **Expenses**. I prepared the workbook, calculated the important figures with Excel formulas, made charts, and wrote my findings and recommendations for the airline management.

## What is in the workbook

The Excel workbook is uploaded in this repository.

| Sheet | What it has |
|---|---|
| Flights | 20 flights (PK101–PK120) with date, route, aircraft, seats, passengers, average fare and status. Two extra columns are calculated by formulas: Load Factor and Estimated Revenue |
| Bookings | 25 bookings with passenger name, class, ticket amount, payment status and booking channel |
| Expenses | 25 expense records with flight ID, category and amount |
| Analysis | My data preparation notes, all the calculations, findings, assumptions and recommendations |
| Charts | Four charts, and below every chart I have written 2–3 lines about what the chart shows |

## How I did the calculations

- First I checked the data and fixed the formatting (dates, number formats, filters, freeze panes). I did not delete any record. Two flights (PK105 and PK117) are cancelled and show 0 passengers; I kept them and explained this in my notes.
- All results are calculated with Excel formulas: `SUM`, `AVERAGE`, `COUNTIF`, `SUMIF` and `IF`.
- Load Factor = Passengers / Seat Capacity × 100
- Estimated Revenue of a flight = Passengers × Average Fare of that flight
- Estimated Operating Result = Total Estimated Revenue − Total Expenses
- The 25 bookings are only a sample, so I used them for payment, class and channel analysis only, not in the revenue.

## Main results

- Total passengers **2,177** and total seats **2,610**, so the overall load factor is **83.4%**.
- The busiest route is **Karachi–Islamabad** with **690 passengers**. Flight **PK108** was 100% full and earned the most revenue, PKR 3,690,000.
- A320 planes are filled better (90.6%) than ATR72 planes (60.8%).
- Business class is only 9 out of 25 bookings, but it gives **56.2%** of the total booking amount.
- The most used booking channel is the **Website** (10 out of 25 bookings).
- **Fuel** is the biggest expense: PKR 5,328,000 out of PKR 5,901,000 total expenses (90.3%).
- Estimated operating result is **PKR 32,624,800** (revenue PKR 38,525,800 − expenses PKR 5,901,000).
- PKR 65,400 of the booking amount is still **pending** and PKR 55,600 was **refunded**.

## Tools used

- Microsoft Excel — for data preparation, formulas and charts
- GitHub Desktop — for uploading this project to GitHub
