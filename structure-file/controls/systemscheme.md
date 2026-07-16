# SystemScheme

Models a visualization block that displays a scheme image with references to other controls overlaid on it.

Available since 11.0

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| imagePath | Details | Path to the image to be shown in this block (Path → uuid from the control) |
| imageVersion | Details | Version that can be used to detect image change |
| mainControl | Details | Uuid of control that should be displayed on overview |
| schemeSize | Details | how much space will the scheme require (the image might be larger/smaller |
| controlReferences | Details | which controls are being referenced and how/where to show them |

## Covered Config Items

- SystemScheme

## Details

- `imagePath`
  - Path to the image to be shown in this block (Path → uuid from the control)
- `imageVersion`
  - Version that can be used to detect image change
- `mainControl`
  - Uuid of control that should be displayed on overview
- `schemeSize`
  - how much space will the scheme require (the image might be larger/smaller and needs to be scaled)
  - Object, containing width and height attribute
- `controlReferences`
  - which controls are being referenced and how/where to show them
  - each object within the array contains the following attributes:
    - `uuidAction`
      - the uuid of the referenced control. The control might not be available within the structure file due to permission restrictions.
    - `pos`
      - position which the displayed control needs to be centered to
      - Object, containing the x and y position.
