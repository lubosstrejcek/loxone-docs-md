# Sauna

Models a sauna controller, optionally with an evaporator, exposing temperature/humidity targets, timers, and mode switching.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| hasVaporizer | Details | determines whether or not it is a full featured sauna with vaporizer |
| hasDoorSensor | Details | whether or not the value of the door sensor can be visualized (might not be |
| active | States | whether or not the sauna is active (!= power!) |
| power | States | is it currently heating up |
| tempActual | States | the actual temperature inside the sauna |
| tempBench | States | the actual temperature provided by the bench sensor |
| tempTarget | States | the current target temperature |
| fan | States | is the fan on |
| drying | States | indicates that the “drying phase” is on |
| doorClosed | States | active if door is closed, only to be used if hasDoorSensor is true |
| presence | States | forwards the state of the presence input of the block |
| error | States | digital indicator for a sauna error |
| saunaError | States | indicates what error has occurred and why the sauna has shut down. |
| timer | States | seconds left of the sauna timer |
| timerTotal | States | total number of seconds of the sauna timer |
| lessWater (evaporator only) | States | becomes active if the evaporator runs out of “water” |
| humidityActual (evaporator only) | States | actual humidity inside the sauna |
| humidityTarget (evaporator only) | States | target humidity inside the sauna |
| mode (evaporator only) | States | when an evaporator is present, different sauna modes can be used, these are |
| on | Commands | turns the sauna on |
| off | Commands | turns the sauna off right away (no airing/drying phase) |
| fanoff | Commands | turns the fan off |
| fanon | Commands | turns the fan on, only works if sauna is active |
| temp/{target} | Commands | set the target temperature (for manual mode) |
| humidity/{target} | Commands | set the target humidity (hasVaporizer only) |
| mode/{modeNr} | Commands | see mode state description for details |
| pulse | Commands | changes between the sauna activity-states |
| starttimer | Commands | starts the sand timer, will count down from timerTotal |
| ontemp/{target} | Commands | turns the sauna on and sets target temperature |

## Covered Config Items

- Sauna controller
- Sauna controller with evaporator

## Details

- `hasVaporizer`
  - determines whether or not it is a full featured sauna with vaporizer
- `hasDoorSensor`
  - whether or not the value of the door sensor can be visualized (might not be attached)

## States

- `active`
  - whether or not the sauna is active (!= power!)
- `power`
  - is it currently heating up
- `tempActual`
  - the actual temperature inside the sauna
- `tempBench`
  - the actual temperature provided by the bench sensor
- `tempTarget`
  - the current target temperature
- `fan`
  - is the fan on
  - indicates the airing phase (if drying is on too)
  - the airing phase will stop after the airing-time configured on the block is reached.
- `drying`
  - indicates that the "drying phase" is on
  - if the fan is on too, it's called the "airing phase"
  - the drying will stop once the targetTemp is reached
- `doorClosed`
  - active if door is closed, only to be used if hasDoorSensor is true
- `presence`
  - forwards the state of the presence input of the block
- `error`
  - digital indicator for a sauna error
- `saunaError`
  - indicates what error has occurred and why the sauna has shut down.
  - 0 = no error
  - 1 = too hot
- `timer`
  - seconds left of the sauna timer
- `timerTotal`
  - total number of seconds of the sauna timer
- `lessWater` (evaporator only)
  - becomes active if the evaporator runs out of "water"
- `humidityActual` (evaporator only)
  - actual humidity inside the sauna
- `humidityTarget` (evaporator only)
  - target humidity inside the sauna
- `mode` (evaporator only)
  - when an evaporator is present, different sauna modes can be used, these are identified by a modeNr
  - 0 = Off
  - 1 = Finnish manual operation
  - 2 = Humidity manual operation
  - 3 = Finnish automatic operation (80°C)
  - 4 = Herbal automatic sauna (45°C, 50%)
  - 5 = Soft steam bath automatic (50°C, 50%)
  - 6 = Warm air bath automatic (45°C, 45%)

## Commands

- `on`
  - turns the sauna on
- `off`
  - turns the sauna off right away (no airing/drying phase)
- `fanoff`
  - turns the fan off
- `fanon`
  - turns the fan on, only works if sauna is active
- `temp/{target}`
  - set the target temperature (for manual mode)
- `humidity/{target}`
  - set the target humidity (hasVaporizer only)
- `mode/{modeNr}`
  - see mode state description for details
- `pulse`
  - changes between the sauna activity-states
    - off -> on
    - on -> drying
    - drying -> airing
    - airing -> off
- `starttimer`
  - starts the sand timer, will count down from timerTotal
- `ontemp/{target}`
  - turns the sauna on and sets target temperature
