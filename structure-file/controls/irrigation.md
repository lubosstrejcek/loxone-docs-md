# Irrigation

Models a Loxone Irrigation controller — rain/precipitation and zone states, and commands to start, stop, and configure irrigation zones.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| rainActive | States | *(no description in source)* |
| expectedPrecipitation | States | *(no description in source)* |
| maxExpectedPrecipitation | States | Parameter maximum precipitation |
| currentZone | States | Current active zone |
| zones | States | json array containing an object for each used zone |
| rainTime | States | Total seconds it was raining in the last 24 hours |
| startForce | Commands | Start irrigation ignoring expected rain and past rain amount |
| start | Commands | Start irrigation only when it has not rained enough and will not rain enough |
| stop | Commands | Stops running irrigation |
| setDuration/{zone ID}={Duration in seconds} | Commands | Set duration of one zone |
| setDurations/{zone ID 1}={Duration}/{zone ID 2}={Duration}/… | Commands | Set duration of multiple zones |
| select/{zone ID} | Commands | Activate a zone manually |
| Tracker | Commands | *(no description in source)* |

## Covered Config Items

- Irrigation

## Details

## States

- rainActive
- expectedPrecipitation
- maxExpectedPrecipitation
  - Parameter maximum precipitation
  - When expected precipitation exceeds this value irrigation will not start when triggered by automatic rule or logic
- currentZone
  - Current active zone
  - -1 - Off
  - 0 - Zone 1
  - 1 - Zone 2
  - …
  - 8 - All active
- zones
  - json array containing an object for each used zone
  - `[{"id":0,"name":"Name of zone","duration":600}]`
    - id - index/id of zone (starting at zero)
    - name - set name of zone
    - duration - ON duration in seconds
    - setByLogic - TRUE when duration is set by logic
- rainTime
  - Total seconds it was raining in the last 24 hours

## Commands

- `startForce`
  - Start irrigation ignoring expected rain and past rain amount
- `start`
  - Start irrigation only when it has not rained enough and will not rain enough
- `stop`
  - Stops running irrigation
  - Irrigation is running when currentZone is not -1
- `setDuration/{zone ID}={Duration in seconds}`
  - Set duration of one zone
- `setDurations/{zone ID 1}={Duration}/{zone ID 2}={Duration}/…`
  - Set duration of multiple zones
- `select/{zone ID}`
  - Activate a zone manually
  - Activates the zone until stopped
  - 0 - Deactivate all
  - 9 - Activate all

## Sub-Controls

- Tracker
