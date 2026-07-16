# Meter

Models a utility meter (power, water, gas, etc.) — reading formats, unidirectional/bidirectional/storage type, running totals, and a reset command.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| actualFormat | Details | format specifier for the value of “actual” |
| totalFormat | Details | format specifier for the value of “total” |
| [type] | Details | available since 13.01 |
| [totalFormatNeg] | Details | unavailable if unidirectional |
| [storageFormat] | Details | only available for storage types |
| [storageMax] | Details | available since 13.01 |
| [displayType] | Details | available since 13.01 |
| [powerName] | Details | Display Name of ‘Power or flow’ |
| actual | States | *(no description in source)* |
| total | States | *(no description in source)* |
| [totalNeg] | States | available since 13.01 |
| [storage] | States | available since 13.01 |
| [totalDay] | States | Meter reading today |
| [totalWeek] | States | Meter reading this week |
| [totalMonth] | States | Meter reading this month |
| [totalYear] | States | Meter reading this year |
| [totalNegDay] | States | Meter reading today |
| [totalNegWeek] | States | Meter reading this week |
| [totalNegMonth] | States | Meter reading this month |
| [totalNegYear] | States | Meter reading this year |
| reset | Commands | Resets all values to 0 |

## Covered Config Items

- Utility meter

## Details

- `actualFormat`
  - format specifier for the value of "actual"
- `totalFormat`
  - format specifier for the value of "total"
- `[type]`
  - available since 13.01
  - values:
    - unidirectional = default, if missing
    - bidirectional
    - storage
    - legacy (old meter objects)
- `[totalFormatNeg]`
  - unavailable if unidirectional
  - available since 13.01
- `[storageFormat]`
  - only available for storage types
  - available since 13.01
- `[storageMax]`
  - available since 13.01
  - this equals 100% filled storage
- `[displayType]`
  - available since 13.01
  - how the app should represent this meter (a container, a battery, …)
  - "regular" or missing -> regular meter UI
  - Values:
    - 0: regular
- `[powerName]`
  - Display Name of 'Power or flow'

## States

- `actual`
- `total`
- `[totalNeg]`
  - available since 13.01
  - only available if type is not unidirectional
- `[storage]`
  - available since 13.01
  - only available if type is storage
- `[totalDay]`
  - Meter reading today
- `[totalWeek]`
  - Meter reading this week
- `[totalMonth]`
  - Meter reading this month
- `[totalYear]`
  - Meter reading this year
- `[totalNegDay]`
  - Meter reading today
  - only available if type is not unidirectional
- `[totalNegWeek]`
  - Meter reading this week
  - only available if type is not unidirectional
- `[totalNegMonth]`
  - Meter reading this month
  - only available if type is not unidirectional
- `[totalNegYear]`
  - Meter reading this year
  - only available if type is not unidirectional

## Commands

- `reset`
  - Resets all values to 0

## Statistics

Since 13.01 instances of this control may support the new StatisticV2 handling. Check the JSON property `statisticV2` vs `statistic` to check what type of statistic is supported.
