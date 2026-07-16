# PVProductionForecast

Models a PV Production Forecast block — configuration flags for logic-driven automation, predicted production states for today/tomorrow/a given period, and a command to fetch the full hourly forecast as JSON.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| periodByLogic | Details | True if period parameter is set by logic |
| hasPeriodAutomation | Details | True if something is connected to period output |
| hasTodayAutomation | Details | True if something is connected to today output |
| hasTomorrowAutomation | Details | True if something is connected to tomorrow output |
| hasReadyAutomation | Details | True if something is connected to ready output |
| maxPower | Details | PV’s theoretical maximum power setting [kWp] |
| inputperiod | States | Value of period parameter [h] |
| period | States | Predicted production for given period of time [kWh] |
| today | States | Predicted production for today [kWh] |
| tomorrow | States | Predicted production for tomorrow [kWh] |
| after | States | Predicted production for the day after tomorrow [kWh] |
| ready | States | False if block locked by off input, or on errors. E.g. fetching data, Weather |
| timestamp | States | Timestamp of predictions [Seconds since 2009] |
| cycleFrom | States | Timestamp of the start of the current prediction hour [Seconds since 2009] |
| cycleUntil | States | Timestamp of the end of the current prediction hour [Seconds since 2009] |
| errorInfo | States | Bitmask of eventual errors: xy where x=WeatherServiceError and |
| getForecasts | Commands | Current predictions as JSON array (24 per day, for each hour): |

## Covered Config Items

- PV Production Forecast

## Details

- `periodByLogic`
  - True if period parameter is set by logic
- `hasPeriodAutomation`
  - True if something is connected to period output
- `hasTodayAutomation`
  - True if something is connected to today output
- `hasTomorrowAutomation`
  - True if something is connected to tomorrow output
- `hasReadyAutomation`
  - True if something is connected to ready output
- `maxPower`
  - PV's theoretical maximum power setting [kWp]

## States

- `inputperiod`
  - Value of period parameter [h]
- `period`
  - Predicted production for given period of time [kWh]
- `today`
  - Predicted production for today [kWh]
- `tomorrow`
  - Predicted production for tomorrow [kWh]
- `after`
  - Predicted production for the day after tomorrow [kWh]
- `ready`
  - False if block locked by off input, or on errors. E.g. fetching data, Weather Subscription expired, etc.
- `timestamp`
  - Timestamp of predictions [Seconds since 2009]
- `cycleFrom`
  - Timestamp of the start of the current prediction hour [Seconds since 2009]
- `cycleUntil`
  - Timestamp of the end of the current prediction hour [Seconds since 2009]
- `errorInfo`
  - Bitmask of eventual errors: xy where x=WeatherServiceError and y=InternetError

## Commands

- `getForecasts`
  - Current predictions as JSON array (24 per day, for each hour):

    ```json
    {
      "today": [
        {"t":1756072800,"v":0},
        {"t":1756076400,"v":0},
        ... ,
        {"t":1756155600,"v":0}
      ],
      "tomorrow": [
        ...
      ],
      "after": [
        ...
      ]
    }
    ```
  - `t` - Timestamp [Unix]
  - `v` - Value [kWh]
