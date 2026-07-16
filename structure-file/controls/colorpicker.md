# ColorPicker

Models a Loxone ColorPicker — RGB/Lumitech color selection with favorites, always used as a subcontrol of the LightController.

This control type only appears as subcontrol of the LightController.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| pickerType | Details | Rgb for RGB Pickers |
| color | States | The color as a string in the text property of the returned JSON |
| favorites | States | The favorites colors in the text property of the returned JSON |
| on | Commands | Enables the ColorPicker |
| off | Commands | Disables the ColorPicker |
| hsv(hue, sat, val) | Commands | set a new HSV color |
| lumitech(brigthness,kelvin) | Commands | set a new color temperature, only supported for Lumitech Pickers |
| setfav/{favIndex}/{color} | Commands | favIndex |

## Details

- pickerType
  - Rgb for RGB Pickers
  - Lumitech for Lumitech Pickers

## States

- color
  - The color as a string in the text property of the returned JSON
  - `hsv(0,100,100)` for RGB Values
  - `lumitech(100,4483)` for Lumitech Values
- favorites
  - The favorites colors in the text property of the returned JSON
  - An array of either hsv or lumitech colors

## Commands

- `on`
  - Enables the ColorPicker
- `off`
  - Disables the ColorPicker
- `hsv(hue, sat, val)`
  - set a new HSV color
- `lumitech(brigthness,kelvin)`
  - set a new color temperature, only supported for Lumitech Pickers
- `setfav/{favIndex}/{color}`
  - favIndex
    - The index of the favorit (1 - 4)
  - color
    - Either an HSV or an lumitech color string
      - `hsv(0,100,100)` for RGB Values
      - `lumitech(100,4483)` for Lumitech Values
