# Intelligent Room Controller

Models a Loxone Intelligent Room Controller — heating/cooling mode configuration, target and actual temperatures, service/override state, and commands to switch modes or run timers.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| restrictedToMode | Details | Visualize heating and cooling |
| heatPeriodStart, heatPeriodEnd | Details | Provided if this room controller is using a custom heating period. Returns the |
| coolPeriodStart, coolPeriodEnd | Details | the same as heatPeriodStart/heatPeriodEnd but for the cooling period. |
| temperatures | Details | id’s of the temperature modes to identify values from the states, e.g. |
| tempTarget | States | the current target temperature |
| tempActual | States | the current temperature |
| error | States | could be a big difference between target and actual temperature, the actual |
| mode | States | information about the mode of the IRoomController |
| serviceMode | States | the current service mode index |
| currHeatTempIx | States | the current heating temperature index of the temperatures |
| currCoolTempIx | States | the current cooling temperature index of the temperatures |
| override | States | the remaining time of the timer |
| openWindow | States | if the window is currently opened |
| overrideTotal | States | the total time with which the timer was started |
| manualMode | States | if the user overrides with manual intervention |
| temperatures | States | an array of temperatures, index is the same as the id of the existing |
| stop | States | While this state is on, all outputs of the room controller will remain off, |
| mode | Commands | in which mode the IRoomController should work (0-6) |
| service | Commands | to activate the service mode with an id from 0 - 4 |
| starttimer | Commands | starts the timer with a temperature id and remaining seconds |
| stoptimer | Commands | stops the timer |
| settemp | Commands | changes the value of an temperature with a temperature id and the new |
| 2 Intelligent room controller daytimer for heating and cooling | Commands | *(no description in source)* |

## Covered Config Items

- Intelligent room controller

## Info

Please note that the Miniserver will convert the temperatures to the unit specified on the Miniserver. This means that if Fahrenheit is set in Loxone Config, the temperatures are transmitted in Fahrenheit.

## Details

- restrictedToMode
  - 0
    - Visualize heating and cooling
  - 1
    - Visualize cooling only
  - 2
    - Visualize heating only
- heatPeriodStart, heatPeriodEnd
  - Provided if this room controller is using a custom heating period. Returns the month and day when the heating period of this IRoomController will start and end. Missing if the global heating period is used.
  - Modified in Config 8.3
- coolPeriodStart, coolPeriodEnd
  - the same as heatPeriodStart/heatPeriodEnd but for the cooling period.
- temperatures
  - id's of the temperature modes to identify values from the states, e.g.
  - temperature-ids
    - 0 = Economy
    - 1 = Comfort Heating
    - 2 = Comfort Cooling
    - 3 = Empty House
    - 4 = Heat Protection
    - 5 = Increased Heat
    - 6 = Party
    - 7 = Manual
  - isAbsolute
    - is the value depending of comfort heating/cooling or an absolute value

## States

- tempTarget
  - the current target temperature
- tempActual
  - the current temperature
- error
  - could be a big difference between target and actual temperature, the actual temperature is bigger than the heat protection temperature or the actual temperature is lower than the empty house temperature
- mode
  - information about the mode of the IRoomController
  - modes:
    - 0 = Automatic
      - cooling or heating depending on the heating/cooling period
      - only returned if neither a heating nor a cooling period is active
    - 1 = Automatic (currently heating)
    - 2 = Automatic (currently cooling)
    - 3 = Automatic heating
    - 4 = Automatic cooling
    - 5 = manual heating
    - 6 = manual cooling
- serviceMode
  - the current service mode index
  - serviceModes:
    - 0 = off
    - 1 = heating and cooling off
    - 2 = heating on cooling of
    - 3 = heating off cooling on
    - 4 = heating and cooling on
- currHeatTempIx
  - the current heating temperature index of the temperatures
- currCoolTempIx
  - the current cooling temperature index of the temperatures
- override
  - the remaining time of the timer
- openWindow
  - if the window is currently opened
- overrideTotal
  - the total time with which the timer was started
- manualMode
  - if the user overrides with manual intervention
  - modes:
    - 0 = off
    - 1 = comfort overriding
    - 2 = economy overriding
    - 3 = timer overriding (through app)
    - 4 = movement/presence
- temperatures
  - an array of temperatures, index is the same as the id of the existing temperatures in the details object
- stop
  - While this state is on, all outputs of the room controller will remain off, regardless of the temperatures. The rest of the room controller will respond as usual.
  - available since Miniserver 9.0

## Commands

- `mode`
  - in which mode the IRoomController should work (0-6)
    - Automatic (currently cooling or heating, nr 1 & 2) are not manually selectable, they are chosen depending on the heating/cooling period. Use 3 & 4 instead.
- `service`
  - to activate the service mode with an id from 0 - 4
- `starttimer`
  - starts the timer with a temperature id and remaining seconds
- `stoptimer`
  - stops the timer
- `settemp`
  - changes the value of an temperature with a temperature id and the new value

## Sub-Controls

- 2 Intelligent room controller daytimer for heating and cooling
