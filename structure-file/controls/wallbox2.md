# Wallbox2

Control type for a Loxone Wallbox Gen. 2 EV charger, exposing charging mode, limit, session, and pricing states plus commands to allow/limit charging.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| Details for Meter | Details | see <Meter> |
| min | Details | Minimum allowed charging Power |
| max | Details | Maximum allowed charging Power |
| modes | Details | configurable charging modes |
| connectedInputs | Details | Bitmask of inputs which are used by logic or referenced device |
| manager | Details | Uuid of Wallbox Energy Manager |
| ocpp | Details | Optional, object when used with OCPP Plugin, missing if not. |
| Details for Meter | States | see <Meter> |
| connected | States | vehicle is connected |
| enabled | States | charging is allowed / enabled |
| active | States | vehicle is currently charging |
| loadshed | States | loadshedding is active |
| phaseSwitching | States | charging is paused as phase switching is active, will resume when done |
| mode | States | limitation mode <int see Modes> |
| limit | States | limitation value [kW] |
| modeUnplug | States | limitation mode after unplugging vehicle |
| session | States | JSON-object for current charging session |
| priority | States | Flag if requested priority (When used in Wallbox Energy Manager) |
| pricePerHour | States | Price per connected hour |
| pricePerkWh | States | Current price per kWh |
| [limitedBy] | States | Limitation type, see limitation flags on Wallbox Manager |
| temporaryLimitation | States | Target charging power is temporary limited due to Regional Regulations, e.g. blocked or |
| Tracker - see <Tracker> | States | History of last charging sessions |
| allow/off | Commands | disable charging |
| allow/on | Commands | enable charging |
| setmode/<value> | Commands | set limitation mode |
| modeUnplug/<value> | Commands | set charging mode when disconnecting vehicle |
| updateMode/<id>/<limitValue>/<name>/<price> | Commands | <name> -> the name, but uriEncoded |
| manualLimit/<value> | Commands | sets the manual charging limit |

## Covered Config Items

- Wallbox Gen. 2

## Details

- Details for Meter
  - see <Meter>
- min
  - Minimum allowed charging Power
- max
  - Maximum allowed charging Power
- modes
  - configurable charging modes
  - JSON-array
  - fields per object:
    - id: connector-id
    - name: configured name, empty: unconfigured
    - value: configured charging limit [kWh]
    - setByLogic: limit is defined by logic
    - price: Price per kWh
      - Since V14.5
- connectedInputs
  - Bitmask of inputs which are used by logic or referenced device
    - Bit 0: Allow charging (Ec)
    - Bit 1: Vehicle Connected (Vc)
    - Bit 2: Power connected
    - Bit 3: Meter Reading connected
    - Bit 4: Charge Active Information
- manager
  - Uuid of Wallbox Energy Manager
  - Since V14.5

- ocpp
  - Optional, object when used with OCPP Plugin, missing if not.
  - “name” – Name of the OCPP Plugin
  - Since 15.1

## States

- Details for Meter
  - see <Meter>
  - using actual + total

- connected
  - vehicle is connected
- enabled
  - charging is allowed / enabled
- active
  - vehicle is currently charging
- loadshed
  - loadshedding is active
- phaseSwitching
  - charging is paused as phase switching is active, will resume when done
- mode
  - limitation mode <int see Modes>
  - additional manual mode:
    - identified by id 99
    - cannot be renamed, but the limit can be changed
- limit
  - limitation value [kW]
- modeUnplug
  - limitation mode after unplugging vehicle
  - cannot be the manual mode.
  - 0 = keep previous mode
- session:
  - JSON-object for current charging session
  - fields
    - connect: unix timestamp of vehicle connection
    - disconnect: unix timestamp if vehicle disconnection
    - start: unix timestamp of last enabling of charge
    - energy: total energy charged in this session
    - power: current charging power
    - user: userID for current charging session
    - price: Price of the session
      - since V14.5
      - Since 15.1, -1337 = no price identifier
    - extAuthority
      - optional, available since 15.2
      - e.g. Name of OCPP Plugin that approved a charging session
- priority
  - Flag if requested priority (When used in Wallbox Energy Manager)
  - since V14.5
- pricePerHour
  - Price per connected hour
  - since V14.5
  - Since 15.1, -1337 = no price identifier
- pricePerkWh
  - Current price per kWh
  - since V14.5
  - Since 15.1, -1337 = no price identifier
- [limitedBy]

  - Limitation type, see limitation flags on Wallbox Manager
  - Only when managed by Wallbox Manager
  - since V14.5

- temporaryLimitation

  - Target charging power is temporary limited due to Regional Regulations, e.g. blocked or ramping up after power loss

  - values:

    - 0: no temporary limitation

    - 1: blocked

    - 2: reduced limitation

    - 3: above limit

  - Since V16.1

## Subcontrol

- Tracker - see <Tracker>
  - History of last charging sessions
  - Each line is a JSON-Object of a single session
  - Fields: see <session> state

## Commands

- `allow/off`
  - disable charging
- `allow/on`
  - enable charging
- `setmode/<value>`
  - set limitation mode
  - allowed range: 1-5 + 99 (manual)
  - When manual mode is selected (99), it will reuse the previous charging limit.
- `modeUnplug/<value>`
  - set charging mode when disconnecting vehicle
  - 0 = keep current Mode
  - 1-5: switch to charging mode 1-5
  - Must not be 99 (Manual Mode)
- `updateMode/<id>/<limitValue>/<name>/<price>`
  - `<name>` -> the name, but uriEncoded
  - `<price>` -> optional, since V14.5
- `manualLimit/<value>`
  - sets the manual charging limit
  - if not already in manual mode, it will activate the manual mode (99)
