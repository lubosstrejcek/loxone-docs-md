# StatusMonitor

Models a status monitor that maps a set of monitored inputs to named, prioritized, colored status states.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| inputs | Details | An array of objects containing information of the inputs monitored by this |
| status | Details | An object containing information about states. This object includes sub- |
| numState0 – numState9, numDef | States | The number of inputs wiht the corresponding state. |
| inputStates | States | Will return a string containing the states of each of the inputs by this block |

## Covered Config Items

- Status Monitor

## Details

- `inputs`
  - An array of objects containing information of the inputs monitored by this block.
  - The index of the object inside this array will correspond to the position of the state for this object in the inputStates array.
  - An object contains a name for the input, the uuid of the room it is in and the installation place
    - `uuid` - the uuid of the control which may be visualized to navigate there
      - Fallback when control cannot be serialized
    - `name` - the name of input
    - `room` - the uuid of the room
    - `installPlace` - the installation place of the input
      - New since V12.0, previously this was part of the name.
- `status`
  - An object containing information about states. This object includes sub-objects, each representing a specific state. Subobject naming index starts 0.
  - States without an status value will not appear in this array.
  - A state has a name, uuid of the state itself, output index, priority and color for the text
    - `name` - text of the status
    - `prio` - priority of the state (starting at 0)
    - `id` - output index of the state (starting at 0)
    - `color` - color of the status text
    - `uuid` - the uuid of the state itself

## States

- `numState0` – `numState9`, `numDef`
  - The number of inputs with the corresponding state.
  - The sum of the values from all these states is equal to the number of inputs monitored including integrated status monitors
  - Inputs that do not have a matching state value will be counted towards numCdef
  - The identifier "id" from Details->states corresponds with these states.
    - e.g. id = 0 → numState0
    - e.g. id = 10 → numDef
- `inputStates`
  - Will return a string containing the states of each of the inputs by this block including integrated status monitors.
  - The individual states are separated by a comma. The position of the state in this string corresponds to the position of the objects inside the inputs array under details.
  - Each state is a integer value that is used to identify the current status the input belongs to (starting at 0)
    - e.g. 1 → status with 'id' = 1
  - Integrated status monitors have the value of the highest priority status.
  - Integrated unconfigured status monitors have value 255.
