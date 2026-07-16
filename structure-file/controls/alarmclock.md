# AlarmClock

Models a Loxone Alarm Clock block — configured wake-up entries, night-light and wake-alarm-sound settings, and commands for managing entries, snoozing, and dismissing alarms.

Operating mode 0, 1 and 2 are prioritized!

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| hasNightLight | Details | If the control has a Touch Nightlight |
| brightInactiveConnected | Details | Is the connector for the nightlight brightness inactive connected |
| brightActiveConnected | Details | Is the connector for the nightlight brightness active connected |
| snoozeDurationConnected | Details | *(no description in source)* |
| wakeAlarmSounds | Details | Array of all available sounds |
| wakeAlarmSoundConnected | Details | true if the parameter input S is defined by logic |
| wakeAlarmVolumeConnected | Details | true if the parameter input Sv is defined by logic |
| wakeAlarmSlopingConnected | Details | true if the parameter input Sr is defined by logic |
| isEnabled | States | If the AlarmClock is enabled |
| isAlarmActive | States | If an entry is ringing |
| confirmationNeeded | States | If the User needs to confirm the entry |
| entryList | States | Object with all the entries |
| wakeAlarmSoundSettings | States | The settings as a JSON containing the following properties |
| currentEntry | States | The “entryID” of the current entry |
| nextEntry | States | The “entryID” of the next entry |
| nextEntryMode | States | Represents operating modes 3 - 9 from our structure file |
| ringingTime | States | countdown in seconds how long the alarmClock will be ringing until it’s going |
| ringDuration | States | The duration the AlarmClock is ringing |
| prepareDuration | States | The preparation time in seconds |
| snoozeTime | States | Seconds until snoozing ends |
| snoozeDuration | States | Duration of snoozing |
| nextEntryTime | States | Date of next entry in seconds since 1.1.2009 |
| deviceState | States | 0 = No Touch Nightlight is connected |
| deviceSettings | States | json object that is empty when no nightlight is used |
| snooze | Commands | snoozes the current active entry |
| dismiss | Commands | dismisses the current active entry |
| entryList/put/{entryID}/{name}/{alarmTime}/{isActive}/{modes\|daily} | Commands | Creates an entry or overrides it if the entryID is the same |
| entryList/delete/{entryID} | Commands | Deletes an entry with the same entryID |
| setPrepDuration/{number} | Commands | Sets the prepare duration |
| setRingDuration/{number} | Commands | Sets the ringing duration |
| setSnoozeDuration/{number} | Commands | Sets the snoozing duration |
| setBeepOn/{1 / 0} | Commands | Set if the buzzer on the nightlight should be used |
| setBrightnessInactive/{0-100} | Commands | Set the display brightness of the nightlight when inactive |
| setBrightnessActive/{0-100} | Commands | Set the display brightness of the nightlight when active |
| setWakeAlarmSound/{number} | Commands | Number = Sound ID from details.wakeAlarmSounds |
| setWakeAlarmVolume/{number} | Commands | *(no description in source)* |
| setWakeAlarmSlopingOn/{0 or 1} | Commands | *(no description in source)* |

## Covered Config Items

- Alarm clock

## Details

- hasNightLight
  - If the control has a Touch Nightlight
  - Available since Miniserver 9.3
  - As of Version 13.0 this flag will always be true, even without a Touch Nightlight Air connected to the block, a default entry exists.
- brightInactiveConnected
  - Is the connector for the nightlight brightness inactive connected
  - Available since Miniserver 10.0
- brightActiveConnected
  - Is the connector for the nightlight brightness active connected
  - Available since Miniserver 10.0
- snoozeDurationConnected
- wakeAlarmSounds
  - Array of all available sounds
  - ```json
    [
      {
        "id": 0
        "name": "SOUND_NAME"
      },
      ...
    ]
    ```
  - Available since Miniserver 10.3
- wakeAlarmSoundConnected
  - true if the parameter input S is defined by logic
  - Available since Miniserver 10.3
- wakeAlarmVolumeConnected
  - true if the parameter input Sv is defined by logic
  - Available since Miniserver 10.3
- wakeAlarmSlopingConnected
  - true if the parameter input Sr is defined by logic
  - Available since Miniserver 10.3

## States

- isEnabled
  - If the AlarmClock is enabled
- isAlarmActive
  - If an entry is ringing
- confirmationNeeded
  - If the User needs to confirm the entry
- entryList
  - Object with all the entries
    - {
      - “entryID”:
        - {
          - “name”: “AlarmClock1”,
          - “isActive”: true,
          - “alarmTime”: 29940,
          - “modes”: [0,1,2,3,5],
          - “nightLight: false,
          - “daily”: false
        - }
    - }
    - nightLight and daily are available since Miniserver 9.3
- wakeAlarmSoundSettings
  - The settings as a JSON containing the following properties
    - sound
      - The ID of the sound found in “wakeAlarmSounds” control details
    - volume
      - The numerical volume of the wake alarm sound
    - isSloping
      - If sloping is enabled
  - Available since Miniserver 10.3
- currentEntry
  - The “entryID” of the current entry
  - -1 if there is no current entry
- nextEntry
  - The “entryID” of the next entry
  - -1 if there is no next entry
- nextEntryMode
  - Represents operating modes 3 - 9 from our structure file
- ringingTime
  - countdown in seconds how long the alarmClock will be ringing until it’s going to snooze again
- ringDuration
  - The duration the AlarmClock is ringing
- prepareDuration
  - The preparation time in seconds
- snoozeTime
  - Seconds until snoozing ends
- snoozeDuration
  - Duration of snoozing
- nextEntryTime
  - Date of next entry in seconds since 1.1.2009
  - available since Miniserver 8.1
- deviceState
  - 0 = No Touch Nightlight is connected
  - 1 = Touch Nightlight is offline
  - 2 = Touch Nightlight is online
  - available since Miniserver 9.3
- deviceSettings
  - json object that is empty when no nightlight is used
  - available since Miniserver 10.0
  - ```json
    {
      "beepUsed": true,      // BOOLEAN if the Buzzer on the nightlight is used
      "brightInactive": 0,   // value - brightness of display when inactive
      "brightActive": 100    // value - brightness of display when active
    }
    ```

## Commands

- `snooze`
  - snoozes the current active entry
- `dismiss`
  - dismisses the current active entry
- `entryList/put/{entryID}/{name}/{alarmTime}/{isActive}/{modes|daily}`
  - Creates an entry or overrides it if the entryID is the same
  - entryID
    - The ID of the entry (Existing IDs will be overridden)
  - name
    - The name of the entry
  - alarmTime
    - Alarmtime in seconds since midnight
  - isActive
    - If the entry should be activated per default
  - modes
    - an array of mode IDs (operating modes found in our structure file)
    - Note: Only for entries without the “nightLight” property
      - Example: “1,3,5,6,7” -> “Holidays, Mondays, Wednesday, Thursday, Friday”
  - daily
    - Integer value
    - Note: Only for entries with the “nightLight” property
      - 0 = Ringing only once
      - 1 = Ringing daily
- `entryList/delete/{entryID}`
  - Deletes an entry with the same entryID
  - entryID
    - The ID of the entry
- `setPrepDuration/{number}`
  - Sets the prepare duration
    - number = The Prepare duration in seconds
- `setRingDuration/{number}`
  - Sets the ringing duration
    - number = The Ringing duration in seconds
- `setSnoozeDuration/{number}`
  - Sets the snoozing duration
    - number = The snoozing duration in seconds
    - Minimum = 60
- `setBeepOn/{1 / 0}`
  - Set if the buzzer on the nightlight should be used
- `setBrightnessInactive/{0-100}`
  - Set the display brightness of the nightlight when inactive
- `setBrightnessActive/{0-100}`
  - Set the display brightness of the nightlight when active
- `setWakeAlarmSound/{number}`
  - Number = Sound ID from details.wakeAlarmSounds
- `setWakeAlarmVolume/{number}`
- `setWakeAlarmSlopingOn/{0 or 1}`
