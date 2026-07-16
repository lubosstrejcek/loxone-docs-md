# InfoOnlyDigital

Models a virtual digital state - a single read-only on/off value with configurable text, image, and color per state.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| text | Details | on text if the value is 1 |
| image | Details | uuid of the “on”-image |
| color | Details | text color if the value is 1 |
| active | States | the current value of the virtual state |

## Covered Config Items

- Virtual state

## Details

- `text`
  - `on`
    - on text if the value is 1
  - `off`
    - off text if the value is 0
- `image`
  - `on`
    - uuid of the "on"-image
  - `onColor`
    - Color of the image. Fill the On image with this color if possible
    - Since 13.1
  - `off`
    - uuid of the "off"-image
  - `offColor`
    - Color of the image. Fill the Off image with this color if possible
    - Since 13.1
- `color`
  - `on`
    - text color if the value is 1
  - `off`
    - text color if the value is 0

## States

- `active`
  - the current value of the virtual state
