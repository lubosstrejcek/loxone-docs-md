# AudioZone

Models a 1st-generation Loxone Music Server zone — playback/volume state, current track metadata, and commands for playback, volume, and source control.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| server | Details | the UUID of the Loxone Music Server this zone belongs to. See section on |
| playerid | Details | the ID used to identify this zone within the Loxone Music Server |
| clientType | Details | 0 = physically connected |
| parameterConnections | Details | bitmask which parameters are controlled via logic |
| serverState | States | -3 = unknown/invalid zone |
| playState | States | -1 = unknown |
| clientState | States | only used for UPNP clients! |
| power | States | whether or not the client power is active |
| volume | States | current volume |
| maxVolume | States | zones can be assigned a maximum volume |
| volumeStep | States | how large a single volume step is (important for button-control) |
| shuffle | States | shuffle/0 = off |
| sourceList | States | JSON containing all zone-favorites. |
| repeat | States | -1 = unknown |
| songName | States | *(no description in source)* |
| duration | States | how long the whole track is, -1 if not known (stream) |
| progress | States | current position in the track, will be updated every 10 seconds |
| album | States | *(no description in source)* |
| artist | States | *(no description in source)* |
| station | States | *(no description in source)* |
| genre | States | *(no description in source)* |
| cover | States | path to an image representing the current item. |
| source | States | current selected source identifier (integer) |
| queueIndex | States | current song-index in audioqueue |
| enableAirPlay | States | Airplay is enabled on the Musicserver |
| enableSpotifyConnect | States | SpotifyConnect is enabled on the Musicserver |
| alarmVolume | States | current volume for Alarm-Events |
| bellVolume | States | current volume for Alarm-Events |
| buzzerVolume | States | current volume for Buzzer-Events |
| ttsVolume | States | current volume for TTS-Events |
| defaultVolume | States | current default-volume |
| maxVolume | States | current max-volume |
| equalizerSettings | States | equalizersettings for this Zone |
| mastervolume | States | mastervolume for grouped zones |
| volume/{newVolume} | Commands | *(no description in source)* |
| volstep/{step} | Commands | increases or decreases the current volume by a step. E.g.” volstep/3” or |
| prev | Commands | previous track |
| next | Commands | next track |
| play | Commands | (urns the client on if needed |
| pause | Commands | *(no description in source)* |
| progress/{seconds} | Commands | *(no description in source)* |
| shuffle | Commands | toggles the shuffle state on/off |
| repeat/{repeatState} | Commands | 0 = off |
| on | Commands | turns the client on and starts playing right away |
| off | Commands | turns the client off |
| svpower/on | Commands | will wake the Music Server from standby |
| svpower/off | Commands | will send the Music Server into standby |
| source/{sourceNumber} | Commands | 1-8, starts playing the corresponding zone-favorite as specified by the app. |
| enablespotifyconnect/{1/0} | Commands | enables spotify Connect on the Musicserver |
| enableairplay/{1/0} | Commands | enables Airplay on the Musicserver |
| alarmvolume/{0-100} | Commands | set minimum-volume for Alarm-Events |
| bellvolume/{0-100} | Commands | set minimum-volume for Bell-Events |
| buzzervolume/{0-100} | Commands | set minimum-volume for Buzzer-Events |
| ttsvolume/{0-100} | Commands | set minumum-volume for TTS-Output |
| defaultvolume/{0-100} | Commands | set default-volume |
| equalizersettings/{string} | Commands | set equalizer-settings for this zone |
| mastervolume/{0-100} | Commands | sets mastervolume for grouped zones |

## Covered Config Items

- Music Server Zone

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

## States

- serverState
  - -3 = unknown/invalid zone
  - -2 = not reachable
  - -1 = unknown
  - 0 = offline
  - 1 = initializing (booting, trying to reach it)
  - 2 = online
- playState
  - -1 = unknown
  - 0 = stopped
  - 1 = paused (only Casatunes)
  - 2 = playing
- clientState
  - only used for UPNP clients!
  - 0 = offline
  - 1 = initializing (booting, trying to reach it)
  - 2 = online
- power
  - whether or not the client power is active
- volume
  - current volume
- maxVolume
  - zones can be assigned a maximum volume
- volumeStep
  - how large a single volume step is (important for button-control)
- shuffle
  - shuffle/0 = off
  - shuffle/1 = on
- sourceList
  - JSON containing all zone-favorites.
  - e.g.: { "getroomfavs_result": [ {"id": 3, "type":4, "totalitems":6, "start":0, "items": [ { "slot": 1, "name": "Led Zeppelin" }, { "slot": 8, "name": "Stüberl" }, { "slot": 7, "name": "Dein Mix der Woche" }, { "slot": 2, "name": "07 Interlude 2.mp3" }, { "slot": 5, "name": "Johnny Cash" }, { "slot": 3, "name": "Große Liste" } ] } ], "command":"audio/cfg/getroomfavs/3/0/10" }
- repeat
  - -1 = unknown
  - 0 = off
  - 1 = repeat all
  - 2 = -not used-
  - 3 = repeat current item
- songName
- duration
  - how long the whole track is, -1 if not known (stream)
- progress
  - current position in the track, will be updated every 10 seconds
- album
- artist
- station
- genre
- cover
  - path to an image representing the current item.
- source
  - current selected source identifier (integer)
  - available since Miniserver 7.4.4.14, Music Server 1.1.4.14
- queueIndex
  - current song-index in audioqueue
  - available since Miniserver 10.3.10.5
- enableAirPlay
  - Airplay is enabled on the Musicserver
  - available since Miniserver 10.3.11.5
- enableSpotifyConnect
  - SpotifyConnect is enabled on the Musicserver
  - available since Miniserver 10.3.11.5
- alarmVolume
  - current volume for Alarm-Events
  - available since Miniserver 10.3.11.5
- bellVolume
  - current volume for Alarm-Events
  - available since Miniserver 10.3.11.5
- buzzerVolume
  - current volume for Buzzer-Events
  - available since Miniserver 10.3.11.5
- ttsVolume
  - current volume for TTS-Events
  - available since Miniserver 10.3.11.5
- defaultVolume
  - current default-volume
  - available since Miniserver 10.3.11.5
- maxVolume
  - current max-volume
  - available since Miniserver 10.3.11.5
- equalizerSettings
  - equalizersettings for this Zone
  - comma-separated list of equalizer-values
  - available since Miniserver 10.3.11.5
- mastervolume
  - mastervolume for grouped zones
  - available since Miniserver 10.5.3.24

## Commands

- `volume/{newVolume}`
- `volstep/{step}`
  - increases or decreases the current volume by a step. E.g. `volstep/3` or `volstep/-3`
  - available since Miniserver 8.0
- `prev`
  - previous track
- `next`
  - next track
- `play`
  - Turns the client on if needed
- `pause`
- `progress/{seconds}`
- `shuffle`
  - toggles the shuffle state on/off
- `repeat/{repeatState}`
  - 0 = off
  - 1 = repeat list
  - 3 = repeat track
- `on`
  - turns the client on and starts playing right away
- `off`
  - turns the client off
- `svpower/on`
  - will wake the Music Server from standby
- `svpower/off`
  - will send the Music Server into standby
- `source/{sourceNumber}`
  - 1-8, starts playing the corresponding zone-favorite as specified by the app.
  - as of now, the list of zone-favorites cannot be obtained from the Miniserver via this API
- `enablespotifyconnect/{1/0}`
  - enables spotify Connect on the Musicserver
- `enableairplay/{1/0}`
  - enables Airplay on the Musicserver
- `alarmvolume/{0-100}`
  - set minimum-volume for Alarm-Events
- `bellvolume/{0-100}`
  - set minimum-volume for Bell-Events
- `buzzervolume/{0-100}`
  - set minimum-volume for Buzzer-Events
- `ttsvolume/{0-100}`
  - set minumum-volume for TTS-Output
- `defaultvolume/{0-100}`
  - set default-volume
- `equalizersettings/{string}`
  - set equalizer-settings for this zone
  - `equalizersettings/0.0,12.0,7.0,0.0,0.0,8.0,0.0,0.0,0.0,2.0`
- `mastervolume/{0-100}`
  - sets mastervolume for grouped zones
