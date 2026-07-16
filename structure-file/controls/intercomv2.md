# IntercomV2

Models a Loxone Intercom (v2) — device identity/video info, bell/mute/device state, and commands to answer, play answers, mute, and configure video settings.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| deviceType | Details | 0 = Custom/Unknown |
| serialNo | Details | The SerialNumber of the device |
| deviceUuid | Details | UUID of the device object |
| deviceName | Details | Name of the device object |
| optionsFramerate | Details | Array with possible framerate options. Use the id in the setvideosettings |
| optionsResolution | Details | Array with possible resolution options. Use the id in the setvideosettings |
| trustAddress | Details | Is set when the intercom device originates from a trust member |
| trustMember | Details | Is set when the intercom device originates from a trust member |
| bell | States | 0 = not ringing. |
| address | States | The resolved IP address of the device |
| answers | States | Array of Answers |
| muted | States | Bool - Represents the Qb output of the Control Block |
| deviceState | States | StateUnknown = 0 |
| video Settings Intern | States | 4 Byte Value divided into 2 pairs |
| videoSettingsExtern | States | 4 Byte Value divided into 2 pairs |
| answer | Commands | Will deactivate the bell. |
| playTts/{idx} | Commands | {idx} |
| mute/{0/1} | Commands | Mute/unmute the Control Block |
| setAnswers/{answer0}/{answer1}/... | Commands | Sets all answers |
| setallvideosettings/{framerate internal}/{resolution internal}/{framerate | Commands | external}/{resolution external} |
| setvideosettings/{internal 0/1}/{framerate}/{resolution} | Commands | *(no description in source)* |
| setframerate/{internal 0/1}/{framerate} | Commands | *(no description in source)* |
| setresolution/{internal 0/1}/{resolution} | Commands | *(no description in source)* |
| setnumberbellimages/{number bell images} | Commands | *(no description in source)* |
| getnumberbellimages | Commands | Sub-Controls |
| 0-N Outputs of type Pushbutton | Commands | *(no description in source)* |

## Covered Config Items

- Intercom

## Details

- deviceType
  - 0 = Custom/Unknown
  - 1 = Intercom
- serialNo:
  - The SerialNumber of the device
- deviceUuid
  - UUID of the device object
- deviceName
  - Name of the device object
- optionsFramerate
  - Array with possible framerate options. Use the id in the `setvideosettings` webservices
  - e.g.: `{ "id": 5, "name": "5 fps" }`
- optionsResolution
  - Array with possible resolution options. Use the id in the `setvideosettings` webservices
  - e.g.: `{ "id": 720, "name": "720p" }`
- trustAddress
  - Is set when the intercom device originates from a trust member
  - This address must be used to connect to the intercom instead of the connected Miniserver
  - Since V12.4
- trustMember
  - Is set when the intercom device originates from a trust member
  - Trust member serial from which the intercom device originates
  - Since V12.4

## States

- bell
  - 0 = not ringing.
  - 1 = ringing.
- address
  - The resolved IP address of the device
- answers
  - Array of Answers
- muted
  - Bool - Represents the Qb output of the Control Block
- deviceState
  - StateUnknown = 0
  - StateOk = 1
  - StateRebooting = 2
  - StateInitializing = 3
- videoSettingsIntern
  - 4 Byte Value divided into 2 pairs
  - Each Pair is a setting
  - Byte 0 & 1: Framerate
  - Byte 2 & 3: Resolution
- videoSettingsExtern
  - 4 Byte Value divided into 2 pairs
  - Each Pair is a setting
  - Byte 0 & 1: Framerate
  - Byte 2 & 3: Resolution

## Commands

- `answer`
  - Will deactivate the bell.
- `playTts/{idx}`
  - {idx}
    - The index of the answer to play
- `mute/{0/1}`
  - Mute/unmute the Control Block
- `setAnswers/{answer0}/{answer1}/...`
  - Sets all answers
  - No empty answer in the middle allowed!
- `setallvideosettings/{framerate internal}/{resolution internal}/{framerate external}/{resolution external}`
- `setvideosettings/{internal 0/1}/{framerate}/{resolution}`
- `setframerate/{internal 0/1}/{framerate}`
- `setresolution/{internal 0/1}/{resolution}`
- `setnumberbellimages/{number bell images}`
- `getnumberbellimages`

## Sub-Controls

- 0-N Outputs of type Pushbutton
