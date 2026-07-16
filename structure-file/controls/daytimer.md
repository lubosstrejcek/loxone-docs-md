# Daytimer

Models a Loxone Daytimer (Schedule) control — a time-based schedule with operating modes and entries; also the base for several specialized daytimer variants (Intelligent Room Controller, Pool).

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| analog | Details | indicates if the daytimer has an analog or digital output |
| text (digital only) | Details | the text if the value is 1 |
| format (analog only) | Details | the format of the value |
| modeList | States | All available modes in a proprietary list format |
| mode | States | current operating mode of the daytimer |
| override | States | the remaining time of the time |
| value | States | current value, 0 or 1 digital and a value for analog |
| entriesAndDefaultValue | States | daytimer event with entries |
| resetActive | States | stays active as long as the reset input of the daytimer is active. |
| needsActivation | States | Only available if the control needs to be activated |
| pulse | Commands | activates the new value if an entry needs activation |
| default | Commands | changes the default value in the analog daytimer |
| startOverride | Commands | starts the timer with a new value |
| stopOverride | Commands | stops the timer |
| set | Commands | change entries of the daytimer, |
| modeslist | Commands | operating modes list sorted by the priority, on the end all weekdays from 3-9 |
| set | Commands | set the calendar entries |
| modeslist | Commands | operating modes list |
| setc | Commands | change entries of the cooling daytimer, |
| set | Commands | for heating daytimer |
| modeslistc | Commands | operating modes list for the cooling daytimer, modeslist for heating |

## Covered Config Items

- Schedule

## Details

- analog
  - indicates if the daytimer has an analog or digital output
- text (digital only)
  - on
    - the text if the value is 1
  - off
    - the text if the value is 0
- format (analog only)
  - the format of the value

## States

- modeList
  - All available modes in a proprietary list format
  - `0:mode=0;name=\"Feiertag\",1:mode=1;name=\"Urlaub\"`
- mode
  - current operating mode of the daytimer
- override
  - the remaining time of the time
- value
  - current value, 0 or 1 digital and a value for analog
- entriesAndDefaultValue
  - daytimer event with entries
  - a default value (used only for analog)
- resetActive
  - stays active as long as the reset input of the daytimer is active.
  - Since Config 9.0
- needsActivation
  - Only available if the control needs to be activated

## Commands

- `pulse`
  - activates the new value if an entry needs activation
- `default`
  - changes the default value in the analog daytimer
  - e.g. `default/8`
- `startOverride`
  - starts the timer with a new value
  - e.g. `startOverride/{value}/{howLongInSecs}`
- `stopOverride`
  - stops the timer
- `set`
  - change entries of the daytimer
  - `set/{numberOfEntries}/{entry}/{entry}/…`
  - `{entry} = {mode};{fromMin};{toMin};{needsActivation};{valueOfEntry}`
    - valueOfEntry will always be "0" in digital daytimers, or left out. Digital daytimers outputs are "On" as long as an entry exists.
    - from and to are to be given as minutes since midnight.
- `modeslist`
  - operating modes list sorted by the priority, on the end all weekdays from 3-9
  - `7,1,2,3,4,5,6,7,8,9`

## Intelligent Room Controller Daytimer v2

Available since Miniserver 10.0.

The daytimer used in the Intelligent Room Controller v2 is an analog daytimer where the entry values identify the target temperature (identified by the temperature id, e.g. Comfort Temperature, Building Protection). This control inherits states and details from the Daytimer.

### Manual Temperature Range in Schedule

**New Since Config xx.xx.xx**

Until now, the daytimer-entry values 0, 1, or 2 indicated which temperature mode is active.

In order to support custom temperatures, entry values can now carry a custom temperature which also defines in which mode the IRC should operate to reach it (heating and cooling, heating only, cooling only). The following steps go into detail on how to identify those entries and extract the contained information:

```
UINT32 nVal = (UINT32) dVal

BYTE cMode = nVal & 0xFF              → erstes Byte ist der Modus

INT16 nTemp = (int16)(nVal >> 8)      → nächste 2 Byte: Target * 10
```

Example: 22.5°C with heating only.

1. Cast the entry's value to a uint32 (it is transferred as a double)
   - Double: 57648.0
   - UInt32: 57648
   - Binary: `0000 0000 0000 0000 1110 0001 0011 0000`
2. If the 5th bit is set, the value contains a custom temperature and whether heating and/or cooling is allowed.
   - Binary: `0011 0000`
3. Heating or Cooling Mode must be defined with bits 6-7.
   - Bit 6 set = Heating allowed (Binary: `0011 0000`)
   - Bit 7 set = Cooling allowed (Binary: `0101 0000`)
   - Both bits set = Heating and Cooling allowed (Binary: `0111 0000`)
4. Omit the first 8 bits and extract the next 16 bits.
   - Binary: `0000 0000 1110 0001`
5. These 16 bits represent the target temperature in INT16 format with a factor of 10.
   - Binary: `0000 0000 1110 0001`
   - INT16 value: 225
   - Target temperature: 22.5°C

### Commands

- `set`
  - set the calendar entries
- `modeslist`
  - operating modes list

## Intelligent Room Controller Daytimer

The daytimers used in the Intelligent Room Controller are analog daytimers where the entry values identify the target temperature (identified by the temperature id, e.g. Comfort Temperature, Empty House). This control inherits states and details from the Daytimer.

### Commands

- `setc`
  - change entries of the cooling daytimer
- `set`
  - for heating daytimer
- `modeslistc`
  - operating modes list for the cooling daytimer; modeslist for heating daytimer

## Pool Daytimer

A pool daytimer is an analog daytimer where the analog value identifies what cycle (e.g. Backwash, Filter) is used while the entry is active. This control inherits states and details from the Daytimer.
