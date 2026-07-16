# PowerUnit

Models a Loxone Power Supply & Backup unit — per-output naming/supply-mode configuration and live power, fuse, and battery-backup states.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| Outputs | Details | An array of the configured names for each Output / fuse |
| supplyMode | Details | configured supply-mode |
| meterRefs | Details | maps between meter-id and subcontrol |
| outputPower | States | Total output power of the Device (kW) |
| CP1 - CP7 | States | Power of Outputs 1 - 7 (kW) |
| fuse | States | Bitmask for all fallen Fuses |
| supplyTimeRemaining | States | Unix-Timestamp: end of supply time in Backupmode |
| batteryStateOfCharge | States | SOC of attached Battery 0 - 100 (%) |
| deviceInfo | States | Bitmask for Additional Device-States |
| Tracker | States | *(no description in source)* |

## Covered Config Items

- Power Supply & Backup

## Details

- `Outputs`
  - An array of the configured names for each Output / fuse
  - provided name with output number if used
  - Empty strings if unused (=no name specified)
  - output numbers starting with 1, not 0!
  - e.g. `[ "East (1)", "", "West (3)", "North (4)", "South (5)", "Outside (6)", "" ]`
- `supplyMode`
  - configured supply-mode
  - 0: use as power-supply and backup
  - 1: use as power-supply only
- `meterRefs`
  - maps between meter-id and subcontrol
  - id 0: total energy meter
  - id 1-7: meters for CP1-CP7

## States

- `outputPower`
  - Total output power of the Device (kW)
- `CP1 - CP7`
  - Power of Outputs 1 - 7 (kW)
- `fuse`
  - Bitmask for all fallen Fuses
  - Bit 1: Fuse for Output 1,...
- `supplyTimeRemaining`
  - Unix-Timestamp: end of supply time in Backupmode
  - 0 if unknown / not applicable
- `batteryStateOfCharge`
  - SOC of attached Battery 0 - 100 (%)
- `deviceInfo`
  - Bitmask for Additional Device-States
  - Bit 1: Backup-Mode active
  - Bit 2: Overcurrent detected
  - Bit 3: Battery Missing
  - Bit 4: Battery Empty
  - Bit 5: Battery-Test active
  - Bit 6: Battery-Test finished
  - Bit 7: Battery needs service
  - Bit 8: Battery defective
  - Bit 9: Battery Test OK
  - Bit 10: Device is overheating

## Subcontrol

- Tracker
