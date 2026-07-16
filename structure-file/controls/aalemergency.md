# AalEmergency

Models a Loxone Emergency Alarm block — a panic/emergency button control with alarm status, reset tracking, and trigger/quit/disable commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| status | States | 0: running, normal operation, waiting for emergency button press |
| disableEndTime | States | end time (unix) when control will start to operate again. |
| resetActive | States | text state with the active reset input (if control is in reset) |
| trigger | Commands | trigger an alarm from the app |
| quit | Commands | quit an active alarm |
| disable/<timespan> | Commands | disable the control for the given time in seconds. Set to 0 to start control |

## Covered Config Items

- Emergency Alarm

## States

- status
  - 0: running, normal operation, waiting for emergency button press
  - 1: alarm triggered
  - 2: reset input in config asserted, control is shut down
  - 3: app has temporarily disabled control
- disableEndTime
  - end time (unix) when control will start to operate again.
- resetActive
  - text state with the active reset input (if control is in reset)

## Commands

- `trigger`
  - trigger an alarm from the app
- `quit`
  - quit an active alarm
- `disable/<timespan>`
  - disable the control for the given time in seconds. Set to 0 to start control again if it is disabled.
