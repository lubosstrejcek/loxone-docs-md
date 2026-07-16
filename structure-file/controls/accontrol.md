# ACControl

Models a Loxone AC Control block — configuration, live status, and commands for driving a connected air-conditioning unit (mode, fan speed, airflow, target temperature, pause/override timers).

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| type | Details | Configured AC Type |
| modes | Details | Json-array with used modes |
| airflow | Details | Json-array with used airflow-modes |
| fanspeed | Details | Json-array with used fanspeeds |
| connectedInputs | Details | Bitmask of Connected Inputs |
| connectedParameters | Details | Bitmask of connected Parameters |
| externalControlled | Details | since 15.1 |
| UuidExternal | Details | since 15.1 |
| UuidClimate | Details | since 15.1 |
| status | States | Power-Status(On/Off) |
| mode | States | Active mode (1-5) |
| fan | States | Active fanspeed(1-6) |
| defaultFan | States | Fan speed set when control is powered off |
| ventMode | States | Active airflow mode (1-7) |
| operatingmodes | States | Json-array with configured mode names |
| fanspeeds | States | Json-array with configured fanspeed names |
| airflows | States | Json-array with configured mode names |
| pauseUntil | States | When unequal 0 a sleep timer is active |
| pauseReason | States | Bitmask reason why the AC is paused (Off) |
| pauseTime | States | Value of pause time parameter (Smt) |
| temperature | States | Current Room Temperature |
| targetTemperature | States | Target Temperature for the AC |
| silentMode | States | Since V15.1 |
| Override | States | JSON -serialized status of override-timer (see command startoverride) |
| settings | States | Since V15.2 |
| minTemp | States | Since V15.3 |
| maxTemp | States | Since V15.3 |
| toggle | Commands | Toggle on/off |
| on | Commands | Set power on |
| off | Commands | Set power off |
| setTarget/<temp> | Commands | Set target temperature |
| setMode/<mode> | Commands | Set operating mode |
| setFan/<mode> | Commands | Set fan speed mode |
| setAirDir/<mode> | Commands | Set airflow mode |
| setmodename/<ID>/<name> | Commands | Update name for operating mode |
| setairflowname/<ID>/<name> | Commands | Update airflow name |
| setfanspeedname/<ID>/<name> | Commands | Update fanspeed-name |
| setoverride/0 | Commands | since V15.1 |
| setoverride/<duration>/<mode>/<fanspeed>/<airflow>/<targettemp> | Commands | since V15.1 |
| startpause/<duration> | Commands | Start pause timer with the given duration |
| cancelpause | Commands | Stop pause timer |
| setdefaultairflow/<ID> | Commands | Update default airflow setting |
| setdefaultfanspeed/<ID> | Commands | Update default fanspeed setting |
| setdefaulttargettemp/<temp> | Commands | Update default target temperature setting |
| setsilentmode/<ID> | Commands | Update silent mode setting |
| SetAutomaticModeFanSpeed/<ID> | Commands | Since V15.1 |
| GetSettings | Commands | Formats the settings in JSON |

## Covered Config Items

- AC Control

## Details

- type
  - Configured AC Type
- modes
  - Json-array with used modes
- airflow
  - Json-array with used airflow-modes
- fanspeed
  - Json-array with used fanspeeds
  - since 15.1
    - Off mode
- connectedInputs
  - Bitmask of Connected Inputs
  - Bit1: toggle (1 << 0 - 0b0001)
  - Bit2: On (1 << 1 - 0b0010)
  - Bit3: Off (1 << 2 - 0b0100)
  - Bit4: ϑt (1 << 3 - 0b1000)
  - Bit5: ϑc (...)
  - Bit6: Mode
  - Bit7: Fan
  - Bit8: ADir
  - Bit9: Door/Window contact
  - Bit10: Pause Timer
  - Bit11: Load Shedding
  - Bit12: Reset to Default
  - Bit13: Silent Mode
- connectedParameters
  - Bitmask of connected Parameters
  - Bit2: externallyControlled
- externalControlled
  - since 15.1
  - true if AC is externally controlled by an IRC
- UuidExternal
  - since 15.1
  - Optional; Uuid of connected IRC if configured
- UuidClimate
  - since 15.1
  - Optional; uuid of configured AC Climate Controller if configured

## States

- status
  - Power-Status(On/Off)
- mode
  - Active mode (1-5)
- fan
  - Active fanspeed(1-6)
- defaultFan
  - Fan speed set when control is powered off
  - since 15.1
- ventMode
  - Active airflow mode (1-7)
- operatingmodes
  - Json-array with configured mode names
- fanspeeds
  - Json-array with configured fanspeed names
- airflows
  - Json-array with configured mode names
- pauseUntil
  - When unequal 0 a sleep timer is active
  - Equal -1 when sleep input is constant on
  - UTC Unix-Seconds Timestamp
- pauseReason
  - Bitmask reason why the AC is paused (Off)
  - When equal 0 block is not paused or Off intentionally (only set when desired state is active)
  - pause_timer = 0x01
    - Paused by timer
  - pause_doorWindow = 0x02
    - Paused by opened window/door
  - pause_loadShed = 0x04
    - Paused by load shedding
  - pause_silentMode = 0x08
    - Since V15.2
    - Paused by Silent Mode
  - pause_prohibitedHeat = 0x10
    - Since V15.1
    - Paused because desired heating mode is prohibited by Ac Climate Controller
  - pause_prohibitedCool = 0x20
    - Since V15.1
    - Paused because desired cooling mode is prohibited by Ac Climate Controller
  - pause_AccDiffmode = 0x40
    - Since V15.1
    - The Ac-Climate controller (outdoor unit) is currently in a different heating/cooling mode
  - pause_IrcDiffmode = 0x80
    - Since V15.6
    - The connected Intelligent Roomcontroller is currently in a different heating/cooling mode
- pauseTime
  - Value of pause time parameter (Smt)
  - Seconds
- temperature
  - Current Room Temperature
- targetTemperature
  - Target Temperature for the AC
- silentMode
  - Since V15.1
- Override
  - JSON-serialized status of override-timer (see command `startoverride`)
  - Available JSON-keys
    - mode: active mode
    - fanspeed: active fanspeed
    - airflow: active airflow (vent-mode)
    - target: target-temperature
    - until: unix timestamp of end of this override timer
    - value 0: no override timer is active
- settings
  - Since V15.2
  - Settings json which can also be retrieved via `/getsettings`
- minTemp
  - Since V15.3
  - minimal possible value for target temperature
- maxTemp
  - Since V15.3
  - maximum possible value for target temperature

## Commands

- `toggle`
  - Toggle on/off
- `on`
  - Set power on
- `off`
  - Set power off
- `setTarget/<temp>`
  - Set target temperature
- `setMode/<mode>`
  - Set operating mode
- `setFan/<mode>`
  - Set fan speed mode
- `setAirDir/<mode>`
  - Set airflow mode
- `setmodename/<ID>/<name>`
  - Update name for operating mode
- `setairflowname/<ID>/<name>`
  - Update airflow name
- `setfanspeedname/<ID>/<name>`
  - Update fanspeed-name
- `setoverride/0`
  - since V15.1
  - stops overridetimer
- `setoverride/<duration>/<mode>/<fanspeed>/<airflow>/<targettemp>`
  - since V15.1
  - starts a override-timer with given parameters
  - duration: in seconds
  - other parameters: if 0, current setting is preserved
- `startpause/<duration>`
  - Start pause timer with the given duration
  - duration: in seconds
- `cancelpause`
  - Stop pause timer
- `setdefaultairflow/<ID>`
  - Update default airflow setting
  - Since V15.1
  - 0: Retain Last Value
  - 1: Auto
  - ...
- `setdefaultfanspeed/<ID>`
  - Update default fanspeed setting
  - Since V15.1
  - 0: Retain Last value
  - 1: Auto
  - ...
- `setdefaulttargettemp/<temp>`
  - Update default target temperature setting
  - Since V15.1
  - -1: Retain Last Value
- `setsilentmode/<ID>`
  - Update silent mode setting
  - Since V15.1
  - 0: Off
  - 1: Auto
  - 2: ...
- `SetAutomaticModeFanSpeed/<ID>`
  - Since V15.1
  - Fan Speed Options
- `GetSettings`
  - Formats the settings in JSON
  - Since V15.1
  - Example:
    - `{"SilentMode":2,"DefaultAirflow":0,"DefaultFanspeed":0,"DefaultTargetTemp":-1.000}`
  - SilentMode: Default Value for Silent Mode
    - 0 Off
  - AutomaticModeFanspeed: Fanspeed which is set when AC is controlled by IRC
    - Fan Speed Options
  - DefaultAirflow: Default Value for Airflow
    - -1: Retain Last Value
  - DefaultFanspeed: Default Value for Fanspeed
    - -1: Retain Last Value
  - DefaultTargetTemp: Default Value for target temperature
    - -1: Retain Last Value
