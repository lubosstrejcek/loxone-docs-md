# Fronius

Models a Loxone Energy Monitor (Fronius/Kostal/generic inverter) — live production, consumption, grid, and battery power plus earnings/pricing states.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| prodCurr | States | kW current production power |
| prodCurrDay | States | kWh energy production all over the current day |
| prodCurrMonth | States | *(no description in source)* |
| prodCurrYear | States | *(no description in source)* |
| prodTotal | States | kWh energy production since setting up |
| consCurr | States | kW current consumption power |
| consCurrDay | States | kWh energy consumed throughout the current day |
| gridCurr | States | kW current grid consumption/delivery power |
| batteryCurr | States | kW current battery charging/usage power. |
| stateOfCharge | States | 0-100, represents the charging state of the battery. 100 = fully charged. |
| earningsDay | States | how much money was earned by either consuming the produced power |
| earningsMonth | States | *(no description in source)* |
| earningsYear | States | *(no description in source)* |
| earningsTotal | States | *(no description in source)* |
| priceDelivery | States | Price per unit when exporting to the grid |
| priceConsumption | States | Price per Unit while consuming from the grid |
| co2Factor | States | How much co2 does it take to produce one kWh, used to compute CO2 |
| generatorType | States | 0 = Fronius |
| mode | States | The mode gives info on what data sources are available on this energy |
| online | States | 0 = online |

## Covered Config Items

- Energy Monitor

## States

- prodCurr
  - kW current production power
- prodCurrDay
  - kWh energy production all over the current day
- prodCurrMonth
- prodCurrYear
- prodTotal
  - kWh energy production since setting up
- consCurr
  - kW current consumption power
- consCurrDay
  - kWh energy consumed throughout the current day
- gridCurr
  - kW current grid consumption/delivery power
  - if negative, power is being delivered to the grid
  - available since Miniserver 8.1
- batteryCurr
  - kW current battery charging/usage power.
  - if negative, the battery is charging
  - available since Miniserver 8.1
- stateOfCharge
  - 0-100, represents the charging state of the battery. 100 = fully charged.
  - available since Miniserver 8.1
- earningsDay
  - how much money was earned by either consuming the produced power yourself instead of consuming it from the grid, or by exporting unused produced power to the grid. Depends on priceDelivery and priceConsumption
- earningsMonth
- earningsYear
- earningsTotal
- priceDelivery
  - Price per unit when exporting to the grid
- priceConsumption
  - Price per Unit while consuming from the grid
- co2Factor
  - How much co2 does it take to produce one kWh, used to compute CO2 savings
- generatorType
  - 0 = Fronius
    - data supplied by a Fronius generator
  - 1 = Inputs
    - data supplied by the block inputs
  - 2 = Kostal
    - data supplied by a Kostal devices
- mode
  - The mode gives info on what data sources are available on this energy monitor. As there are several combinations, a bitmask is used to determine whether or not certain sources are available.
    - ProducedPower: 0x01
    - Cons -> GridPower: 0x02
    - Batt -> BattPower: 0x04
    - ProdEnergy: 0x08
    - ConsEnergy: 0x16
    - DelEnergy: 0x32
  - Here are some examples for possible resulting values
    - 3 = Production and Consumption available
    - 1 = Production only
    - 2 = Consumption only
    - 0 = No data available
    - 7 = Production, Consumption and Battery available
    - ..
- online
  - 0 = online
  - 1 = offline
