# SolarPumpController

Models a thermal solar controller that manages the solar pump for one or more heat buffers based on collector temperature.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| buffers | Details | List of used buffers |
| bufferTemp{n} | States | n: number from 0 to 4 |
| bufferState{n} | States | n: number from 0 to 4 |
| logicOverride | States | If the control is overwritten by logic |
| collectorTemp | States | Temperature of the collector |
| heatOverload | States | If heat overload is reached |

## Covered Config Items

- Thermal Solar Controller

## Details

- `buffers`
  - List of used buffers
  - eg.
    ```json
    [
      { "name": "Buffer 1" },
      { "name": "Buffer2" }
    ]
    ```

## States

- `bufferTemp{n}`
  - n: number from 0 to 4
  - Temperature of buffer n
- `bufferState{n}`
  - n: number from 0 to 4
  - State of buffer n
  - Possible Values
    - 0 = Waiting, Buffer is waiting to be heated
    - 1 = Heating, Buffer is heating
    - 2 = Cooling, Buffer is cooling
    - 3 = OK, Buffer is heated to its temperature
- `logicOverride`
  - If the control is overwritten by logic
- `collectorTemp`
  - Temperature of the collector
- `heatOverload`
  - If heat overload is reached
