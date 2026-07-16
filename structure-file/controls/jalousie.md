# Jalousie

Models a Loxone Jalousie (blinds/shutters/awning) control — position and slat orientation states, automatic-mode/safety states, and manual movement and end-position-adjustment commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| isAutomatic | Details | If this is an Jalousie with Automatic (automatic blinds, automatic blinds |
| animation | Details | The animation type of the JalousieControl |
| availableModes | Details | ConfigMode, not documented. |
| type | Details | subtype of control |
| up | States | Jalousie is moving up |
| down | States | Jalousie is moving down |
| position | States | The position of the Jalousie, a number from 0 to 1 |
| shadePosition | States | The orientation of the slats (important only for animation 0 = blinds), a |
| safetyActive | States | Only used by ones with Automatic, this represents the safety shutdown |
| autoAllowed | States | Only used by ones with Automatic |
| autoActive | States | Only used by ones with Automatic |
| locked | States | Only used by ones with Automatic, this represents the output QI in Loxone |
| hasEndposition | States | ConfigMode, not documented. |
| mode | States | ConfigMode, not documented. |
| learningStep | States | ConfigMode, not documented. |
| infoText | States | informs e.g. on what caused the locked state, or what did cause the safety to |
| deviceState | States | State of used device (0 - no device, 1 - offline, 2 - online) |
| targetPosition | States | Blind target position (0 = upper position, 1 = lower position) |
| targetPositionLamelle | States | Slats target position (0 = horizontal, 1 = vertical) |
| adjustingEndPos | States | Contains the Bitmask when Adjusting the End-Position is active |
| up | Commands | Sends an Up command to the Jalousie, as long as no UpOff or other direction |
| UpOff | Commands | Sends an UpOff command to the Jalousie, this will stop the up motion of the |
| down | Commands | Sends an Down command to the Jalousie, as long as no DownOff or other |
| DownOff | Commands | Sends an DownOff command to the Jalousie, this will stop the down motion |
| FullUp | Commands | Triggers a full up motion |
| FullDown | Commands | Triggers a full down motion |
| shade | Commands | Shades the Jalousie to the perfect position |
| auto | Commands | Enables the Automatic of the Jalousie (if the control supports it) |
| NoAuto | Commands | This disables the Automatic mode for the Jalousie (if the control supports it) |
| manualPosition/{targetPosition} | Commands | when received, the jalousie will move to the targetPosition provided |
| manualLamelle/{targetPosition} | Commands | when received, the slats will rotate to this position |
| manualPosBlind/{targetPosition}/{targetLamellePosition} | Commands | combination of manualPosition and manualLamelle |
| stop | Commands | immediately stops the position, remains in current position |
| setAdjustingEndPos/{0/1} | Commands | Used to activate end position adjustment mode. Activating the mode is |
| endPosAdjustment/{outputBitmask}. | Commands | Only allowed, when adjustingEndPos is active, which in turn can be activated |

## Covered Config Items

- Blinds
- Automatic blinds
- Automatic blinds integrated
- Roof Window Shading

## Details

- isAutomatic
  - If this is an Jalousie with Automatic (automatic blinds, automatic blinds integrated)
- animation
  - The animation type of the JalousieControl
    - 0 = Blinds
    - 1 = Shutters
    - 2 = Curtain both sides
    - 3 = Not supported
    - 4 = Curtain Left
    - 5 = Curtain Right
- availableModes
  - ConfigMode, not documented.
- type
  - subtype of control
    - 348: AutoJalousie
    - 502: Roof Shade

## States

- up
  - Jalousie is moving up
- down
  - Jalousie is moving down
- position
  - The position of the Jalousie, a number from 0 to 1
    - Jalousie upper position = 0
    - Jalousie lower position = 1
- shadePosition
  - The orientation of the slats (important only for animation 0 = blinds), a number from 0 to 1
    - horizontal slats = 0
    - vertical slats (fully shaded) = 1
- safetyActive
  - Only used by ones with Automatic, this represents the safety shutdown
- autoAllowed
  - Only used by ones with Automatic
- autoActive
  - Only used by ones with Automatic
- locked
  - Only used by ones with Automatic, this represents the output QI in Loxone Config. Overrules the safetyActive, as not even for moving to the safety position is allowed.
- hasEndposition
  - ConfigMode, not documented.
- mode
  - ConfigMode, not documented.
- learningStep
  - ConfigMode, not documented.
- infoText
  - informs e.g. on what caused the locked state, or what did cause the safety to become active.
  - available since Miniserver 9.0
- deviceState
  - State of used device (0 - no device, 1 - offline, 2 - online)
  - available since Miniserver 11.3
- targetPosition
  - Blind target position (0 = upper position, 1 = lower position)
  - available since Miniserver 11.3
- targetPositionLamelle
  - Slats target position (0 = horizontal, 1 = vertical)
  - available since Miniserver 11.3
- adjustingEndPos
  - Contains the Bitmask when Adjusting the End-Position is active
  - Bits are described in Command “endPosAdjustment”

## Commands

- up
  - Sends an Up command to the Jalousie, as long as no UpOff or other direction command has been sent the Jalousie will go UP
- UpOff
  - Sends an UpOff command to the Jalousie, this will stop the up motion of the Jalousie
- down
  - Sends an Down command to the Jalousie, as long as no DownOff or other direction command has been sent the Jalousie will go Down
- DownOff
  - Sends an DownOff command to the Jalousie, this will stop the down motion of the Jalousie
- FullUp
  - Triggers a full up motion
- FullDown
  - Triggers a full down motion
- shade
  - Shades the Jalousie to the perfect position
- auto
  - Enables the Automatic of the Jalousie (if the control supports it)
- NoAuto
  - This disables the Automatic mode for the Jalousie (if the control supports it)
- `manualPosition/{targetPosition}`
  - when received, the jalousie will move to the targetPosition provided
  - targetPosition
    - 0 = fully open
    - 100 = fully closed
- `manualLamelle/{targetPosition}`
  - when received, the slats will rotate to this position
    - 0 = horizontal
    - 100 = vertical (user facing edge higher than window facing edge)
- `manualPosBlind/{targetPosition}/{targetLamellePosition}`
  - combination of manualPosition and manualLamelle
- stop
  - immediately stops the position, remains in current position
- `setAdjustingEndPos/{0/1}`
  - Used to activate end position adjustment mode. Activating the mode is required to be able to use “endPosAdjustment”
  - Requires expert mode permission.
    - 0 = off, both the up and down output turn off and the shading is back to normal operation
    - 1 = on, the command “endPosAdjustment” can be used to activate the up and down outputs.
  - The adjust mode has to be kept alive, by resending it every 5000ms
    - Otherwise, the adjust mode will be disabled and the outputs will turn off 15000ms (15s) after the last command.
- `endPosAdjustment/{outputBitmask}`
  - Only allowed, when adjustingEndPos is active, which in turn can be activated using the “setAdjustingEndPos”-Command
  - Bits
    - 0x00 → Up & Down off
    - 0x01 → Down output on
    - 0x02 → Up output on
  - Active output commands must be repeated each 200ms, otherwise, the outputs will turn off after 600ms (safety precaution)
  - Examples
    - `endPosAdjust/0` → both outputs are off
    - `endPosAdjust/1` → up output is on
    - `endPosAdjust/2` → down output is on
    - `endPosAdjust/3` → up and down outputs are on
