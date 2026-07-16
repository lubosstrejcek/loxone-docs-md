# AalSmartAlarm

Models a Loxone AAL (Ambient Assisted Living) Smart Alarm block — tracks alarm level and lock/leave state, and provides confirm/disable/test-drill commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| alarmLevel | States | state of alarm |
| alarmCause | States | A string representing the last cause for an alarm |
| isLocked | States | Reset active, inputs will be ignored and therefore no alarms will be executed |
| isLeaveActive | States | Leave input is set, no alarms will be executed |
| disableEndTime | States | End time for the control to be disabled |
| confirm | Commands | Confirm pending alarm |
| disable/{seconds} | Commands | Disable control for a certain period of time, no alarms will be executed |
| startDrill | Commands | Execute test alarm |

## Covered Config Items

- AAL Smart Alarm

## States

- alarmLevel
  - state of alarm
    - 0 = no alarm
    - 1 = immediate alarm
    - 2 = delayed alarm
- alarmCause
  - A string representing the last cause for an alarm
- isLocked
  - Reset active, inputs will be ignored and therefore no alarms will be executed
- isLeaveActive
  - Leave input is set, no alarms will be executed
- disableEndTime
  - End time for the control to be disabled

## Commands

- `confirm`
  - Confirm pending alarm
- `disable/{seconds}`
  - Disable control for a certain period of time, no alarms will be executed
  - `disable/0` will reenable the Smart Alarm
- `startDrill`
  - Execute test alarm
