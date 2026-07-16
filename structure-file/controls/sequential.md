# Sequential

Models a sequential controller that activates one of a set of configured named sequences.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| sequences | Details | JSON array containing sequence objects. |
| activeSequence | States | id of the currently active sequence |
| triggerSequence/{sequenceId} | Commands | activates the sequence with the provided id. |

## Covered Config Items

- Sequential Controller

## Details

- `sequences`
  - JSON array containing sequence objects.
  - `[{ id: 4, name: "Gustav" }, {id: 8, name: "Karl"} ]`

## States

- `activeSequence`
  - id of the currently active sequence
  - 0 = no sequence active.

## Commands

- `triggerSequence/{sequenceId}`
  - activates the sequence with the provided id.
  - id 0 means that any currently active sequence will be stopped.
