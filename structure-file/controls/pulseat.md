# PulseAt

Models a Pulse At block — fires a configurable output pulse at a scheduled time or one-time date.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| pulseDurationLocked | Details | true wenn Pulse time input is set by logic |
| isActive | States | If the Output on Q is 1 |
| startTime | States | seconds since midnight |
| oneTimePulseDate | States | If a fix date for a one time pulse is set secondsSince2009 |
| pulseDuration | States | Pulse duration in seconds |
| type | States | Current used type |
| setTime/{time} | Commands | *(no description in source)* |
| setOneTimePulse/{date} | Commands | Value=0 sets the pulse recurring every day |
| setPulseDuration/{duration} | Commands | *(no description in source)* |
| pulse | Commands | *(no description in source)* |
| setType/{type-id} | Commands | Set the pulse type to one of the types available in the control details |

## Covered Config Items

- Pulse At

## Details

- `pulseDurationLocked`
  - true wenn Pulse time input is set by logic

## States

- `isActive`
  - If the Output on Q is 1
- `startTime`
  - seconds since midnight
- `oneTimePulseDate`
  - If a fix date for a one time pulse is set secondsSince2009
- `pulseDuration`
  - Pulse duration in seconds
- `type`
  - Current used type

## Commands

- `setTime/{time}`
- `setOneTimePulse/{date}`
  - Value=0 sets the pulse recurring every day
- `setPulseDuration/{duration}`
- `pulse`
- `setType/{type-id}`
  - Set the pulse type to one of the types available in the control details
