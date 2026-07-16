# ColorPickerV2

Models a Loxone ColorPickerV2 — RGB, tunable-white, and daylight-sequence color control, used as a subcontrol of the LightControllerV2.

This control type only appears as subcontrol of the LightControllerV2.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| TWMin | Details | Lowest color-temperature supported |
| TWMax | Details | Highest color-temperature supported |
| pickerType | Details | Color-picker type |
| pickerType | Details | Rgb for RGB Pickers |
| color | States | The color as a string in the text property of the returned JSON |
| sequence | States | an JSON-Object containing the description of a sequence |
| sequenceColorIdx | States | -1 if the sequence isn’t active |
| setFav/{favColorIdx}/{color} | Commands | Sets the favorite color |
| setFavSequence/{sequenceIdx}/{duration_seconds}/{colro_n...} | Commands | sequenceIdx |
| setSequence/{duration_seconds}/{color_n...}/{startIdx} | Commands | duration_second |
| setBrightness/{value} | Commands | updates the sequencers brightness. |
| hsv({hue},{saturation},{value}) | Commands | sets a certain color, using HSV representation |
| temp({brightness},{temperature}) | Commands | sets a light with a certain color. (warm white, cold white) |
| daylight({brightness}) | Commands | Available since version 13.0 |
| daylighttype({type}) | Commands | Set direct/indirect daylight type for this channel |

## Details

- TWMin
  - Lowest color-temperature supported
  - e.g. 2700[K]
  - Available since 15.0 (default: 2700)
- TWMax
  - Highest color-temperature supported
  - e.g. 8500[K]
  - Available since 15.0 (default: 6500)
- pickerType
  - Color-picker type
  - Rgb/Lumitech
    - Support color temperature + RGB
  - TunableWhite
    - Support only color temperature
  - Rgb for RGB Pickers
  - Lumitech for Lumitech Pickers
  - TunableWhite: no RGB support, only light-temperature

## States

- color
  - The color as a string in the text property of the returned JSON
  - `hsv(0,100,100)` for RGB Values
  - `temp(100,4483)` for color temperatures (brightness, kelvin)
- sequence
  - an JSON-Object containing the description of a sequence
  - colors
    - An array of colors that will be iterated while being active
    - z.B.: `["hsv(0,100,100)", "hsv(100,100,100)", "hsv(200,100,100)"]`
  - interval
    - seconds how long it takes until one color changes to the next color.
    - between 60s and 3600
  - type
    - Available since version 13.0
    - type of sequence
    - 0: rgb
    - 2: daylight
  - mode
    - available for daylight-sequence (since version 13.0)
    - 4 = Daylight-sequence for direct lighting
    - 5 = Daylight-sequence for indirect lighting
- sequenceColorIdx
  - -1 if the sequence isn't active
  - otherwise it's the index of the active target color in the colors array of the current sequence.

## Commands

- `setFav/{favColorIdx}/{color}`
  - Sets the favorite color
    - favColorIdx
      - The index of the color in the favoriteColors array
      - A new entry is created if the value already exists
      - Value is updated if it already exists
    - color
      - Either an HSV or an lumitech color string
        - `hsv(0,100,100)` for RGB Values
        - `temp(100,4483)` for brightness/colortemp
      - favorite color is deleted if color is empty
- `setFavSequence/{sequenceIdx}/{duration_seconds}/{color_n...}`
  - sequenceIdx
    - Index of Sequence array in GlobalStates
  - duration_seconds
    - duration in seconds
  - color_n / Maximal 6
    - Colors separated by `/`
- `setSequence/{duration_seconds}/{color_n...}/{startIdx}`
  - duration_second
    - duration in seconds
  - color_n / Maximal 6
    - Color separated by `/`
  - startIdx
    - Start index of the sequence
    - -1 if the position in the sequence should not be modified.
- `setBrightness/{value}`
  - updates the sequencers brightness.
- `hsv({hue},{saturation},{value})`
  - sets a certain color, using HSV representation
- `temp({brightness},{temperature})`
  - sets a light with a certain color. (warm white, cold white)
- `daylight({brightness})`
  - Available since version 13.0
- `daylighttype({type})`
  - Set direct/indirect daylight type for this channel
  - Available since version 15.1
  - Types: 4 (direct), 5 (indirect)
