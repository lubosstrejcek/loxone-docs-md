# Switch

Models a simple virtual switch or push button with an on/off state.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| active | States | the current state of the switch |
| lockedOn | States | active when switch cant be deactivated because of a constant on by logic |
| on | Commands | activates the switch |
| off | Commands | deactivates the switch |

## Covered Config Items

- Virtual Input (Switch)
- Push button

## States

- `active`
  - the current state of the switch
- `lockedOn`
  - active when switch cant be deactivated because of a constant on by logic

## Commands

- `on`
  - activates the switch
- `off`
  - deactivates the switch
