# Dimmer

Models a Loxone Dimmer control — light dimming with a position, min/max range, and step size.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| position | States | The current position for the dimmer |
| min | States | The current min value |
| max | States | The current max value |
| step | States | The current step value |
| on | Commands | Sets the Dimmer to the last known position |
| off | Commands | Disables the dimmer, sets position to 0 |
| {pos} | Commands | The position of the Dimmer |

## Covered Config Items

- Dimmer

## States

- position
  - The current position for the dimmer
- min
  - The current min value
- max
  - The current max value
- step
  - The current step value

## Commands

- `on`
  - Sets the Dimmer to the last known position
- `off`
  - Disables the dimmer, sets position to 0
- `{pos}`
  - The position of the Dimmer
  - If position is over max, max will be set and if position is over min, min will be set
