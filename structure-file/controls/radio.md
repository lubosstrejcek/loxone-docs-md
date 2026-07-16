# Radio

Models a Radio Button block (8x or 16x) — mutually-exclusive output selection with an optional "all off" state.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| allOff | Details | the name shown when no output is selected |
| outputs | Details | set of output names with their ID as key. (1 - 16) |
| activeOutput | States | ID of the currently active output. |
| reset | Commands | Deselects the currently selected ID, changes activeOutput to 0 |
| ID | Commands | Simply sending an ID will activate the corresponding output & change |
| next | Commands | Select the next output. Respects the ‘Sk0’ parameter |
| prev | Commands | Select the previous output. Respects the ‘Sk0’ parameter |

## Covered Config Items

- Radio buttons (8x)
- Radio buttons (16x)

## Details

- `allOff`
  - the name shown when no output is selected
  - Empty string if selecting neither one of the outputs is not an option
- `outputs`
  - set of output names with their ID as key (1 - 16)
  - there might be missing IDs (e.g.: 1,2,5,8 is a valid set of IDs)

## States

- `activeOutput`
  - ID of the currently active output
  - 0 means no output is selected, show "All Off" (if available)

## Commands

- `reset`
  - Deselects the currently selected ID, changes activeOutput to 0
- `ID`
  - Simply sending an ID will activate the corresponding output & change activeOutput
  - Send '1' for the first output
  - 0 cannot be selected directly, only via 'reset'
- `next`
  - Select the next output. Respects the 'Sk0' parameter
  - Since 13.3.1.10
- `prev`
  - Select the previous output. Respects the 'Sk0' parameter
  - Since 13.3.1.10
