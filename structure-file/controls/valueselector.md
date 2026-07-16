# ValueSelector

Control type for a push-button that increases (and optionally decreases) a numeric value between min and max in configurable steps.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| increaseOnly | Details | indicates if the button has only an “+”-input |
| format | Details | the format of the value |
| min | States | the minimum value |
| max | States | the maximum value |
| step | States | the step to the next value of the virtual input when pressing |
| value | States | the current value of the virtual input |
| {value} | Commands | value for the virtual input |

## Covered Config Items

- Push-button +/-
- Push-button +

## Details

- increaseOnly
  - indicates if the button has only an "+"-input
- format
  - the format of the value

## States

- min
  - the minimum value
- max
  - the maximum value
- step
  - the step to the next value of the virtual input when pressing up/down/left/right
- value
  - the current value of the virtual input

## Commands

- `{value}`
  - value for the virtual input
  - between min and max
