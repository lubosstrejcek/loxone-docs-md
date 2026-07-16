# Gate

Models a Loxone Gate control — garage doors, sliding/folding gates, with position/state feedback and open/close/stop commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| animation | Details | 0 = Garage Door |
| position | States | the position from 1 = open and 0 = closed |
| active | States | -1 = close |
| preventOpen | States | 0 = not preventing opening of door |
| preventClose | States | 0 = not preventing closing of door |
| open | Commands | Opens the Gate |
| close | Commands | Closes the Gate |
| stop | Commands | Stops a moving gate |
| forceOpen | Commands | Stops the gate when it is moving and then opens it |
| forceClose | Commands | Stops the gate when it is moving and then closes it |
| PartiallyOpen | Commands | Moves the gate to the defined partially open position |
| getState | Commands | Fetches the gate current state [direction, position] |

## Covered Config Items

- Gate

## Details

- animation
  - 0 = Garage Door
  - 1 = Single Gate opening to the left
  - 2 = Single Gate opening to the right
  - 3 = Gate opening to both sides
  - 4 = Folding door opening to the left
  - 5 = Folding door opening to the right

## States

- position
  - the position from 1 = open and 0 = closed
- active
  - -1 = close
  - 0 = not moving
  - 1 = open
- preventOpen
  - 0 = not preventing opening of door
  - 1 = preventing opening of door
- preventClose
  - 0 = not preventing closing of door
  - 1 = preventing closing of door

## Commands

- `open`
  - Opens the Gate
- `close`
  - Closes the Gate
- `stop`
  - Stops a moving gate
- `forceOpen`
  - Stops the gate when it is moving and then opens it
  - Since V12.1
- `forceClose`
  - Stops the gate when it is moving and then closes it
  - Since V12.1
- `PartiallyOpen`
  - Moves the gate to the defined partially open position
  - Since 14.2
- `getState`
  - Fetches the gate current state [direction, position]
  - Since 16.2
