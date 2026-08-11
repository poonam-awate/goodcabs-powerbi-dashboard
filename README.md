# Goodcabs Performance Analysis

A Power BI report analyzing cab trip performance across 10 regional
Indian cities, built during the IBM/Simplilearn Data Analyst Master's
Program using a public dataset.

---

## Business question

Goodcabs runs a cab service across 10 regional Indian cities, competing
on affordability and reliability. Management set monthly trip and
passenger targets and wanted to know which cities were performing better,
whether those targets were being met, and how much business came from
returning customers.

## Data

Public dataset covering January to June — 426K trips, ₹108M in fare
revenue, and 238K passengers across 10 cities. Two sources, trip records
and monthly city targets, cleaned in Power Query and modeled together
in Power BI.

## What I built

A four-page Power BI report with slicers, field parameters, and page
navigation so users can explore the data themselves rather than
requesting new reports.

### Home
![Home page](home.png)

### Overview — city rankings, demand patterns, fare and distance
![Overview page](overview.png)

### Target & Ratings — monthly actuals against targets, service ratings
![Target and Ratings page](targets.png)

### Passenger & Revenue — revenue breakdown and repeat customer trends
![Passenger and Revenue page](passengers.png)

---

## What I found

- **Repeat customers were 26% of passengers but took 58% of all trips**,
  so keeping existing customers mattered more than finding new ones.

- **Jaipur led on revenue (₹37M) and average fare (₹484) but had the
  lowest repeat rate.** Surat had the highest repeat rate and one of the
  lowest average fares — the most valuable market was also the least
  loyal.

- **June missed target by 11%** across trips, revenue, and passengers,
  the largest shortfall in the period.

- **Demand varies by day of the week.** Jaipur, Kochi, and Chandigarh
  are busier at weekends; Visakhapatnam, Coimbatore, and Mysore are
  busier on weekdays.

- **Peak demand months differ by city**, so one plan for all cities
  would put cars in the wrong places.

## Recommendations

**1. Spend more on keeping customers than finding new ones.**
A quarter of passengers took over half of all trips. A loyalty offer
would likely return more than discounts for first-time riders.

**2. Start with Jaipur's retention problem.**
Jaipur earns the most per trip (₹484) but fewest customers come back.
Because its trips are worth more, fixing retention there is worth more
than the same fix anywhere else.

**3. Set fares by city and season instead of keeping them flat.**
Each city peaks in a different month, and some are busier at weekends
than weekdays. Prices could follow those patterns.

**4. Plan the fleet city by city, not one rule for all.**
Jaipur, Kochi, and Chandigarh are weekend cities. Visakhapatnam,
Coimbatore, and Mysore are weekday cities. One schedule everywhere
leaves cars idle in one place and short in another.

**5. Find out what happened in June before setting new targets.**
June was 11% below target on trips, revenue, and passengers. Six months
isn't enough to tell a seasonal dip from a real decline.

---

## Tools

Power BI — DAX, Power Query, data modeling, field parameters, drill-through

## Files

- `Goodcabs Performance Analysis.pbix` — the Power BI report
- `home.png`, `overview.png`, `targets.png`, `passengers.png` — page screenshots
