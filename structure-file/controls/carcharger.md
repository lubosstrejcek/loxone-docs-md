# CarCharger

Models a Loxone Wallbox Gen. 1 (KEBA or BMW) — charger type, charging session state, current-limit control, and (for BMW hardware) profile switching.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| chargerType | Details | -1 = no external charger, block only |
| limitAllowed | Details | whether or not the charging limit input is used. If false, limitMode 2 (Automatic) will |
| status (0=Offline, 1=Initializing, 2=Online) | States | *(no description in source)* |
| charging (0,1) | States | *(no description in source)* |
| connected (0,1) | States | *(no description in source)* |
| chargingFinished (0,1) | States | *(no description in source)* |
| power (kW) | States | *(no description in source)* |
| energySession (kWh) | States | *(no description in source)* |
| limitMode (0=Off, 1 = Manual, 2= Automatic) | States | *(no description in source)* |
| currentLimit (kW) | States | *(no description in source)* |
| minLimit (kW) | States | *(no description in source)* |
| maxLimit (kW) | States | *(no description in source)* |
| chargeDuration (Secs) | States | *(no description in source)* |
| showLoadManagement (0,1) | States | Standalone, Keba |
| charge/on (start charging) | Commands | *(no description in source)* |
| charge/off (stop/pause charging) | Commands | *(no description in source)* |
| limitMode/{mode} | Commands | 0 = maxLimit |
| limit/{limit} | Commands | charging limit between minLimit and maxLimit (kW) |
| profiles (String, “\|”-separated) | Commands | profiles must be set up on the BMW Wallbox |
| currentProfile (0,1) | Commands | Commands: |
| profile/{profile} | Commands | switches the profile (0,1) |

## Covered Config Items

- Wallbox Gen. 1

## Details

- chargerType
  - -1 = no external charger, block only
  - 0 = KEBA
  - 1 = BMW
- limitAllowed
  - whether or not the charging limit input is used. If false, limitMode 2 (Automatic) will default to limitMode 0 (maxLImit)
  - available since Miniserver 8.0

## States

- status (0=Offline, 1=Initializing, 2=Online)
- charging (0,1)
- connected (0,1)
- chargingFinished (0,1)
- power (kW)
- energySession (kWh)
- limitMode (0=Off, 1 = Manual, 2= Automatic)
- currentLimit (kW)
- minLimit (kW)
- maxLimit (kW)
- chargeDuration (Secs)
- showLoadManagement (0,1)
  - Standalone, Keba
    - always 1
  - BMW
    - "Loadmanagement with Miniserver" must be enabled on the BMW Wallbox

## Commands

- `charge/on` (start charging)
- `charge/off` (stop/pause charging)
- `limitMode/{mode}`
  - 0 = maxLimit
  - 1 = manually with App
  - 2 = Automatic (Input (All) is used)
- `limit/{limit}`
  - charging limit between minLimit and maxLimit (kW)
  - changes only take every 15min affect (BMW only)

## BMW Wallbox Specific

### Status

- profiles (String, "|"-separated)
  - profiles must be set up on the BMW Wallbox
  - separate statistics (energy) are supported for each profile
- currentProfile (0,1)

### Commands

- `profile/{profile}`
  - switches the profile (0,1)
