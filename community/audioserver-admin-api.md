# AudioServer Admin API

> **⚠️ Unofficial / community-sourced.** Reverse-engineered by [mr-manuel/Loxone_api_documentation](https://github.com/mr-manuel/Loxone_api_documentation) from the Loxone app bundle and the open-source `lox-audioserver` project — this is NOT an official Loxone document. Cross-check against official docs where they overlap; treat with more skepticism than the rest of `docs/`.

Version: **1.0.0**

Internal REST API used by the AudioServer's browser-based web Admin UI (server configuration/management — distinct from the Miniserver App/WebSocket protocol used elsewhere in this codebase).

Base URL (per spec `servers`): `http://{host}:{port}`, default `http://192.168.1.78:7091` — i.e. the AudioServer's own IP, not the Miniserver's, on its admin port. All endpoint paths below are relative to this.

**Auth:** cookie-based session, not the token/JWT scheme used by the Miniserver App protocol. `POST /admin/api/auth/login` (username/password) sets a `lox_admin_session` cookie (`apiKey`, `in: cookie`, see `securitySchemes.cookieAuth`). That cookie must be present on all non-public endpoints. Sessions expire after **12 hours**. Endpoints with `security: []` in the spec are explicitly public (no cookie required) — these are called out per-endpoint below.

**CORS:** all origins allowed; supported methods `GET POST PUT PATCH DELETE`.

## Error envelope

Error responses (any non-2xx) share one shape, declared once in the spec's `info.description` and reused via `#/components/schemas/ErrorResponse`:

```json
{ "error": "error-code", "message": "optional description" }
```

| `error` code | HTTP status | Meaning |
|---|---|---|
| `auth-required` | 401 | Not logged in |
| `forbidden` | 403 | Insufficient rights |
| `not-found` | 404 | Resource not found |
| `invalid-payload` | 400 | Bad request body |
| `conflict` | 409 | State conflict |
| `in-progress` | 409 | Operation already running |
| `unavailable` | 503 | Upstream service unavailable |
| `internal-error` | 500 | Unexpected server error |

Per-endpoint sections below only list the specific status codes the spec documents for that operation (often just `200`); assume the `ErrorResponse` shape for any error response even where a schema ref isn't explicit.

---

## Auth

Login, logout, session info. All three endpoints are marked `security: []` in the spec (public — makes sense since `me`/`logout` need to work whether or not a valid session exists, and `login` is how you obtain one).

### POST /admin/api/auth/login

Log in with username/password; on success sets the `lox_admin_session` cookie.

**Request body** (`application/json`, required):

```json
{ "username": "admin", "password": "..." }
```

**Response `200`:** [`LoginResponse`](#loginresponse) — `ok`, `username`, `tokenRights` (integer), `loginAt` / `expiresAt` (Unix ms).

**Errors:**
- `400` — invalid payload (`ErrorResponse`)
- `401` — invalid credentials (`ErrorResponse`)
- `409` — Miniserver not configured (`ErrorResponse`)
- `502` — Miniserver unreachable (`ErrorResponse`)

### GET /admin/api/auth/me

Get current session info.

**Response `200`:** [`MeResponse`](#meresponse) — `ok`, `username`, `loginAt`, `expiresAt`.

**Errors:** `401` — not authenticated (`ErrorResponse`).

### POST /admin/api/auth/logout

Log out; clears the session cookie.

**Response `204`:** logged out, no body.

---

## Info

### GET /admin/api/info

Get server info. Marked `security: []` — public, no session required.

**Response `200`:** [`ServerInfo`](#serverinfo):

| Field | Type | Notes |
|---|---|---|
| `version` | string | |
| `uptime` | number | seconds |
| `name` | string | |
| `serial` | string | |
| `firmwareVersion` | number | |
| `apiVersion` | number | |
| `miniserverIp` | string | paired Miniserver's IP |
| `miniserverSerial` | string | |
| `zones` | integer | |
| `activeAdapters` | integer | |
| `paired` | boolean | whether linked to a Miniserver |
| `authEnabled` | boolean | |
| `containerized` | boolean | |
| `packages` | array | `{ name, version }[]` — installed optional components |

---

## Zones

Zone state inspection and bulk operations, plus the `/streams/...` media endpoints (tagged `Zones` in the spec despite the different path prefix).

### GET /admin/api/zones/states

Get all zone states with technical details.

**Response `200`:** [`ZoneStatesResponse`](#zonestatesresponse) — `zones: ZoneAdminState[]` plus a `system` block (`now`, `loadavg`, `uptimeSec`, `clockOffsetMs`, `cores`). See [`ZoneAdminState`](#zoneadminstate) below for per-zone fields including the nested `tech` block (input/output adapters, transports, session, stream URLs).

### GET /admin/api/zones/state-controllers

List available state controller implementations.

**Response `200`:** `{ "stateControllers": NamedItem[] }` — each `{ id, label, description }`.

### POST /admin/api/zones/{zoneId}/favorites/purge

Purge favorites for a single zone.

**Parameters:** `zoneId` (path, integer, required).

**Response `200`:** purged, no schema. **Error `400`:** `ErrorResponse`.

### POST /admin/api/zones/{zoneId}/favorites/copy

Copy favorites from this zone to another.

**Parameters:** `zoneId` (path, integer, required).

**Request body** (`application/json`, required): `{ "targetZoneId": <integer> }`.

**Response `200`:** copied, no schema. **Error `400`:** `ErrorResponse`.

### POST /admin/api/zones/{zoneId}/recents/purge

Purge recently-played history for a single zone.

**Parameters:** `zoneId` (path, integer, required).

**Response `200`:** purged, no schema, no documented error.

### POST /admin/api/zones/favorites/purge

Purge favorites for **all** zones. No parameters. **Response `200`:** no schema.

### POST /admin/api/zones/recents/purge

Purge recently-played history for **all** zones. No parameters. **Response `200`:** no schema.

### GET /streams/{zone}/{streamId}.{format}

Get a zone's live audio stream (chunked). Marked `security: []` — public, no session cookie required (this is the actual playable stream URL, e.g. embedded in `<audio>` tags).

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `zone` | path | integer | yes | Zone ID |
| `streamId` | path | string | yes | Stream ID, or literal `current` |
| `format` | path | string | yes | One of `mp3`, `wav`, `pcm`, `aac`, `flac` |
| `sync` | query | string | no | Sync group ID for synchronized playback |
| `expect` | query | integer | no | Expected client count for the sync group |
| `icy` | query | string (`"1"`\|`"true"`) | no | Force ICY metadata headers |
| `prime` | query | string (`"0"`\|`"false"`) | no | Disable stream priming |

**Response `200`:** chunked audio body, `audio/mpeg` \| `audio/wav` \| `audio/aac` \| `audio/flac` depending on `format`.

### GET /streams/{zone}/{streamId}/cover

Get current track cover art for a zone. Marked `security: []` — public.

**Parameters:** `zone` (path, integer, required), `streamId` (path, string, required).

**Response `200`:** `image/jpeg` binary.

### GET /streams/proxy

Proxy an external audio/playlist URL. Marked `security: []`, but restricted at the network layer to local clients (`127.0.0.1`, `::1`, or LAN) — rewrites M3U/PLS playlists so sub-URLs also route through the proxy.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `u` | query | string | yes | Target URL to proxy |
| `h` | query | string | no | URL-encoded extra request headers |

**Response `200`:** proxied audio stream or playlist, no fixed schema.

---

## Transports

Output transport discovery (AirPlay, Google Cast, DLNA, Sonos, Music Assistant, Snapcast, Squeezelite, Sendspin, Spotify Connect) and a generic reachability ping. Two endpoints here carry a secondary tag (`Snapcast`, `Spotify` respectively) but are grouped here since `Transports` is listed first on them.

### GET /admin/api/transports

List available transport types with their config field definitions.

**Response `200`:** [`TransportsResponse`](#transportsresponse) — `transports[]` (`id`, `label`, `description`, `fields[]` where each field has `id`, `label`, `type`, `placeholder`, `description`, `required`) and `stateControllers: NamedItem[]`.

### GET /admin/api/transports/airplay/devices

Discover AirPlay devices on the network. **Response `200`:** [`DeviceListResponse`](#devicelistresponse) (open-ended object, `additionalProperties: true`).

### GET /admin/api/transports/googlecast/devices

Discover Google Cast devices. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/dlna/devices

Discover DLNA/UPnP devices. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/sonos/devices

Discover Sonos speakers. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/musicassistant/devices

Discover Music Assistant players. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/musicassistant/status

Get Music Assistant connection status. **Response `200`:** open object (`additionalProperties: true`), no fixed schema.

### GET /admin/api/transports/snapcast/clients

List Snapcast clients. Tags: `Transports`, `Snapcast`. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/squeezelite/clients

List Squeezelite clients. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/sendspin/clients

List Sendspin clients. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/sendspin/mdns-clients

List Sendspin clients discovered via mDNS. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/sendspin/sources

List Sendspin audio sources. **Response `200`:** `DeviceListResponse`.

### GET /admin/api/transports/spotify/devices

List Spotify Connect devices. Tags: `Transports`, `Spotify`. **Response `200`:** `DeviceListResponse`.

### POST /admin/api/transports/ping

Ping a `host:port` for reachability (e.g. to test a Snapcast/AirPlay target before configuring it).

**Request body** (`application/json`, required):

```json
{ "host": "192.168.1.10", "port": 1704 }
```

**Response `200`:** `{ "reachable": <boolean>, "latencyMs": <number> }`.

---

## Snapcast

### POST /admin/api/snapcast/clients/{clientId}/stream

Assign a Snapcast client to a stream.

**Parameters:** `clientId` (path, string, required).

**Request body** (`application/json`, required): `{ "streamId": "<string>" }`.

**Response `200`:** `{ "clientId": "<string>", "streamId": "<string>" }`.

---

## Spotify

Spotify Connect and account management (linked accounts, librespot daemon status/auth, and "bridge" accounts for additional Spotify logins).

### GET /admin/api/spotify/auth/callback

OAuth callback URL for the Spotify authorization flow. Marked `security: []` — public (Spotify's redirect hits this without a session cookie).

**Parameters:** `code` (query, string), `state` (query, string) — both optional per spec (no `required` flag set).

**Response `302`:** redirect to the admin UI after completing the OAuth flow.

### GET /admin/api/spotify/accounts/link

Get the Spotify OAuth authorization URL to start linking an account.

**Response `200`:** `{ "authUrl": "<string>" }`.

### DELETE /admin/api/spotify/accounts/{accountId}

Remove a linked Spotify account.

**Parameters:** `accountId` (path, string, required).

**Response `204`:** removed. **Error `400`:** `ErrorResponse`.

### GET /admin/api/spotify/librespot/status

Get librespot daemon status. **Response `200`:** open object (`additionalProperties: true`).

### GET /admin/api/spotify/librespot/credentials

Get stored librespot credentials (partial). Marked `security: []` — public; response is described as "partial" (presumably secrets redacted), which is presumably why it's exempted from auth.

**Response `200`:** open object (`additionalProperties: true`).

### POST /admin/api/spotify/librespot/oauth

Authenticate librespot via username/password (as opposed to the OAuth-link flow above).

**Request body** (`application/json`, not marked required, both fields optional in schema): `{ "username": "<string>", "password": "<string>" }`.

**Response `200`:** open object (`additionalProperties: true`).

### POST /admin/api/spotify/bridges

Add a Spotify "bridge" — an additional linked Spotify account beyond the primary one.

**Request body** (`application/json`, required): `{ "name": "<string>", "username": "<string>", "password": "<string>" }` (all required).

**Response `200`:** open object (`additionalProperties: true`).

### DELETE /admin/api/spotify/bridges/{bridgeId}

Remove a Spotify bridge.

**Parameters:** `bridgeId` (path, string, required).

**Response `204`:** removed. **Error `400`:** `ErrorResponse`.

---

## Apple Music

Apple Music (Widevine DRM) setup — status plus binary credential uploads.

### GET /admin/api/applemusic/auth

Get Apple Music auth status. **Response `200`:** open object (`additionalProperties: true`).

### GET /admin/api/applemusic/widevine/status

Get Widevine credential status.

**Response `200`:** `{ "hasPrivateKey": <boolean>, "hasClientId": <boolean> }`.

### PUT /admin/api/applemusic/widevine/private-key

Upload the Widevine private key. Binary body, max 256 KB.

**Request body** (`application/octet-stream`, required): raw binary.

**Response `200`:** private key stored, no schema.

### PUT /admin/api/applemusic/widevine/client-id

Upload the Widevine client ID blob. Binary body, max 10 MB.

**Request body** (`application/octet-stream`, required): raw binary.

**Response `200`:** client ID stored, no schema.

---

## Line In

Line-in bridge management — physical line-in capture devices ("bridges") that stream audio into a configured line-in input, plus per-input ingest connection details. Note this tag's paths use the `/api/...` prefix, not `/admin/api/...` like most other tags.

### GET /api/linein

List configured line-in inputs.

**Response `200`:** `{ "lineins": LineInEntry[] }` — each `{ id, name }`.

### GET /api/linein/bridges

List registered line-in bridges.

**Response `200`:** `{ "bridges": LineInBridge[] }` — see [`LineInBridge`](#lineinbridge) below.

### POST /api/linein/bridges/register

Register a new line-in bridge.

**Request body** (`application/json`, required): [`LineInBridgeRegistration`](#lineinbridgeregistration) — `bridge_id` (required) plus optional `hostname`, `version`, `ip`, `mac`, `capture_devices: CaptureDevice[]`.

**Response `200`:** [`LineInBridgeConfig`](#lineinbridgeconfig) — bridge registered and ingest config returned (open object, `additionalProperties: true`).

### DELETE /api/linein/bridges/{bridgeId}

Remove a line-in bridge.

**Parameters:** `bridgeId` (path, string, required).

**Response `204`:** removed. **Error `409`:** bridge is currently assigned to an active input (no schema documented).

### POST /api/linein/bridges/{bridgeId}/status

Update bridge operational status (e.g. from the bridge device itself, heartbeat-style).

**Parameters:** `bridgeId` (path, string, required).

**Request body** (`application/json`, required): [`LineInBridgeStatus`](#lineinbridgestatus) — `state`, `device`, `rate`, `channels`, `format`, `rms_db`, `last_error`, `track_change`, `capture_devices: CaptureDevice[]` (all nullable/optional).

**Response `200`:** `LineInBridgeConfig` (open object).

### GET /api/linein/{lineinId}/ingest

Get ingest connection details for a line-in input.

**Parameters:** `lineinId` (path, string, required).

**Response `200`:** [`LineInIngestConfig`](#lineiningestconfig) — `linein_id`, `ingest_tcp_host`, `ingest_tcp_port` (e.g. `7080`), `ingest_sample_rate`, `ingest_resampler`, `capture_device`, `vad_threshold_db`, `vad_hold_ms`.

### GET /api/linein/{lineinId}/bridge-status

Get bridge assignment status for a line-in input.

**Parameters:** `lineinId` (path, string, required).

**Response `200`:** [`LineInBridgeStatusResponse`](#lineinbridgestatusresponse) — `linein_id`, `bridge_id`, `connected` (boolean), `state`, `received_at`, `device`.

---

## Library

Local media library management: index status, rescans, uploads, deletions, and network storage locations.

### GET /admin/api/content/library/status

Get library index status.

**Response `200`:** [`LibraryStatus`](#librarystatus) — `scanning` (boolean), `indexedTracks`, `indexedAlbums`, `indexedArtists` (integers), `lastScanAt` (date-time, nullable).

### POST /admin/api/content/library/rescan

Trigger a full library rescan.

**Response `200`:** rescan started, no schema. **Error `409`:** scan already in progress (`ErrorResponse`).

### POST /admin/api/content/library/upload

Upload audio files. Multipart, max 32 MB.

**Request body** (`multipart/form-data`, required): `files: binary[]`.

**Response `200`:** [`UploadResult`](#uploadresult) — `imported`, `skipped` (integers), `errors: string[]`.

### GET /admin/api/content/library/covers

List library cover art entries.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `start` | query | integer | no | default `0` |
| `limit` | query | integer | no | default `50` |

**Response `200`:** open object (`additionalProperties: true`).

### DELETE /admin/api/content/library/tracks

Delete tracks by ID.

**Request body** (`application/json`, required): `{ "trackIds": ["<string>", ...] }`.

**Response `200`:** deleted, no schema.

### DELETE /admin/api/content/library/albums

Delete albums by ID.

**Request body** (`application/json`, required): `{ "albumIds": ["<string>", ...] }`.

**Response `200`:** deleted, no schema.

### DELETE /admin/api/content/library/artists

Delete artists by ID.

**Request body** (`application/json`, required): `{ "artistIds": ["<string>", ...] }`.

**Response `200`:** deleted, no schema.

### GET /admin/api/content/library/storages

List network storage locations.

**Response `200`:** `{ "storages": StorageEntry[] }` — see [`StorageEntry`](#storageentry) below.

### POST /admin/api/content/library/storages

Add a network storage location.

**Request body** (`application/json`, required): [`StorageEntry`](#storageentry).

**Response `200`:** `StorageEntry` (the added entry, presumably with server-assigned `id`).

### DELETE /admin/api/content/library/storages/{storageId}

Remove a storage location.

**Parameters:** `storageId` (path, string, required).

**Response `204`:** removed. **Error `400`:** `ErrorResponse`.

### GET /admin/api/content/library/storages/{storageId}/status

Get storage connection status.

**Parameters:** `storageId` (path, string, required).

**Response `200`:** open object (`additionalProperties: true`).

---

## Radio

Custom radio station management.

### GET /admin/api/content/radio/custom

List custom radio stations.

**Response `200`:** `{ "stations": RadioStation[] }` — each `{ id, name, url }`.

### POST /admin/api/content/radio/custom

Add a custom radio station.

**Request body** (`application/json`, required): `{ "name": "<string>", "url": "<uri>" }`.

**Response `200`:** [`RadioStation`](#radiostation) — the created station.

### DELETE /admin/api/content/radio/custom/{stationId}

Remove a custom radio station.

**Parameters:** `stationId` (path, string, required).

**Response `204`:** removed. **Error `400`:** `ErrorResponse`.

### POST /admin/api/content/radio/tunein/validate

Validate a TuneIn/stream URL before adding it as a station.

**Request body** (`application/json`, required): `{ "url": "<uri>" }`.

**Response `200`:** `{ "valid": <boolean>, "error": <string|null> }`.

---

## Logs

Log access and level control.

### GET /admin/api/logs

Get recent log entries.

**Response `200`:** `{ "entries": LogEntry[] }` — each [`LogEntry`](#logentry): `timestamp` (Unix ms), `level` (`spam`\|`debug`\|`info`\|`warn`\|`error`), `component`, `message`.

### GET /admin/api/logs/stream

Stream live log output via Server-Sent Events.

**Response `200`:** `text/event-stream` body (string stream of log entries).

### POST /admin/api/logs/level

Change the active log level.

**Request body** (`application/json`, required): `{ "level": "spam" | "debug" | "info" | "warn" | "error" | "none" }`.

**Response `200`:** level changed, no schema.

---

## Config

Server configuration — full-document and sub-path access, plus containerized-deployment re-initialization (tagged `Config` in the spec despite appearing in the "Updates" section of the file).

### GET /admin/api/config

Get the full server configuration.

**Response `200`:** open object (`additionalProperties: true`) — schema is not modeled, arbitrary config tree.

### PUT /admin/api/config

Replace the full configuration.

**Request body** (`application/json`, required): open object (`additionalProperties: true`).

**Response `200`:** config replaced.

### PATCH /admin/api/config

Partially update the configuration.

**Request body** (`application/json`, required): open object (`additionalProperties: true`).

**Response `200`:** config patched.

### DELETE /admin/api/config

Reset configuration to defaults.

**Response `204`:** reset, no body.

### GET /admin/api/config/{path}

Get a specific config sub-path.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `path` | path | string | yes | Dot-separated config path, e.g. `zones.1.name` |

**Response `200`:** open object (`additionalProperties: true`) — the value at that path.

### DELETE /admin/api/config/{path}

Delete a config key.

**Parameters:** `path` (path, string, required — dot-separated).

**Response `204`:** deleted, no body.

### POST /admin/api/setup/reinitialize

Re-initialize the server. Containerized deployments only.

**Response `200`:** re-initialized, no schema.

**Error `501`:** not supported in non-containerized deployments (no schema documented).

---

## Alerts

Alert sound file management (built-in, custom-uploaded, and per-file metadata/revert).

### GET /admin/api/alerts/files

List alert sound files.

**Response `200`:** `{ "files": AlertFile[] }` — each [`AlertFile`](#alertfile): `id`, `name`, `source` (`default`\|`custom`\|`uploaded`).

### POST /admin/api/alerts/event-sounds/upload

Upload a custom alert sound file. Multipart, max 32 MB. Allowed extensions: `.mp3`, `.wav`, `.ogg`, `.m4a`, `.aac`, `.flac`.

**Request body** (`multipart/form-data`, required): `file: binary`.

**Response `200`:** `{ "filename": "<string>", "size": <integer> }`.

### POST /admin/api/alerts/files/{alertId}

Update alert file metadata.

**Parameters:** `alertId` (path, string, required).

**Request body** (`application/json`, required): open object (`additionalProperties: true`).

**Response `200`:** updated, no schema.

### POST /admin/api/alerts/files/{alertId}/revert

Revert an alert file to its default.

**Parameters:** `alertId` (path, string, required).

**Response `204`:** reverted, no body.

---

## Groups

### GET /admin/api/groups

Get all zone groups (synchronized multi-zone playback groupings).

**Response `200`:** `{ "groups": ZoneGroup[] }` — each [`ZoneGroup`](#zonegroup): `id` (integer), `name`, `type`, `zones: integer[]` (member zone IDs).

---

## Updates

Admin UI and optional-component update management.

### POST /admin/api/adminui/update

Update the Admin UI itself to the latest (or a specific) release.

**Request body** (`application/json`, optional): `{ "release": "<string>|null" }` — specific release tag, or omit/`null` for latest.

**Response `200`:** [`UpdateResult`](#updateresult) — `ok` (boolean), `release`, `distUrl`, `targetDir`, `updatedAt` (date-time, nullable), `error` (nullable).

### POST /admin/api/components/update

Update an optional server component (e.g. a codec or transport plugin package).

**Request body** (`application/json`, required): `{ "name": "<string>", "version": "<string>|null" }` — `name` required (component package name), `version` optional (specific version, or omit for latest).

**Response `200`:** [`ComponentUpdateResult`](#componentupdateresult) — `ok`, `name`, `requestedVersion` (nullable), `installed` (nullable), `declared` (nullable), `updatedAt` (date-time, nullable), `error` (nullable).

---

## Data Models

Referenced schemas not already fully inlined above.

### LoginResponse

`ok` (boolean), `username` (string), `tokenRights` (integer), `loginAt` (integer, Unix ms), `expiresAt` (integer, Unix ms).

### MeResponse

`ok` (boolean), `username` (string), `loginAt` (integer), `expiresAt` (integer).

### ServerInfo

See fields table under [`GET /admin/api/info`](#get-adminapiinfo).

### ZoneAdminState

| Field | Type | Notes |
|---|---|---|
| `id` | integer | |
| `name` | string | |
| `title` | string | current track title |
| `artist` | string | |
| `album` | string | |
| `sourceName` | string | |
| `station` | string | |
| `state` | string | `play` \| `pause` \| `stop` |
| `powerState` | string | `on` \| `off` |
| `coverurl` / `coverUrl` | string | both casings present in spec |
| `updatedAt` | integer | Unix ms |
| `tech` | object | technical details, see below |

`tech` sub-fields: `input` / `output` (open objects — adapter details), `inputProvider` / `outputTarget` (string, nullable), `outputs: string[]`, `transports: string[]`, `session` (open object), `streams: { mp3: string|null, pcm: string|null }`.

### ZoneStatesResponse

`zones: ZoneAdminState[]`, `system: { now (Unix ms), loadavg: number[], uptimeSec, clockOffsetMs (nullable), cores }`.

### ZoneGroup

`id` (integer), `name` (string), `type` (string), `zones: integer[]`.

### NamedItem

`id` (string), `label` (string), `description` (string). Generic `{id, label, description}` shape reused for state controllers and transport type listings.

### TransportsResponse

See [`GET /admin/api/transports`](#get-adminapitransports).

### DeviceListResponse

Open object (`additionalProperties: true`) — shape varies per transport type; no fixed schema in the spec.

### LineInBridge

`bridge_id` (string), `hostname` / `version` / `ip` / `mac` (string, nullable), `assigned_input_id` (string, nullable), `last_seen` (date-time, nullable), `capture_devices: CaptureDevice[]`.

### CaptureDevice

`id` (string), `name` (string, nullable), `channels` (integer, nullable), `sample_rates: integer[]` (nullable).

### LineInBridgeRegistration

`bridge_id` (string, **required**), `hostname`, `version`, `ip`, `mac` (all string, optional), `capture_devices: CaptureDevice[]` (optional).

### LineInBridgeConfig

Open object (`additionalProperties: true`).

### LineInBridgeStatus

`state`, `device`, `format`, `last_error` (string, nullable); `rate`, `channels`, `vad_hold_ms` (integer, nullable); `rms_db`, `vad_threshold_db` (number, nullable); `track_change` (boolean, nullable); `capture_devices: CaptureDevice[]` (nullable).

### LineInBridgeStatusResponse

`linein_id` (string), `bridge_id` (string, nullable), `connected` (boolean), `state` (string, nullable), `received_at` (date-time, nullable), `device` (string, nullable).

### LineInIngestConfig

`linein_id` (string), `ingest_tcp_host` (string), `ingest_tcp_port` (integer, e.g. `7080`), `ingest_sample_rate` (integer, nullable), `ingest_resampler` (string, nullable), `capture_device` (string, nullable), `vad_threshold_db` (number, nullable), `vad_hold_ms` (integer, nullable).

### LibraryStatus

`scanning` (boolean), `indexedTracks` / `indexedAlbums` / `indexedArtists` (integer), `lastScanAt` (date-time, nullable).

### UploadResult

`imported` (integer), `skipped` (integer), `errors: string[]`.

### StorageEntry

`id` (string), `name` (string), `path` (string), `type`: `smb` \| `nfs` \| `local`.

### RadioStation

`id` (string), `name` (string), `url` (uri string).

### LogEntry

`timestamp` (integer, Unix ms), `level`: `spam` \| `debug` \| `info` \| `warn` \| `error`, `component` (string), `message` (string).

### AlertFile

`id` (string), `name` (string), `source`: `default` \| `custom` \| `uploaded`.

### UpdateResult

`ok` (boolean), `release` (string), `distUrl` (string), `targetDir` (string), `updatedAt` (date-time, nullable), `error` (string, nullable).

### ComponentUpdateResult

`ok` (boolean), `name` (string), `requestedVersion` (string, nullable), `installed` (string, nullable), `declared` (string, nullable), `updatedAt` (date-time, nullable), `error` (string, nullable).

### ErrorResponse

`error` (string), `message` (string, nullable). See [Error envelope](#error-envelope) above.
