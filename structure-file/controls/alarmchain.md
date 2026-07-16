# AlarmChain

Models a Loxone Alarm Sequence block — tracks the currently active and next-escalating alarm level/text, with a Tracker subcontrol for history.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| activeAlarmType | States | Bitmap |
| nextAlarmLevelAt | States | Seconds since 2009 when the next level will be escalated to |
| activeAlarmText | States | Json array with zero to two elements, describing the currently active alarm |
| nextAlarmText | States | The text describing the next alarm Sequence |
| iterationCount | States | Counts how many iterations have already been made |
| quit | Commands | Acknowledge the alarm (quit the alarm) |
| Tracker | Commands | *(no description in source)* |

## Covered Config Items

- Alarm Sequence

## States

- activeAlarmType:
  - Bitmap
    - 0: Inactive
    - 1: Acknowledged
      - user has quitted the alarm
    - 2: Alarm
      - Equals Input “A” of the AlarmSequence block
    - 4: Urgent Alarm
      - Equals Input “AU” of the AlarmSequence block
    - 8: EMS Alarm
      - Equals Input “AEs” of the AlarmSequence block
- nextAlarmLevelAt:
  - Seconds since 2009 when the next level will be escalated to
  - null if there is no next level
- activeAlarmText:
  - Json array with zero to two elements, describing the currently active alarm sequence. Can be an empty string at startup
- nextAlarmText:
  - The text describing the next alarm Sequence
  - empty if there is no next alarm
- iterationCount:
  - Counts how many iterations have already been made

## Commands

- `quit`
  - Acknowledge the alarm (quit the alarm)

## Subcontrol

- Tracker
