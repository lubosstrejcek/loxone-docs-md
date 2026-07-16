# PMS & Access API

The PMS & Access API is a robust solution designed to streamline many tasks within a hospitality management system. It covers four functional areas: User Configuration, Door Opening, Room Moods, and Room Status.

Version: **1.0.1**

Base URL (per spec `servers`): `https://miniserver-ip/jdev/sps` — all endpoint paths below are relative to this. Every endpoint is a Loxone Miniserver `jdev/sps/...` command, so the full URL for e.g. `GET /getgrouplist` is `https://miniserver-ip/jdev/sps/getgrouplist`.

Useful links from the spec:
- [User Management Documentation](https://www.loxone.com/wp-content/uploads/datasheets/UserManagement.pdf)
- [Structure File](https://www.loxone.com/wp-content/uploads/datasheets/StructureFile.pdf)
- [Communicating with the Loxone Miniserver](https://www.loxone.com/wp-content/uploads/datasheets/CommunicatingWithMiniserver.pdf)

## Authentication

Every operation accepts either scheme (`security` is an OR of the two on each path):

| Scheme | Type | Notes |
|---|---|---|
| `hospitality_auth` | HTTP Basic | username/password Basic auth |
| `bearer_auth` | HTTP Bearer (JWT) | `Authorization: Bearer <token>` |

## Response envelope

All 17 endpoints return the same Miniserver-style envelope shape on success and on error — there is no per-endpoint custom schema, only different `control`/`value` content:

```json
{
  "LL": {
    "control": "dev/sps/<path that was called>",
    "value": "<string — meaning depends on endpoint, see below>",
    "Code": "200"
  }
}
```

- `control` — echoes the invoked command path.
- `value` — a string whose content is endpoint-specific: sometimes a plain scalar (e.g. `"1"`), sometimes a JSON string that must be parsed again (e.g. serialized user details or music favorites), sometimes empty on error.
- `Code` — the HTTP-style status code as a **string**, e.g. `"200"`, `"400"`, `"423"`, `"500"`.

Every endpoint declares a `200` response and a `default` (error) response using this same envelope; per-endpoint sections below only call out what `value` actually contains and which error codes are documented.

## Secured commands (`/ios/{hash}/...`)

Several devices can be configured with `IsSecured = true` in the Structure File (`LoxAPP3.json`, under the control's `details`). Depending on that flag you must call either the plain `/io/...` command or the `/ios/{hash}/...` variant, which additionally requires a `{hash}` of the visualization password as the first path segment:

1. Request the visualization password from the user (`{visuPw}`).
2. Call `jdev/sys/getvisusalt/{user}` on the Miniserver to get `key`, `salt`, and `hashAlg`.
3. Hash: `{hashAlg}({visuPw}:{salt})` → `{visuPwHash}` (uppercase).
4. HMAC: `HMAC-{hashAlg}({visuPwHash}, key)` → `{hash}` — this is the path parameter.

More detail: [Communicating with the Miniserver, "Secured Commands"](https://www.loxone.com/wp-content/uploads/datasheets/CommunicatingWithMiniserver.pdf#page=14).

Every UUID-taking endpoint below (NFC code touch, Intelligent Room Controller, Audio Player, Room Status block) exists in both an unsecured `/io/...` form and a secured `/ios/{hash}/...` form. Check the device's `IsSecured` field in the Structure File to know which to use.

## Data Models

### UserConfiguration

Used as the request body for `POST /configureuser` (and, base64-encoded, for `GET /configureuser`). Required: `name`.

| Field | Type | Description |
|---|---|---|
| `name` | string | Username used to log in via the app. **Required.** |
| `userid` | string | ID returned by the NFC permission block when granting access; in Loxone Config this is the "NFC Code Touch ID" field. May be empty. |
| `isAdmin` | boolean | Whether the user has administrative rights on the Miniserver. |
| `changePassword` | boolean | Whether the user may change their password from within the apps. |
| `masterAdmin` | boolean | Legacy flag (pre-config-11.0) marking the one non-removable main admin. |
| `userRights` | integer (int32) | The user's rights/permissions bitmask. |
| `password` | string | Hash of the user's login password. See password-hashing steps under `POST /configureuser` below. |
| `visupassword` | string | Hash of the user's visualization password. Same hashing approach as `password`. |
| `scorePWD` | integer (int32) | Strength score of `password`. |
| `scoreVisuPWD` | integer (int32) | Strength score of `visupassword`. |
| `userState` | integer (int32) | Whether the user is active and may log in / get access. |
| `usergroups` | string[] | UUIDs of the groups this user belongs to (see `GET /getgrouplist`). |
| `nfcTags` | string[] | NFC tags associated with this user. |
| `keycodes` | string[] | Numeric keycode(s) (2-8 digits, digits 0-9, passed as string, hashed once stored). Currently only one keycode per user is supported even though this is an array. |

The response to `configureuser` returns a richer, server-populated object as a JSON string in `LL.value`, including fields not present in the request schema: `desc`, `uuid`, `ocppid`, `firstName`, `lastName`, `email`, `phone`, `uniqueUserId`, `company`, `department`, `personalno`, `title`, `debitor`, `customField1`-`customField5`, `lastEdit`, `trustMember`, and `customFields` (array of the 5 custom field labels), plus `nfcTags`/`keycodes` as objects (`{name, id}` / `{code}`) rather than bare strings. Treat the request schema (`UserConfiguration`) and the response shape as related but not identical.

## User Configuration

Simplifies user creation and NFC tag assignment: create a user, set an NFC code touch to learning mode, and assign the learned tag to the user — in one call, or as separate steps.

Each command uses the NFC code touch `{uuid}`, found in the Structure File (`LoxAPP3.json`) under `controls` by device name. A system may have multiple NFC Code Touch devices; the caller must pick which one to use for learning.

Assigning a user to a group (via `usergroups`) is required for the user to have any access; group UUIDs come from `GET /getgrouplist`.

### GET /getgrouplist

Lists all available user-groups and additional information. Needed before creating a user, since `usergroups` on `UserConfiguration` must reference valid group UUIDs.

**Parameters:** none.

**Request body:** none.

**Response `200`:** `LL.value` is a JSON string (must be parsed) — an array of group objects:

```json
[
  {
    "name": "User",
    "description": "User",
    "uuid": "1e05269f-015d-3de4-ffffbb105e80296f",
    "type": 0,
    "userRights": 129
  },
  {
    "name": "Full access",
    "description": "Full access",
    "uuid": "1e05269f-015d-3de8-ffffbb105e80296f",
    "type": 4,
    "userRights": 4294967295
  }
]
```

**Error (`default`):** standard envelope, `Code` `"500"` example given, `value` empty.

### POST /configureuser

Creates or updates a user, optionally teaching in an NFC tag in the same call.

- If `nfcUuid` is provided, the specified NFC Code Touch is set to learning mode and the call waits (up to `timeout`) for a tag to be presented and learned.
- If `nfcUuid` is omitted, only the user is created/updated, with no NFC assignment.
- Assign the user to at least one group via `usergroups` (UUIDs from `GET /getgrouplist`).

**Password hashing** (for both `password` and `visupassword`):
1. `GET jdev/sys/getkey2/{username}` → returns `{salt}` and `{hashAlg}` (recent Miniservers use SHA256; salt is user-specific and long-lived; the returned `key` is not used here).
2. `passHash = {hashAlg}({password} + ":" + {salt}).toUpperCase()`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `nfcUuid` | query | string | no | UUID of the NFC code touch to set to learning mode. |
| `timeout` | query | integer | no | Milliseconds to stay in learning mode. Default `7000`. |

**Request body** (`application/json`, required): [`UserConfiguration`](#userconfiguration).

**Response `200`:** `LL.value` is a JSON string of the created/updated user, e.g.:

```json
{
  "name": "Name",
  "desc": "",
  "uuid": "1e213699-03aa-168f-ffff504f94a1173b",
  "userid": "1236",
  "userState": 0,
  "isAdmin": false,
  "changePassword": true,
  "masterAdmin": false,
  "userRights": 16416,
  "scorePWD": 0,
  "scoreVisuPWD": -1,
  "usergroups": [],
  "nfcTags": [{ "name": "Tester-1-editedNFC", "id": "7E D9 EA EC FE 2A 9F CB EC" }],
  "keycodes": [{ "code": "A73289F7CAE7B78F9341026A482E578CD27D924F" }],
  "customFields": ["Custom Field 1", "Custom Field 2", "Custom Field 3", "Custom Field 4", "Custom Field 5"]
}
```

(See [Data Models](#data-models) for the full field list of the response shape, which is a superset of the request schema.)

**Error (`default`):** e.g. `Code "400"`, `value` `"NFC learn failure"`.

### GET /configureuser

Functionally identical to `POST /configureuser` (create/update a user, optionally teach in an NFC tag), but the user JSON is passed as a **Base64-encoded** query parameter instead of a request body. **The spec recommends using `POST /configureuser` instead.**

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `nfcUuid` | query | string | no | UUID of the NFC code touch to set to learning mode. |
| `timeout` | query | integer | no | Milliseconds to stay in learning mode. Default `7000`. |
| `userjson` | query | string | yes | Base64 encoding of the [`UserConfiguration`](#userconfiguration) JSON. |

**Request body:** none (all data passed via query string).

**Response `200` / error:** same envelope shape as `POST /configureuser` above.

### GET /discovernfc/{nfcUuid}

Sets the given NFC code touch to learning mode so a tag can be discovered/read without necessarily being tied to `configureuser` in the same call. The learned tag still needs to be assigned to a user afterward to grant it permissions.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `nfcUuid` | path | string | yes | UUID of the NFC code touch to set to learning mode. |
| `timeout` | query | integer | no | Milliseconds to stay in learning mode. Default `7000`. |

**Request body:** none.

**Response `200`:** `LL.value` is the learned NFC tag ID as a string, e.g. `"04 1A 63 BA 81 5E 80 00"`.

**Error (`default`):** e.g. `Code "400"`, `value` `"NFC learn failure"`.

## Door Opening

Sends a pulse to an output on an NFC code touch function block — typically to open a door. Determine `outputNr` (1-6) from the Structure File under the device's `details.accessOutputs.q1`...`q6`.

Whether to use `/io/...` (unsecured) or `/ios/{hash}/...` (secured) depends on the NFC code touch's `IsSecured` flag in the Structure File — see [Secured commands](#secured-commands-ioshashpath) above.

### GET /io/{nfcUuid}/output/{outputNr}

Sends a pulse to the specified output on the NFC code touch block. Use only when the device's `IsSecured` is `false`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `nfcUuid` | path | string | yes | UUID of the NFC code touch on which the output will be triggered. |
| `outputNr` | path | integer | yes | Output number to trigger, 1-6. |

**Request body:** none.

**Response `200`:** `LL.value` echoes which output was triggered, e.g. `"output/1"`.

**Errors (`default`):**
- `500` — NFC code touch uses interface password (should use the `/ios/` secured variant instead).
- `423` — user is not permitted to execute the command right now, or `outputNr` is out of range.

### GET /ios/{hash}/{nfcUuid}/output/{outputNr}

Secure-command variant of the above. Use when the device's `IsSecured` is `true`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | Hash of the visualization password — see [Secured commands](#secured-commands-ioshashpath). |
| `nfcUuid` | path | string | yes | UUID of the NFC code touch on which the output will be triggered. |
| `outputNr` | path | integer | yes | Output number to trigger, 1-6. |

**Request body:** none.

**Response `200`:** `LL.value` echoes which output was triggered, e.g. `"output/1"`.

**Errors (`default`):**
- `500` — NFC code touch password hash incorrect.
- `423` — user is not permitted to execute the command right now, or `outputNr` is out of range.

## Room Moods

Sets room temperature and/or the default-played music favorite via the room's Intelligent Room Controller (IRC) and Audio Player.

**Temperature:** `{ircUuid}` comes from the Structure File (`controls`, by device name). Check `details.singleComfortTemperature` on the IRC:
- `true` → only call `setComfortTemperature`.
- `false` → `setComfortTemperature` sets the heating comfort temperature and `setComfortTemperatureCool` sets the cooling comfort temperature; both may be needed.

**Music:** `{audioPlayerUuid}` comes from the Structure File the same way. Favorite IDs and names come from `GET .../getmusicfavorites`.

As with Door Opening, each device exposes both `/io/...` and `/ios/{hash}/...` forms depending on its `IsSecured` flag — see [Secured commands](#secured-commands-ioshashpath).

### GET /io/{ircUuid}/setComfortTemperature/{temp}

Sets the comfort temperature on the Intelligent Room Controller. If the block does not use a single temperature, this sets the **heating** comfort temperature specifically.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `ircUuid` | path | string | yes | UUID of the Intelligent Room Controller. |
| `temp` | path | number | yes | Temperature to set, e.g. `22.5`. |

**Request body:** none.

**Response `200`:** `LL.value` e.g. `"setcomforttemperature/20"`.

**Errors (`default`):**
- `500` — IRC uses a secure command (use the `/ios/` variant instead).
- `423` — user not permitted to execute the command right now.

### GET /io/{ircUuid}/setComfortTemperatureCool/{temp}

Sets the **cooling** comfort temperature on the Intelligent Room Controller. Use only when the block does not use a single temperature (`singleComfortTemperature = false`); otherwise use `setComfortTemperature`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `ircUuid` | path | string | yes | UUID of the Intelligent Room Controller. |
| `temp` | path | number | yes | Temperature to set, e.g. `14`. |

**Request body:** none.

**Response `200`:** `LL.value` e.g. `"setcomforttemperaturecool/14"`.

**Errors (`default`):**
- `500` — IRC uses a secure command (use the `/ios/` variant instead).
- `423` — user not permitted to execute the command right now.

### GET /ios/{hash}/{ircUuid}/setComfortTemperature/{temp}

Secure-command variant of `setComfortTemperature`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | Hash of the visualization password. |
| `ircUuid` | path | string | yes | UUID of the Intelligent Room Controller. |
| `temp` | path | number | yes | Temperature to set, e.g. `22.5`. |

**Request body:** none.

**Response `200`:** `LL.value` e.g. `"setcomforttemperature/20"`.

**Errors (`default`):**
- `500` — IRC visualization password hash incorrect.
- `423` — user not permitted to execute the command right now.

### GET /ios/{hash}/{ircUuid}/setComfortTemperatureCool/{temp}

Secure-command variant of `setComfortTemperatureCool`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | Hash of the visualization password. |
| `ircUuid` | path | string | yes | UUID of the Intelligent Room Controller. |
| `temp` | path | number | yes | Temperature to set, e.g. `14`. |

**Request body:** none.

**Response `200`:** `LL.value` e.g. `"setcomforttemperaturecool/14"`.

**Errors (`default`):**
- `500` — IRC visualization password hash incorrect.
- `423` — user not permitted to execute the command right now.

### GET /io/{audioPlayerUuid}/getmusicfavorites

Retrieves the list of music favorites configured for an Audio Player, with each favorite's play-priority position, numeric ID, and name.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `audioPlayerUuid` | path | string | yes | UUID of the Audio Player. |

**Request body:** none.

**Response `200`:** `LL.value` is a JSON string (must be parsed):

```json
{
  "favorites": [
    { "priority": 1, "id": 3, "name": "Rock" },
    { "priority": 2, "id": 1, "name": "Jazz" },
    { "priority": 3, "id": 4, "name": "Pop" },
    { "priority": 4, "id": 5, "name": "Hip-Hop" },
    { "priority": 5, "id": 2, "name": "Classical" }
  ]
}
```

**Errors (`default`):**
- `400` — Audio Player has no favorites.
- `404` — no Audio Player found with the given `audioPlayerUuid`.
- `500` — Audio Player uses a visualization password (use the `/ios/` variant instead).

### GET /ios/{hash}/{audioPlayerUuid}/getmusicfavorites

Secure-command variant of `getmusicfavorites`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | Hash of the visualization password. |
| `audioPlayerUuid` | path | string | yes | UUID of the Audio Player. |

**Request body:** none.

**Response `200`:** same `{ "favorites": [...] }` JSON string as the unsecured variant.

**Errors (`default`):**
- `400` — Audio Player has no favorites.
- `404` — no Audio Player found with the given `audioPlayerUuid`.
- `500` — Audio Player visualization password incorrect.

### GET /io/{audioPlayerUuid}/setmusicfavorite/{favoriteID}

Sets which music favorite plays by default/first in the room. The guest can still switch favorites afterward.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `audioPlayerUuid` | path | string | yes | UUID of the Audio Player. |
| `favoriteID` | path | number | yes | ID of the favorite to set as first choice (from `getmusicfavorites`). |

**Request body:** none.

**Response `200`:** `LL.value` is the favorite ID that was set, e.g. `1`.

**Errors (`default`):**
- `404` — no Audio Player found with the given `audioPlayerUuid`.
- `500` — Audio Player uses a visualization password (use the `/ios/` variant instead).
- Example error text given for invalid input: `400` — `"favorite id value is invalid"` (note: spec's error description list only mentions 404/500, but the example payload shows 400; treat 400 as possible too).

### GET /ios/{hash}/{audioPlayerUuid}/setmusicfavorite/{favoriteID}

Secure-command variant of `setmusicfavorite`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | Hash of the visualization password. |
| `audioPlayerUuid` | path | string | yes | UUID of the Audio Player. |
| `favoriteID` | path | number | yes | ID of the favorite to set as first choice. |

**Request body:** none.

**Response `200`:** `LL.value` is the favorite ID that was set, e.g. `1`.

**Errors (`default`):**
- `404` — no Audio Player found with the given `audioPlayerUuid`.
- `500` — Audio Player visualization password hash incorrect.
- `400` — `"favorite id value is invalid"` (see note above; same discrepancy in the source spec).

## Room Status

Retrieves or sets a room's status (e.g. clean/unclean, occupied, do-not-disturb) via a Room Status function block. Status ID-to-label mappings are defined per installation in the Structure File under the block's `details.outputs`.

`{roomstatusUuid}` comes from the Structure File (`controls`, by device name). As elsewhere, use `/io/...` or `/ios/{hash}/...` depending on the block's `IsSecured` flag — see [Secured commands](#secured-commands-ioshashpath).

### GET /io/{roomstatusUuid}/status

Retrieves the currently active Room Status id.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `roomstatusUuid` | path | string | yes | UUID of the Room Status block. |

**Request body:** none.

**Response `200`:** `LL.value` is the active status id, e.g. `1`. A value of `"0"` means no output is currently active.

**Errors (`default`):**
- `404` — no Room Status block found with the given `roomstatusUuid`.
- `500` — Room Status block uses a visualization password (use the `/ios/` variant instead).

### GET /ios/{hash}/{roomstatusUuid}/status

Secure-command variant of `status`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | Hash of the visualization password. |
| `roomstatusUuid` | path | string | yes | UUID of the Room Status block. (The spec's parameter description mislabels this as "Audio Player" — it is the Room Status block UUID, per the path and operation.) |

**Request body:** none.

**Response `200`:** `LL.value` is the active status id, e.g. `1`. `"0"` means no output currently active.

**Errors (`default`):**
- `404` — no Room Status block found with the given `roomstatusUuid`.
- `500` — Room Status block visualization password hash incorrect.

### GET /io/{roomstatusUuid}/{idToActivate}

Sets the Room Status to the given id.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `roomstatusUuid` | path | string | yes | UUID of the Room Status block. |
| `idToActivate` | path | integer | yes | The status id to activate. |

**Request body:** none.

**Response `200`:** `LL.value` echoes the set id, e.g. `"1"`.

**Errors (`default`):**
- `404` — no Room Status block found with the given `roomstatusUuid`.
- `500` — Room Status block uses a visualization password (`value` is empty).
- `500` — invalid status id (e.g. `value: "17"` for an id not defined on this block).

### GET /ios/{hash}/{roomstatusUuid}/{idToActivate}

Secure-command variant of setting Room Status.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | Hash of the visualization password. |
| `roomstatusUuid` | path | string | yes | UUID of the Room Status block. (Spec parameter description again mislabels this as "Audio Player"; it's the Room Status block UUID.) |
| `idToActivate` | path | integer | yes | The status id to activate. |

**Request body:** none.

**Response `200`:** `LL.value` echoes the set id, e.g. `"1"`.

**Errors (`default`):**
- `404` — no Room Status block found with the given `roomstatusUuid`.
- `500` — Room Status block visualization password hash incorrect (`value` is empty).
- `500` — invalid status id (e.g. `value: "17"`).
