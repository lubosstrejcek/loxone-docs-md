# TimedSwitch

Control type for a stairwell-light or comfort/multifunction switch that turns an output on for a configurable delay.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| isStairwayLs | Details | true = “Stairwell light switch” |
| deactivationDelayTotal | States | seconds, how long the output will be active if the timer is used. |
| deactivationDelay | States | countdown until the output is deactivated. |
| on | Commands | Permanently activates the TimedSwitch, deactivationDelay will change to -1 |
| off | Commands | Turns off the TimedSwitch, deactivationDelay will change to 0 |
| pulse | Commands | deactivationDelay = 0 |

## Covered Config Items

- Stairwell light switch
- Comfort/Multifunction switch

## Details

- `isStairwayLs`
  - true = "Stairwell light switch"
  - false = "Comfort/Multifunction switch"

## States

- `deactivationDelayTotal`
  - seconds, how long the output will be active if the timer is used.
- `deactivationDelay`
  - countdown until the output is deactivated.
    - 0 = the output is turned off
    - -1 = the output is permanently on
    - otherwise it will count down from deactivationDelayTotal

## Commands

- `on`
  - Permanently activates the TimedSwitch, deactivationDelay will change to -1
- `off`
  - Turns off the TimedSwitch, deactivationDelay will change to 0
- `pulse`
  - deactivationDelay = 0
    - Will start the countdown, from deactivationDelayTotal to 0
  - isStairwayLs = true
    - deactivationDelay = -1
      - No effect, will remain permanently on.
    - deactivationDelay > 0
      - Restarts the countdown
  - isStairwayLs = false
    - turns it off. (from countdown or permanent on state)
