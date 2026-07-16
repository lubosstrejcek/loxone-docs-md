# LightController

Models a Loxone Lighting Controller (v1) — scene selection state and commands for activating, learning, deleting, and cycling through lighting scenes.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| movementScene | Details | The scene number that is assigned as the movement scene |
| activeScene | States | The current active scene number |
| sceneList | States | Returns a JSON-Object in the following format |
| off | Commands | Enables lightscene 0 (All off) |
| on | Commands | Enables lightscene 9 (All on) |
| {sceneNumber} | Commands | This will activate the scene |
| {sceneNumber}/learn/{sceneName} | Commands | This learns the current output values to the given scene and overrides it if the |
| {sceneNumber}/delete | Commands | This deletes the given scene |
| plus | Commands | Changes to the next scene |
| minus | Commands | Changes to the previous scene |

## Covered Config Items

- Lighting controller
- Hotel lighting controller

## Details

- movementScene
  - The scene number that is assigned as the movement scene

## States

- activeScene
  - The current active scene number
- sceneList
  - Returns a JSON-Object in the following format
  - uuid -> the UUID of the LightControl
  - uuidIcon -> This is only used by the Status Control
  - text -> This is an array of Scenes separated by a ","
    - `"1=\"Szene1\",2=\"Szene2\",7=\"Szene7\""`

## Commands

- `off`
  - Enables lightscene 0 (All off)
- `on`
  - Enables lightscene 9 (All on)
- `{sceneNumber}`
  - This will activate the scene
- `{sceneNumber}/learn/{sceneName}`
  - This learns the current output values to the given scene and overrides it if the scene already exists. Also used to rename a scene or create a new one.
- `{sceneNumber}/delete`
  - This deletes the given scene
- plus
  - Changes to the next scene
  - available since Miniserver 8.1
- minus
  - Changes to the previous scene
  - available since Miniserver 8.1
