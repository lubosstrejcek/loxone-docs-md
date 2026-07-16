# MailBox

Models a Loxone Paketsafe/mailbox device — device type, packet/mail arrival states, and notification-control commands.

Available Since 10.5.1.14

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| deviceType | Details | 0 -> no device |
| notificationsDisabledInput | States | State of the notifications disabled input |
| packetReceived | States | State if a packet has been received |
| mailReceived | States | State if mail has been received |
| disableEndTime | States | UTC timestamp until the notifications are disabled in seconds since 2009 |
| Tracker | States | Commands |
| confirmPacket | Commands | Confirm receive of a packet |
| confirmMail | Commands | Confirm receive of mail |
| disableNotifications/[seconds] | Commands | Disable the notifications for x seconds |

## Covered Config Items

- Paketsafe

## Details

- `deviceType`
  - 0 -> no device
  - 1 -> Air device
  - 2 -> Tree device

## States

- `notificationsDisabledInput`
  - State of the notifications disabled input
- `packetReceived`
  - State if a packet has been received
- `mailReceived`
  - State if mail has been received
- `disableEndTime`
  - UTC timestamp until the notifications are disabled in seconds since 2009

## Subcontrol

- Tracker

## Commands

- `confirmPacket`
  - Confirm receive of a packet
- `confirmMail`
  - Confirm receive of mail
- `disableNotifications/[seconds]`
  - Disable the notifications for x seconds
  - 0 seconds for cancelling timer
