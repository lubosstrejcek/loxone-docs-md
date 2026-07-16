# Alarm

Models a Loxone Burglar Alarm block — arm/disarm state, alarm level escalation, and the commands used to arm, disarm, and acknowledge it.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| alert | Details | Not used |
| presenceConnected | Details | TRUE if a presence detector is connected to DisMv |
| armed | States | If the AlarmControl is armed |
| nextLevel | States | the ID of the next alarm level |
| nextLevelDelay (DEPRECATED as of Version 13.0, use nextLevelAt) | States | The delay of the next level in seconds, this can be specified with the |
| nextLevelAt | States | unix Timestamp when the next alarm level goes off |
| nextLevelDelayTotal | States | The total delay of the next level in seconds, this can be specified with the |
| level | States | The ID of the current alarm level |
| armedDelay (DEPRECATED as of Version 13.0, use armedAt) | States | The delay of the alarm control being armed |
| armedAt | States | unix timestamp when the alarm is armed |
| armedDelayTotal | States | The total delay of the alarm control being armed |
| sensors (DEPRECATED, handled by subcontrol) | States | A string of sensors separated by a pipe (“\|”) |
| disabledMove | States | If the movement is disabled or not |
| startTime | States | timestamp when alarm started |
| on | Commands | Arms the AlarmControl |
| on/{number} | Commands | number can be 0 or 1 |
| delayedon | Commands | Arms the AlarmControl with the given delay (Parameter “Da”) |
| delayedon/{number} | Commands | number can be 0 or 1 |
| off | Commands | Disarms the AlarmControl |
| quit | Commands | Acknowledge the alarm (quit the alarm) |
| dismv/{number} | Commands | number can be 0 or 1 |

## Covered Config Items

- Burglar alarm

## Details

- alert
  - Not used
- presenceConnected
  - TRUE if a presence detector is connected to DisMv

## States

- armed
  - If the AlarmControl is armed
- nextLevel
  - the ID of the next alarm level
    - 1 = Silent
    - 2 = Acustic
    - 3 = Optical
    - 4 = Internal
    - 5 = External
    - 6 = Remote
- nextLevelDelay (DEPRECATED as of Version 13.0, use nextLevelAt)
  - The delay of the next level in seconds, this can be specified with the parameters D1 - D6 in Loxone Config. This increments every second…
- nextLevelAt
  - unix Timestamp when the next alarm level goes off
  - initial value = 0
- nextLevelDelayTotal
  - The total delay of the next level in seconds, this can be specified with the parameters D1 - D6 in Loxone Config.
- level
  - The ID of the current alarm level
    - 1 = Silent
    - 2 = Acustic
    - 3 = Optical
    - 4 = Internal
    - 5 = External
    - 6 = Remote
- armedDelay (DEPRECATED as of Version 13.0, use armedAt)
  - The delay of the alarm control being armed
- armedAt
  - unix timestamp when the alarm is armed
  - initial value = 0
- armedDelayTotal
  - The total delay of the alarm control being armed
- sensors (DEPRECATED, handled by subcontrol)
  - A string of sensors separated by a pipe (“|”)
- disabledMove
  - If the movement is disabled or not
- startTime
  - timestamp when alarm started

## Commands

- `on`
  - Arms the AlarmControl
- `on/{number}`
  - number can be 0 or 1
    - 0 = arm without movement
    - 1 = arm with movement
  - available since Miniserver 7.4.4.14
- `delayedon`
  - Arms the AlarmControl with the given delay (Parameter "Da")
- `delayedon/{number}`
  - number can be 0 or 1
    - 0 = delayed arm without movement
    - 1 = delayed arm with movement
  - available since Miniserver 7.4.4.14
- `off`
  - Disarms the AlarmControl
- `quit`
  - Acknowledge the alarm (quit the alarm)
- `dismv/{number}`
  - number can be 0 or 1
    - 0 = disable movement
    - 1 = enable movement
