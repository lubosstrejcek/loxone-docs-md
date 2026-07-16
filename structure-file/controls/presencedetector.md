# PresenceDetector

Models a presence detector virtual input — tracker/logic-lock configuration, presence and lock states, and commands to set the virtual input value or force presence on/off.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| maxEntries | Details | Maximum number of Tracker-Entries |
| parameterConnections | Details | bitmask of parameters controlled by logic. |
| activeSince | States | timestamp in seconds since 2009 |
| active | States | presence state |
| locked | States | locked state |
| infoText | States | reason why the presence detector is locked |
| time | States | current overrun time (TH) |
| {value} | Commands | value for the virtual input |
| time/{value] | Commands | set overrun time |
| presence/{value] | Commands | set presence on for the given duration |
| deactivate/{value] | Commands | turns presence off for the given duration |
| trackerSubcontrol | Commands | *(no description in source)* |

## Details

- `maxEntries`
  - Maximum number of Tracker-Entries
- `parameterConnections`
  - bitmask of parameters controlled by logic
  - the index is in the order of the parameters of the control
  - Value 1 (Bit0): parameter `time` is locked

## States

- `activeSince`
  - timestamp in seconds since 2009
- `active`
  - presence state
- `locked`
  - locked state
- `infoText`
  - reason why the presence detector is locked
- `time`
  - current overrun time (TH)

## Commands

- `{value}`
  - value for the virtual input
  - between min and max
- `time/{value}`
  - set overrun time
- `presence/{value}`
  - set presence on for the given duration
- `deactivate/{value}`
  - turns presence off for the given duration

## Subcontrol

- trackerSubcontrol
