# LightControllerV2

Models a Loxone Lighting Controller V2 (mood controller) — mood/scene lists, daylight and presence configuration, mood activation/management commands, and per-light-circuit subcontrols.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| masterValue | Details | the UUID of the master brightness in the subcontrols |
| masterColor | Details | the UUID of the master rgb in the subcontrols |
| activeMoods | States | A list of mood ids that are currently active (JSON-Array) |
| moodList | States | Returns an array with JSON-Objects each containing the attributes listed |
| favoriteMoods | States | [ID1,ID12,ID4,ID5] |
| additionalMoods | States | [ID2,ID3,ID6,ID7,ID8,ID9,ID10,ID11,ID13] |
| circuitNames | States | Available since version 11.3.1.26 |
| daylightConfig | States | Available since version 13.0 |
| presence | States | Bitmask that tells if presence is allowed on the control |
| changeTo/{moodId} | Commands | This will activate the mood, other moods will be deactivated |
| addMood/{moodId} | Commands | adds the provided mood and mixes it with the other moods that are active |
| removeMood/{moodId} | Commands | deactivates the provided mood, leaves the other moods untouched. |
| moveFavoriteMood/{moodId}/{newIdx} | Commands | moves a mood within the favorite mood list |
| moveAdditionalMood/{moodId}/{newIdx} | Commands | Moves a mood within the additional mood list |
| moveMood/{moodId}/{newIdx} | Commands | Moves a mood within the mood list |
| addToFavoriteMood/{moodId} | Commands | Moves a mood to the favorite mood (last index) |
| removeFromFavoriteMood/{moodId} | Commands | Moves a mood from the favorite mood list to the additional mood list |
| learn/{moodId}/{moodName} | Commands | This learns the current output values to the given mood and overrides it if the |
| delete/{moodId} | Commands | This deletes the given mood. |
| plus | Commands | Changes to the next mood |
| minus | Commands | Changes to the previous mood |
| setmoodid/{currentID}/{newID} | Commands | changes the id of an existing mood |
| setmoodshortname/{moodId}/{new name} | Commands | Set the short name of a mood |
| setmoodname/{moodId}/{new name} | Commands | Set the name of a mood |
| setcircuitnames/{json key/value pairs} | Commands | Available since Miniserver version 11.3.1.26 |
| setdaylightconfig/{json} | Commands | available since Version 13.0 |
| presence/{on,off} | Commands | Enable/disable presence functionality |
| There is one subcontrol per light circuit attached to this block and, if available, | Commands | Master-Brightness and/or Master-Color. |
| Types of subcontrols | Commands | Dimmer: |
| Commands | Commands | setName/[new Name] |

## Covered Config Items

- Lighting Controller

## Details

- masterValue
  - the UUID of the master brightness in the subcontrols
  - will always be present.
- masterColor
  - the UUID of the master rgb in the subcontrols
  - will only be present if there are subcontrols of the type colorPicker

## States

- activeMoods
  - A list of mood ids that are currently active (JSON-Array)
- moodList
  - Returns an array with JSON-Objects each containing the attributes listed below. The position in the array reflects the list order.
  - name
    - The userfriendly name for this mood.
  - shortName
    - Short name (used e.g. for Touch Flex display)
      - Since version 12.4.2.24
  - id
    - An ID that uniquely identifies this mood (e.g. inside activeMoods) (e.g. ID1, ID2,..)
  - t5
    - whether or not this mood can be controlled with a t5 input
  - static
    - If a mood is marked as static it cannot be deleted or modified in any way. But it can be moved within and between favorite and additional lists.
  - used
    - Bitmask that tells if the mood is used for a specific purpose in the logic. If it's not used, it can be removed without affecting the logic on the Miniserver.
      - 0: not used
      - 1: this mood is activated by a movement event
      - 2: assigned to a T5/1-n input and there is logic or a touch connected to
      - 4: this mood is activated by the Alarm Clock
      - 8: assigned to a P/1-n input and there is logic or a presence/movement detector connected to it
        - Supported from config V12.xx on
- favoriteMoods
  - `[ID1,ID12,ID4,ID5]`
- additionalMoods
  - `[ID2,ID3,ID6,ID7,ID8,ID9,ID10,ID11,ID13]`
- circuitNames
  - Available since version 11.3.1.26
  - This is used for dynamic names of the subcontrols
  - Name of light circuits in a key value json
- daylightConfig
  - Available since version 13.0
  - from → minutes since midnight
  - until → minutes since midnight
  - mode
    - 0 → sunrise / sunset
    - 1 → custom time
  - type
    - Key-value json if daylight-lighting-type per light circuit:
    - Values: 4: direct, 5: indirect
    - Contains only circuits which supports daylight controls
- presence
  - Bitmask that tells if presence is allowed on the control
    - Bit0: Presence is allowed by control-input DisP
    - Bit1: Presence is allowed by App-Setting
    - Bit2: Presence is used on control (any presence or movement input connected)
  - Presence on the control is allowed when both bits are active

## Commands

- `changeTo/{moodId}`
  - This will activate the mood, other moods will be deactivated
  - The moodID 0 is always "off"
- `addMood/{moodId}`
  - adds the provided mood and mixes it with the other moods that are active
- `removeMood/{moodId}`
  - deactivates the provided mood, leaves the other moods untouched.
- `moveFavoriteMood/{moodId}/{newIdx}`
  - moves a mood within the favorite mood list
  - moodId
    - Id of the mode
  - newIdx
    - New Index of the mood
- `moveAdditionalMood/{moodId}/{newIdx}`
  - Moves a mood within the additional mood list
  - moodId
    - Id of the mode
  - newIdx
    - New Index of the mood
- `moveMood/{moodId}/{newIdx}`
  - Moves a mood within the mood list
  - moodId
    - id of the mode
  - newIdx
    - New Index of the mood
- `addToFavoriteMood/{moodId}`
  - Moves a mood to the favorite mood (last index)
  - moodId
    - Id of the mode
- `removeFromFavoriteMood/{moodId}`
  - Moves a mood from the favorite mood list to the additional mood list
  - moodId
    - Id of the mode
- `learn/{moodId}/{moodName}`
  - This learns the current output values to the given mood and overrides it if the mood already exists. Also used to rename a mood or create a new one.
  - moodIds < 8 are linked to the appropriate T5 Input
- `delete/{moodId}`
  - This deletes the given mood.
- plus
  - Changes to the next mood
- minus
  - Changes to the previous mood
- `setmoodid/{currentID}/{newID}`
  - changes the id of an existing mood
  - if a mood with newID exists, moodIDs are exchanged
- `setmoodshortname/{moodId}/{new name}`
  - Set the short name of a mood
  - since version 12.4.2.24
- `setmoodname/{moodId}/{new name}`
  - Set the name of a mood
- `setcircuitnames/{json key/value pairs}`
  - Available since Miniserver version 11.3.1.26
  - Json Key must be subcontrol IDs, for example
    - `{"AI1":"Name circuit 1", "uuidaction/AI2":"Name circuit 2"}`
- `setdaylightconfig/{json}`
  - available since Version 13.0
  - from → minutes since midnight
  - until → minutes since midnight
  - mode
    - 0 → sunrise / sunset
    - 1 → custom time
- `presence/{on,off}`
  - Enable/disable presence functionality

## Subcontrols

- There is one subcontrol per light circuit attached to this block and, if available, Master-Brightness and/or Master-Color.
- Types of subcontrols
  - Dimmer:
    - Master-Brightness, if available
    - Light-Circuits of any dimmer type and suitable smart actuators
  - ColorPickerV2:
    - Master-Color, if available
    - Light-Circuits of type RGB, Lumitech and suitable smart actuators
  - Switch:
    - Light-Circuits of type switch
- Commands
  - `setName/[new Name]`
    - Available since Miniserver version 11.3.1.26
    - Set name of light-circuit, if setting names of more light circuits please use `setcircuitnames` command
