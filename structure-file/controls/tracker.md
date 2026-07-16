# Tracker

Control type that records a history of text-log entries returned by the Miniserver, used as a subcontrol for logging events (e.g. Wallbox2 charging sessions).

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| maxEntries | Details | maximal count of entries returned by the miniserver |
| entries | States | entries returned from the miniserver as string |

## Covered Config Items

- Tracker

## Details

- `maxEntries`
  - maximal count of entries returned by the miniserver

## States

- `entries`
  - entries returned from the miniserver as string
  - entries are separated by a pipe symbol "|"
  - Hex character "\x14" indicates a new line
