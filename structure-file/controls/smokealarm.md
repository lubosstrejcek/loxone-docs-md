# SmokeAlarm

Models a fire/water alarm control with escalating alarm levels, an optional acoustic siren, and a service (test) mode.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| hasAcousticAlarm | Details | returns true if the smoke alarm control has an acoustic alarm configured |
| availableAlarms | Details | Bitmask showing what is being monitored (may be a combination) |
| nextLevel | States | the ID of the next alarm level |
| nextLevelDelay | States | The delay of the next level in seconds, this can be specified with the |
| nextLevelDelayTotal | States | The total delay of the next level in seconds, this can be specified with the |
| level | States | The ID of the current alarm level |
| sensors (DEPRECATED, handled by subcontrol) | States | A string of sensors separated by a pipe (“\|”) |
| acousticAlarm | States | The state of the acoustic alarm 0 for not active and 1 for active |
| testAlarm | States | 0 if testalarm is not active and 1 if it is active |
| alarmCause | States | Bitmask for Alarm-Causes (may be a combination) |
| startTime | States | timestamp when alarm started |
| timeServiceMode | States | Remaining seconds how long the service mode remains active |
| areAlarmSignalsOff | States | State if all alarm signals are disabled (by confirming alarm) |
| mute | Commands | mutes the sirene |
| confirm | Commands | Acknowledge the alarm |
| servicemode/{number} | Commands | 0 = Off |
| startDrill | Commands | Start a test alarm (available since 10.3) |

## Covered Config Items

- Fire/water alarm

## Details

- `hasAcousticAlarm`
  - returns true if the smoke alarm control has an acoustic alarm configured
- `availableAlarms`
  - Bitmask showing what is being monitored (may be a combination)
    - 0x01: Smoke
    - 0x02: Water
    - 0x04: Temperature
    - 0x08: Arc Fault (electrical wiring), available since Miniserver 9.3

## States

- `nextLevel`
  - the ID of the next alarm level
    - 1 = Silent
    - 2 = Acustic
    - 3 = Optical
    - 4 = Internal
    - 5 = External
    - 6 = Remote
- `nextLevelDelay`
  - The delay of the next level in seconds, this can be specified with the parameters D1 - D6 in Loxone Config. This increments every second...
- `nextLevelDelayTotal`
  - The total delay of the next level in seconds, this can be specified with the parameters D1 - D6 in Loxone Config.
- `level`
  - The ID of the current alarm level
    - 1 = Pre Alarm
    - 2 = Main Alarm
- `sensors` (DEPRECATED, handled by subcontrol)
  - A string of sensors separated by a pipe ("|")
- `acousticAlarm`
  - The state of the acoustic alarm 0 for not active and 1 for active
  - This only can be 1 if something is connected to the "Qh" Output in Loxone Config and the main alarm is active
- `testAlarm`
  - 0 if testalarm is not active and 1 if it is active
- `alarmCause`
  - Bitmask for Alarm-Causes (may be a combination)
    - 0x01: Smoke
    - 0x02: Water
    - 0x04: Temperature
    - 0x08: Arc Fault (electrical wiring)
- `startTime`
  - timestamp when alarm started
- `timeServiceMode`
  - Remaining seconds how long the service mode remains active
  - 99999 - infinite
- `areAlarmSignalsOff`
  - State if all alarm signals are disabled (by confirming alarm)
    - available since 10.3

## Commands

- `mute`
  - mutes the sirene
- `confirm`
  - Acknowledge the alarm
- `servicemode/{number}`
  - 0 = Off
  - 1 = duration is infinite (timeServiceMode state will be set to 99999)
  - >1 Time in seconds until the service mode stops
- `startDrill`
  - Start a test alarm (available since 10.3)
