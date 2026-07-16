# Loxone AudioServer API — App & MiniServer Protocol

> **⚠️ Unofficial / community-sourced.** Reverse-engineered by [mr-manuel/Loxone_api_documentation](https://github.com/mr-manuel/Loxone_api_documentation) from the Loxone app bundle and the open-source `lox-audioserver` project — this is NOT an official Loxone document. Cross-check against official docs where they overlap; treat with more skepticism than the rest of `docs/`.

Version: **1.0.0** (per spec `info.version`). Source: `docs/community/openapi.yaml` (OpenAPI 3.1.0).

This documents the `audio/…` command protocol spoken by **both the Loxone App and the Loxone MiniServer** when talking to an AudioServer. The AudioServer runs two identical HTTP + WebSocket servers on different ports — same route registry — but the MiniServer additionally sends config-sync and pairing commands the App never sends (see [MiniServer-only sections](#miniserver--pairing--auth) below).

## Servers & ports

| Client | Server name | Default port | Purpose |
|---|---|---|---|
| Loxone App | `appHttp` | `7091` | Zone control, browsing, search |
| Loxone MiniServer | `msHttp` | `7090` | Same as App **+** config sync, pairing, heartbeat |

Base URL per spec `servers`: `http://{host}:{appPort}` or `http://{host}:{msPort}` (`host` default `192.168.1.78` in the spec's example — substitute the real AudioServer IP). All paths below are relative to one of these two bases, chosen by which port your client connects on — the route registry itself is identical.

## Transport & command format

- Transport: **HTTP GET** or a **WebSocket text frame carrying the same command string** — every operation below works either way.
- Parameters: slash-separated path segments, no request body, ever.
- Audio paths / URIs embedded in a path segment are URL-encoded (e.g. `spotify%3Atrack%3A4iV5W9uYEdYUVa79Axb7Rh`).
- WebSocket identification string sent on connect differs by client:
  - App: `LWSS V 16.1.10.01 | ~API:1.6~ | Session-Token: …`
  - MiniServer: `MINISERVER V LWSS V 16.1.10.01 {mac} | ~API:1.6~ | Session-Token: …`
- When the MiniServer's WebSocket connects, the AudioServer also emits a **server heartbeat** with current state back to the MiniServer (not separately modeled in the spec beyond the events below).
- No `securitySchemes` are declared anywhere in the spec — auth/session establishment is the `Session-Token` in the WS identification string plus, for the MiniServer, the `/secure/...` pairing handshake (see [MiniServer › Pairing & Auth](#miniserver--pairing--auth)). There is no HTTP Basic/Bearer scheme like `pms-access-api.md` documents for the Miniserver's own REST API.

## Response envelope

Nearly every operation shares one wire shape, described once in the spec's `info.description` as the general rule:

```json
{
  "<command>_result": "<payload — shape varies per endpoint>",
  "command": "<original command path as sent>"
}
```

- `command` echoes the request path verbatim, e.g. `"audio/1/play"`.
- The payload key follows the pattern `<lastPathSegment>_result` — e.g. `status` → `status_result`, `getqueue` → `getqueue_result`, `ready` → `ready_result`. This is stated as the general convention in the spec's overview, not repeated per endpoint.
- On error, an `error` field is present (string on most endpoints; **integer** error code on the `/secure/...` pairing endpoints — see below).
- The spec's generic fallback schema for this shape is `CommandResponse` (`command: string`, `error: string` optional, `additionalProperties: true` — i.e. the actual `<command>_result` key is left untyped). Most of the 117 operations below use this generic schema; only ones with a more specific named schema are called out.
- **Named response schemas** (used instead of generic `CommandResponse`): `ZoneStatusResponse` (`status_result`), `QueueResponse` (`getqueue_result`), `ServicePlayResponse` (`serviceplay_result`), `RoomFavPlayResponse` (`roomfav_result`), `ScanStatusResponse` (`scanstatus_result`), and two inline schemas for `/audio/cfg/ready` (`ready_result`) and `/audio/cfg/getconfig` (`getconfig_result`).
- **Deviation:** the three `secure/...` pairing responses (`SecurePairingResponse`, `SecureHelloResponse`, `SecureInitResponse`) do **not** follow the `<command>_result` convention — their fields (`master`, `peers`, `public_key`, `jwt`, etc.) sit directly alongside `command`/`error` at the top level. Treat pairing responses as a structurally different family from the rest of the API.

Per-endpoint sections below only note the result key and any custom schema; assume the generic envelope otherwise.

## Shared enums

**Audio Types (`audiotype`)**

| Value | Description |
|---|---|
| 0 | File (local) |
| 1 | Radio |
| 2 | Playlist |
| 3 | Line-In |
| 4 | AirPlay |
| 5 | Spotify |
| 6 | Bluetooth |
| 7 | SoundSuit |

**File / Container Types (`type`)**

| Value | Description |
|---|---|
| 0 | Unknown |
| 1 | Folder |
| 2 | File |
| 3 | Playlist |
| 4 | Favorite |
| 5 | Spotify Connect |
| 6 | Line-In |
| 7 | Playlist (browsable) |
| 8 | Search |
| 11 | Playlist (editable) |
| 13 | Playlist (followable) |

**Repeat Modes (`plrepeat`)**

| Value | Description |
|---|---|
| 0 | Off |
| 1 | Repeat queue |
| 3 | Repeat track |

**Line-in icon types (`icontype`, on `ZoneState`)**

| Value | Description |
|---|---|
| 0 | Line-In |
| 1 | CD Player |
| 2 | Computer |
| 3 | iMac |
| 4 | iPod |
| 5 | Mobile |
| 6 | Radio |
| 7 | Screen |
| 8 | TurnTable |

## Data models

### ZoneState

Full state snapshot of a zone/player — the array element type of `status_result` and of the `audio_event` WebSocket push. Required: `playerid`, `name`, `mode`, `volume`.

| Field | Type | Description |
|---|---|---|
| `playerid` | integer | Zone identifier |
| `name` | string | Zone display name |
| `mode` | string enum `play`\|`pause`\|`stop` | Current playback state |
| `power` | string enum `on`\|`off` | Physical power state |
| `clientState` | string enum `on`\|`off` | Client (UI) power state |
| `powerState` | string enum `on`\|`off`, nullable | Managed amplifier power state |
| `volume` | integer 0–100 | Current volume |
| `title` | string | Current track title |
| `artist` | string | Track artist |
| `album` | string | Track album |
| `station` | string | Radio station metadata (name/description) |
| `coverurl` | string | Album/cover art URL |
| `audiopath` | string | Internal encoded audio URI of current track |
| `audiotype` | integer enum (0–7) | See [Audio Types](#shared-enums) |
| `type` | integer | File/container type — see [File/Container Types](#shared-enums) |
| `time` | number | Current playback position, seconds |
| `duration` | number | Total track duration, seconds |
| `qindex` | integer | Current zero-based queue position |
| `plshuffle` | integer enum 0\|1 | Shuffle off/on |
| `plrepeat` | integer enum 0\|1\|3 | See [Repeat Modes](#shared-enums) |
| `queueAuthority` | string, nullable | Queue owner identifier (e.g. `local`, `spotify`) |
| `sourceName` | string | Human-readable source name |
| `icontype` | integer, nullable | Line-in icon type — see table above |
| `qid` | string, nullable | Queue identifier |
| `parent` | object\|null | Currently-playing parent container: `{ audiopath, coverurl, id, items, name, type }`, or `null` |

### QueueItem / QueueResult

`getqueue_result` (array) → `QueueResult`:

| Field | Type | Description |
|---|---|---|
| `id` | string | Queue identifier |
| `items` | `QueueItem[]` | See below |
| `shuffle` | boolean | |
| `start` | integer | Requested start index |
| `totalitems` | integer | Total items in the queue |

`QueueItem`:

| Field | Type | Description |
|---|---|---|
| `qindex` | integer | Zero-based position in queue |
| `unique_id` | string | Unique queue item identifier |
| `title`, `artist`, `album`, `station`, `coverurl` | string | Metadata |
| `audiopath` | string | Encoded audio URI |
| `audiotype` | integer enum (0–7) | See [Audio Types](#shared-enums) |
| `duration` | number | Track duration, seconds |
| `user` | string | Source account (e.g. username or `"nouser"`) |
| `originalIndex` | integer, nullable | Original position before shuffling |

### Other named schemas

- **`ServicePlayResponse`** — `serviceplay_result`: array of `{ zoneId: integer, uri: string }`.
- **`RoomFavPlayResponse`** — `roomfav_result`: array of `{ playerid: integer, playing_slot: integer }`.
- **`ScanStatusResponse`** — `scanstatus_result`: `{ status: 0|1|2 (idle/scanning/complete), folders: integer|null, files: integer|null }`.
- **`SecurePairingResponse`** (`/secure/info/pairing`) — `{ command, error: integer (0=paired, -81=not paired to any master), master: string (paired MiniServer serial, empty if unpaired), peers: string[] }`.
- **`SecureHelloResponse`** (`/secure/hello/{publicKey}`) — `{ command, error: integer, public_key: string (echo of the key sent) }`.
- **`SecureInitResponse`** (`/secure/init`) — `{ command, error: integer, jwt: string (fixed legacy JWT, not cryptographically verified) }`.

---

## Zone Status

**App + MiniServer.** Zone state retrieval.

### GET /audio/{zoneId}/status
Full current state of a zone: playback mode, metadata, volume, repeat/shuffle. **Params:** `zoneId` (path, integer, required). **Response:** `ZoneStatusResponse` — `status_result`: `ZoneState[]`.

### GET /audio/{zoneId}/recent
Recently played items for a zone. **Params:** `zoneId`. **Response:** generic `CommandResponse` (no dedicated schema in the spec despite the data-heavy nature of this endpoint — treat the result shape as unverified).

### GET /audio/{zoneId}/recent/clear
Clears the recently-played history for a zone. **Params:** `zoneId`. **Response:** `CommandResponse`.

## Zone Queue

**App + MiniServer.** Queue inspection and navigation.

### GET /audio/{zoneId}/getqueue
First 50 queue items. **Params:** `zoneId`. **Response:** `QueueResponse` — `getqueue_result`: `QueueResult[]`.

### GET /audio/{zoneId}/getqueue/{start}/{limit}
Paginated queue. **Params:** `zoneId`; `start` (path, integer, default `0`) zero-based start index; `limit` (path, integer, default `50`) max items. **Response:** `QueueResponse`.

### GET /audio/{zoneId}/queueplus
Skip to next track. **Params:** `zoneId`. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/queueminus
Skip to previous track. **Params:** `zoneId`. **Response:** `CommandResponse`.

## Zone Playback

**App + MiniServer.** Per-zone playback control.

### GET /audio/{zoneId}/play
Start/resume playback. **Params:** `zoneId`. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/pause
Pause playback. **Params:** `zoneId`. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/resume
Resume playback. **Params:** `zoneId`. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/on
Power zone on. **Params:** `zoneId`. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/off
Power zone off. **Params:** `zoneId`. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/volume/{value}
Set volume. **Params:** `zoneId`; `value` (path, integer, 0–100). **Response:** `CommandResponse`.

### GET /audio/{zoneId}/mastervolume/{value}
Set amplifier master volume. **Params:** `zoneId`; `value` (path, integer, 0–100). **Response:** `CommandResponse`.

### GET /audio/{zoneId}/position/{seconds}
Seek to position. **Params:** `zoneId`; `seconds` (path, number, ≥0) target position. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/shuffle/{mode}
Set shuffle mode. **Params:** `zoneId`; `mode` (path, string enum `enable`\|`disable`\|`on`\|`off`\|`"1"`\|`"0"`). **Response:** `CommandResponse`.

### GET /audio/{zoneId}/repeat/{mode}
Set repeat mode. **Params:** `zoneId`; `mode` (path, integer enum `0`\|`1`\|`3` — see [Repeat Modes](#shared-enums)). **Response:** `CommandResponse`.

## Zone Content

**App + MiniServer.** Content playback: services, playlists, library, favorites, line-in.

### GET /audio/{zoneId}/serviceplay/{service}/{user}/{audiopath}
Play content from a streaming service. **Params:** `zoneId`; `service` (path, string, e.g. `spotify`); `user` (path, string) service username/account id; `audiopath` (path, string) URL-encoded audio path/URI, e.g. `spotify%3Atrack%3A4iV5W9uYEdYUVa79Axb7Rh`. **Response:** `ServicePlayResponse` — `serviceplay_result`.

### GET /audio/{zoneId}/serviceplay/{service}/{user}/{audiopath}/noshuffle
Same as above but forces shuffle off. **Params:** identical to above. **Response:** `ServicePlayResponse`.

### GET /audio/{zoneId}/playlist/play/{audiopath}
Play a playlist. **Params:** `zoneId`; `audiopath` (path, string) URL-encoded playlist path. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/library/play/{audiopath}
Play from local library. **Params:** `zoneId`; `audiopath` (path, string) URL-encoded library path. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/playurl/{url}
Play an arbitrary stream URL. **Params:** `zoneId`; `url` (path, string) URL-encoded stream URL. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/linein
Switch to the zone's default line-in input. **Params:** `zoneId`. **Response:** `CommandResponse`.

### GET /audio/{zoneId}/linein/{inputId}
Switch to a specific line-in input. **Params:** `zoneId`; `inputId` (path, string). **Response:** `CommandResponse`.

### GET /audio/{zoneId}/roomfav/play/{favoriteId}
Play a room favorite. **Params:** `zoneId`; `favoriteId` (path, integer) 1-based favorite slot index. **Response:** `RoomFavPlayResponse` — `roomfav_result`.

### GET /audio/{zoneId}/roomfav/play/{favoriteId}/fade/{durationMs}
Play a room favorite with fade-in. **Params:** `zoneId`; `favoriteId` (path, integer); `durationMs` (path, integer) fade-in duration. **Response:** `RoomFavPlayResponse`.

### GET /audio/{zoneId}/roomfav/plus
Play the next favorite in rotation. **Params:** `zoneId`. **Response:** `CommandResponse`.

## Grouped Playback

**App + MiniServer.** Commands targeting multiple zones simultaneously.

### GET /audio/grouped/play
Start playback on multiple zones. Zone IDs are passed as a comma-separated list (query or path per spec note, exact segment not modeled in the path template). **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/grouped/pause
Pause multiple zones. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/grouped/volume/{zoneIds}/{value}
Set volume on multiple zones. **Params:** `zoneIds` (path, string, e.g. `"1,2,3"`) comma-separated zone IDs; `value` (path, integer, 0–100). **Response:** `CommandResponse`.

### GET /audio/grouped/playuploadedfile/{filename}/{playerIds}/{volume}
Play an uploaded audio file on multiple zones. **Params:** `filename` (path, string); `playerIds` (path, string, e.g. `"1,2"`); `volume` (path, integer, 0–100). **Response:** `CommandResponse`.

### GET /audio/grouped/playeventfile/{zoneIds}
Play an event file (e.g. doorbell/notification sound) on multiple zones. **Params:** `zoneIds` (path, string). **Response:** `CommandResponse`.

## Config – Radio

**App + MiniServer.** Custom radio station management.

### GET /audio/cfg/getradios
Get all radio stations. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/radios/add
Add a custom radio station. **Params:** none declared (station data presumably in undocumented path/query segments). **Response:** `CommandResponse`.

### GET /audio/cfg/radios/del
Delete a custom radio station. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/radios/modify
Modify a custom radio station. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/radios/coverurl/{id}
Manage cover art for a radio station. **Params:** `id` (path, string). **Response:** `CommandResponse`.

## Config – Playlists

**App + MiniServer.** Playlist management.

### GET /audio/cfg/getplaylists2
Get all playlists. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/getplaylists2/lms/{service}/{user}/{offset}/{limit}
Get playlists with pagination. **Params:** `service` (path, string); `user` (path, string); `offset` (path, integer); `limit` (path, integer). **Response:** `CommandResponse`.

### GET /audio/cfg/playlist/create
Create a new playlist. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/playlist/deletelist
Delete a playlist. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/playlist/rename
Rename a playlist. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/playlist/update
Update playlist items (add/remove/reorder). **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/playlist/follow
Follow a playlist. **Params:** none declared. **Response:** `CommandResponse`.

## Config – Favorites

**App + MiniServer.** Room favorites management.

### GET /audio/cfg/getroomfavs/{playerId}
Get room favorites for a zone. **Params:** `playerId` (path, integer). **Response:** `CommandResponse`.

### GET /audio/cfg/roomfavs
Add / delete / reorder / modify room favorites. **Params:** none declared (operation presumably disambiguated by undocumented query/body data). **Response:** `CommandResponse`.

### GET /audio/cfg/roomfavs/{playerId}/copy/{sourcePlayerId}
Copy favorites from one zone to another. **Params:** `playerId` (path, integer) target zone; `sourcePlayerId` (path, integer) source zone. **Response:** `CommandResponse`.

### GET /audio/cfg/follow/{service}/{user}/{audioPath}
Follow an item/playlist. **Params:** `service`, `user`, `audioPath` (all path, string). **Response:** `CommandResponse`.

### GET /audio/cfg/unfollow/{service}/{user}/{audioPath}
Unfollow an item/playlist. **Params:** `service`, `user`, `audioPath` (all path, string). **Response:** `CommandResponse`.

### GET /audio/cfg/isfollowed/{service}/{user}/{audioPath}
Check if an item is followed. **Params:** `service`, `user`, `audioPath` (all path, string). **Response:** `CommandResponse`.

## Config – Services

**App + MiniServer.** Streaming service configuration (Spotify, SoundSuit, TuneIn, …).

### GET /audio/cfg/getservices
Get all configured services. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/getavailableservices
Get services not yet configured. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/getservicefolder/{service}/{user}/{path}/{offset}/{limit}
Browse a service content folder. **Params:** `service` (path, string); `user` (path, string); `path` (path, string, URL-encoded folder path); `offset` (path, integer); `limit` (path, integer). **Response:** `CommandResponse`.

### GET /audio/cfg/servicecfg/add
Add a new service account. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/servicecfg/delete/{service}/{id}
Delete a service account. **Params:** `service` (path, string); `id` (path, string). **Response:** `CommandResponse`.

### GET /audio/cfg/servicecfg/update/{service}/{oldUser}/{newUser}/{password}
Update service credentials. **Params:** `service`, `oldUser`, `newUser` (path, string); `password` (path, string, URL-encoded, possibly encrypted). **Response:** `CommandResponse`.

### GET /audio/cfg/servicecfg/set
Set default service account for a zone. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/servicecfg/getlink/{service}
Get an OAuth/authentication link for a service. **Params:** `service` (path, string, e.g. `spotify`). **Response:** `CommandResponse`.

## Config – Storage

**App + MiniServer.** Network storage and media library.

### GET /audio/cfg/storage/list
List configured network storage locations. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/storage/add
Add a network storage location. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/storage/edit/{id}/{config}
Edit a storage configuration. **Params:** `id` (path, string); `config` (path, string, URL-encoded JSON configuration). **Response:** `CommandResponse`.

### GET /audio/cfg/storage/delete/{id}
Delete a storage location. **Params:** `id` (path, string). **Response:** `CommandResponse`.

### GET /audio/cfg/getmediafolder
Get media library folder structure. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/rescan
Rescan the entire media library. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/rescan/{folder}
Rescan a specific folder. **Params:** `folder` (path, string, URL-encoded folder path). **Response:** `CommandResponse`.

### GET /audio/cfg/scanstatus
Get media library scan status. **Params:** none. **Response:** `ScanStatusResponse` — `scanstatus_result`: `{ status, folders, files }`.

## Config – Equalizer

**App + MiniServer.** Equalizer settings.

### GET /audio/cfg/geteq
Get equalizer settings. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/seteq
Set equalizer (single band or all bands). **Params:** none declared. **Response:** `CommandResponse`.

## Config – Features

**App + MiniServer.** Feature toggles.

### GET /audio/cfg/airplay/enable
Enable AirPlay. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/airplay/disable
Disable AirPlay. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/spotifyconnect/enable
Enable Spotify Connect. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/spotifyconnect/disable
Disable Spotify Connect. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/tunein/enable
Enable TuneIn. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/tunein/disable
Disable TuneIn. **Params:** none. **Response:** `CommandResponse`.

## Config – Search

**App + MiniServer.** Search across all services and the local library.

### GET /audio/cfg/search
Global search across all services. **Params:** none declared (query presumably in undocumented segments). **Response:** `CommandResponse`.

### GET /audio/cfg/search/{service}/{user}/{tag}/{query}/{limit}/{offset}
Detailed search within a service. **Params:** `service` (path, string); `user` (path, string); `tag` (path, string) search scope tag; `query` (path, string, URL-encoded); `limit` (path, integer); `offset` (path, integer). **Response:** `CommandResponse`.

### GET /audio/cfg/globalsearch
Trigger a global search; the result is **not** returned synchronously — it's delivered asynchronously via the `globalsearch_result` WebSocket event (see [WebSocket Events](#websocket-events)). **Params:** none declared. **Response:** `CommandResponse` (acknowledgement only).

### GET /audio/cfg/globalsearch/describe
Describe/paginate a previous global search result. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/searchdetails/library/nouser/{query}
Search the local library, no account required. **Params:** `query` (path, string, URL-encoded). **Response:** `CommandResponse`.

## Config – Info

**App + MiniServer.** Server and player information, diagnostics, maintenance.

### GET /audio/cfg/getplayersdetails
Get details for all players/zones. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/getinputs
Get all available line-in inputs. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/getsyncedplayers
Get synchronized player groups. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/getkey
Get encryption key (short form). **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/getkey/full
Get encryption key (full form). **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/mac
Get server MAC address. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/diagnosis
Get diagnostic information. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/restart
Restart the AudioServer. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/installupdate
Install a pending software update. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/props/updatelevel
Update property level. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/dgroup/update
Update dynamic player groups. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/unsyncmulti/{playerIds}
Unsync multiple players. **Params:** `playerIds` (path, string, e.g. `"1,2,3"`, comma-separated). **Response:** `CommandResponse`.

### GET /audio/cfg/audiodelay/{playerId}
Get audio delay for a zone. **Params:** `playerId` (path, integer). **Response:** `CommandResponse`.

### GET /audio/cfg/audiodelay/{playerId}/{delay}
Set audio delay for a zone. **Params:** `playerId` (path, integer); `delay` (path, integer, milliseconds). **Response:** `CommandResponse`.

### GET /audio/cfg/input/{playerId}/{inputId}
Select line-in input for a zone. **Params:** `playerId` (path, integer); `inputId` (path, string). **Response:** `CommandResponse`.

### GET /audio/cfg/upload/audioupload/add/{filename}
Register an uploaded audio file (for use with `/audio/grouped/playuploadedfile/...`). **Params:** `filename` (path, string). **Response:** `CommandResponse`.

---

## MiniServer › Pairing & Auth

**MiniServer only — the App never sends these.** Bootstrap/pairing handshake sent immediately after the MiniServer establishes its WebSocket connection. Responses in this section deviate from the `<command>_result` envelope convention — see the note in [Response envelope](#response-envelope).

### GET /secure/info/pairing
Query pairing status. **Params:** none. **Response:** `SecurePairingResponse` — `{ command, error: integer, master, peers[] }`. `error` code `-81` means "not paired to any master"; `0` means paired.

### GET /secure/hello/{publicKey}
Key-exchange bootstrap: the MiniServer sends its RSA public key, the AudioServer echoes it back to confirm the channel. **Params:** `publicKey` (path, string) Base64-encoded RSA public key. **Response:** `SecureHelloResponse` — `{ command, error: integer, public_key }`.

### GET /secure/authenticate
Acknowledge authentication. **Params:** none. **Response:** `CommandResponse`, fixed value `"authentication successful"`.

### GET /secure/init
Session initialization — returns a legacy JWT used by older MiniServer firmware for session bookkeeping (fixed value, not cryptographically verified). **Params:** none. **Response:** `SecureInitResponse` — `{ command, error: integer, jwt }`.

## MiniServer › Config Sync

**MiniServer only — the App never sends these.** Configuration synchronization: pushing/pulling zone names, volumes, timestamps, and other settings.

### GET /audio/cfg/ready
Sent by the MiniServer once its startup sequence finishes. **Params:** none. **Response:** inline schema — `{ command, ready_result: { session: integer (Unix ms timestamp of current AudioServer session) } }`. The AudioServer uses this to let the MiniServer detect AudioServer restarts.

### GET /audio/cfg/getconfig
The MiniServer calls this to check whether its cached configuration is still valid. **Params:** none. **Response:** inline schema — `{ command, getconfig_result: { crc32: string|null (CRC-32 hex of current zone config), extensions: string[] } }`.

### GET /audio/cfg/setconfig
Push zone configuration (names, UUIDs, settings) from MiniServer to AudioServer, so the AudioServer can map Loxone zone UUIDs to internal player IDs. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/setconfigtimestamp
Sync configuration version timestamp, used to detect stale caches. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/miniservertime
Periodic sync of the MiniServer's current Unix timestamp, so the AudioServer can correct relative time values (e.g. schedule offsets). **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/volumes
Bulk-set initial zone volumes; sent by the MiniServer on startup to restore the last-known volume for every zone at once. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/playername
Set a zone's display name. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/identify
MiniServer identification: sends serial number and firmware version so the AudioServer can tag log entries and heartbeats. **Params:** none declared. **Response:** `CommandResponse`.

### GET /audio/cfg/defaultvolume/{zoneId}/{volume}
Set default startup volume for a zone. **Params:** `zoneId` (path, integer); `volume` (path, integer, 0–100). **Response:** `CommandResponse`.

### GET /audio/cfg/maxvolume/{zoneId}/{volume}
Set maximum allowed volume for a zone. **Params:** `zoneId` (path, integer); `volume` (path, integer, 0–100). **Response:** `CommandResponse`.

### GET /audio/cfg/eventvolumes/{zoneId}/{volume}
Set alert/event volume for a zone. **Params:** `zoneId` (path, integer); `volume` (path, integer, 0–100). **Response:** `CommandResponse`.

### GET /audio/cfg/miniserverip
**Placeholder — accepted but ignored.** Sent as a MiniServer IP hint for protocol compatibility; the AudioServer takes no action. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/miniserverversion
**Placeholder — accepted but ignored.** MiniServer firmware version hint. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/timezone
**Placeholder — accepted but ignored.** Timezone hint. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/presencemode
**Placeholder — accepted but ignored.** Presence mode hint. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/groupopts
**Placeholder — accepted but ignored.** Group options hint. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/speakertype
**Placeholder — accepted but ignored.** Speaker type hint. **Params:** none. **Response:** `CommandResponse`.

### GET /audio/cfg/playeropts
**Placeholder — accepted but ignored.** Player options hint. **Params:** none. **Response:** `CommandResponse`.

---

## WebSocket Events

Server-to-client push, sent to **all connected clients** (App and MiniServer alike) whenever the corresponding state changes. Not requests — these arrive unsolicited on the open WebSocket connection. Six of the eight have a schema defined in the spec (`Ws*` types below); the remaining two (`audio_sync_event`, `lineinchanged_event`) are only named in the spec's event table with no payload schema — treat their shape as unverified.

### WS event: audio_event
Trigger: zone state changed. Payload: `{ audio_event: ZoneState[] }` — same [`ZoneState`](#zonestate) shape as `status_result`.

### WS event: audio_queue_event
Trigger: queue contents changed. Payload: `{ audio_queue_event: [{ playerid: integer, queuesize: integer, restrictions: integer }] }`.

### WS event: roomfavchanged_event
Trigger: room favorites changed. Payload: `{ roomfavchanged_event: [{ playerid: integer, count: integer }] }`.

### WS event: recentlyplayedchanged_event
Trigger: recently played list changed. Payload: `{ recentlyplayedchanged_event: [{ playerid: integer, ts: integer (Unix timestamp) }] }`.

### WS event: rescan_event
Trigger: media library scan progress update. Payload: `{ rescan_event: [{ status: 0|1|2 (idle/scanning/complete), folders: integer|null, files: integer|null }] }`.

### WS event: globalsearch_result
Trigger: async result of `/audio/cfg/globalsearch`. Payload: `{ globalsearch_result: { error: 0|1, type: string (service that provided results, e.g. spotify), unique: string (correlation ID matching the original request), result: { tracks, albums, artists, playlists, shows, episodes, topresults: SearchResultSection, user: string } } }`.

`SearchResultSection`: `{ caption: string, count: integer, totalitems: integer, link: string, items: object[] }` (items are loosely typed, `additionalProperties: true`).

### WS event: audio_sync_event
Trigger: player sync group changed. **No payload schema defined in the spec** — only listed in the event table (`info.description`). Treat as unverified until confirmed against a live AudioServer.

### WS event: lineinchanged_event
Trigger: line-in inputs changed. **No payload schema defined in the spec** — only listed in the event table. Treat as unverified until confirmed against a live AudioServer.
