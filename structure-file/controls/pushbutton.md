# Pushbutton

Models a momentary pushbutton-style virtual input, push button block, or scene trigger — a single active state and pulse/on/off commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| type | Details | 511 - scene |
| active | States | the current state of the pushbutton |
| pulse | Commands | if the button was only tapped for a very short time, use pulse instead of on |
| on | Commands | when the button is hit but not released immediately |
| off | Commands | to deactivate the button after an on-command |

## Covered Config Items

- Virtual Input (Pushbutton)
- Push Button
- Scene

## Details

- `type`
  - 511 - scene
  - 71 - virtual input visualized as push button
  - Missing = Push button block

## States

- `active`
  - the current state of the pushbutton

## Commands

- `pulse`
  - if the button was only tapped for a very short time, use pulse instead of on and off
- `on`
  - when the button is hit but not released immediately
- `off`
  - to deactivate the button after an on-command
