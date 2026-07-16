# Intelligent Room Controller v2

Models Loxone's second-generation Intelligent Room Controller - climate/room control with heating and cooling modes, comfort and eco temperature settings, override timers, HVAC capability reporting, and a Daytimer sub-control.

available since Miniserver 10.0

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| format | Details | defines Temperature-Format (°C or °F) |
| timerModes | Details | Defined the available timers |
| connectedInputs | Details | Bitmap; defines which temperature-settings are locked |
| possibleCapabilities | Details | Bitmask of possible capabilities of the room controller |
| SingleComfortTemperature | Details | Since Miniserver 15.1 |
| sources | Details | Array containing an object for each source |
| linkedAcControls | Details | Array of UUIDs of the AC Controls linked to this IRC |
| linkedFancoils | Details | useFancoil [bool] - if it is linked to IRC |
| activeMode | Details | The active mode |
| operatingMode | Details | Available modes |
| overrideEntries | Details | Shows an array of the current active override or an empty array if no active |
| prepareState | Details | Possible Values |
| overrideReason | Details | PossibleValues |
| tempActual | Details | The current Temperature |
| tempTarget | Details | The current target Temperature |
| comfortTemperature | Details | Comfort temperature for heating |
| comfortTemperatureCool | Details | Comfort temperature for cooling |
| comfortTolerance | Details | Since 15.1 |
| absentMinOffset | Details | Literally the minimal temperature offset of the economy mode |
| absentMaxOffset | Details | Literally the maximal temperature offset of the economy mode |
| frostProtectTemperature | Details | Literally the minimal temperature of the Building protection |
| heatProtectTemperature | Details | Literally the maximal temperature of the Building protection |
| comfortTemperatureOffset | Details | The offset of the comfort temperature, if adopted. this is temporary and will |
| openWindow | Details | state of open Window |
| excessEnergyTempOffset | Details | available since miniserver 11.02 |
| temperatureBoundaryInfo | Details | Information about the temperature boundaries |
| actualOutdoorTemp | Details | The outdoor temperature |
| averageOutdoorTemp | Details | the calcualted average-temperature |
| currentMode | Details | shows the currently active Mode |
| capabilities | Details | State because Climate/HVAC Control may not provide cooling or heating due |
| shadingCoolTemp | Details | Temperature when shading is started in mode cooling |
| shadingHeatTemp | Details | Temperature when shading is started in mode heating |
| shadingOut | Details | Status of shading output |
| co2 | Details | Since 15.1 |
| humidityActual | Details | Since 15.1 |
| fan | Details | Fanspeed mode to Ac Unit (since 16.2.x.x) |
| ventMode | Details | *(no description in source)* |
| Airflow mode to Ac Unit (since 16.2.x.x) | Details | *(no description in source)* |
| co2Target | Details | *(no description in source)* |
| CO2 Target from Fan-based blocks [ppm] (since 16.3.x.x) | Details | Commands |
| override/{modeId}/[{until}]/[{temp}] | Commands | Starts a override timer |
| stopOverride | Commands | Stops a currently running override timer |
| setComfortTemperature/{temp} | Commands | The comfort temperature for heating |
| setComfortTemperatureCool/{temp} | Commands | The comfort temperature for cooling |
| setshadingtemperaturecool/{temp} | Commands | Temperature when shading is started in mode cooling |
| setshadingtemperatureheat/{temp} | Commands | Temperature when shading is started in mode heating |
| setComfortTolerance/{tolerance} | Commands | Since 15.1 |
| setAbsentMinTemperature/{offset} | Commands | offset |
| setAbsentMaxTemperature/{offset} | Commands | offset |
| setManualTemperature/{temp} | Commands | The Manual Target-Temperature |
| setOperatingMode/{opMode} | Commands | opMode |
| setComfortModeTemp/{temp} | Commands | Temporary change the comfort mode temperature. This adoption wil be |
| set/ | Commands | Set calendar-Entries |
| modeslist/ | Commands | Set new Modeslist for Daytimer |
| setCoolingBoundary/ | Commands | sets the upper temperature-boundary for “only cooling allowed” |
| setHeatingBoundary/ | Commands | sets the lower Temperature-boundary for “only heating allowed |
| activatePresenceSchedule | Commands | Available since 12.0 |
| setFan/{mode} | Commands | Sends the fan speed to be set on the connected Ac Unit Controller |
| setAirDir/{mode} | Commands | Sends the airflow to be set on the connected Ac Unit Controller |
| increasetemperature/{amount} | Commands | Increases target temperature by the set amount (when no amount is given |
| decreasetemperature/{amount} | Commands | Decreases target temperature by the set amount (when no amount is given |
| A daytimer to define when which temperature is to be used | Commands | *(no description in source)* |

## Covered Config Items

- Intelligent room controller V2

## Details

- `format`
  - defines Temperature-Format (°C or °F)
- `timerModes`
  - Defined the available timers
  - A manual mode is also available (id = 3), but not available in this structure
  - Structure description
    - `name` = Name of the mode
    - `id` = ID of the mode, defined by the Miniserver (is used in `states.activeMode`)
- `connectedInputs`
  - Bitmap; defines which temperature-settings are locked
  - Available Bits
    - Bit 1: Comfort-Temperature Heating
    - Bit 2: Comfort-Temperature Cooling
    - Bit 3: Comfort Temperature Heat+Cooling
    - Bit 4: Allowed Comfort-Tolerance
    - Bit 5: Lower absent Temperature
    - Bit 6: Upper absent Temperature
    - Bit 7: Allowe deviation absent
    - Bit 8: Shading temperature heating
    - Bit 9: Shading temperature cooling
    - Bit 10: FFrostprotect Temperature
    - Bit 11: HeatProtect Temperature
    - Bit 12: Mode input
    - Bit 13: CO2-Level
    - Bit 14: Indoor Humidity
- `possibleCapabilities`
  - Bitmask of possible capabilities of the room controller
    - 1 Bit = Active Heat possible
    - 2 Bit = Active Cooling possible
    - 3 Bit = Shading possible
    - 4 Bit = ventilation available
    - 5 Bit = reserved
    - 6 Bit = Passive Cooling (set with shading capability)
  - Depending on the status of the HVAC/ClimateControllers the capabilities may be different during runtime (see state `capabilities`)
- `SingleComfortTemperature`
  - Since Miniserver 15.1
  - If true, the miniserver uses a fixed comfort temperature instead of separate heating/cooling temperature
- `sources`
  - Array containing an object for each source
  - Each object having a `name` and `uuid` attribute
- `linkedAcControls`
  - Array of UUIDs of the AC Controls linked to this IRC
  - Since Miniserver 15.1
- `linkedFancoils`
  - `useFancoil` [bool] - if it is linked to IRC
  - `fanspeedSteps` [int] - max number of Fan speed steps
  - Since 16.3.x.x

## States

- `activeMode`
  - The active mode
  - Available modes:
    - 0 = Economy
    - 1 = Comfort temperature
    - 2 = Building protection
    - 3 = Manual
    - 4 = Off
    - @TODO-combined mode can also be set here
- `operatingMode`
  - Available modes
    - 0 = Automatic, heating and cooling allowed
    - 1 = Automatic, only heating allowed
    - 2 = Automatic, only cooling allowed
    - 3 = Manual, heating and cooling allowed
    - 4 = Manual, only heating allowed
    - 5 = Manual, only cooling allowed
    - -1 = Off
- `overrideEntries`
  - Shows an array of the current active override or an empty array if no active override exists
  - Structure
    - `start` = Seconds since 2009
    - `end` = 0 if currently active or seconds since 2009
    - `reason`
      - 0 = None
      - 1 = Someone is present -> Comfort mode is active
      - 2 = Window open -> Eco+ mode is active
      - 3 = Comfort override
      - 4 = Eco override
      - 5 = Eco+ override
      - 6 = Prepare State Heat Up
      - 7 = Prepare State Cool Down
      - 8 = Overriden by source (source needs demand)
      - 9 = Cooling Forbidden
      - 10 = Heating Forbidden
      - 11 = Manual
      - 12 = No Cooling Available
      - 13 = No Heating Available
      - 14 = Low request
      - 15 = Pause timer
      - 16 = Different mode
      - 17 = Load shedding
      - 18 = Locked
      - 19 = Device offline
      - 20 = Different mode than central
    - `level`
      - -1 = none (for timers)
      - 0 = central block (Climate Controller, AC Central, ...)
      - 1 = executing block (AC Unit, Fancoil Unit, ...)
    - `severity`
      - -1 = none
      - 0 = info
      - 3 = error
    - `source`
      - the name of the source, e.g: The name of the connected input of the block or null it not available
    - `isTimer`
      - Indicates, that the timer has been started via the app
      - true | false
- `prepareState`
  - Possible Values
    - -1 = Cooling down
    - 0 = No Action
    - 1 = Heating up
- `overrideReason`
  - Possible Values
    - Please refer to `overrideEntries.reason`
- `tempActual`
  - The current Temperature
- `tempTarget`
  - The current target Temperature
- `comfortTemperature`
  - Comfort temperature for heating
  - When using single comfort temperature: comfort temperature for heating and cooling (since 15.1)
- `comfortTemperatureCool`
  - Comfort temperature for cooling
  - Available since Miniserver version 12.1
- `comfortTolerance`
  - Since 15.1
  - The allowed comfort tolerance (±)
- `absentMinOffset`
  - Literally the minimal temperature offset of the economy mode
  - When using single comfort temperature: Allowed deviation in Eco-Mode (±) (since 15.1)
- `absentMaxOffset`
  - Literally the maximal temperature offset of the economy mode
- `frostProtectTemperature`
  - Literally the minimal temperature of the Building protection
- `heatProtectTemperature`
  - Literally the maximal temperature of the Building protection
- `comfortTemperatureOffset`
  - The offset of the comfort temperature, if adopted. this is temporary and will reset itself once the next scheduled comfort window ends.
- `openWindow`
  - state of open Window
- `excessEnergyTempOffset`
  - available since miniserver 11.02
  - shows relative offset to planned target temperature forced by heating or cooling source (KlimaController, ...)
- `temperatureBoundaryInfo`
  - Information about the temperature boundaries
  - Possible values
    - 0 = Not enough data
    - 1 = Ok
    - 2 = No data at all
- `actualOutdoorTemp`
  - The outdoor temperature
  - -1000 = No temperature available
- `averageOutdoorTemp`
  - the calcualted average-temperature
  - -1000 = no 48h average available yet
- `currentMode`
  - shows the currently active Mode
  - values identical to `operatingMode`
  - as a difference to the state `operatingMode`, this state gives information about the actual mode in heating+cooling modes
- `capabilities`
  - State because Climate/HVAC Control may not provide cooling or heating due to current outdoor temperature
  - Bitmask of current capabilities of the room controller
    - 1 Bit = Active Heat possible
    - 2 Bit = Active Cooling possible
    - 3 Bit = Shading possible
    - 4 Bit = ventilation available
- `shadingCoolTemp`
  - Temperature when shading is started in mode cooling
- `shadingHeatTemp`
  - Temperature when shading is started in mode heating
- `shadingOut`
  - Status of shading output
- `co2`
  - Since 15.1
  - Current co2 level
- `humidityActual`
  - Since 15.1
  - Current indoor humidity
- `fan`
  - Fanspeed mode to Ac Unit (since 16.2.x.x)
- `ventMode`
  - Airflow mode to Ac Unit (since 16.2.x.x)
- `co2Target`
  - CO2 Target from Fan-based blocks [ppm] (since 16.3.x.x)

## Commands

- `override/{modeId}/[{until}]/[{temp}]`
  - Starts a override timer
  - `modeId`
    - The requested modeId of the timer
  - `[until]`
    - Seconds since 2009 when the timer should end
  - `[temp]`
    - Only needed if we specifically want to set the temperature (manual mode)
- `stopOverride`
  - Stops a currently running override timer
- `setComfortTemperature/{temp}`
  - `temp`
    - The comfort temperature for heating
  - When using a single comfort temperature, this webservice sets the the absolute comfort temperature (since 15.1)
- `setComfortTemperatureCool/{temp}`
  - `temp`
    - The comfort temperature for cooling
  - Available since Miniserver version 12.1
- `setshadingtemperaturecool/{temp}`
  - Temperature when shading is started in mode cooling
  - Available since Miniserver version 12.1
- `setshadingtemperatureheat/{temp}`
  - Temperature when shading is started in mode heating
  - Available since Miniserver version 12.1
- `setComfortTolerance/{tolerance}`
  - Since 15.1
  - `tolerance`
    - The allowed deviation between current temperature and comfort temperature before switching mode
      - Min = 0.5, max = 3.0
- `setAbsentMinTemperature/{offset}`
  - `offset`
    - The minimum temperature in Eco-Mode
  - When using single comfort temperature: Set Allowed deviation in Eco-Mode (±) (since 15.1)
- `setAbsentMaxTemperature/{offset}`
  - `offset`
    - The maximum temperature in Eco-Mode
- `setManualTemperature/{temp}`
  - `temp`
    - The Manual Target-Temperature
- `setOperatingMode/{opMode}`
  - `opMode`
    - Please check `states.operatingMode`
- `setComfortModeTemp/{temp}`
  - Temporary change the comfort mode temperature. This adoption wil be reset once the next scheduled comfort-mode ends.
  - `temp`
    - Temperature described as an numerical value
  - How to calculate the temp:
    - `states.comfortTemperatur + states.comfortTemperatureOffset + step(0.5)`
    - `states.comfortTemperatur + states.comfortTemperatureOffset - step(0.5)`
- `set/`
  - Set calendar-Entries
- `modeslist/`
  - Set new Modeslist for Daytimer
- `setCoolingBoundary/`
  - sets the upper temperature-boundary for "only cooling allowed"
- `setHeatingBoundary/`
  - sets the lower Temperature-boundary for "only heating allowed"
- `activatePresenceSchedule`
  - Available since 12.0
- `setFan/{mode}`
  - Sends the fan speed to be set on the connected Ac Unit Controller
    - Available since 16.2.x.x
- `setAirDir/{mode}`
  - Sends the airflow to be set on the connected Ac Unit Controller
    - Available since 16.2.x.x
- `increasetemperature/{amount}`
  - Increases target temperature by the set amount (when no amount is given default: 0.5 is used)
- `decreasetemperature/{amount}`
  - Decreases target temperature by the set amount (when no amount is given default: 0.5 is used)

## Sub-Controls

- A daytimer to define when which temperature is to be used
