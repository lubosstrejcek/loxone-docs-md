# NFC Code Touch

Models a Loxone NFC Code Touch access-control keypad — output/authentication configuration, code and NFC-tag inventories, access history, and code/NFC management commands.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| accessOutputs | Details | object with output names, q1-q6 |
| place | Details | optional field with the installation place string if the object has one |
| twoFactorAuth | Details | optional field, true if device requires two authentifications for |
| keyPadAuthType | Details | authentication type int |
| historyDate | States | unix timestamp in milliseconds from the latest history entry |
| codeDate | States | unix timestamp in milliseconds from the latest change of some code |
| deviceState | States | available since 10.2 |
| nfcLearnResult | States | available since 10.2 |
| keyPadAuthType | States | Available since V15.0 |
| output/{outputNr} | Commands | outputNr can be 1-6 |
| history | Commands | returns JSON array with history entry objects |
| codes | Commands | JSON array with Code objects from this keypad |
| code/create/{name}/{code}/{type}/{outputs}/{standardOutput} | Commands | creates a new code with the following properties: |
| code/create/{name}/{code}/{type}/{outputs}/{standardOutput}/{timeFrom}/{time | Commands | To} |
| code/update/{uuid}/{isActive}/{name}/{code}/{type}/{outputs}/{standardOutput} | Commands | updates the code with the following properties: |
| code/update/{uuid}/{isActive}/{name}/{code}/{type}/{outputs}/{standardOutput}/{ | Commands | timeFrom}/{timeTo} |
| code/activate/{uuid} | Commands | activates code |
| code/deactivate/{uuid} | Commands | deactivates code |
| code/delete/{uuid} | Commands | deletes the code |
| nfc/startlearn | Commands | starts a nfc learn session. Returns 423 if device is not capable of executing |
| nfc/stoplearn | Commands | stops a nfc learn session |

## Covered Config Items

- NFC Code Touch

## Details

- `accessOutputs`
  - object with output names, q1-q6
  - if output isn't used, it isn't listed
- `place`
  - optional field with the installation place string if the object has one
  - available since 10.2
- `twoFactorAuth`
  - optional field, true if device requires two authentifications for access
  - available since 10.3
- `keyPadAuthType`
  - authentication type int
  - available since v 13.2
  - Deprecated since v 15.0
  - 0 = 2FA
  - 1 = Code or Nfc
  - 2 = Nfc
  - 3 = Code

## States

- `historyDate`
  - unix timestamp in milliseconds from the latest history entry
  - is 0 if no history exists
  - reload the history if this updates
- `codeDate`
  - unix timestamp in milliseconds from the latest change of some code
  - the codes has changed, reload them
- `deviceState`
  - available since 10.2
  - `bitmap`: determines if the linked device has the capability to learn nfc tags
    - bit 0: offline
    - bit 1: dummy
    - bit 2: nfc unavailable (battery powered air device)
- `nfcLearnResult`
  - available since 10.2
  - json array with nfc objects
  - nfc structure:
    - `name` - name of nfc tag, or 0
    - `id` - Tag Id, always given
      - In case of error:
        - `00 00 00 00 00 00 00 00 E8` read error
        - `00 00 00 00 00 00 00 00 EE` authentication error
        - `00 00 00 00 00 00 00 00 EF` init error
        - `00 00 00 00 00 00 00 00` init error (for backwards compatibility)
    - `userUuid` - uuid of the user this is linked to, or 0
    - `deviceUuid` - uuid of a nfc code touch this is linked to, or 0
- `keyPadAuthType`
  - Available since V15.0
  - 0 = 2FA
  - 1 = Code or Nfc
  - 2 = Nfc
  - 3 = Code
  - 4 = OCPP

## Commands

- `output/{outputNr}`
  - outputNr can be 1-6
  - sends an impulse to the specific output
  - Code 423
    - user is not permitted at the moment
- `history`
  - returns JSON array with history entry objects
  - entry structure:
    - `ts`
      - unix timestamp in utc
    - `output`
      - 1-6 for standard operation
      - 1-9999 with additional preselection enabled
      - 0 for first factor of two factor authentication
        - available since 10.3
      - -1 for denied access
    - `type`
      - int, 0-11
      - 0 = code (can be associated with one user)
      - 1 = code (with name)
      - 2 = code (ambiguous, used from multiple users)
      - 3 = nfc (can be associated with one user)
      - 4 = nfc (with name)
      - 5 = nfc (ambiguous, used from multiple users)
      - 6 = via app
      - 7 = denied code
      - 8 = denied NFC Tag
      - 9 = denied app access attempt
      - 10 = allowed external (available since V15.1)
      - 11 = denied external (available since V15.1)
      - 12 = keycode disabled
      - 13 = nfc disabled
    - `user`
      - string, optional, name of user (if type is 0, 3, 6, 10, 11)
      - if user of trust member, trust member name
    - `description`
      - string optional
        - if type 1: name of code
        - if type 3 or 4: name of tag
    - `extMedium`
      - Only for types 10 and 11
      - optional, e.g. "Card" or "OCPP-ID" or "NFC Tag"
    - `extAuthority`
      - Only for types 10 and 11
      - e.g. "Server", "Charging Station Management"
- `codes`
  - JSON array with Code objects from this keypad
  - Code structure:
    - `uuid`
      - string
    - `name`
      - string
    - `isActive`
      - boolean, if code is currently active
    - `isEmpty`
      - boolean, if code is not yet given
    - `type`
      - int, 0-5
      - 0 = permanent code
      - 1 = one-time code
      - 2 = time-dependent code
      - 3 = valid until code
        - available since v 13.2
      - 4 = valid from code
        - available since v 13.2
      - 5 = deactivated code
        - available since v 13.2
    - `outputs`
      - permitted outputs this code can be used for
      - bitmask
        - 1 = q1, 2 = q2, 3 = q1+q2, 4 = q3, 5 = q1+q3, 6 = q2+q3...
    - `standardOutput`
      - int, 1-6
    - `timeFrom`
      - optional, if type is 2
      - unix timestamp in utc
    - `timeTo`
      - optional, if type is 2
      - unix timestamp in utc
- `code/create/{name}/{code}/{type}/{outputs}/{standardOutput}`
  - creates a new code with the following properties:
  - `name`
    - string, URIComponent encoded
  - `code`
    - string (numeric)
  - `type`
    - int, 0-2 (see Code structure above)
  - `outputs`
    - bitmask (see Code structure above)
  - `standardOutput`
    - int, 1-6
- `code/create/{name}/{code}/{type}/{outputs}/{standardOutput}/{timeFrom}/{timeTo}`
  - same as previous command but for codes with type 2:
  - `timeFrom`
    - unix timestamp in utc
  - `timeTo`
    - unix timestamp in utc
- `code/update/{uuid}/{isActive}/{name}/{code}/{type}/{outputs}/{standardOutput}`
  - updates the code with the following properties:
  - `uuid`
    - string, code uuid
  - `isActive`
    - true/false, if the code should be activated or deactivated
  - `code`
    - code or -1 if code does not change
- `code/update/{uuid}/{isActive}/{name}/{code}/{type}/{outputs}/{standardOutput}/{timeFrom}/{timeTo}`
  - updates the code with the following properties:
  - `timeFrom`
  - `timeTo`
- `code/activate/{uuid}`
  - activates code
- `code/deactivate/{uuid}`
  - deactivates code
- `code/delete/{uuid}`
  - deletes the code
- `nfc/startlearn`
  - starts a nfc learn session. Returns 423 if device is not capable of executing the command (device offline, not configured or battery powered). Returns 500 in every other error case (User not admin, user has no visu pwd…)
  - available since 10.2
- `nfc/stoplearn`
  - stops a nfc learn session
  - available since 10.2
