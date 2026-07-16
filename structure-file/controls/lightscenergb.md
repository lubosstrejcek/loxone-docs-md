# LightsceneRGB

Models a Loxone RGB Lighting Controller — a scene list and current color state, with commands to activate, turn on/off, and learn RGB lighting scenes.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| sceneList | Details | An array of scene names |
| activeScene | States | The current active scene number |
| color | States | A string of the current color |
| off | Commands | Enables lightscene 0 (All off) |
| on | Commands | All on |
| {sceneNumber} | Commands | this will activate the scene |
| {sceneNumber}/learn | Commands | this will override the selected scene with the new selected color If this scene |

## Covered Config Items

- RGB lighting controller

## Details

- sceneList
  - An array of scene names

## States

- activeScene
  - The current active scene number
- color
  - A string of the current color
    - `hsv(0, 100, 100)`

## Commands

- `off`
  - Enables lightscene 0 (All off)
- `on`
  - All on
- `{sceneNumber}`
  - this will activate the scene
- `{sceneNumber}/learn`
  - this will override the selected scene with the new selected color If this scene does not exist no new scene will be created!
