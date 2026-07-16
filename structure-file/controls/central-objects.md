# Central Objects

Models Loxone Central control blocks (CentralAlarm, CentralGate, CentralJalousie, CentralLightController, CentralWindow, etc.) that fan a single command out to every control of that type in the project.

available since Miniserver 9.0

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| controls - an array of JSON-Objects | Details | uuid - uuid of the control |
| Command for selective control of objects | Commands | selectedcontrols/{ids - separated with comma}/{command} |
| CentralAlarm | Commands | on, off, quit, delayedon |
| CentralAudio | Commands | play, pause, volup, voldown |
| CentralGate | Commands | open, close, stop |
| CentralJalousie | Commands | FullUp, FullDown, shade, auto, NoAuto, stop |
| CentralLightController | Commands | on, reset |
| CentralWindow | Commands | toggle, fullopen, fullclose, moveToPosition, open/[on/off], close/[on/off], |

## Covered Config Items

- CentralAlarm
- CentralAudioZone
- CentralGate
- CentralJalousie
- CentralLightController
- CentralWindow
- CentralPresence

## Details

- controls - an array of JSON-Objects
  - uuid - uuid of the control
  - id - ID for selectedControls Command

## Commands

- Command for selective control of objects
  - `selectedcontrols/{ids - separated with comma}/{command}`
  - If a selected control requires a visu password, it needs to be provided when sending the command to the Central Object.
  - If a control isn’t accessible to a certain user, it also can’t be controlled it via the Central Object.
  - for possible values for {command}, please see the concrete types below.
- CentralAlarm
  - `on, off, quit, delayedon`
- CentralAudio
  - `play, pause, volup, voldown`
- CentralGate
  - `open, close, stop`
- CentralJalousie
  - `FullUp, FullDown, shade, auto, NoAuto, stop`
- CentralLightController
  - `on, reset`
  - `setMoods/{uuidLightController1}:{moodId1},{uuidLightController2}:{moodId2},...`
    - sets the mood of light controller with uuidLightController1 to moodId1, uuidLightController2 to moodId2 and so on
- CentralWindow
  - `toggle, fullopen, fullclose, moveToPosition, open/[on/off], close/[on/off], slightlyOpen, protection, stop`
