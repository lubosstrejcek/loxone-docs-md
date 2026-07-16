# WindowMonitor

Control type that aggregates the open/closed/tilted/locked state of a group of windows and doors.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| windows | Details | An array of objects containing information on a window or a door monitored |
| windowStates | States | Will return a string containing the states of each of the windows and doors |
| numOpen, numClosed, numTilted, numOffline, numLocked, numUnlocked | States | The number of windows & doors in the corresponding states. |

## Covered Config Items

- Window- and Door Monitor

## Details

- windows
  - An array of objects containing information on a window or a door monitored by this block.
  - The index of the object inside this array will correspond to the position of the state for this door or window in the windowStates array.
  - An object contains a name for the door or window, the uuid of the room it is in and the installation place
    - uuid
      - the uuid of the control which may be visualized to navigate there
      - Fallback when control cannot be serialized
    - name
      - the name of the door/window
    - room
      - the uuid of the room
    - installPlace
      - the installation place of the window/door
      - New since V12.0, previously this was part of the name.

## States

- windowStates
  - Will return a string containing the states of each of the windows and doors monitored by this block.
  - The individual states are separated by a comma. The position of the state in this string corresponds to the position of the object this state is for inside the windows-array in the details.
  - Each state is a integer value that represents a bitmask where the individual bits correspond to the following states:
    - none → state unknown / sensor offline
    - 1 → closed
    - 2 → tilted
    - 4 → open
    - 8 → locked
    - 16 → unlocked
- numOpen, numClosed, numTilted, numOffline, numLocked, numUnlocked
  - The number of windows & doors in the corresponding states.
  - The sum of the values from all these states is equal to the number of windows & doors monitored.
  - The windows/doors with two states will always be counted to the "worst" state.
    - e.g.: A lockable door is unlocked and closed. It will be counted to numUnlocked and not to numClosed.
