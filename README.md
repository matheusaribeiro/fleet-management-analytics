# Fleet Management Analytics — Power BI Project

**Turning 5,032 deliveries into a R$ 3.3M fuel-savings opportunity.**

![Executive Overview](images/01-executive-overview.png)

**Tools:** Power BI Desktop · Power Query (M) · DAX · Power BI Project format (PBIP: TMDL model + PBIR report)
**Skills:** Data cleaning · Star schema modeling · Time intelligence · Fleet KPIs (cost per km, km/L, daily cost per vehicle) · Data validation · Business recommendations

📊 [Project deck (PDF)](Fleet%20Management%20Analytics%20-%20Project%20Deck.pdf) · 📁 [Power BI project](Fleet%20Management%20Analytics.pbip) · 🧮 [DAX measures](DAX-measures.md)

*Portfolio project built on simulated company data. Amounts are in Brazilian reais (R$).*

---

## The business question

A mid-sized delivery company based in Uberlândia (MG), Brazil, wanted to professionalize fleet management. The fleet manager asked to see **revenue and expenses by vehicle type, region and time**, and to answer a list of business questions.

| 5,032 | 20 | 31 | 3 |
|:-:|:-:|:-:|:-:|
| deliveries | months (Jan 2020 – Aug 2021) | vehicles and 31 drivers | raw sources: 2 Excel files + a text logbook |

| R$ 16.3M | R$ 13.6M | 16.4% | +29.3% |
|:-:|:-:|:-:|:-:|
| gross revenue | operating cost | net margin | revenue YoY (Jan–Aug 2021 vs 2020) |

## Key insights

| # | Finding | Recommendation to test |
|---|---|---|
| 1 | **Fuel is 92.6% of operating cost**, and the fleet runs **27% below the fuel efficiency in its own vehicle register** (3.35 vs 4.57 km/L). That gap is worth **R$ 3.35M**, about a quarter of total cost, and it shows up every month (24–30%), so it is structural, not seasonal. | Telematics, driver coaching and maintenance |
| 2 | **5 vehicles (#23, #33, #2, #37, #17) account for over half** of the excess fuel cost. | Start the fuel program with these 5 vehicles |
| 3 | **8 of 31 vehicles never made a delivery** (74% utilization): 4 Trucks, 3 Single-Axle Trucks and 1 Tractor Unit. The Tractor Unit type also has the lowest margin (11.4% vs ~16.7% for the others). | Review idle and low-margin vehicles before buying more |
| 4 | **99.6% of revenue comes from two southern states** (Santa Catarina 73%, Paraná 27%), with zero deliveries in Minas Gerais, the company's home state. | Treat concentration as a risk and a growth gap |
| 5 | **Tuesdays and Wednesdays are almost empty** (74 and 62 deliveries vs ~900–1,070 on other days), and 39% of deliveries happen on weekends. | Check scheduling and staffing by weekday |

*These are hypotheses from the data, to be validated with the operations team. Recovering half of the fuel gap would be worth about R$ 1.7M (roughly 10 points of margin); this is an estimate based on registered consumption, meant to size the opportunity.*

---

## How it was built

```
3 raw files → Power Query → Star schema → 42 DAX measures → Validation → 4-page report
```

### 1. Power Query
- Typed and cleaned two Excel workbooks and a semicolon-delimited text logbook (decimal commas, Windows-1252 encoding)
- Merged the logbook into the fact table on invoice number (mileage, liters, fuel, maintenance and driver costs)
- Split the registration workbook into three dimensions (customers, drivers, vehicles)
- One `DataFolder` parameter drives every source path

### 2. Data model
- Star schema: `F_Freight` plus `D_Calendar`, `D_Customers`, `D_Vehicles` and `D_Drivers`, all one-to-many
- Marked date table, auto date/time off, sort-by columns for months, quarters and semesters
- Keys and raw columns hidden, implicit measures off

### 3. DAX: 42 measures in 7 folders
Volume, revenue, costs, profitability, fleet, calendar and time intelligence. Every measure has a description; ratios use `DIVIDE`; year-over-year measures use `SAMEPERIODLASTYEAR` with `HASONEVALUE` guards so totals never show misleading numbers. → [See all measures](DAX-measures.md)

### 4. Report: 4 pages, one question each

| Page | Question |
|---|---|
| Executive Overview | How is the business doing? |
| Costs & Efficiency | Where does the money go? |
| Fleet Performance | Which vehicles and drivers perform? |
| Regional Analysis | Where do we deliver? |

Each chart title states the finding, not just the metric (for example, *"Top 10 vehicles by excess fuel cost — 5 account for over half"*).

![Costs & Efficiency](images/02-costs-efficiency.png)
![Fleet Performance](images/03-fleet-performance.png)
![Regional Analysis](images/04-regional-analysis.png)

---

## The business questions

All answers were reproduced with DAX queries against the model.

| # | Question | Answer |
|---|---|---|
| 1 | Worst month for revenue | December 2020 |
| 2 | Trips in that month | 191 |
| 3 | Tons carried by Tractor Units in Jan 2021 | 15.35 t |
| 4 | Deliveries in the first half of 2021 | 1,671 |
| 5 | Weight carried in Q2 2020 | 1,437.22 t |
| 6 | Fleet expenses in Q1 2021 | R$ 2,050,440.93 |
| 7 | Change vs Q1 2020 | +4.89% |
| 8 | Vehicle with the lowest daily cost in Feb 2021, and the amount | Vehicle #42, R$ 491.62 *(see note below)* |
| 9 | Vehicles used in São Paulo (SP) in July 2021 | 2 |
| 10 | Vehicle type with the highest expense in Q1 2021 | Truck (R$ 1,346,392.92) |
| 11 | Net result in the first half of 2020 | R$ 706,511.81 |
| 12 | Vehicle with the most deliveries in Q2 2021 | 4-way tie: #22, #29, #33 and #45 (63 each) |
| 13 | Revenue change, March → April 2021 | +2.36% |
| 14 | Average ticket per vehicle in Q1 2021 | R$ 133,593.68 (18 vehicles) |

*Questions 1–9 came with an answer key: 8 match exactly, and #8 is explained below. Questions 10–14 had no key.*

### Data quality: two issues found while validating

**A definition that contradicted the answer key.** The brief defines business days as the Monday–Friday dates in the period, but its answer key divides by weekday deliveries instead. The key gives vehicle #17 at R$ 3,686.85; by the brief's own definition (20 business days in Feb 2021), vehicle #17 costs R$ 1,659.08 per day and the lowest is vehicle #42 at R$ 491.62. The report follows the definition, and a hidden, documented measure, `Daily Cost per Vehicle (Answer Key)`, keeps the key's logic for reconciliation.

**License plates that didn't match the register.** Plates in the freight file differ from the vehicle register on every row, in format and in value. The report uses the register's plate through the vehicle ID and hides the unreliable column.

---

## Built with AI

| I built the foundation | AI accelerated | I decided and validated |
|---|---|---|
| Power Query ingestion of 3 sources | Model audit and refactor | Scope, audience and English-only output |
| Star schema and relationships | Report pages built as code | New version; original kept intact |
| 25 DAX measures from the brief | Fuel-efficiency and fleet metrics | Reviewed every change and pruned unused measures |
| Answers to the 13 business questions | DAX checks of every answer | Redesigned visuals that didn't work |

**Tools:** Claude with the Power BI Modeling MCP server. Because the project is saved as PBIP (TMDL model, PBIR report), every change is a readable text diff that can be reviewed and version-controlled like code.

---

## How to open it

1. Clone or download this repository.
2. Open `Fleet Management Analytics.pbip` in Power BI Desktop.
3. Go to **Transform data → Edit parameters** and set `DataFolder` to the folder where you saved the repository, ending with a backslash (for example `C:\Users\you\fleet-management-analytics\`).
4. Click **Refresh**.

## Repository structure
```
├── Fleet Management Analytics.pbip            # Open this in Power BI Desktop
├── Fleet Management Analytics.Report/         # Report definition (PBIR)
├── Fleet Management Analytics.SemanticModel/  # Data model and measures (TMDL)
├── Freight_Data.xlsx                          # Source: deliveries
├── Registration_Data.xlsx                     # Source: customers, drivers, vehicles
├── Logbook.txt                                # Source: trip costs, liters and mileage
├── Fleet Management Analytics - Project Deck.pdf
├── DAX-measures.md                            # All 42 measures with descriptions
└── images/                                    # Screenshots used in this README
```

---

**Matheus Ribeiro** · PMP · MBA, Duke University
[LinkedIn](LINKEDIN_URL) · [GitHub](https://github.com/matheusaribeiro)
