# PoolController

Models a Loxone Pool Controller driving an Aquastar Air Valve — valve/cycle configuration, water/cover/temperature states, and the commands to run filter, backwash, and other pool cycles.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| valveType | Details | The types of the valve |
| currentOpMode | States | current operating mode |
| currentTempMode | States | current temperature mode |
| tempActual | States | The actual water temperature |
| tempModeCycleActive | States | If the temperature regulation cycle is active |
| tempTarget | States | The target temperature |
| waterLevel | States | The actual water level |
| custom1 | States | The value of AI1 |
| custom2 | States | The value of AI2 |
| heatingApproved | States | If heating is approved, only used if hasHeating is true |
| coolingApproved | States | If cooling is approved, only used if hasCooling is true |
| ecoActive | States | If the eco mode is active |
| swimmingMachine | States | This value can either be digital or analog, please refer to |
| coverPosition | States | Analog value of the cover position |
| coverOpening | States | If the cover is opening right now |
| coverClosing | States | If the cover is closing right now |
| currentCycle | States | Current active cycle |
| remainingTime | States | Remaining time of the active cycle in seconds |
| valvePosition | States | The current position of the valve |
| pump | States | If the pump is active |
| drainValve | States | If the drainvalve is opened. There might be a separate drainValve attached |
| delayTime | States | The time of the delay |
| filterTime | States | The time in seconds the mode “Filter” will be active |
| backwashTime | States | The time in seconds the mode “BackwashTime” will be active |
| rinseTime | States | The time in seconds the mode “Rinse” will be active |
| circulateTime | States | The time in seconds the mode “Circulate” will be active |
| drainTime | States | The time in seconds the mode “Drain” will be active |
| error | States | Error status of the PoolController (available since Miniserver 8.0) |
| cycleAbortable | States | State that shows if the current cycle can be aborted |
| coverClose | Commands | Closes the cover if one is connected |
| coverOpen | Commands | Opens the cover if one is connected |
| operatingMode/{opMode} | Commands | Activates the given operating mode |
| tempMode/{tempMode} | Commands | Activates the given temperature mode |
| eco/{state} | Commands | state |
| targetTemp/{temperatur} | Commands | Sets the given target temperature |
| swimmingMachine/{value} | Commands | value can be either analog (0.0 - 1.0) or digital. Please refer to |
| startCycle/{cycleID}/{seconds1}/{seconds2} | Commands | starts the given cycle with the given seconds |
| filter | Commands | Short for “startCycle/1” |
| backwash | Commands | short for “startCycle/2” |
| circulate | Commands | short for “startCycle/3” |
| drain | Commands | short for “startCycle/4” |
| valvePos/{position} | Commands | Sets the valve position |
| pump/{state} | Commands | Activates or deactivates the pump |
| drainValve/{state} | Commands | Opens or closes the drainvalve |
| reset | Commands | Pulse for reset |
| disable/{state} | Commands | Disables or enables childlock |
| delayTime/{time} | Commands | Sets the delaytime in seconds |
| filterTime/{time} | Commands | Sets the filtertime in seconds |
| backwashTime/{time} | Commands | Sets the backwashtime in seconds |
| rinseTime/{time} | Commands | Sets the rinseTime in seconds |
| circulateTime/{time} | Commands | Sets the circulateTime in seconds |
| drainTime/{time} | Commands | Sets the drainTime in seconds |
| approveHeating/{value} | Commands | Approves or disapproves heating |
| approveCooling/{value} | Commands | Approves or disapproves heating |
| skipDelay | Commands | This cancels the delay |
| ackError | Commands | Acknowledges the current error (available since Miniserver 8.0) |

## Covered Config Items

- Pool Controller

## Info

The PoolControl only works with an Aquastar Air Valve.

## Details

- `valveType`
  - The types of the valve
    - 0 = No Valve
    - 1 = Aquastar
- `hasEco`
  - If something is connected to the ECO input
- `hasTargetTemp`
  - Is input T connected
- `hasActualTemp`
  - Is input AI connected
- `hasWaterLevel`
  - Is input WI connected
- `waterLevelUnit`
  - The unit for the waterlevel
- `hasCoverPosition`
  - Is input CP connected
- `hasCover`
  - Is output Qco and Qcc connected
- `swimmingMachineType`
  - Is dependent on output AQsm
    - 0 = no swimming machine
    - 1 = digital value
    - 2 = analog value
- `hasCustom1`
  - Is input AI1 connected
- `hasCustom2`
  - Is input AI2 connected
- `customName1`
  - Name for value of input AI1
- `customName2`
  - Name for value of input AI2
- `customUnit1`
  - Unit for value of AI1
- `customUnit2`
  - Unit for value of AI2
- `filterBounds`
  - Min and max values for mode "Filter" in seconds
- `backwashBounds`
  - Min and Max values for mode "backwash" in seconds
- `rinseBounds`
  - Min and Max values for mode "rinse" in seconds
- `circularBounds`
  - Min and Max values for mode "circulate" in seconds
- `drainBounds`
  - Min and Max values for mode "drain" in seconds
- `hasHeating`
  - Is output Qh connected
- `hasCooling`
  - Is output Qc connected

## States

- `currentOpMode`
  - current operating mode
    - 0 = Out of order
      - while the reset input is active
    - 1 = Automatic
    - 2 = Servicemode
- `currentTempMode`
  - current temperature mode
    - 0 = off
    - 1 = Automatic
    - 2 = Automatic heating
    - 3 = Automatic cooling
    - 4 = manual heating
    - 5 = manual cooling
- `tempActual`
  - The actual water temperature
- `tempModeCycleActive`
  - If the temperature regulation cycle is active
- `tempTarget`
  - The target temperature
- `waterLevel`
  - The actual water level
- `custom1`
  - The value of AI1
- `custom2`
  - The value of AI2
- `heatingApproved`
  - If heating is approved, only used if hasHeating is true
- `coolingApproved`
  - If cooling is approved, only used if hasCooling is true
- `ecoActive`
  - If the eco mode is active
- `swimmingMachine`
  - This value can either be digital or analog, please refer to `swimmingMachineType` in the control details
- `coverPosition`
  - Analog value of the cover position
    - 0.0 = open
    - 1.0 = closed
- `coverOpening`
  - If the cover is opening right now
- `coverClosing`
  - If the cover is closing right now
- `currentCycle`
  - Current active cycle
    - 0 = No cycle is active
    - 1 = Filter
    - 2 = Flushing
    - 3 = Circulate
    - 4 = Drain
- `remainingTime`
  - Remaining time of the active cycle in seconds
- `valvePosition`
  - The current position of the valve
    - -1 = Valve moves
    - 0 = Filter
    - 1 = Backwash
    - 2 = Clearwash
    - 3 = Circulate
    - 4 = Closed
    - 5 = Drain
      - 2-way ball valve is activated
      - Valve moves to position drain
      - Activates pump for a given time
      - After given time valve will be deactivated, but the 2-way ball valve and the valve stays at the drain position
    - 6 = Relieve
      - This is used to relieve the valve in the winter
- `pump`
  - If the pump is active
- `drainValve`
  - If the drainvalve is opened. There might be a separate drainValve attached that needs to be opened besides setting the valvePosition to drain.
- `delayTime`
  - The time of the delay
    - This must be in the range of `delayBounds`
- `filterTime`
  - The time in seconds the mode "Filter" will be active
    - This must be in the range of `filterBounds`
- `backwashTime`
  - The time in seconds the mode "BackwashTime" will be active
    - This must be in the range of `backwashBounds`
- `rinseTime`
  - The time in seconds the mode "Rinse" will be active
    - This must be in the range of `rinseBounds`
- `circulateTime`
  - The time in seconds the mode "Circulate" will be active
    - This must be in the range of `circulateBounds`
- `drainTime`
  - The time in seconds the mode "Drain" will be active
- `error`
  - Error status of the PoolController (available since Miniserver 8.0)
    - 0 = No error is or was present
    - 1 = An error was present
    - 2 = An error is currently present
    - 3 = Device is offline
- `cycleAbortable`
  - State that shows if the current cycle can be aborted
  - available since 10.2

## Commands

- `coverClose`
  - Closes the cover if one is connected
- `coverOpen`
  - Opens the cover if one is connected
- `operatingMode/{opMode}`
  - Activates the given operating mode
    - 0 = Out of order
    - 1 = Automatic
    - 2 = Servicemode
- `tempMode/{tempMode}`
  - Activates the given temperature mode
    - 0 = off
    - 1 = Automatic
    - 2 = Automatic heating
    - 3 = Automatic cooling
    - 4 = manual heating
    - 5 = manual cooling
- `eco/{state}`
  - state
    - 0 = off
    - 1 = on
- `targetTemp/{temperatur}`
  - Sets the given target temperature
- `swimmingMachine/{value}`
  - value can be either analog (0.0 - 1.0) or digital. Please refer to `swimmingMachineType`
- `startCycle/{cycleID}/{seconds1}/{seconds2}`
  - starts the given cycle with the given seconds
    - `cycleID`
      - 1 = Filter
      - 2 = Flushing
      - 3 = Circulate
      - 4 = Drain
    - seconds1 = The duration the cycle will be active
      - If no seconds are given the values from the states (filterTime, circleTime,..) will be used
- `filter`
  - Short for `startCycle/1`
- `backwash`
  - short for `startCycle/2`
- `circulate`
  - short for `startCycle/3`
- `drain`
  - short for `startCycle/4`
- `valvePos/{position}`
  - Sets the valve position
    - position
      - 0 = Filter
      - 1 = Backwash
      - 2 = Clearwash
      - 3 = Circulate
      - 4 = Closed
      - 5 = Drain
    - Position 6 = Relieve-position cannot be set using a command
- `pump/{state}`
  - Activates or deactivates the pump
  - state
    - 0 = off
    - 1 = on
- `drainValve/{state}`
  - Opens or closes the drainvalve
  - state
    - 0 = open
    - 1 = close
- `reset`
  - Pulse for reset
  - reset/1 will activate "Out of order"
- `disable/{state}`
  - Disables or enables childlock
  - state
    - 0 = off
    - 1 = on
- `delayTime/{time}`
  - Sets the delaytime in seconds
  - NOTE: This value must be between `delayBounds`
- `filterTime/{time}`
  - Sets the filtertime in seconds
  - NOTE: This value must be between `filterBounds`
- `backwashTime/{time}`
  - Sets the backwashtime in seconds
  - NOTE: This value must be between `backwashBounds`
- `rinseTime/{time}`
  - Sets the rinseTime in seconds
  - NOTE: This value must be between `rinseBounds`
- `circulateTime/{time}`
  - Sets the circulateTime in seconds
  - NOTE: This value must be between `circulateBounds`
- `drainTime/{time}`
  - Sets the drainTime in seconds
  - NOTE: This value must be between `drainTime`
- `approveHeating/{value}`
  - Approves or disapproves heating
  - value
    - 1 = approve
    - 0 = disapprove
- `approveCooling/{value}`
  - Approves or disapproves heating
  - value
    - 1 = approve
    - 0 = disapprove
- `skipDelay`
  - This cancels the delay
- `ackError`
  - Acknowledges the current error (available since Miniserver 8.0)

## Subcontrol

- Daytimer
  - The poolcontroller uses a daytimer as subcontrol for defining the schedule
