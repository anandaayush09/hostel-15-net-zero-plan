# Net Zero Plan for Hostel 15, IIT Bombay

Course project, Department of Chemical Engineering, IIT Bombay (course code CL 665 as printed on the report
cover). Instructor: Prof. Yogendra Shastri. 2024.

## Team

Group 11, four members: Subodh Kumar Singh, Rahul B, Uttara Nandanwar, Aayush M Anand.

## Question

How far can solar cooking and efficient appliances cut the operational greenhouse gas emissions of a student
hostel over its remaining life (assumed 30 years), after counting the embodied carbon of the new equipment?

## Method

- Baseline: Scope 1 (mess LPG) and Scope 2 (12 months of electricity bills, October 2023 to September 2024),
  using an electricity factor of 0.85 kgCO2e/kWh.
- Solar cooking: Scheffler dishes sized and simulated over a typical meteorological year (8,760 hours) in Python
  with NSRDB solar data.
- Savings from three measures, minus embodied carbon: Scheffler solar cookers, solar table lamps and heat-pump
  dryers.

## Key results (modelled, nothing was installed)

- Baseline of about 1,163 tCO2e a year from 1,266 MWh of electricity and mess LPG; about 92% from electricity.
- 14 Scheffler dishes would displace about 530 LPG cylinders a year, roughly a quarter of mess use.
- Over 30 years the three measures save more than 3,400 tCO2e net under the report's assumptions:

| Measure | Net saving over 30 years (tCO2e) |
|---|---|
| Solar cookers | about 654 |
| Solar table lamps | about 185 |
| Heat-pump dryers | about 2,727 |

## Known limitations

- This is a first step, not net zero: the measures cut roughly a tenth of the annual baseline.
- Dryer savings assume use in 52 weeks a year, while lamps and the mess assume 75% occupancy. With 75% for dryers
  and a grid factor of 0.727 kgCO2e/kWh, the 30-year total falls to about 2,550 tCO2e.
- The emission factor is held constant for 30 years, which overstates later savings.
- The report has arithmetic slips: the dryer net figure is printed as 2,627.28 (2,741 - 13.72 = 2,727.3) and the
  total as 3,466.5 (the line items sum to 3,566).
- No cost or payback analysis was done.
- The Python script for the 8,760-hour calculation is not included (it was not found).

## Contents

| Path | What it is |
|---|---|
| `report/Net Zero Plan for Hostel 15 - Final Report.pdf` | Final course report |
