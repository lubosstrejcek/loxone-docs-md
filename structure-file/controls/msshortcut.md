# MsShortcut

Models a shortcut/link to another Miniserver (including Trust Link setups), exposing its address details.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| trust | Details | Boolean – True when its a Trust Link |
| serialNr | Details | Serial number of the Miniserver |
| localUrl | Details | Local address of the Miniserver |
| remoteUrl | Details | Remote address of the Miniserver |

## Covered Config Items

- Miniserver Shortcut

## Details

- `trust`
  - Boolean - True when its a Trust Link
  - Get the address in this case from the Trust Link API
- `serialNr`
  - Serial number of the Miniserver
- `localUrl`
  - Local address of the Miniserver
  - Only when not a Trust Miniserver
- `remoteUrl`
  - Remote address of the Miniserver
  - Only when not a Trust Miniserver
