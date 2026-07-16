# TextState

Control type for a simple status display showing text, optionally paired with an icon and color.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| textAndIcon | States | TextEvent with text and icon |
| iconAndColor | States | Text state with json containing icon and icon color |

## Covered Config Items

- Status

## States

- `textAndIcon`
  - TextEvent with text and icon
- `iconAndColor`
  - Text state with json containing icon and icon color
  - `{ "icon":"Icons/xxxx-xxx-xx.svg", "color": "#45864A" }`
  - Since 13.1
