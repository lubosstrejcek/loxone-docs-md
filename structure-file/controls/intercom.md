# Intercom

Models a Loxone Door Controller intercom (v1) — device/video/audio info, bell state, and the command to answer a ringing bell.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| deviceType | Details | 0 = Custom/Unknown |
| videoInfo | Details | An empty object for legacy reasons |
| audioInfo | Details | An empty object for legacy reasons |
| The content of videoInfo and audioInfo have been moved to securedDetails in | Details | Version 8.1 |
| lastBellEventImages | Details | true if the Miniserver does store images for the last bell event entries. |
| showBellImage | Details | Bool |
| videoInfo | Details | alertImage |
| audioInfo | Details | the host portion for making a sip-call |
| bell | States | 0 = not ringing. |
| lastBellEvents | States | Text containing the timestamps for each bell-activity that wasn’t answered. |
| version | States | Loxone Intercoms only - text containing the currently installed firmware |
| lastBellTimestamp | States | Timestamp during ringing when ringing started |
| answer | Commands | Will deactivate the bell. |
| 0-3 Outputs of type Pushbutton | Commands | since 8.0 outputs can handle a ‘pulse’ command. It was ignored in earlier |

## Covered Config Items

- Door Controller

## Details

- deviceType
  - 0 = Custom/Unknown
  - 1 = Loxone Intercom
  - 2 = Loxone Intercom XL
  - available since Miniserver 8.0
- videoInfo
  - An empty object for legacy reasons
- audioInfo
  - An empty object for legacy reasons
- The content of videoInfo and audioInfo have been moved to securedDetails in Version 8.1
- lastBellEventImages
  - true if the Miniserver does store images for the last bell event entries.
  - false or missing if it does not.
  - available since Miniserver 8.3
- showBellImage
  - Bool
  - false by default
  - true → the app shows the bell image when ringing
  - false → the app automatically starts the live stream
  - Since version 12.4.1.14

## Secured Details

- videoInfo
  - alertImage
    - an (optional) path to a still image (jpg), used to save pictures for "lastBellEvents"
  - streamUrl
    - The path to either a mjpg stream or jpg images
    - the streamUrl might contain "remoteConnect" or "cloudDNS" instead of a hostname or ip address. If so, they need to be replaced as follows:
      - cloudDNS
        - Replace it with the resolved IP of the Miniserver
      - remoteConnect
        - Replace the host and the port with the current hostname & port of the Miniserver.
        - `https://{adoptedip}.{snr}.dyndns.loxonecloud.com:{port}`
        - The Miniserver will forward the video from the camera.
        - https is mandatory in this case
  - user
  - pass
- audioInfo
  - host
    - the host portion for making a sip-call
  - user
    - the (optional) user portion for making an sip-call
  - pass
    - Loxone Intercoms only - the password to authenticate the call
    - available since Miniserver 8.0

## States

- bell
  - 0 = not ringing.
  - 1 = ringing.
- lastBellEvents
  - Text containing the timestamps for each bell-activity that wasn't answered.
  - YYYYMMDDHHMMSS, separated by a pipe
  - e.g.: "20151001074904|20151001075008|20151008171552"
  - recorded images (if available) can be accessed via `camimage/{uuidAction}/{timestamp}`
- version
  - Loxone Intercoms only - text containing the currently installed firmware versions.
- lastBellTimestamp
  - Timestamp during ringing when ringing started
  - Format: YYYYMMDDHHMMSS,
  - Same timestamp as bell image
  - From Version 12.2.9.14

## Commands

- `answer`
  - Will deactivate the bell.

## Sub-Controls

- 0-3 Outputs of type Pushbutton
  - since 8.0 outputs can handle a `pulse` command. It was ignored in earlier versions.
