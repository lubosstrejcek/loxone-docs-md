# UpDownLeftRight analog

Control type for a virtual analog input driven by up/down or left/right buttons, moving a value between min and max in configurable steps.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| format | Details | the format of the value |
| min | Details | the minimum value |
| max | Details | the maximum value |
| step | Details | the step to the next value of the virtual input when pressing |
| value | States | the current value of the virtual input |
| error | States | indicates an invalid value of the virtual input |
| {value} | Commands | value for the virtual input |

## Covered Config Items

- Virtual Input (Left-Right buttons)
- Virtual Input (Up-Down buttons)

## Details

- format
  - the format of the value
- min
  - the minimum value
- max
  - the maximum value
- step
  - the step to the next value of the virtual input when pressing up/down/left/right

## States

- value
  - the current value of the virtual input
- error
  - indicates an invalid value of the virtual input

## Commands

- `{value}`
  - value for the virtual input
  - between min and max
