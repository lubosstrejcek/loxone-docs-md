# ClimateController

Models a Loxone AC Climate Controller block — the outdoor/central unit that coordinates heating/cooling demand across a group of Intelligent Room Controllers (IRCv2), reporting per-control demand and providing service-mode and boundary-temperature commands.

available since Miniserver 10.0

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| capabilities | Details | Defined, what outputs are used |
| connectedParameters | Details | Bitmask which parameters are controlled by logic and may not be adapted by |
| connectedInputs | Details | Bit 0: Outdoor Temperature |
| controls | States | List of controls (IRCv2) added to the ClimateController |
| currentMode | States | The current active mode |
| autoMode | States | -1 = Off |
| currentAutomatic | States | The current active automatic mode |
| temperatureBoundaryInfo | States | Information about the temperature boundaries |
| heatingTempBoundary | States | Temperature boundary for heating |
| coolingTempBoundary | States | Temperature boundary for cooling |
| actualOutdoorTemp | States | The outdoor temperature |
| averageOutdoorTemp | States | the calcualted average-temperature |
| overwriteReason | States | How the control is overwritten |
| infoText | States | The name of the control connected to the currently active overwrite input |
| serviceMode | States | What service mode setting is currently active |
| nextMaintenance | States | Unix timestamp when the next maintenance must occur |
| ventilation | States | State of Ventilation-Output |
| excessEnergy | States | Bitmask State of EH / EC-Input: |
| standbyReason | States | Reason why control is not heating or cooling |
| resetMaintenance | Commands | Resets the maintenance counter |
| setServiceMode/{active} | Commands | Activates or deactivates the service mode |
| ventilation/{active} | Commands | Activates the ventilator |
| autoMode/{mode} | Commands | Activated the automatic mode |
| setHeatingBoundary/{temp} | Commands | *(no description in source)* |
| setCoolingBoundary/{temp} | Commands | States |

## Covered Config Items

- ClimateController

## Details

- capabilities
  - Defined, what outputs are used
  - Possible values:
    - 0 = None
    - 1 = Only heating
    - 2 = Only cooling
    - 3 = Heating and cooling
- connectedParameters
  - Bitmask which parameters are controlled by logic and may not be adapted by commands
  - Bit 0: Mode (autoMode/)
  - Bit 13: Heating Boundary (setHeatingBoundary/)
  - Bit 14: Cooling Boundary (setCoolingBoundary/)
- connectedInputs
  - Bit 0: Outdoor Temperature
  - Bit 1: Boost
  - Bit 2: Off
  - Bit 3: Additional Heating
  - Bit 4: Fan
  - Bit 5: Confirm filter change
  - Bit 6: Excess Cool
  - Bit 7: Excess Heat
  - Bit 8: Manual Heating

## Commands

- `resetMaintenance`
  - Resets the maintenance counter
- `setServiceMode/{active}`
  - Activates or deactivates the service mode
  - active:
    - Please check “serviceMode”
- `ventilation/{active}`
  - Activates the ventilator
- `autoMode/{mode}`
  - Activated the automatic mode
  - mode
    - -1 = Off
    - 0 = Heating and cooling
    - 1 = heating
    - 2 = cooling
- `setHeatingBoundary/{temp}`
- `setCoolingBoundary/{temp}`

## States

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
- currentMode
  - The current active mode
  - Possible values:
    - 0 = No requirement
    - 1 = Heating
    - 2 = Cooling
    - 3 = Heating boost
    - 4 = Cooling boost
    - 5 = Service mode
    - 6 = External Heater
- autoMode
  - -1 = Off
  - 0 = Heating and cooling
  - 1 = Heating
  - 2 = Cooling
- currentAutomatic
  - The current active automatic mode
  - Possible values:
    - 0 = Automatic like conditions
    - 1 = Automatik like average temperature
- temperatureBoundaryInfo
  - Information about the temperature boundaries
  - Possible values
    - 0 = Not enough data
    - 1 = Ok
    - 2 = No data at all
- heatingTempBoundary
  - Temperature boundary for heating
- coolingTempBoundary
  - Temperature boundary for cooling
- actualOutdoorTemp
  - The outdoor temperature
  - -1000 = No temperature available
- averageOutdoorTemp
  - the calcualted average-temperature
  - -1000 = no 48h average available yet
- overwriteReason
  - How the control is overwritten
  - Possible values:
    - 0 = Automatic
    - 1 = Boost
    - 2 = External Heater
    - 3 = Stop
    - 4 = Custom Info
- infoText
  - The name of the control connected to the currently active overwrite input
  - Possible values:
    - “...” = The name of the connected control
- serviceMode
  - What service mode setting is currently active
  - Possible values:
    - 0 = Off
    - 1 = Standby (Heating & Cooling OFF)
    - 2 = Heating On
    - 3 = Cooling On
    - 4 = Fan On
- nextMaintenance
  - Unix timestamp when the next maintenance must occur
- ventilation
  - State of Ventilation-Output
- excessEnergy
  - Bitmask State of EH / EC-Input:
  - Bit 0: EH is Active
  - Bit 1: EC is Active
- standbyReason
  - Reason why control is not heating or cooling
  - 0: not in standby
  - 1: no request from RoomControllers
  - 2: demand below threshold
  - 3: mode prevented by outdoor temperature
