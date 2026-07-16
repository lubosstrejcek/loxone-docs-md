# EnergyManager2

Models a Loxone Energy Manager Gen. 2 — prioritized, storage-aware load management with per-load status, ordering, and inline editing commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| MinSocLocked | Details | Boolean |
| MaxSpwrLocked | Details | Boolean |
| HasSsoc | Details | Ssoc (Storage state of charge) is connected and valid |
| HasSpwr | Details | Spwr (Storage power) is connected and valid |
| Gpwr | States | value of Input Gpwr (Grid Power) [kW] |
| Spwr | States | value of Input Spwr (Storage Power) [kW] |
| Ppwr | States | value of Input Ppwr (Production Power) [kW] |
| Ssoc | States | value of Input Ssoc (Storage State of Charge) [%] |
| MinSoc | States | value of Parameter MinSoc(Minimum Storage State of Charge) [%] |
| MaxSpwr | States | value of Parameter MaxSpwr (Max Storage Power) [kW] |
| loads | States | Json TextEvent |
| manage | Commands | Do a Check of the inputs right now without waiting for any timeouts |
| setMinSoc/{value} | Commands | Set MinSoc Parameter |
| setMaxSpwr/{value} | Commands | Set MaxSpwr Parameter |
| [uuid load]/activate | Commands | Activate load until midnight |
| [uuid load]/deactivate | Commands | Deactivate load until midnight |
| [uuid load]/automatic | Commands | Set load back to automatic |
| [uuid load]/edit/… | Commands | Same commands and returns as in expert mode |
| order/[uuidPrio1],[uuidPrio2],... | Commands | *(no description in source)* |
| getStorageSettingDescriptions | Commands | json-Array containing the title, description and unit of the energy storage |

## Covered Config Items

- Energy Manager Gen. 2

## Details

- MinSocLocked
  - Boolean
  - Parameter MinSoc has something connect and thus can not be changed
- MaxSpwrLocked
  - Boolean
  - Parameter MaxSpwr has something connect and thus can not be changed
- HasSsoc
  - Ssoc (Storage state of charge) is connected and valid
- HasSpwr
  - Spwr (Storage power) is connected and valid

## States

- Gpwr
  - value of Input Gpwr (Grid Power) [kW]
- Spwr
  - value of Input Spwr (Storage Power) [kW]
- Ppwr
  - value of Input Ppwr (Production Power) [kW]
- Ssoc
  - value of Input Ssoc (Storage State of Charge) [%]
- MinSoc
  - value of Parameter MinSoc (Minimum Storage State of Charge) [%]
- MaxSpwr
  - value of Parameter MaxSpwr (Max Storage Power) [kW]
- loads
  - Json TextEvent
  - Array containing an object for each used load
    - prio - priority of the load (starting at 0)
    - id - output index (starting at 0) - used for automatic designer actions
    - name - The name of the load
    - uuid - Unique identifier used for webservices
    - icon - path to icon. Request the icon with `[miniserver address]/[icon]`
    - pwr - current actual used power
      - The actual used power, this will equal the provided power if the Manager does not know the state
    - ppwr - provided power, the power which is provided by the Energy Manager
      - Since V15.1
    - hasActual - Boolean, True when the Manager knows the status of the load (e.g. digital status, or actual power)
      - False when status input of load is not connected and manager can only assume that load is active when power is provided
      - Since V15.1
    - active - Output for the load is currently active
    - activatedManually - activated manually (input or app)
    - deactivatedManually - deactivated manually (input or app)
    - minimumActiveUntil - UTC Seconds Since 2009 until when the load is active at minimum (when load has a minimum runtime)
    - activeDueToDailyRuntime - Load was activated to reach minimum daily runtime

## Commands

- `manage`
  - Do a Check of the inputs right now without waiting for any timeouts
- `setMinSoc/{value}`
  - Set MinSoc Parameter
  - Will only work when input is not locked (see details)
- `setMaxSpwr/{value}`
  - Set MaxSpwr Parameter
  - Will only work when input is not locked (see details)
- `[uuid load]/activate`
  - Activate load until midnight
- `[uuid load]/deactivate`
  - Deactivate load until midnight
- `[uuid load]/automatic`
  - Set load back to automatic
  - Since V13.1.11.2
- `[uuid load]/edit/…`
  - Same commands and returns as in expert mode
  - `[uuid load]/edit/load`
    - Get edit json in the same format as expert mode
    - excluding priority setting
  - `[uuid load]/edit/cancel`
    - Cancel editing
  - `[uuid load]/edit/verify/[setting-id]/[setting-value]`
  - `[uuid load]/edit/refresh`
    - Refresh edit timeout
  - `[uuid load]/edit/save`
    - Apply changed settings
- `order/[uuidPrio1],[uuidPrio2],...`
- `getStorageSettingDescriptions`
  - json-Array containing the title, description and unit of the energy storage settings (MinSoc, MaxSpwr)
