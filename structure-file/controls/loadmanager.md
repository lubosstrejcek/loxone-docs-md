# LoadManager

Models a Load Manager block that locks/unlocks a prioritized list of loads to stay within an overload or peak power limit.

Available Since 12.1.5.25

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| loads | Details | Json array containing an object for each load: |
| mode | Details | 0 = Overload Manager, 1 = Peak Manager, 2 = Peak Overload Manager |
| currentPower | States | Current power in kW (rounded to two decimal places) in ‘Overload’ mode |
| peakOverloadPower | States | Current power in kW (rounded to two decimal places) in ‘Peak Overload’ |
| maxTp | States | Maximum technical power in kW (rounded to two decimal places) from the |
| maxPower | States | Maximum power in kW (rounded to two decimal places) |
| availablePower | States | Remaining free Power in kW (rounded to two decimal places) |
| maxPowerExceeded | States | TRUE when maximum power is reached |
| lockedLoads | States | Bitmask of each locked load |
| statusLoads | States | Bitmask of each active load |

## Covered Config Items

- Load Manager (Last Manager)

## Details

- `loads`
  - JSON array containing an object for each load:
  - `{ "id": Index of the load, "name": "Name of load", "power": Power of the load in kW, "hasStatus": boolean if the status in the status bitmask is valid and should be displayed }`
  - `idx=0` is the first load that will be locked
- `mode`
  - 0 = Overload Manager, 1 = Peak Manager, 2 = Peak Overload Manager
  - Since V15.3

## States

- `currentPower`
  - Current power in kW (rounded to two decimal places) in 'Overload' mode
  - Average power in kW (rounded to two decimal places) in 'Peak' mode
- `peakOverloadPower`
  - Current power in kW (rounded to two decimal places) in 'Peak Overload' mode
  - Since V15.3
- `maxTp`
  - Maximum technical power in kW (rounded to two decimal places) from the block parameter in 'Peak Overload' mode
  - Since V15.3
- `maxPower`
  - Maximum power in kW (rounded to two decimal places)
- `availablePower`
  - Remaining free Power in kW (rounded to two decimal places)
- `maxPowerExceeded`
  - TRUE when maximum power is reached
- `lockedLoads`
  - Bitmask of each locked load
  - 1 -> locked
  - First Bit -> First Load
- `statusLoads`
  - Bitmask of each active load
  - 1 -> active
  - First Bit -> First Load
  - Only display status if `hasStatus` attribute of load is true
