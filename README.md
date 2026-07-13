# Customer Lifetime Value & Loyalty Programme Analysis
**R | dplyr | CLV Modelling | CAC Comparison | Retention Analytics**

Customer segmentation and lifetime value analysis for a bubble tea 
retail business, computing CLV across foodie and non-foodie customer 
segments, evaluating three customer acquisition methods by CAC, and 
modelling the financial impact of a loyalty programme on long-term 
profitability.

## Overview
This project applies customer analytics fundamentals — customer 
acquisition cost (CAC), customer lifetime value (CLV), and retention 
modelling — to evaluate marketing strategy for a new retail business. 
The analysis compares blanket, targeted, and SEM acquisition channels, 
segments customers by foodie status using survey data, and models how 
a loyalty programme affects CLV across both segments over a 24-month 
horizon.

## Key Skills Demonstrated
- **Survey data analysis** — loading, filtering, and computing 
  summary statistics for two customer segments using dplyr
- **CAC calculation** — comparing blanket mailing, targeted mailing, 
  and SEM acquisition methods on cost per acquired customer
- **CLV modelling** — 24-month discounted CLV with monthly discount 
  rate, retention decay, and COGS adjustment

  ![CLV Calculation - Foodie Segment](clv_foodie.png)

  ![CLV Calculation with Loyalty Discount Factor](clv_calc.png)

- **Segment comparison** — CLV before and after loyalty programme 
  for foodie vs non-foodie segments
- **Business recommendation** — structured financial justification 
  for loyalty programme investment based on CLV delta
- **Statistical critique** — identifying survey design flaws 
  including location bias, self-reporting bias, and demographic gaps

## Methods & Tools
| Task | Package / Method |
|---|---|
| Data loading & filtering | dplyr, readr |
| Summary statistics | base R summary(), dplyr::summarise() |
| CLV computation | Custom R functions with retention decay |
| Segment comparison | dplyr::filter(), group_by() |
| Visualisation | base R, dplyr |

## Results Summary
| Segment | CLV Before Loyalty | CLV After Loyalty | Change |
|---|---|---|---|
| Foodie | £162.65 | £195.12 | +£32.46 |
| Non-Foodie | £26.94 | £25.16 | -£1.78 |

| Acquisition Method | CAC |
|---|---|
| Blanket mailing | £30 |
| Targeted mailing | £24 |
| SEM | £2 |

The loyalty programme significantly increases CLV for the foodie 
segment (+£32.46) by raising retention from 85% to 90%, more than 
compensating for the cost of free drinks. The non-foodie segment 
sees a marginal CLV decrease due to lower baseline frequency.

## Key Finding
SEM is the most cost-efficient acquisition channel (CAC = £2), and 
foodies deliver over 6x the CLV of non-foodies (£162 vs £27). The 
loyalty programme is financially justified when targeted at foodies, 
as the retention uplift generates a net CLV gain of £32.46 per 
customer over 24 months — more than offsetting the cost of free drinks.

## Academic Context
Completed as part of MSIN0094 — Marketing Analytics, MSc Business 
Analytics, UCL School of Management, 2024/25.
