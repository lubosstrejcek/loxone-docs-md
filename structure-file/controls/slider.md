# Slider

Models a virtual slider input that produces a numeric value within a configured range.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| format | Details | the format of the value |
| min | Details | the minimum value |
| max | Details | the maximum value |
| step | Details | the step to the next value of the slider when pressing “-” or “+” |
| value | States | the current value of the slider |
| error | States | indicates an invalid value of the slider |
| {number} | Commands | value for the slider |

## Covered Config Items

- Virtual Input (Slider)

## Details

- `format`
  - the format of the value
- `min`
  - the minimum value
- `max`
  - the maximum value
- `step`
  - the step to the next value of the slider when pressing "-" or "+"

## States

- `value`
  - the current value of the slider
- `error`
  - indicates an invalid value of the slider

## Commands

- `{number}`
  - value for the slider
  - between min and max
