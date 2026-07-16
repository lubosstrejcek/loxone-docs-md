# EnergyManager

Models a Loxone Energy Manager — prioritized load-shedding control that turns configured loads on/off/triggered based on available power.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| loads | Details | Json Array containing an object for each used load |
| currentPower | States | value of Input AIp |
| currentBat | States | value of Input AIb |
| loads | States | Json TextEvent |
| trigger/{id} | Commands | Start an output for minimum time or start activation |
| turnOn/{id} | Commands | Permanent On for load |
| turnOff/{id} | Commands | Turn load off |

## Covered Config Items

- Energy Manager

## Details

- loads
  - Json Array containing an object for each used load
  - `{"id": 0, "name": "Name of load", "minOnTime":10}`
  - minOnTime - in seconds (when zero no trigger available)

## States

- currentPower
  - value of Input AIp
- currentBat
  - value of Input AIb
- loads
  - Json TextEvent
  - Array containing an object for each used load
  - `{"id":0,"isActive":false,"isPreparing":false,"activeUntil":0,"isWaitingforActivation":false,"isPermanentOn":false}`
    - id - identifier/priority of the load (starting at 0)
    - isActive - Output for the load is currently active
    - isPreparing - Output is active due to preparing/activation time
    - activeUntil - Seconds Since 2009 until when the output is active (0 when active without end)
    - isWaitingforActivation - Needs manual activation so that it can activate
    - isPermanentOn - True when load is permanentely activated by input or via app

## Commands

- `trigger/{id}`
  - Start an output for minimum time or start activation
- `turnOn/{id}`
  - Permanent On for load
- `turnOff/{id}`
  - Turn load off
  - Overrides input until next change on input
