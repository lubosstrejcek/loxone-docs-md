# SpotPriceOptimizer

Models a spot-price optimizer that activates an output for a configured demand duration during the cheapest price periods.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| format | Details | Unit format e.g. “%.3f€/kWh” |
| demandByLogic | Details | if true demand parameter is set by logic |
| periodByLogic | Details | if true period parameter is set by logic |
| minRuntimeByLogic | Details | If true minimum runtime is set by logic |
| hasAutomation | Details | If something is connected to output O |
| active | States | If the output is currently active |
| current | States | Current Price/Value |
| demand | States | Value of Demand Parameter |
| period | States | Value of period Parameter |
| minRuntime | States | Value of minimum runtime parameter, which defines the minimum |
| manualMax | States | Is the price above this value it's always very high |
| forecastsTimestamp | States | Timestamp of the forecasts - when it changes request the forecasts again |
| cycleFrom | States | Seconds since 2009 UTC |
| cycleUntil | States | Seconds since 2009 UTC |

## Covered Config Items

- Spot Price Optimizer

## Details

- `format`
  - Unit format e.g. "%.3f€/kWh"
- `demandByLogic`
  - if true demand parameter is set by logic
- `periodByLogic`
  - if true period parameter is set by logic
- `minRuntimeByLogic`
  - If true minimum runtime is set by logic
- `hasAutomation`
  - If something is connected to output O

## States

- `active`
  - If the output is currently active
- `current`
  - Current Price/Value
- `demand`
  - Value of Demand Parameter
- `period`
  - Value of period Parameter
- `minRuntime`
  - Value of minimum runtime parameter, which defines the minimum continuous duration for which the output must remain active once turned on.
- `manualMax`
  - Is the price above this value it's always very high
- `forecastsTimestamp`
  - Timestamp of the forecasts - when it changes request the forecasts again with `getforecasts`
- `cycleFrom`
  - Seconds since 2009 UTC
  - Timestamp from what time the current cycle started (rounded to hours)
- `cycleUntil`
  - Seconds since 2009 UTC
  - Timestamp until what time the current cycle is running (rounded to hours)

## Commands

- `cancel`
  - Cancel active cycle
- `start/[demand in hours]/[period in hours]`
  - Start a new cycle with the given parameters
  - When demand is set by logic the parameter can be set to 0
- `getForecasts`
  - Current available forecast objects as json array
    ```json
    {
      "u": "1a173fef-02bf-223c-ffff504f94a00067",
      "v": 24.795,
      "s": 1668510000,
      "e": 1668513600,
      "planned": true
    }
    ```
  - u - unique id
  - v - value
  - s - Start Unix UTC Timestamp
  - e - End Unix UTC Timestamp
  - planned
    - optional
    - true when the block has planned to activate the output at this timestamp
- `getCheapestForecasts/[demand in hours]/[period in hours]` (Loxone Config 16.1.11.5)
  - Finds the cheapest forecast objects for given cycle and demand (in hours) as json array. Note: if we are in an active cycle, cheapest forecast objects are taken from the planned function block forecasts
    ```json
    {
      "u": "1a173fef-02bf-223c-ffff504f94a00067",
      "v": 24.795,
      "s": 1668510000,
      "e": 1668513600
    }
    ```
  - u - unique id
  - v - value
  - s - Start Unix UTC Timestamp
  - e - End Unix UTC Timestamp
- `getNextDayCheckTime`
  - Returns the saved time in the miniserver (seconds since midnight) when data for the selected market is available (Loxone Config 16.3.2.11)
