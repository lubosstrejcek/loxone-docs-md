# Remote

Models a remote-control style keypad (e.g. a media controller) that sends discrete button-press commands and can switch between configured modes.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| favoritePad | Details | 0 = D-Pad should be initially visible |
| modeList | Details | Object with the modes (usedButtons are currently not used!) |
| timeout | States | The timeout in milliseconds |
| mode | States | The key for the current mode (The key is for the modeList) |
| active | States | Will be true if the Miniserver is sending the commands for switching the |
| mode/{modeID} | Commands | This enables the mode with the given ID |
| on | Commands | This enables the AQp (Power) output |
| off | Commands | This disables the AQp (Power) output |
| mute | Commands | Represents the Mute Button |
| play | Commands | Represents the Play Button |
| pause | Commands | Represents the Pause Button |
| stop | Commands | Represents the Stop Button |
| rewind | Commands | Represents the Rewind Button |
| previous | Commands | Represents the Previous Button |
| next | Commands | Represents the Next Button |
| forward | Commands | Represents the Forward Button |
| menu | Commands | Represents the Menu Button |
| info | Commands | Represents the Info Button |
| exit | Commands | Represents the Exit Button |
| guide | Commands | Represents the Guide Button |
| volplus | Commands | Represents the press of the Volume Plus Button |
| volminus | Commands | Represents the press of the Volume Minus Button |
| volplusoff | Commands | Represents the release of the Volume Plus Button |
| volminusoff | Commands | Represents the release of the Volume Minus Button |
| prgplus | Commands | Represents the press of the Program Plus Button |
| prgminus | Commands | Represents the press of the Program Minus Button |
| prgplusoff | Commands | Represents the release of the Program Plus Button |
| prgminusoff | Commands | Represents the release of the Program Minus Button |
| return | Commands | Represents the Return Button |
| btnred | Commands | Represents the Red Button |
| btnblue | Commands | Represents the Blue Button |
| btnyellow | Commands | Represents the Yellow Button |
| btngreen | Commands | Represents the Green Button |
| dirok | Commands | Represents the D-Pad OK Button |
| dirup | Commands | Represents the press of the D-Pad Up Button |
| dirupoff | Commands | Represents the release of the D-Pad Up Button |
| dirdown | Commands | Represents the press of the D-Pad Down Button |
| dirdownoff | Commands | Represents the release of the D-Pad Down Button |
| dirleft | Commands | Represents the press of the D-Pad Left Button |
| dirleftoff | Commands | Represents the release of the D-Pad Left Button |
| dirright | Commands | Represents the press of the D-Pad Right Button |
| dirrightoff | Commands | Represents the release of the D-Pad Right Button |
| num{x} | Commands | This sends the number “x”, “x” goes from 0-9 |
| number/{x} | Commands | This sends the number “x”, “x” can be any positive number |
| reset | Commands | turns off all devices of the current mode & changes to mode 0 (= no mode |

## Covered Config Items

- Media controller

## Details

- `favoritePad`
  - 0 = D-Pad should be initially visible
  - 1 = Number-Pad should be initially visible
- `modeList`
  - Object with the modes (usedButtons are currently not used!)
    - `{ "1": { "name": "Mode One", "usedButtons": []}}`

## States

- `timeout`
  - The timeout in milliseconds
- `mode`
  - The key for the current mode (The key is for the modeList)
  - 0 means "no mode selected" = all off.
- `active`
  - Will be true if the Miniserver is sending the commands for switching the modes or power on
  - since Config 8.0

## Commands

- `mode/{modeID}`
  - This enables the mode with the given ID
  - cannot select mode "0" - use reset for that.
- `on`
  - This enables the AQp (Power) output
- `off`
  - This disables the AQp (Power) output
- `mute`
  - Represents the Mute Button
- `play`
  - Represents the Play Button
- `pause`
  - Represents the Pause Button
- `stop`
  - Represents the Stop Button
- `rewind`
  - Represents the Rewind Button
- `previous`
  - Represents the Previous Button
- `next`
  - Represents the Next Button
- `forward`
  - Represents the Forward Button
- `menu`
  - Represents the Menu Button
- `info`
  - Represents the Info Button
- `exit`
  - Represents the Exit Button
- `guide`
  - Represents the Guide Button
- `volplus`
  - Represents the press of the Volume Plus Button
- `volminus`
  - Represents the press of the Volume Minus Button
- `volplusoff`
  - Represents the release of the Volume Plus Button
- `volminusoff`
  - Represents the release of the Volume Minus Button
- `prgplus`
  - Represents the press of the Program Plus Button
- `prgminus`
  - Represents the press of the Program Minus Button
- `prgplusoff`
  - Represents the release of the Program Plus Button
- `prgminusoff`
  - Represents the release of the Program Minus Button
- `return`
  - Represents the Return Button
- `btnred`
  - Represents the Red Button
- `btnblue`
  - Represents the Blue Button
- `btnyellow`
  - Represents the Yellow Button
- `btngreen`
  - Represents the Green Button
- `dirok`
  - Represents the D-Pad OK Button
- `dirup`
  - Represents the press of the D-Pad Up Button
- `dirupoff`
  - Represents the release of the D-Pad Up Button
- `dirdown`
  - Represents the press of the D-Pad Down Button
- `dirdownoff`
  - Represents the release of the D-Pad Down Button
- `dirleft`
  - Represents the press of the D-Pad Left Button
- `dirleftoff`
  - Represents the release of the D-Pad Left Button
- `dirright`
  - Represents the press of the D-Pad Right Button
- `dirrightoff`
  - Represents the release of the D-Pad Right Button
- `num{x}`
  - This sends the number "x", "x" goes from 0-9
    - Example: "num1" for number 1
- `number/{x}`
  - This sends the number "x", "x" can be any positive number
    - Example: "number/18" for number 18
- `reset`
  - turns off all devices of the current mode & changes to mode 0 (= no mode active)
  - available since Miniserver 8.0
