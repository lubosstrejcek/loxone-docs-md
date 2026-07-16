# ClimateControllerUS

Models a Loxone HVAC Controller (US-style multi-stage heating/cooling system control) — capabilities, connected I/O, mode/ventilation/emergency-heat commands, and live status.

available since Miniserver 12.1

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| capabilities | Details | Defined, what outputs are used |
| type | Details | 0 = Furnace (Fossil Fuel) |
| ctype | Details | Since 15.1 |
| connectedOutputs | Details | Bitmask |
| connectedInputs | Details | Bitmask |
| connectedParameters | Details | Bitmask |
| mode | States | 0 = Off |
| controls | States | List of controls (IRCv2) added to the ClimateController |
| currentStatus | States | The current active status/mode |
| fanTimerUntil | States | Seconds since 2009 until the fan timer is running |
| modeTimerUntil | States | Seconds since 2009 until the mode override is running |
| emergencyTimerUntil | States | Seconds since 2009 until the emergency heating is used |
| fan | States | Current status of fan output |
| emergencyOverride | States | State of emergency input or value set via app when nothing is connected to |
| humidity | States | Current humidity in % |
| actualOutdoorTemp | States | The outdoor temperature |
| minimumTempCooling | States | Minimum temperature to be able to cool |
| maximumTempHeating | States | Minimum temperature to be able to heat |
| protectionTemp | States | Optional, only available for HVAC USA (details:ctype:510) |
| threshold | States | Minimum demand in percent (0-100) to start heating or cooling |
| demandCool | States | Cooling demand of all room controllers in percent (0-100) |
| demandHeat | States | Heating demand of all room controllers in percent (0-100) |
| ExcessEnergy | States | Since V15.1 |
| stage | States | Currently active heating/cooling stage |
| serviceMode | States | What service mode setting is currently active |
| outdoorTempInfo | States | Information about the used outdoor temperature |
| outdoorTempMode | States | Since V15.1 |
| ventilation/{active} | Commands | Only when not defined via logic (connectedInputs) |
| startVentilationTimer/{secondsSince2009Until} | Commands | Stop with 0 |
| setMode/{mode} | Commands | Activated the automatic mode |
| startmodetimer/{mode}/{until}/{modeend} | Commands | When wanting to set a mode without a timer please use setMode command |
| useEmergency/{1/0} | Commands | Only when not defined via logic (connectedInputs) |
| startEmergencyTimer/{secondsSince2009Until} | Commands | Activate emergency input until the given time |
| setMinimumTempCooling/{temp} | Commands | *(no description in source)* |
| setMaximumTempHeating/{temp} | Commands | *(no description in source)* |
| setServiceMode/{active} | Commands | *(no description in source)* |
| Since 15.1 | Commands | *(no description in source)* |
| Activates or deactivates the service mode | Commands | *(no description in source)* |
| active | Commands | Please check “serviceMode” |

## Covered Config Items

- HVAC Controller

## Details

- capabilities
  - Defined, what outputs are used
  - Bitmask
    - 1 Bit = Heating
    - 2 Bit = Cooling
    - 3 Bit = Emergency Heat
    - 4 Bit = Fan (Since 15.1)
    - 5 Bit = Switch On-Threshold (Since 15.1)
    - 6 Bit = Servicemode (Since 15.1)
- type
  - 0 = Furnace (Fossil Fuel)
  - 1 = Heatpump (Fossil Fuel)
  - 2 = Heatpump (Electric)
- ctype
  - Since 15.1
  - Which control type is used for this visualization
  - Climate Controller, HVAC Controller, ...
  - Used to provide proper filter-functionality in automatic designer
- connectedOutputs
  - Bitmask
  - 1 Bit = Heat Stage 1
  - 2 Bit = Heat Stage 2
  - 3 Bit = Compressor
  - 4 Bit = Cool Stage 2
  - 5 Bit = Heat Emergency
  - 6 Bit = Reversing Valve
  - 7 Bit = Fan
  - 8 Bit = Humidifer
- connectedInputs
  - Bitmask
  - 1 Bit = Mode
  - 2 Bit = Outside temperature
  - 3 Bit = Boost
  - 4 Bit = Stop
  - 5 Bit = Emergency
  - 6 Bit = Actual Humidity
- connectedParameters
  - Bitmask
  - 1 Bit = Minimum off time
  - 2 Bit = On Threshold
  - 3 Bit = Fan overrun time
  - 4 Bit = Time for second stage
  - 5 Bit = Delta temp for second stage
  - 6 Bit = Minimum temperature for cooling
  - 7 Bit = Maximum temperature for heating
  - 8 Bit = Humidity Target

## Commands

- `ventilation/{active}`
  - Only when not defined via logic (connectedInputs)
  - 0 / false = automatic ventilation based on demand
  - 1 / true = activates the ventilator and opens all the vents in the rooms
- `startVentilationTimer/{secondsSince2009Until}`
  - Stop with 0
  - -1 for always on
- `setMode/{mode}`
  - Activated the automatic mode
  - Only when not defined via logic (connectedInputs)
  - mode
    - 0 = Off
    - 1 = Heating and cooling
    - 2 = heating
    - 3 = cooling
- `startmodetimer/{mode}/{until}/{modeend}`
  - When wanting to set a mode without a timer please use setMode command
  - mode = mode that should be set during the time
  - until = seconds since 2009 until the timer should run
    - Setting this value to zero stops an existing timer
    - -1 activates the mode endlessly
  - modeend = mode that should be set after the timer elapses or timer is stopped
- `useEmergency/{1/0}`
  - Only when not defined via logic (connectedInputs)
  - If activated emergency heat is used for heating
- `startEmergencyTimer/{secondsSince2009Until}`
  - Activate emergency input until the given time
  - Stop with 0
  - -1 for always on
- `setMinimumTempCooling/{temp}`
- `setMaximumTempHeating/{temp}`
- `setServiceMode/{active}`
  - Since 15.1
  - Activates or deactivates the service mode
  - active: please check `serviceMode`

## States

- mode
  - 0 = Off
  - 1 = Heating and cooling
  - 2 = Heating
  - 3 = Cooling
- controls
  - List of controls (IRCv2) added to the ClimateController
  - Possible values:
    - uuid = The uuidAction of the represented IRCv2
    - demand = The demand of the represented IRCv2
      - -1 = Cooling
      - 0 = None
      - 1 = Heating
  - Example:
    ```json
    [
      {
        "uuid": "",
        "demand": -1 // or 0, or 1
      }
    ]
    ```
- currentStatus
  - The current active status/mode
  - Bitmask:
    - 1 Bit = Heating first stage active
    - 2 Bit = Heating second stage active
    - 3 Bit = Heating emergency active
    - 4 Bit = Cooling first stage active
    - 5 Bit = Cooling second stage active
    - 6 Bit = Switching mode to cool
    - 7 Bit = Switching mode to heat
    - 8 Bit = Switching delayed by reversing valve
    - 9 Bit = Switching delayed by fan overrun time
    - 10 Bit = Switching delayed by minimum off time
    - 11 Bit = Need heat but too hot outside
    - 12 Bit = Need cool but too cold outside
    - 13 Bit = Cooling demand but too less
    - 14 Bit = Heating demand but too less
- fanTimerUntil
  - Seconds since 2009 until the fan timer is running
  - -1 if the fan runs until manually put back to auto
  - 0 when the fan is on auto
- modeTimerUntil
  - Seconds since 2009 until the mode override is running
  - -1 if the mode override is active without an end specified.
  - 0 when no mode timer is active
- emergencyTimerUntil
  - Seconds since 2009 until the emergency heating is used
  - -1 for always until deactivated
  - 0 when the emergency heat is not used
- fan
  - Current status of fan output
- emergencyOverride
  - State of emergency input or value set via app when nothing is connected to input
- humidity
  - Current humidity in %
- actualOutdoorTemp
  - The outdoor temperature
  - -1000 = No temperature available
- minimumTempCooling
  - Minimum temperature to be able to cool
- maximumTempHeating
  - Minimum temperature to be able to heat
- protectionTemp
  - Optional, only available for HVAC USA (details:ctype:510)
  - If given, the value defines the lower bound for minimumTempCooling
- threshold
  - Minimum demand in percent (0-100) to start heating or cooling
- demandCool
  - Cooling demand of all room controllers in percent (0-100)
- demandHeat
  - Heating demand of all room controllers in percent (0-100)
- ExcessEnergy
  - Since V15.1
  - Bitmask State of EH / EC-Input:
  - Bit 1: EH is Active
  - Bit 2: EC is Active
- stage
  - Currently active heating/cooling stage
  - 0 - Off
  - 1 - First stage
  - 2 - Second stage
- serviceMode
  - What service mode setting is currently active
  - Possible values:
    - 0 = Off
    - 1 = Standby (Heating & Cooling OFF)
    - 2 = Heating On
    - 3 = Cooling On
    - 4 = Fan On
- outdoorTempInfo
  - Information about the used outdoor temperature
  - Possible values
    - 0 = Not enough data
    - 1 = Ok
    - 2 = No data at all
  - Since V15.1
- outdoorTempMode
  - Since V15.1
  - Info about which outdoor temperature is used
  - 0 = not used
  - 1 = average of past 48h
  - 2 = system variable Expected outdoor temperature 48h
  - 3 = current outdoor temperature
