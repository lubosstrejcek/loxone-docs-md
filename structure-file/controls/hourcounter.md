# Hourcounter

Models a Loxone Maintenance Counter — tracks active runtime toward a maintenance interval and reports overdue status.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| total | States | total number of seconds the counter has been active so far |
| remaining | States | how many seconds left until the next maintenance is required |
| lastActivation | States | the timestamp (in seconds) when the counter was activated the last time. |
| overdue | States | 0 if not overdue, otherwise maintenance is required |
| maintenanceInterval | States | seconds until the next maintenance |
| stateUnit | States | desired output unit on the UI (state values remain in seconds!) |
| active | States | 0/1, whether or not the counter is currently active |
| overdueSince | States | seconds since the maintainanceInterval was exceeded |
| reset | Commands | will cause a reset of the following values |
| resetAll | Commands | like reset, but also sets |

## Covered Config Items

- Maintenance counter

## States

- total
  - total number of seconds the counter has been active so far
- remaining
  - how many seconds left until the next maintenance is required
  - 0 if required or overdue
- lastActivation
  - the timestamp (in seconds) when the counter was activated the last time.
  - updated on each new activation
- overdue
  - 0 if not overdue, otherwise maintenance is required
- maintenanceInterval
  - seconds until the next maintenance
- stateUnit
  - desired output unit on the UI (state values remain in seconds!)
    - 0 = seconds
    - 1 = minutes
    - 2 = hours
    - 3 = days
- active
  - 0/1, whether or not the counter is currently active
- overdueSince
  - seconds since the maintainanceInterval was exceeded
  - 0 maintenance is not required yet.

## Commands

- `reset`
  - will cause a reset of the following values
    - remaining to maintenanceInterval
    - overdue to 0
    - overdueSince to 0
- `resetAll`
  - like reset, but also sets
    - total to 0
    - lastActivation to 0
