# SteakThermo

Models a Touch & Grill meat thermometer device with per-sensor temperatures, alarms, a timer, and multi-room control assignment.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| deviceType | Details | 0: No device connected |
| isTouchProtectConnected | Details | 0: No logic connected to the input DisT |
| isBrightnessConnected | Details | 0: No logic connected to the parameter B |
| currentTemperatures | States | TextEvent can be interpreted as JSON |
| temperatureYellow | States | Temperature of the yellow sensor |
| temperatureGreen | States | Temperature of the green sensor |
| sensorInfo | States | TextEvent text can be interpreted as JSON |
| targetYellow | States | Target temperature of the yellow sensor |
| targetGreen | States | Target temperature of the green sensor |
| sensorAlarms | States | TextEvent can be interpreted as JSON |
| yellowAlarmActive | States | If the yellow sensor does have an active alarm |
| greenAlarmActive | States | If the green sensor does have an active alarm |
| activeAlarmText | States | TextEvent the text property is the text of the currently active Alarm |
| timerRemaining | States | Remaining time in seconds of the timer |
| timerInfo | States | TextEvent, can be interpreted as JSON |
| timerAlarm | States | TextEvent, can be interpreted as JSON |
| timerAlarmActive | States | If a timer alarm is active |
| deviceState | States | The current state of the device |
| displayAlwaysOnBat | States | If the display should stay on while the device is running on battery |
| displayAlwaysOnDc | States | If the display should stay on while the device is connected to power |
| availableControls | States | TextEvent, can be interpreted as JSON |
| activeControl | States | Index of the availableControls state |
| isActive | States | If this particular control is the active control |
| touchProtection | States | If the touch protection of the device is active |
| displayBrightness | States | Brightness of the display, available since 10.3 |
| powerMode | States | The powerMode of the device, available since 10.2.1.16 |
| batteryStateOfCharge | States | The battery state of charge in percentage, available since 10.2.1.16 |
| quitAlarm | Commands | Quits all ongoing alarms |
| setSensor/{sensorIndex}/{targetTemp}/{sensorName} | Commands | sensorIndex |
| setDisplayAlwaysOnBat/{on} | Commands | 0 = Disabled |
| setDisplayAlwaysOnDc/{on} | Commands | 0 = Disabled |
| setActive/{index} | Commands | Sets the given control as active |
| setThisActive | Commands | Sets this control as the active control |
| setTimerDuration/{duration} | Commands | Sets the timer duration |
| startTimer | Commands | Starts the timer with the defined duration |
| stopTimer | Commands | Stops the timer |
| setTouchProtection/{on} | Commands | Enables or disables the touch protection |
| setDisplayBrightness/{brightness} | Commands | Sets the brightness of the display, available since 10.3 |

## Covered Config Items

- Touch & Grill
  - Sensors are counted from left (yellow) to right (green)

## Details

- `deviceType`
  - 0: No device connected
  - 1: Touch & Grill Air with two sensors
- `isTouchProtectConnected`
  - 0: No logic connected to the input DisT
  - 1: Logic connected to the input DisT
- `isBrightnessConnected`
  - 0: No logic connected to the parameter B
  - 1: Logic connected to the parameter B

## States

- `currentTemperatures`
  - TextEvent can be interpreted as JSON
    ```json
    [82, 148]
    ```
  - Temperatures of the sensors, from left to right
- `temperatureYellow`
  - Temperature of the yellow sensor
- `temperatureGreen`
  - Temperature of the green sensor
- `sensorInfo`
  - TextEvent text can be interpreted as JSON
    ```json
    [
      { "name": "Brisket", "connected": true, "target": 85 },
      { "name": "Meat", "connected": true, "target": 100 }
    ]
    ```
  - `name` - Name of the sensor, can be set by the user
  - `connected` - If the sensor is connected
  - `target` - defined target temperature of the sensor
  - Index in the Array
    - 0 = Left (yellow)
    - 1 = Right (green)
- `targetYellow`
  - Target temperature of the yellow sensor
- `targetGreen`
  - Target temperature of the green sensor
- `sensorAlarms`
  - TextEvent can be interpreted as JSON
    ```json
    [
      { "text": "Target temperature reached", "time": {secondsSince2009}, "ringing": true },
      { "text": "Target temperature reached", "time": {secondsSince2009}, "ringing": false }
    ]
    ```
  - `text` - Description of the sensor alarm
  - `time` - When the alarm has been triggered in seconds since 2009
  - `ringing` - If the device is beeping or not
- `yellowAlarmActive`
  - If the yellow sensor does have an active alarm
- `greenAlarmActive`
  - If the green sensor does have an active alarm
- `activeAlarmText`
  - TextEvent the text property is the text of the currently active Alarm
  - Text is set if Qa is active and logic is connected Qa
  - If no alarm is active this value will be an empty string
- `timerRemaining`
  - Remaining time in seconds of the timer
- `timerInfo`
  - TextEvent, can be interpreted as JSON
    ```json
    { "active": true, "duration": 300 }
    ```
  - `active` - If the timer is running
  - `duration` - Time in Seconds
- `timerAlarm`
  - TextEvent, can be interpreted as JSON
    ```json
    { "text": "Timer started", "time": {secondsSince2009}, "ringing": true }
    ```
  - `text` - Description of the timer alarm
  - `time` - When the alarm has been triggered in seconds since 2009
  - `ringing` - If the device is beeping or not
- `timerAlarmActive`
  - If a timer alarm is active
- `deviceState`
  - The current state of the device
  - 0 = Running
  - 1 = Offline
  - 2 = Turned off
  - 3 = Error
  - 4 = Device Asleep
- `displayAlwaysOnBat`
  - If the display should stay on while the device is running on battery
- `displayAlwaysOnDc`
  - If the display should stay on while the device is connected to power
- `availableControls`
  - TextEvent, can be interpreted as JSON
    ```json
    [
      { "name": "Kitchen", "uuid": "0f38633e-0073-1a75-ffffed93b67b4c69" },
      { "name": "Garden", "uuid": "0b734138-032f-0284-ffff403fb0c34b9e" }
    ]
    ```
  - Defines the available controls the device has been assigned to
- `activeControl`
  - Index of the availableControls state
- `isActive`
  - If this particular control is the active control
- `touchProtection`
  - If the touch protection of the device is active
- `displayBrightness`
  - Brightness of the display, available since 10.3
  - Values from 0 - 100 (%)
- `powerMode`
  - The powerMode of the device, available since 10.2.1.16
  - 1 = Device is DC powered
  - 2 = Device is battery powered
- `batteryStateOfCharge`
  - The battery state of charge in percentage, available since 10.2.1.16
  - Values from 0 - 100 (%)

## Commands

- `quitAlarm`
  - Quits all ongoing alarms
- `setSensor/{sensorIndex}/{targetTemp}/{sensorName}`
  - `sensorIndex`
    - The index of the sensor
      - 0 = Left (yellow)
      - 1 = Right (green)
  - `targetTemp`
    - The target temperature of the sensor
  - `sensorName`
    - The name for the sensor
- `setDisplayAlwaysOnBat/{on}`
  - `on`
    - 0 = Disabled
    - 1 = Enabled
- `setDisplayAlwaysOnDc/{on}`
  - `on`
    - 0 = Disabled
    - 1 = Enabled
- `setActive/{index}`
  - Sets the given control as active
  - `index` - The index of the control in the availableControls state
- `setThisActive`
  - Sets this control as the active control
- `setTimerDuration/{duration}`
  - Sets the timer duration
  - `duration` - The duration in seconds
- `startTimer`
  - Starts the timer with the defined duration
- `stopTimer`
  - Stops the timer
- `setTouchProtection/{on}`
  - Enables or disables the touch protection
  - `on`
    - 0 = Disabled
    - 1 = Enabled
- `setDisplayBrightness/{brightness}`
  - Sets the brightness of the display, available since 10.3
  - `brightness` - Values from 0 to 100 (%)
