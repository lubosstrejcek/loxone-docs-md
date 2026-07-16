# Window

Control type for a motorized window (tilt/sliding), exposing position, direction, and lock-reason states with jog and absolute-position commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| position | States | window position |
| direction | States | -1.. window is getting closed |
| lockedReason | States | Name of the reason why the control is blocked. It is the name of the input |
| targetPosition | States | Window target position (0 = fully closed - 1 = fully opened) |
| type | States | Window Type for Visualisation |
| 0... Tilt Top | States | *(no description in source)* |
| 1... Tilt Bottom | States | *(no description in source)* |
| 2... Tilt Left | States | *(no description in source)* |
| 3... Tilt Right | States | *(no description in source)* |
| 4... Sliding Left | States | *(no description in source)* |
| 5... Sliding Right | States | Commands |
| open/on, open/off | Commands | start/stop opening window in jog mode |
| close/on, close/off | Commands | start/stop closing window in jog mode |
| fullopen | Commands | open window completely |
| fullclose | Commands | close window completely |
| moveToPosition/… | Commands | starts movement to a defined position |
| slightlyOpen/ | Commands | move to partially open position |
| stop | Commands | Stop movement |

## Covered Config Items

- Window

## States

- position
  - window position
  - 0..fully closed
  - 1..fully opened
  - 0 < pos < 1...something in between
- direction
  - -1.. window is getting closed
  - 0.. window is not moving
  - 1.. window is getting opened
- lockedReason
  - Name of the reason why the control is blocked. It is the name of the input connected with "WP"
- targetPosition
  - Window target position (0 = fully closed - 1 = fully opened)
  - available since Miniserver 11.3
- type
  - Window Type for Visualisation
    - Since V15.3
  - 0... Tilt Top
  - 1... Tilt Bottom
  - 2... Tilt Left
  - 3... Tilt Right
  - 4... Sliding Left
  - 5... Sliding Right

## Commands

- `open/on`, `open/off`
  - start/stop opening window in jog mode
- `close/on`, `close/off`
  - start/stop closing window in jog mode
- `fullopen`
  - open window completely
- `fullclose`
  - close window completely
- `moveToPosition/…`
  - starts movement to a defined position
  - 0 = fully closed
  - 100 = fully open
- `slightlyOpen/`
  - move to partially open position
- `stop`
  - Stop movement
  - available since Miniserver 11.3
