# Ventilation

Control type for a ventilation/HRV unit, exposing presence- and humidity-driven speed control, timer profiles, and mode selection.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| hasPresence | Details | indicates that the “Mv” input is connected to logic |
| hasAbsenceMin | Details | indicates that the parameter “V” is connected to logic |
| hasAbsenceMax | Details | indicates that the parameter “Vi” is connected to logic |
| hasPresenceMin | Details | indicates that the parameter “VP” is connected to logic |
| hasPresenceMax | Details | indicates that the parameter “VPi is connected to logic |
| hasHumidityMax | Details | indicates that the parameter “Hmax” is connected to logic |
| hasIndorHumidity | Details | indicates that the “Hi” input is connected to logic |
| modes | Details | All available modes |
| timerProfiles | Details | Available timer profiles |
| type | Details | Defines the type of the control. This will be used to differentiate between |
| ventReason | States | The ID for ventilation reason |
| temperatureSupport | States | Whether or not temperature support is active |
| activeTimerProfile | States | Index of the current active timer profile |
| stoppedBy | States | The name of the connected logic if the stop (“St”) input is active |
| overwriteUntil | States | Unixtimestamp |
| controlInfo | States | TextEvent can be interpreted as JSON |
| speed | States | Value in % representing the speed of the ventilation |
| mode | States | Defines the id of the current active mode defined in the details modes object |
| presenceMin | States | Minimal procentual value of the ventilation if someone is present |
| presenceMax | States | Maximal procentual value of the ventilation if someone is present |
| absenceMin | States | Minimal procentual value of the ventilation if no one is present |
| absenceMax | States | Maximal procentual value of the ventilation if no one is present |
| humidityIndoor | States | Value of the indoor humidity sensor |
| presence | States | If presence is active |
| frostTemp | States | Temperature when the frost protection gets active |
| humidityMax | States | The max humidity set (in %) |
| airQualityMax | States | The max air quality set (in ppm) |
| airQualityIndoor | States | The current air quality in ppm) |
| temperatureIndoor | States | The current indoor temperature |
| temperatureOutdoor | States | The current outdoor temperature |
| temperatureTarget | States | The current target temperature |
| setTimer/{interval}/{speed}/{modeId}/{timerProfileIdx} | Commands | interval |
| setTimer/0 | Commands | stops any currently running timer, returns to automatic mode |
| setAbsenceMin/{value} | Commands | Sets the minimal ventilation intensity if no one is present |
| setAbsenceMax/{value} | Commands | Sets the maximal ventilation intensity if no one is present |
| setPresenceMin/{value} | Commands | Sets the minimal ventilation intensity if someone is present |
| setPresenceMax/{value} | Commands | Sets the maximal ventilation intensity if someone is present |
| ackFilterChange | Commands | Acknowledges the “filter change” message |

## Covered Config Items

- Ventilation

## Details

- hasPresence
  - indicates that the "Mv" input is connected to logic
- hasAbsenceMin
  - indicates that the parameter "V" is connected to logic
- hasAbsenceMax
  - indicates that the parameter "Vi" is connected to logic
- hasPresenceMin
  - indicates that the parameter "VP" is connected to logic
- hasPresenceMax
  - indicates that the parameter "VPi" is connected to logic
- hasHumidityMax
  - indicates that the parameter "Hmax" is connected to logic
- hasIndorHumidity
  - indicates that the "Hi" input is connected to logic
- modes
  - All available modes
  - ```
    [
      {
        name: "Heat exchanger",
        id: 2
      },
      {
        name: "Exhaust",
        id: 1
      },
      ...
    ]
    ```
- timerProfiles
  - Available timer profiles
  - ```
    [
      {
        name: "Resting",
        useCase: "",
        interval: 3600,
        speed: {
          value: 100,
          enabled: true
        },
        modes: [
          0,
          1,
          4,
        ],
        defaultMode: 1
      },
      ...
    ]
    ```
  - [useCase]
    - Optional description of the timer profile, string will be empty if no useCase is given
  - interval
    - Time in seconds this timer should be running
  - speed
    - Object with following properties
      - value
        - Speed in % of the ventilator
      - enabled
        - If the current timer profile is allowed to change the speed
  - modes
    - Array of available mode ids for this particular timer profile
    - These mode ids refer to the ids of the mode object in the modes detail
  - defaultMode
    - defines the per default selected mode for the timerProfile
  - In addition manual timers are available, the manual timer must be handled by the app itself, these are not provided by the Miniserver
- type
  - Defines the type of the control. This will be used to differentiate between different blocks to be able to use different UI or functions
    - 0: Generic
    - 1: Leaf

## States

- ventReason
  - The ID for ventilation reason
    - 0: Basic ventilation
    - 1: Increased ventilation
    - 2: Reserved for future use
    - 3: Reserved for future use
    - 4: Stop
      - Block input "St"
    - 5: Window opened
      - Block input "Iw"
    - 6: Turbo
      - Block input "Tb"
    - 7: Manual
      - Overwritten via timer
    - 8: Exhaust
      - Block input "Ex"
    - 9: Fall-asleep-mode
      - Block input "Sl"
    - 10: Frostprotection
      - Intake Temperature < TF
      - available since 10.2
- temperatureSupport
  - Whether or not temperature support is active
  - -1: Cooling
  - 0: No Temperature support is active
  - 1: Heating
- activeTimerProfile
  - Index of the current active timer profile
  - -1: Manual
  - -2: No timer active
  - -3: Someone is changing settings
- stoppedBy
  - The name of the connected logic if the stop ("St") input is active
- overwriteUntil
  - Unixtimestamp
  - This state is 0 if no timer is active
- controlInfo
  - TextEvent can be interpreted as JSON
  - ```
    {
      level: 1,
      title: "Error",
      desc: "Ventilation left offline",
      link: "https://www.loxone.com",
      action: {
        name: "Acknowledge",
        cmd: "cancelAlarm"
      }
    }
    ```
  - level
    - Defines the state of the control
    - 0: Ok
      - Won't be displayed in the visualisation
    - 1: Error
      - Red colored
    - 2: Warning
      - Orange colored
    - 3: Info
      - Gray colored
  - [title]
    - Optional: The level will be used instead, if no title is defined
  - desc
    - Describes the current state
  - [link]
    - Optional: link to further information, e.g Online documentation
  - [action]
    - Optional: Defines an action object to resolve the current state
    - name: Name of the action
    - cmd: Command that resolves the current state
- speed
  - Value in % representing the speed of the ventilation
- mode
  - Defines the id of the current active mode defined in the details modes object
- presenceMin
  - Minimal procentual value of the ventilation if someone is present
- presenceMax
  - Maximal procentual value of the ventilation if someone is present
- absenceMin
  - Minimal procentual value of the ventilation if no one is present
- absenceMax
  - Maximal procentual value of the ventilation if no one is present
- humidityIndoor
  - Value of the indoor humidity sensor
- presence
  - If presence is active
- frostTemp
  - Temperature when the frost protection gets active
- humidityMax
  - The max humidity set (in %)
- airQualityMax
  - The max air quality set (in ppm)
- airQualityIndoor
  - The current air quality in ppm)
- temperatureIndoor
  - The current indoor temperature
- temperatureOutdoor
  - The current outdoor temperature
- temperatureTarget
  - The current target temperature

## Commands

- `setTimer/{interval}/{speed}/{modeId}/{timerProfileIdx}`
  - interval
    - Time in seconds
  - speed
    - Ventilation speed
    - 0 - 100
  - modeId
    - Id of the mode defined in the details modes object
  - timerProfileIdx
    - Array index of the timer
    - -1 for the Manual mode
- `setTimer/0`
  - stops any currently running timer, returns to automatic mode
- `setAbsenceMin/{value}`
  - Sets the minimal ventilation intensity if no one is present
- `setAbsenceMax/{value}`
  - Sets the maximal ventilation intensity if no one is present
- `setPresenceMin/{value}`
  - Sets the minimal ventilation intensity if someone is present
- `setPresenceMax/{value}`
  - Sets the maximal ventilation intensity if someone is present
- `ackFilterChange`
  - Acknowledges the "filter change" message
