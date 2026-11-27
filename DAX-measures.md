# DAX measures

All 42 measures live in the `Measures Table`, grouped in display folders. Each one has a description in the model.

## Volume

### No. of Deliveries

Count of deliveries (freight invoices).

```dax
COUNTROWS(F_Freight)
```

### KM Driven

Sum of mileage driven.

```dax
SUM(F_Freight[Mileage])
```

### Weight in Tons

Sum of Weight (kg) / 1,000.

```dax
DIVIDE(SUM(F_Freight[Weight (kg)]), 1000)
```

### Liters Consumed *(hidden)*

Fuel consumed, in liters.

```dax
SUM(F_Freight[Liters])
```

### Avg KM per Delivery

Average trip length.

```dax
DIVIDE([KM Driven], [No. of Deliveries])
```

## Revenue

### Revenue

Gross revenue: sum of Freight Cost (amount billed to customers).

```dax
SUM(F_Freight[Freight Cost])
```

### Average Ticket

Average revenue per delivery.

```dax
AVERAGE(F_Freight[Freight Cost])
```

### Avg Ticket per Vehicle

Gross revenue / number of vehicles used.

```dax
DIVIDE([Revenue], [No. of Vehicles])
```

### Cargo Value

Value of the goods transported.

```dax
SUM(F_Freight[Cargo Value])
```

### Freight % of Cargo Value

Freight price as a share of the value of the goods.

```dax
DIVIDE([Revenue], [Cargo Value])
```

### Revenue per KM

Gross revenue / KM driven.

```dax
DIVIDE([Revenue], [KM Driven])
```

## Costs

### Fuel Cost

Sum of fuel expenses.

```dax
SUM(F_Freight[Fuel])
```

### Maintenance Cost

Sum of maintenance expenses.

```dax
SUM(F_Freight[Maintenance])
```

### Driver Cost

Sum of driver expenses.

```dax
SUM(F_Freight[Driver Costs])
```

### Total Cost

Fuel + Maintenance + Driver costs.

```dax
[Fuel Cost] + [Maintenance Cost] + [Driver Cost]
```

### Fuel % of Total Cost

Share of fuel in total operating cost.

```dax
DIVIDE([Fuel Cost], [Total Cost])
```

### Cost per Ton

Total cost / tons transported.

```dax
DIVIDE([Total Cost], [Weight in Tons])
```

### Cost per KM Driven

Total cost / KM driven.

```dax
DIVIDE([Total Cost], [KM Driven])
```

### Daily Cost per Vehicle

Total cost / business days / vehicles used (briefing definition, with Business Days = Mon–Fri dates).

```dax
DIVIDE(DIVIDE([Total Cost], [Business Days]), [No. of Vehicles])
```

### Daily Cost per Vehicle (Answer Key) *(hidden)*

Answer-key version from the project brief: divides by weekday DELIVERIES instead of business DAYS. Kept hidden to document the discrepancy; the report uses Daily Cost per Vehicle.

```dax
DIVIDE(DIVIDE([Total Cost], [Weekday Deliveries]), [No. of Vehicles])
```

## Profitability

### Result

Net result: gross revenue - total cost.

```dax
[Revenue] - [Total Cost]
```

### Result %

Net margin: result / gross revenue.

```dax
DIVIDE([Result], [Revenue])
```

### Revenue per Ton

Gross revenue / tons.

```dax
DIVIDE([Revenue], [Weight in Tons])
```

### Result per Ton

Result / tons.

```dax
DIVIDE([Result], [Weight in Tons])
```

## Fleet

### No. of Vehicles

Distinct vehicles used in deliveries.

```dax
DISTINCTCOUNT(F_Freight[VehicleID])
```

### Fleet Size

Vehicles in the fleet register.

```dax
COUNTROWS(D_Vehicles)
```

### Fleet Utilization %

Share of registered vehicles that made at least one delivery.

```dax
DIVIDE([No. of Vehicles], [Fleet Size])
```

### Deliveries per Vehicle

Deliveries / vehicles used.

```dax
DIVIDE([No. of Deliveries], [No. of Vehicles])
```

### Actual km per L

Real fuel efficiency: KM driven / liters consumed.

```dax
DIVIDE([KM Driven], [Liters Consumed])
```

### Expected Liters *(hidden)*

Liters the trips would have used at each vehicle's registered consumption.

```dax
SUMX(F_Freight, DIVIDE(F_Freight[Mileage], RELATED(D_Vehicles[Fuel Consumption (km/L)])))
```

### Registered km per L

Mileage-weighted registered fuel efficiency.

```dax
DIVIDE([KM Driven], [Expected Liters])
```

### Fuel Efficiency Gap %

How far real efficiency is from registered (negative = worse than registered).

```dax
DIVIDE([Actual km per L], [Registered km per L]) - 1
```

### Excess Fuel Cost

Fuel spend above what registered consumption would imply (savings opportunity).

```dax
[Fuel Cost] * (1 - DIVIDE([Expected Liters], [Liters Consumed]))
```

## Calendar

### Days

Calendar days in context.

```dax
COUNTROWS(D_Calendar)
```

### Business Days

Count of dates from Monday to Friday (briefing definition).

```dax
CALCULATE(COUNTROWS(D_Calendar), D_Calendar[Day Type] = "Weekday")
```

### Weekday Deliveries *(hidden)*

Deliveries made Monday–Friday (this was the original 'Business Days' logic).

```dax
CALCULATE([No. of Deliveries], D_Calendar[Day Type] = "Weekday")
```

### Weekend Delivery %

Share of deliveries made on Saturdays and Sundays.

```dax
DIVIDE(CALCULATE([No. of Deliveries], D_Calendar[Day Type] = "Weekend"), [No. of Deliveries])
```

## Time Intelligence

### Total Cost_SamePeriod_LastYear

Total cost in the same period of the previous year.

```dax
IF ( HASONEVALUE ( D_Calendar[Quarter_Year] ), CALCULATE ( [Total Cost], SAMEPERIODLASTYEAR ( D_Calendar[Date] ) ) )
```

### % Variation

Total cost vs same period last year. Blank when there is no prior-year data.

```dax
VAR _prev = [Total Cost_SamePeriod_LastYear]
RETURN
    IF ( HASONEVALUE ( D_Calendar[Quarter_Year] ) && NOT ISBLANK ( _prev ), DIVIDE ( [Total Cost] - _prev, _prev ) )
```

### Revenue Previous Month

Gross revenue in the previous month.

```dax
CALCULATE([Revenue], PREVIOUSMONTH(D_Calendar[Date]))
```

### Revenue MoM %

Month-over-month change in gross revenue. Blank when there is no previous month.

```dax
VAR _prev = [Revenue Previous Month]
RETURN
    IF ( NOT ISBLANK ( _prev ), DIVIDE ( [Revenue] - _prev, _prev ) )
```

### Revenue YoY % (YTD)

Year-to-date gross revenue vs the same period of the previous year, up to the last date with data in the current selection. Blank when there is no prior-year data.

```dax
VAR _maxDate = MAX ( F_Freight[Date] )
VAR _start = DATE ( YEAR ( _maxDate ), 1, 1 )
VAR _cur = CALCULATE ( [Revenue], DATESBETWEEN ( D_Calendar[Date], _start, _maxDate ) )
VAR _prev = CALCULATE ( [Revenue], DATESBETWEEN ( D_Calendar[Date], EDATE ( _start, -12 ), EDATE ( _maxDate, -12 ) ) )
RETURN
    IF ( _prev > 0, DIVIDE ( _cur - _prev, _prev ) )
```
