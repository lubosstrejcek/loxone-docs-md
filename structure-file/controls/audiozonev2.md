# AudioZoneV2

Models a 2nd-generation Loxone Music Server zone (Audioserver/Miniserver Compact) — playback state, volume/speaker/presence configuration, and playback and Bluetooth/presence commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| server | Details | the UUID of the Loxone Music Server this zone belongs to. See section on |
| playerid | Details | the ID used to identify this zone within the Loxone Music Server |
| clientType | Details | 0 = physically connected |
| parameterConnections | Details | bitmask which parameters are controlled via logic |
| validOutputs | Details | FALSE when no Audio output is connected and player is therefore not |
| groupObjects | Details | Array of objects containing uuid of linked music player (only when in a group) |
| groupName | Details | Name of group (only when in a group) |
| volumeModes | Details | Bitmask of all used Volumemodes |
| disableFeature | Details | Bitmask for disabled features |
| speakerConfig | Details | Bitmask for information about connected Hardware |
| playerGroup | Details | Uuid of player group |
| presence | Details | Bitmask that tells if presence is allowed on the control |
| serverState | States | -5 = server is rebooting |
| playState | States | -1 = unknown |
| clientState | States | -5 = rebooting |
| power | States | whether or not the client power is active |
| volumeStep | States | how large a single volume step is (important for button-control) |
| defaultVolume | States | *(no description in source)* |
| volume | States | *(no description in source)* |
| alarmVolume | States | *(no description in source)* |
| bellVolume | States | *(no description in source)* |
| buzzerVolume | States | *(no description in source)* |
| ttsVolume | States | *(no description in source)* |
| maxVolume | States | Since V16.1 |
| presenceFrom | States | Presence simulation start time |
| presenceTo | States | Presence simulation end time |
| isLocked | States | Status of Reset Input |
| bluetooth | States | Info if Bluetooth parameter is on/off |
| volUp | Commands | *(no description in source)* |
| volDown | Commands | *(no description in source)* |
| volume/{value} | Commands | *(no description in source)* |
| tts/{text}/{volume} | Commands | text = The Text that should be spoken |
| playZoneFav/{id} | Commands | *(no description in source)* |
| prev | Commands | previous track |
| next | Commands | next track |
| play | Commands | (turns the client on if needed |
| Pause | Commands | *(no description in source)* |
| bluetooth/[1/0] | Commands | Enable or disable bluetooth |
| resetbluetoothpairings | Commands | Resets all bluetooth pairings |
| presence/{on,off} | Commands | Enable/disable presence functionality |

## Covered Config Items

- Music Server Zone Gen. 2

## Details

- server
  - the UUID of the Loxone Music Server this zone belongs to. See section on Loxone Music Server for details.
- playerid
  - the ID used to identify this zone within the Loxone Music Server
- clientType
  - 0 = physically connected
  - 1 = UPNP
- parameterConnections
  - bitmask which parameters are controlled via logic
  - the index is in the order of the parameters of the control
  - Parameter-Bits
    - Bit 1 = Bluetooth
    - Bit 2 = Default Volume
    - Bit 4 = Alarm Volumes (Alarm + Firealarm)
    - Bit 5 = Bell
    - Bit 6 = Buzzer
    - Bit 7 = TTS
- validOutputs
  - FALSE when no Audio output is connected and player is therefore not working
- groupObjects
  - Array of objects containing uuid of linked music player (only when in a group)
- groupName
  - Name of group (only when in a group)
- volumeModes
  - Bitmask of all used Volumemodes
    - 0: Audioserver
    - 1: External Absolute Value
    - 2: External up/down pulses
      - volup/voldown commands are to be sent instead of absolute values or volume step changes.
  - Available since 12.2
- disableFeature
  - Bitmask for disabled features
    - Bit 0: Spotify
    - Bit 1: Airplay
    - Bit 2: Bluetooth
    - Bit 3: Wlan
    - Bit 4: equalizer
- speakerConfig
  - Bitmask for information about connected Hardware
    - Value 0: no speakers
    - Bit 1: Stereo Extension(s)
    - Bit 2: Master Speakers
    - Bit 3: Audioserver Channel
    - Bit 9: Subwoofer
    - Bit 10: Client Speaker
    - Bit 11: Any Speaker
    - Bit 12: Bluetooth is supported
- playerGroup
  - Uuid of player group
  - Since V15.0
- presence
  - Bitmask that tells if presence is allowed on the control
    - Bit0: Presence is allowed by control-input DisP
    - Bit1: Presence is allowed by App-Setting
    - Bit2: Presence is used on block (Input is connected)
  - Presence on the control is allowed when both bits are active
  - Since V15.3

## States

- serverState
  - -5 = server is rebooting
  - -2 = not reachable
  - -1 = unknown
  - 0 = offline
  - 1 = initializing (booting, trying to reach it)
  - 2 = online
- playState
  - -1 = unknown
  - 0 = stopped
  - 1 = paused
  - 2 = playing
- clientState
  - -5 = rebooting
  - -4 = updating
  - -2 = not reachable
  - 0 = offline
  - 1 = initializing (booting, trying to reach it)
  - 2 = online
- power
  - whether or not the client power is active
- volumeStep
  - how large a single volume step is (important for button-control)
- defaultVolume
- volume
- alarmVolume
- bellVolume
- buzzerVolume
- ttsVolume
- maxVolume
  - Since V16.1
- presenceFrom
  - Presence simulation start time
- presenceTo
  - Presence simulation end time
- isLocked
  - Status of Reset Input
- bluetooth
  - Info if Bluetooth parameter is on/off
  - Since V15.0

## Commands

- `volUp`
- `volDown`
- `volume/{value}`
- `tts/{text}/{volume}`
  - text = The Text that should be spoken
  - volume = optional
- `playZoneFav/{id}`
- `prev`
  - previous track
- `next`
  - next track
- `play`
  - Turns the client on if needed
- `Pause`
- `bluetooth/[1/0]`
  - Enable or disable bluetooth
  - Will return an error if parameter is set by logic
  - Since V15.0
- `resetbluetoothpairings`
  - Resets all bluetooth pairings
  - Since V15.0
- `presence/{on,off}`
  - Enable/disable presence functionality
