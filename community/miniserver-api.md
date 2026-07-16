# Loxone MiniServer API

> **⚠️ Unofficial / community-sourced.** Reverse-engineered by [mr-manuel/Loxone_api_documentation](https://github.com/mr-manuel/Loxone_api_documentation) from the Loxone app bundle and the open-source `lox-audioserver` project — this is NOT an official Loxone document. Cross-check against official docs where they overlap; treat with more skepticism than the rest of `docs/`.

Version: **1.0.0**. Servers (per spec `servers`): `http://{host}` where `{host}` defaults to `192.168.1.77` (MiniServer IP or hostname) — all paths below are relative to this. Every command can also be sent as a WebSocket text frame on `ws://{host}/ws/rfc6455` (the spec's preferred transport) using the same path as the command string; the HTTP `GET {path}` form is described as a mirrored alternative. The spec defines **no OpenAPI `securitySchemes` / `security` blocks at all** — auth is described only in prose (see cross-check below) and in the dedicated Authentication endpoints.

## Cross-check against the official protocol doc

Compared against `../communicating-with-the-miniserver.md` (official, v17.0), specifically its `## Tokens` (legacy), `## Command Encryption`, and second `## Tokens` (JWT, "Available since 9.0, Updated in 10.2") sections.

**Where they agree:**
- Overall shape of the flow matches: discover API info → get an RSA public key → hash credentials → request a token → authenticate with a stored token on reconnect → refresh before expiry → kill on logout. The YAML's `info.description` "Authentication flow" (6 steps) and the official doc's "Acquiring tokens" → "Authenticating using tokens" → "Refreshing tokens" → "Killing tokens" sections describe the same lifecycle.
- `permission` semantics match exactly: YAML constrains `gettoken`'s `{permission}` to `enum: [2, 4]` with description "2=web, 4=app"; the official doc's permission bit-flag table confirms `0x00000002 Web — Short lived token, used for Web Interface` and `0x00000004 App — Long lived token, used for Apps`.
- `GET /jdev/sys/keyexchange/{sessionKey}` matches the official doc's step 7 (`jdev/sys/keyexchange/{encrypted-session-key}`) almost verbatim, including that it's the first command sent after opening the WebSocket.
- `GET /jdev/sys/enc/{command}` and `GET /jdev/sys/fenc/{command}` match the official "Command Encryption" step-by-step guide's `jdev/sys/enc/{enc-cipher}` (command-only encryption) and `jdev/sys/fenc/{enc-cipher}` (command + response encryption) exactly, including the RSA-then-AES key exchange the official doc describes (`GET /jdev/cfg/getPublicKey` matches the official Command-Encryption guide's step 1, which also names the endpoint `getPublicKey`, X.509/PEM format).
- `GET /jdev/sys/killtoken/{token}/{user}` matches the official doc's `killtoken` command name exactly.
- Token response fields largely line up: YAML's `TokenResponse.value` has `token`, `key`, `validUntil`, `tokenRights` — all present in the official doc's "Acquiring tokens" result list.

**Discrepancies and gaps (the important part):**
- **Legacy vs. JWT endpoint naming.** The YAML's primary/only documented token-acquisition endpoint is `GET /jdev/sys/gettoken/{hash}/{user}/{permission}/{clientId}/{clientName}`. The official doc explicitly deprecates this style ("Acquiring, refreshing and authenticating with legacy tokens is still supported, but deprecated... It is highly recommended to move to JSON Web Tokens") and documents the *recommended* endpoint as `jdev/sys/getjwt/{hash}/{user}/{permission}/{uuid}/{info}` with a companion `jdev/sys/refreshjwt/{tokenHash}/{user}`. The YAML never mentions `getjwt` or `refreshjwt` at all — it only has `gettoken` and `refreshtoken`, i.e. it documents the deprecated legacy flow as if it were the only/current one.
- **Missing `checktoken`.** The official doc's "Checking if tokens are valid" (`jdev/sys/checktoken/{tokenHash}/{user}`, available since 10.0) has no equivalent anywhere in the YAML.
- **Missing password-hashing chain / `getkey2`.** The YAML's description says only "Hash password → `GET /jdev/sys/gettoken/{hash}/...`" without ever defining how `{hash}` is derived. The official doc requires `jdev/sys/getkey2/{user}` first to obtain `{key}`, `{userSalt}`, `{hashAlg}`, then `{pwHash} = hashAlg("{password}:{userSalt}").toUpperCase()`, then `{hash} = HMAC-hashAlg("{user}:{pwHash}", key)`. There is no `getkey2` (or `getkey`) path anywhere in this YAML — a significant functional gap for anyone trying to implement login from this spec alone.
- **Missing Secured Commands entirely.** The official doc's "Secured Commands" mechanism (`jdev/sys/getvisusalt/{user}`, `jdev/sps/checkuservisupwd/{hash}`, and the `jdev/sps/ios/{hash}/{uuid}/{command}` path variant for `IsSecured` controls) has zero presence in this YAML — no `getvisusalt`, no `checkuservisupwd`, no `/ios/` paths. Notably, the sibling doc in this same `docs/` folder, `pms-access-api.md`, *does* fully document this exact mechanism (see its "Secured commands" section), so its absence here is a real gap in this particular spec rather than the feature not existing.
- **No mention that `getjwt`/token requests must be encrypted.** The official doc states plainly: "This request must be encrypted. Unencrypted getjwt requests will be declined with 400 Bad Request." The YAML's `gettoken` operation has no such note — an implementer following only the YAML could plausibly send an unencrypted request and get rejected without knowing why.
- **Field-name mismatch.** YAML's `TokenResponse.value.unsecurePassword` vs. the official doc's `{unsecurePass}` — different field name for the same "weak password" warning flag.
- **`getPublicKey` vs. `getcertificate`.** The YAML only documents `jdev/cfg/getPublicKey` (matches the official doc's older Command-Encryption guide). It doesn't mention the newer, more current step-by-step guide's `jdev/sys/getcertificate` flow (fetch full cert chain, verify against the Loxone Root CA, extract the public key from the leaf cert) — the more secure/current recommended approach per the official doc's top-level "Step-by-step guide" section.
- **`authwithtoken` hash-vs-plaintext ambiguity.** YAML's `GET /jdev/sys/authwithtoken/{token}/{user}` names the parameter `token` (implying plaintext). The official doc says the parameter should normally be a hash of the token (`HMAC(token, key)`), with "the token can also be sent in plaintext instead of a hash" only as an option since v11.2. The YAML doesn't surface this distinction at all.

Net assessment: the YAML is directionally correct on the high-level shape of authentication (RSA/AES key exchange, token-based auth, refresh/kill lifecycle, encrypted commands, web/app permission split) but documents the **deprecated legacy token flow**, omits the **recommended JWT flow** (`getjwt`/`refreshjwt`/`checktoken`), omits the **entire password-hashing prerequisite** (`getkey2`), and omits **Secured Commands** altogether. Treat this file's Authentication section as a rough map of the command surface, not a sufficient implementation guide — cross-reference `communicating-with-the-miniserver.md` for anything auth-related before writing code.

## Response envelope

Nearly every endpoint (all except `GET /data/LoxAPP3.json`, which returns the raw structure file) returns the same Miniserver-style envelope:

```json
{
  "LL": {
    "control": "<command path that was executed>",
    "value": "<endpoint-specific: string, number, or nested object>",
    "Code": "<HTTP-like status as string, e.g. \"200\">"
  }
}
```

The spec models two near-identical variants of this shape, both with the same three fields:
- **`IoResponse`** — used by `jdev/sps/io/{uuid}/{command}` control commands. `value` is typically the acknowledged value (often `"1"`/`"0"`), described generically as "Acknowledged value".
- **`MiniserverResponse`** — used by everything else (structure/config/user/calendar/statistics/pairing/PNS endpoints). `value` can be a string, number, or nested object depending on the command.

This spec (unlike `pms-access-api.md` in this same folder) documents **no `default`/error responses and no explicit error codes** for any operation — every path only declares a `200` response. Only `200` responses are noted per endpoint below; assume error behavior (4xx/5xx `Code` values) is undocumented here and must be verified against a live Miniserver or the official docs.

## Control types (`type` field in the structure file)

| Type string | Description |
|---|---|
| `InfoOnlyAnalog` | Read-only analog sensor value (most common type) |
| `InfoOnlyDigital` | Read-only digital sensor (on/off with custom labels) |
| `Switch` | Simple on/off switch |
| `Pushbutton` | Momentary pushbutton |
| `TextState` | Read-only text + icon state display |
| `Meter` | Energy / consumption meter (actual + totals) |
| `Dimmer` | Dimmable light output |
| `LightController` | Light scene controller (legacy) |
| `LightControllerV2` | Enhanced light scene controller with moods |
| `CentralLightController` | Centralized light group controller |
| `ColorPicker` | RGB color picker |
| `ColorPickerV2` | Enhanced color picker (HSV + Lumitech tunable white) |
| `Jalousie` | Blinds / shades / shutters |
| `CentralJalousie` | Centralized blinds group controller |
| `Gate` | Gate / barrier |
| `GarageDoor` | Garage door |
| `DoorLock` | Door lock |
| `CarGate` | Car gate |
| `WindowMonitor` | Window open/closed/tilted state monitor |
| `IRoomController` | Room climate controller (heating, legacy) |
| `IRoomControllerV2` | Enhanced room climate (heating + cooling + ventilation) |
| `IRoomControllerV2021` | Latest room climate controller |
| `ClimateController` | HVAC climate controller |
| `ClimateControllerUS` | US-style HVAC climate controller |
| `Ventilation` | Ventilation / air quality controller |
| `Alarm` | Security alarm system |
| `SmokeAlarm` | Smoke detector alarm |
| `AalSmartAlarm` | AAL smart alarm |
| `AalEmergency` | AAL emergency button |
| `Intercom` | Intercom / video doorbell |
| `NfcCodeTouch` | NFC/code access panel |
| `TimedSwitch` | Timed switch with countdown |
| `UpDownDigital` | Up/down digital control |
| `TimedPulse` | Timed pulse output |
| `Counter` | Event counter |
| `Hourcounter` | Operating hour counter with maintenance interval |
| `AlarmClock` | Scheduled alarm clock with wake profiles |
| `Daytimer` | Day/week schedule timer (analog or digital) |
| `ValueSelector` | Bounded analog value selector with step |
| `Slider` | Analog value slider |
| `Radio` | Multi-output selector (one-of-N or all-off) |
| `PresenceDetector` | Presence / motion sensor with lock and timeout |
| `Tracker` | GPS / asset tracker with entry log |
| `EnergyManager` | Energy management |
| `EnergyManager2` | Enhanced energy manager |
| `EFM` | Energy flow meter (multi-node: grid, generation, storage) |
| `LoadManager` | Power load manager with priority control |
| `Fronius` | Fronius inverter integration |
| `SolarPumpController` | Solar pump control |
| `PoolController` | Pool/spa automation |
| `Sauna` | Sauna control |
| `AudioZone` | Audio zone (legacy) |
| `AudioZoneV2` | Audio zone v2 (multiroom, linked to AudioServer) |
| `CentralAudioZone` | Centralized audio zone group controller |
| `SystemScheme` | Floor plan / system scheme visualization |
| `Webpage` | Embedded webpage widget |
| `ePaper` | E-paper display |
| `CarCharger` | EV charger |
| `CentralAlarm` | Central alarm group |
| `CentralGate` | Central gate group |
| `CentralLock` | Central lock group |
| `CentralPushButton` | Central pushbutton |
| `CentralWindow` | Central window group |

## Shared parameter: `uuid`

Almost every `jdev/sps/io/{uuid}/...` endpoint below takes this same path parameter (component `#/components/parameters/uuid`); it is only re-stated in full where an endpoint has additional parameters.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID from the structure file (`GET /data/LoxAPP3.json`), e.g. `12ab34cd-ef56-7890-abcd-ef1234567890`. |

---

## Authentication

Token-based authentication flow. See the [cross-check](#cross-check-against-the-official-protocol-doc) above — this section documents the **legacy** token endpoints as given in the spec.

### GET /jdev/cfg/api

Get API version and key-exchange info. Tagged both `Authentication` and `Structure` in the spec. **Parameters:** none. **Response `200`:** `ApiInfo` schema — `LL.value` is an object; fields shown in the schema example include none explicitly (schema only defines the envelope shape generically for this operation — see `MiniserverResponse`-style value).

### GET /jdev/cfg/getPublicKey

Get RSA public key for credential encryption. **Parameters:** none. **Response `200`:** `PublicKeyResponse` — `LL.value` is a string: PEM-encoded RSA public key.

### GET /jdev/sys/gettoken/{hash}/{user}/{permission}/{clientId}/{clientName}

Obtain an auth token. Per the spec description: `hash = HMAC-SHA1(SHA1(password) + ":" + user, sessionKey)`; `permission` = `2` (web) or `4` (app). **Note:** see cross-check — the official doc's current/recommended hash derivation differs (`getkey2` → `pwHash` → `HMAC(user:pwHash, key)`), and the official doc's current endpoint for this purpose is `getjwt`, not `gettoken`.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `hash` | path | string | yes | HMAC-SHA1 credential hash. |
| `user` | path | string | yes | Username. |
| `permission` | path | integer, enum `[2, 4]` | yes | 2=web, 4=app. |
| `clientId` | path | string | yes | Unique client identifier (UUID). |
| `clientName` | path | string | yes | Human-readable client name. |

**Response `200`:** `TokenResponse` — `LL.value` object: `token` (string), `key` (AES session key, string), `validUntil` (integer, Unix timestamp), `tokenRights` (integer bitmask), `unsecurePassword` (boolean).

### GET /jdev/sys/authwithtoken/{token}/{user}

Authenticate with an existing token.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | string | yes | The token (see cross-check: official doc normally expects a hash of the token here, plaintext only supported since v11.2). |
| `user` | path | string | yes | Username. |

**Response `200`:** `MiniserverResponse` — generic envelope.

### GET /jdev/sys/refreshtoken/{token}/{user}

Refresh a token before expiry.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | string | yes | Current token. |
| `user` | path | string | yes | Username. |

**Response `200`:** `TokenResponse` — same shape as `gettoken`.

### GET /jdev/sys/killtoken/{token}/{user}

Invalidate (kill) a token.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | string | yes | Token to kill. |
| `user` | path | string | yes | Username. |

**Response `200`:** `MiniserverResponse` — generic envelope.

### GET /jdev/sys/keyexchange/{sessionKey}

Exchange session key (WebSocket only). Sent as the first command over the WebSocket connection after connecting.

**Parameters:**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `sessionKey` | path | string | yes | AES session key, RSA-encrypted and Base64-encoded. |

**Response `200`:** `MiniserverResponse` — generic envelope ("Session established").

---

## Structure

### GET /data/LoxAPP3.json

Returns the complete structure file describing all rooms, categories, controls, and their state-variable UUIDs. Parse this once to resolve UUIDs before sending commands. **Parameters:** none. **Response `200`:** `StructureFile` schema (not wrapped in the `LL` envelope) — see [Structure File Schema](#structure-file-schema-loxapp3json) below for the full field breakdown.

Also see `GET /jdev/cfg/api` under [Authentication](#authentication) (dual-tagged `Authentication`/`Structure`) for API-version/key-exchange discovery, and `GET /jdev/cfg/version` under [Configuration](#configuration) for firmware version.

### Structure File Schema (LoxAPP3.json)

Top-level fields of the `StructureFile` object:

| Field | Type | Description |
|---|---|---|
| `lastModified` | string | Timestamp of last config change, format `YYYY-MM-DD HH:MM:SS`. Compare against `jdev/sps/LoxAPPversion3` to detect staleness of a cached copy. |
| `msInfo` | `MsInfo` | MiniServer identity, location, and regional settings. |
| `globalStates` | `GlobalStates` | System-wide state UUIDs (see below). |
| `operatingModes` | map<string, string> | Numeric mode ID → display name. IDs 0–11 system-defined (weekdays, holiday, heat/cool period); negative IDs are user-defined (e.g. `-1`=Alarm, `-5`=Party, `-6`=Away). |
| `modes` | map<uuid, `OperatingMode`> | Same operating modes, keyed by mode UUID instead of numeric ID. |
| `rooms` | map<uuid, `Room`> | Room UUID → Room. |
| `cats` | map<uuid, `Category`> | Category UUID → Category. |
| `controls` | map<uuid, `Control`> | Control UUID → Control — the main control registry. |
| `weatherServer` | `WeatherServer` | Weather integration metadata and state UUIDs. |
| `times` | map<string, `TimeEntry`> | Time zone ID → time zone definition. |
| `mailer` | map<uuid, `MailerEntry`> | UUID → email notification configuration. |
| `mediaServer` | map<uuid, `Control`> | UUID → media server control (AudioZoneV2 preset source). |
| `autopilot` | map<uuid, `AutopilotEntry`> | UUID → autopilot control (tracks rule changes). |
| `messageCenter` | map<uuid, `MessageCenterEntry`> | UUID → message center control (system notifications). |
| `partnerInfo` | `PartnerInfo` | Installer / integrator contact information. |

`MsInfo` fields: `serialNr`, `msName`, `projectName`, `localUrl` (LAN IP), `remoteUrl` (cloud/remote hostname), `hostname`, `tempUnit` (0=Celsius, 1=Fahrenheit), `currency`, `squareMeasure`, `location`, `latitude`, `longitude`, `altitude`, `languageCode` (ISO 639-2, e.g. "DEU"), `heatPeriodStart`/`heatPeriodEnd`/`coolPeriodStart`/`coolPeriodEnd` (format `MM-DD`), `catTitle`, `roomTitle`, `miniserverType` (0=Gen1, 1=Go, 2=Gen2, 3=Gen2 Go), `deviceMonitor` (UUID), `currentUser` (`CurrentUser`).

`CurrentUser` (values are server-side template placeholders resolved at login, not literal): `name` (`$$username`), `uuid` (`$$useruuid`), `isAdmin` (`"1"`/`"0"`, `$$isAdmin`), `changePassword` (`$$changePwd`), `userRights` (bitmask, `$$userRights`).

`Room` fields: `uuid`, `name`, `image` (icon path, e.g. `IconsFilled/location-pin.svg`), `defaultRating` (sort priority), `isFavorite`, `default` (true for built-in "Unassigned" room), `type` (integer), `color` (hex string).

`Category` fields: `uuid`, `name`, `image`, `defaultRating`, `isFavorite`, `default` (true for built-in "Unassigned" category), `type` (string: `undefined`/`lights`/`shading`/`climate`/`media`/`entrance`/`device`/`home`), `color`.

`OperatingMode` (from the `modes` map): `id` (integer; 0–11 system-defined per the `operatingModes` doc above), `name`.

`GlobalStates` (all values are subscribable state UUIDs): `operatingMode`, `sunrise`, `sunset` (Unix timestamp, seconds since midnight), `pastTasks`, `plannedTasks`, `notifications`, `modifications` (config change counter), `miniserverTime` (wall-clock Unix timestamp), `favColorSequences`, `favColors`, `liveSearch`, `userSettings`, `userSettingsTs`, `cloudservice`, `trustVersion`, `propsVersion`, `hasInternet` (`"1"`/`"0"`).

`WeatherServer`: `states.actual`/`states.forecast` (state UUIDs); `format.*` (printf-style display strings for `relativeHumidity`, `temperature`, `windSpeed`, `precipitation`, `barometricPressure`); `weatherTypeTexts` (map: weather type ID → name, e.g. 1=clear, 2=fair, 3=cloudy, 4=overcast, 5=covered); `weatherFieldTypes` (map: field ID → `WeatherFieldType`).

`WeatherFieldType`: `id` (known IDs: 1=Temperature, 2=Dew point, 3=Relative humidity, 4=Wind speed, 5=Wind direction, 6=Wind gust, 7=Wind gust direction, 8=UV index, 9=Precipitation, 10=Precipitation probability, 11=Barometric pressure, 26=Perceived temperature), `analog` (boolean), `unit`, `format`.

`TimeEntry`: `id` (integer), `name` (IANA zone name, e.g. `Europe/Rome`), `analog` (boolean).

`MailerEntry`: `id` (mailer UUID), `name`, `eMailAddress`.

`AutopilotEntry`: `name`, `uuidAction`, `states.changed` (fires on any rule), `states.history`.

`MessageCenterEntry`: `name`, `uuidAction`, `states.changed` (fires on new system message).

`PartnerInfo`: `name` (installer/company), `details` (phone/email/website etc., freeform object).

#### `Control` object

| Field | Type | Description |
|---|---|---|
| `uuid` | string | Control UUID. |
| `name` | string | Display name. |
| `type` | string | Control type string — see [Control types](#control-types-type-field-in-the-structure-file). |
| `uuidAction` | string | UUID to use when sending commands (may differ from the map key UUID). |
| `room` | string | Room UUID. |
| `cat` | string | Category UUID. |
| `defaultRating` | integer | Sort priority (higher = more prominent). |
| `isFavorite` | boolean | |
| `isSecured` | boolean | Whether commands require a PIN/password confirmation (see cross-check: Secured Commands are undocumented elsewhere in this spec). |
| `restrictions` | integer | Bitmask of user-right restrictions on this control. |
| `details` | object | Type-specific static configuration (see table below). |
| `states` | map<string, uuid> | State name → state UUID; subscribe over WebSocket for real-time updates (see table below). |
| `subControls` | map<string, `Control`> | Child controls (e.g. individual circuit dimmers within a `LightControllerV2`). Keys are composite `{parentUuid}/{slotName}`. |

`details` fields by control type (non-exhaustive, per spec):

| Type | Notable `details` fields |
|---|---|
| `InfoOnlyAnalog` | `format` (printf-style, e.g. `"%.1f °C"`) |
| `InfoOnlyDigital` | `text.on`, `text.off`, `color.on`, `color.off` |
| `Meter` | `type` (`unidirectional`/`bidirectional`), `actualFormat`, `totalFormat`, `powerName`, `displayType` |
| `Dimmer` | `jLockable` |
| `LightControllerV2` | `jLockable`, `masterValue` (subcontrol UUID), `masterColor` (subcontrol UUID), `controlHistory` |
| `ColorPickerV2` | `pickerType` (`Rgb`/`Lumitech`/`RGB+Lumitech`), `TWMin`, `TWMax` |
| `Jalousie` | `jLockable`, `isAutomatic`, `animation`, `type` |
| `IRoomControllerV2` | `timerModes`, `format`, `connectedInputs`, `possibleCapabilities`, `singleComfortTemperature`, `sources`, `linkedAcControls` |
| `Ventilation` | `modes`, `timerProfiles`, `type`, `hasPresence`, `hasIndoorHumidity`, `hasAirQuality`, `hasHeatExchanger` |
| `AlarmClock` | `hasNightLight`, `wakeAlarmSounds`, `snoozeDurationConnected` |
| `Daytimer` | `analog` (true = analog output), `format` |
| `ValueSelector` | `min`, `max`, `step`, `format`, `increaseOnly` |
| `Slider` | `min`, `max`, `step`, `format` |
| `Radio` | `allOff` (label), `outputs` (map: output index → name) |
| `AudioZoneV2` | `server` (media server UUID), `playerid`, `clientType`, `speakerConfig`, `volumeModes` |
| `EFM` | `actualFormat`, `totalFormat`, `storageFormat`, `nodes`, `rest`, `restMeter`, `restName` |
| `LoadManager` | `loads`, `mode` |
| `WindowMonitor` | `windows` |
| `SystemScheme` | `imagePath`, `imageVersion`, `schemeSize`, `controlReferences` |
| `Intercom` | `deviceType`, `videoInfo`, `audioInfo`, `outputs`, `lastBellEventImages` |

`states` fields by control type (state UUIDs to subscribe to over WebSocket after `jdev/sps/enablebinstatusupdate`; non-exhaustive, per spec):

| Type | State keys |
|---|---|
| `InfoOnlyAnalog` | `value` |
| `InfoOnlyDigital` | `active` |
| `TextState` | `textAndIcon`, `iconAndColor` |
| `Meter` | `jLocked`, `actual`, `total`, `totalDay`, `totalWeek`, `totalMonth`, `totalYear` |
| `Switch` | `jLocked`, `active`, `lockedOn` |
| `Pushbutton` | `jLocked`, `active` |
| `Dimmer` | `jLocked`, `position`, `min`, `max`, `step` |
| `ColorPickerV2` | `color`, `sequence`, `sequenceColorIdx` |
| `LightControllerV2` | `jLocked`, `activeMoods`, `moodList`, `activeMoodsNum`, `favoriteMoods`, `additionalMoods`, `circuitNames`, `daylightConfig`, `presence` |
| `Jalousie` | `jLocked`, `up`, `down`, `position`, `shadePosition`, `safetyActive`, `autoAllowed`, `autoActive`, `locked`, `infoText`, `autoInfoText`, `autoState`, `deviceState`, `targetPosition`, `targetPositionLamelle`, `adjustingEndPos` |
| `Gate` | `jLocked`, `position`, `active`, `preventOpen`, `preventClose` |
| `IRoomControllerV2` | `jLocked`, `tempActual`, `tempTarget`, `comfortTemperature`, `comfortTemperatureCool`, `comfortTolerance`, `absentMinOffset`, `absentMaxOffset`, `frostProtectTemperature`, `heatProtectTemperature`, `shadingCoolTemp`, `shadingHeatTemp`, `co2`, `humidityActual`, `actualOutdoorTemp`, `currentMode`, `shadingOut`, `active`, `activeMode`, `comfortTemperatureOffset`, `overrideEntries`, `prepareState`, `useOutdoor`, `operatingMode`, `overrideReason`, `excessEnergyTempOffset`, `averageOutdoorTemp`, `temperatureBoundaryInfo`, `capabilities`, `fan`, `ventMode`, `co2Target`, `airDeviceState`, `openWindow` |
| `ClimateControllerUS` | `jLocked`, `mode`, `controls`, `currentStatus`, `serviceMode`, `fanTimerUntil`, `modeTimerUntil`, `emergencyTimerUntil`, `demandCool`, `demandHeat`, `stage`, `minimumTempCooling`, `maximumTempHeating`, `actualOutdoorTemp`, `fan`, `emergencyOverride`, `humidity`, `threshold`, `excessEnergy`, `outdoorTempInfo`, `nextMaintenance`, `outdoorTempMode` |
| `Ventilation` | `jLocked`, `ventReason`, `speed`, `absenceMax`, `absenceMin`, `presenceMax`, `presenceMin`, `humidityIndoor`, `humidityMax`, `airQualityMax`, `airQualityIndoor`, `stoppedBy`, `controlInfo`, `activeTimerProfile`, `presence`, `overwriteUntil`, `mode`, `temperatureIndoor`, `temperatureOutdoor`, `temperatureTarget`, `temperatureSupport`, `frostTemp`, `activeMode`, `heatExchanger` |
| `Alarm` | `jLocked`, `armed`, `nextLevel`, `nextLevelDelay`, `nextLevelDelayTotal`, `level`, `startTime`, `armedAt`, `nextLevelAt`, `armedDelay`, `armedDelayTotal`, `sensors`, `disabledMove`, `events` |
| `Intercom` | `jLocked`, `bell`, `lastBellEvents`, `lastBellTimestamp` |
| `Daytimer` | `jLocked`, `mode`, `override`, `value`, `needsActivation`, `modeList`, `entriesAndDefaultValue`, `resetActive` |
| `AlarmClock` | `jLocked`, `isEnabled`, `isAlarmActive`, `confirmationNeeded`, `entryList`, `currentEntry`, `nextEntry`, `nextEntryMode`, `ringingTime`, `ringDuration`, `prepareDuration`, `snoozeTime`, `snoozeDuration`, `nextEntryTime`, `deviceState`, `deviceSettings`, `wakeAlarmSoundSettings` |
| `ValueSelector` | `jLocked`, `min`, `max`, `step`, `value` |
| `Slider` | `value`, `error` |
| `Radio` | `jLocked`, `activeOutput` |
| `PresenceDetector` | `jLocked`, `active`, `locked`, `events`, `time`, `activeSince`, `infoText`, `lockedUntil`, `activeUntil` |
| `Tracker` | `entries` |
| `Hourcounter` | `total`, `remaining`, `lastActivation`, `overdue`, `maintenanceInterval`, `stateUnit`, `totalTime`, `active`, `overdueSince` |
| `AudioZoneV2` | `jLocked`, `power`, `volume`, `defaultVolume`, `alarmVolume`, `bellVolume`, `buzzerVolume`, `ttsVolume`, `maxVolume`, `volumeStep`, `isLocked`, `bluetooth`, `serverState`, `clientState`, `playState`, `presence` |
| `CentralLightController` / `CentralJalousie` / `CentralAudioZone` | `jLocked`, `events` (`CentralJalousie` also has `safetyActive`) |
| `WindowMonitor` | `numOpen`, `numClosed`, `numTilted`, `numOffline`, `numLocked`, `numUnlocked`, `windowStates` |
| `EFM` | `jLocked`, `Ppwr`, `Gpwr`, `Spwr`, `Pre`, `Pri`, `CO2`, `selfConsumption`, `actual0`, `actual1` |
| `LoadManager` | `jLocked`, `currentPower`, `peakOverloadPower`, `maxPower`, `maxTp`, `maxPowerExceeded`, `availablePower`, `lockedLoads`, `statusLoads` |

---

## System

### GET /jdev/sys/getminiserverinfo

Get MiniServer hardware and firmware info. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sys/check

Health check / keepalive ping. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sys/enc/{command}

Send an encrypted command (command-only AES encryption; see [cross-check](#cross-check-against-the-official-protocol-doc)).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `command` | path | string | yes | AES-encrypted command, Base64-encoded. |

**Response `200`:** `MiniserverResponse` — decrypted command result.

### GET /jdev/sys/fenc/{command}

Send a full encrypted command (AES command **and** AES-encrypted response, per official "Command Encryption" step-by-step guide).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `command` | path | string | yes | AES-encrypted command, Base64-encoded. |

**Response `200`:** `MiniserverResponse`.

---

## Blinds (Jalousie)

Blind / shade / shutter control. All take the shared `uuid` path parameter.

### GET /jdev/sps/io/{uuid}/Up

Move blind up (tilt open). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/Down

Move blind down (tilt closed). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/Stop

Stop movement. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/FullUp

Move fully open (100%). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/FullDown

Move fully closed (0%). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/Auto

Enable automatic shading mode. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/shade/{position}

Set position and slat angle. `position` encodes both blind position and slat angle as a composite value; 0 = fully open, 1 = fully closed.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `position` | path | number, `0`–`1` | yes | Target position (0 = open, 1 = closed). |

**Response `200`:** `IoResponse`.

---

## Lights

Light controller (scenes, dimmers, RGB). All take the shared `uuid` path parameter unless noted.

### GET /jdev/sps/io/{uuid}/On

Turn on (lights, switches, etc.). Dual-tagged `Lights`+`Switches` — the same command is used for `Switch`/`Pushbutton` controls under Switches. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/Off

Turn off. Dual-tagged `Lights`+`Switches`. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/plus

Increase brightness / next mood. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/minus

Decrease brightness / previous mood. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setBrightness/{value}

Set dimmer brightness (`Dimmer` control).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | integer, `0`–`100` | yes | Brightness percent. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setMoodToId/{moodId}

Activate a light scene / mood (`LightControllerV2`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `moodId` | path | integer | yes | Mood/scene ID from the structure file. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/addMood/{moodId}

Add a mood to the current mix (`LightControllerV2`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `moodId` | path | integer | yes | Mood ID. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/removeMood/{moodId}

Remove a mood from the current mix (`LightControllerV2`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `moodId` | path | integer | yes | Mood ID. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setSaturation/{value}

Set color saturation (`ColorPicker`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | integer, `0`–`100` | yes | Saturation percent. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/color/{hsv}

Set RGB color (`ColorPicker`/`ColorPickerV2`). HSV encoded as `hsv(hue,saturation,value)` or Lumitech `lxt(colorTemp,brightness)`. Examples: `hsv(120,100,80)` (green at 80% brightness), `lxt(3000,50)` (warm white at 50% brightness).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `hsv` | path | string | yes | `hsv(h,s,v)` or `lxt(ct,bri)`. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setFavoriteColor/{index}

Recall a saved favorite color (`ColorPickerV2`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `index` | path | integer, min `0` | yes | Favorite color slot index. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/learn

Trigger scene learn / save current state. **Response `200`:** `IoResponse`.

---

## Climate

Room climate and HVAC control. All take the shared `uuid` path parameter plus the listed value parameter.

### GET /jdev/sps/io/{uuid}/setOperatingMode/{mode}

Set room operating mode (`IRoomController`). Mode values: `0` Auto (economy/comfort by schedule), `1` Automatic heating only, `2` Automatic cooling only, `3` Manual heating, `4` Manual cooling, `5` Off.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `mode` | path | integer, `0`–`5` | yes | See mode table above. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setComfortTemperature/{value}

Set comfort temperature (heating setpoint).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | number | yes | Temperature in °C (or °F depending on MiniServer config). |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setComfortTemperatureCool/{value}

Set comfort temperature (cooling setpoint).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | number | yes | Temperature. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setEcoTemperatureMin/{value}

Set eco minimum temperature (heating).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | number | yes | Temperature. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setEcoTemperatureMax/{value}

Set eco maximum temperature (cooling).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | number | yes | Temperature. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/override/{mode}/{duration}

Override operating mode for a duration.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `mode` | path | integer | yes | Mode to override to. |
| `duration` | path | integer | yes | Duration in seconds. |

**Response `200`:** `IoResponse`.

---

## Switches

Switches, pushbuttons, timed outputs. `On`/`Off` are documented under [Lights](#lights) (dual-tagged); the rest are below.

### GET /jdev/sps/io/{uuid}/pulse

Send a momentary pulse (`Pushbutton`/`TimedPulse`). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/pulse/{durationMs}

Send a timed pulse with explicit duration.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `durationMs` | path | integer | yes | Pulse duration in milliseconds. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/on/{durationMs}

Turn on for a timed duration (`TimedSwitch`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `durationMs` | path | integer | yes | Duration in milliseconds. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/reset

Reset counter to zero (`Counter` control). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/set/{value}

Set an analog value (`Counter`, `Slider`, `AnalogInput`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | number | yes | Value to set. |

**Response `200`:** `IoResponse`.

---

## Access & Security

Doors, gates, locks, alarms, intercoms. All take the shared `uuid` path parameter plus any listed value parameter.

### GET /jdev/sps/io/{uuid}/open

Open gate / door / garage. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/close

Close gate / door / garage. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/lock

Lock a door (`DoorLock`). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/unlock

Unlock a door (`DoorLock`). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/arm

Arm alarm system. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/disarm/{code}

Disarm alarm system with code.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `code` | path | string | yes | Disarm code (PIN). |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/delayedOn/{delaySeconds}

Arm with exit delay.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `delaySeconds` | path | integer | yes | Exit delay in seconds. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/acknowledge

Acknowledge / silence active alarm. **Response `200`:** `IoResponse`.

---

## Users

User management.

### GET /jdev/sps/getuserlist

Get list of all users. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/getuserlist2

Get extended user list. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/getuser/{username}

Get a single user's details.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `username` | path | string | yes | Username. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/createuser/{username}

Create a new user.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `username` | path | string | yes | Username. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/deleteuser/{username}

Delete a user.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `username` | path | string | yes | Username. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/addedituser/{config}

Add or edit a user (URL-encoded JSON config).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `config` | path | string | yes | URL-encoded JSON user config. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/addusernfc/{uuid}/{nfcTag}/{permission}

Assign NFC tag to user.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | User UUID. |
| `nfcTag` | path | string | yes | NFC tag identifier. |
| `permission` | path | integer | yes | Permission to grant. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/checkuserid/{userId}

Check if a user ID exists.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `userId` | path | string | yes | User ID to check. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/getusersettings

Get current user's settings. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

---

## Calendar

Calendar entries for scheduling controls.

### GET /jdev/sps/calendargetentries

Get all calendar entries. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/calendarcreateentry/{calendarUuid}/{start}/{end}/{value}

Create a calendar entry.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `calendarUuid` | path | string | yes | Calendar control UUID. |
| `start` | path | integer | yes | Start timestamp (Unix seconds). |
| `end` | path | integer | yes | End timestamp (Unix seconds). |
| `value` | path | string | yes | Operating mode or value to set. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/calendardeleteentry/{entryId}

Delete a calendar entry.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `entryId` | path | string | yes | Entry ID. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/calendarupdateentry/{entryId}/{calendarUuid}/{start}/{end}/{value}

Update a calendar entry.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `entryId` | path | string | yes | Entry ID. |
| `calendarUuid` | path | string | yes | Calendar control UUID. |
| `start` | path | integer | yes | Start timestamp (Unix seconds). |
| `end` | path | integer | yes | End timestamp (Unix seconds). |
| `value` | path | string | yes | Operating mode or value. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/calendargetcoolperiod

Get cooling period configuration. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/calendargetheatperiod

Get heating period configuration. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

---

## Statistics

Historical statistics.

### GET /jdev/sps/getStatistic/{uuid}/{statType}/{from}/{to}/{resolution}/{format}/{timezone}

Fetch historical statistics for a control.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control or state UUID. |
| `statType` | path | string | yes | Statistic type. |
| `from` | path | integer | yes | Start timestamp (Unix seconds). |
| `to` | path | integer | yes | End timestamp (Unix seconds). |
| `resolution` | path | string | yes | e.g. `15m`, `1h`, `1d`. |
| `format` | path | string | yes | Output format. |
| `timezone` | path | string | yes | Timezone. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/getstatsdate

Get statistics availability date range. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/io/{uuid}/gethistory

Get control value history.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |

**Response `200`:** `MiniserverResponse`.

---

## App Pairing

Mobile app pairing management.

### GET /jdev/sps/apppairing/list

List paired apps. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/apppairing/create/{clientId}

Create a new pairing entry.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `clientId` | path | string | yes | Client UUID. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/apppairing/remove/{clientId}

Remove a pairing entry.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `clientId` | path | string | yes | Client UUID. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/apppairing/identify/{clientId}/{confirm}

Confirm pairing via physical button.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `clientId` | path | string | yes | Client UUID. |
| `confirm` | path | integer, enum `[0, 1]` | yes | 1 = confirm, 0 = reject. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/apppairing/unpair/{clientId}

Unpair an app.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `clientId` | path | string | yes | Client UUID. |

**Response `200`:** `MiniserverResponse`.

---

## Push Notifications

Push notification service (PNS).

### GET /jdev/pns/register/v1/{token}/{deviceId}

Register device for push notifications.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | string | yes | Push token. |
| `deviceId` | path | string | yes | Device identifier. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/pns/unregister/v1/{token}

Unregister device from push notifications.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | string | yes | Push token. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/pns/checkregistration/v1/{token}

Check push notification registration status.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | string | yes | Push token. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/pns/settings/v1/{token}

Get push notification settings.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | string | yes | Push token. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/pns/readMessage/v1/{messageId}

Mark a push notification as read.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `messageId` | path | string | yes | Message ID. |

**Response `200`:** `MiniserverResponse`.

---

## Configuration

MiniServer network and system configuration.

### GET /jdev/cfg/version

Get firmware version. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/cfg/ip

Get current IP address. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/cfg/mac

Get MAC address. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/cfg/ntp

Get NTP server configuration. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/cfg/timezoneoffset

Get timezone offset. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/cfg/updatelevel

Get firmware update channel level. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/getcatlist

Get category list. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/getroomlist

Get room list. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/geticonlist

Get available icon list. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/getgrouplist

Get group list. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/listcmds

List available SPS commands. **Parameters:** none. **Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/io/{uuid}/controlnotes

Get notes for a control.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |

**Response `200`:** `MiniserverResponse`.

### GET /jdev/sps/io/{uuid}/securedDetails

Get secured (password-protected) control details.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |

**Response `200`:** `MiniserverResponse`.

---

## Audio

Multiroom audio zones (MiniServer side). Applies to `AudioZoneV2` (per-zone commands) and `CentralAudioZone` (`volup`/`voldown` master commands). The MiniServer side relays these commands to the connected Loxone Music Server (AudioServer); state (power, volume, playState, clientState, serverState, bluetooth, presence, defaultVolume, etc.) is pushed back via WebSocket, not returned by these commands.

### GET /jdev/sps/io/{uuid}/play

Play / resume playback. Resumes playback on the audio zone; if the zone is powered off the Music Server is woken first. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/pause

Pause playback. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/next

Skip to next track in the queue. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/prev

Skip to previous track in the queue. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/on

Wake audio zone (client on). If the Music Server is offline it is started first (`svpower/on`). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/off

Turn audio zone off (client off). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/svpower/on

Power on the Music Server associated with this zone. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/svpower/off

Power off the Music Server. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/volume/{value}

Set volume to an absolute level.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `value` | path | integer, `0`–`100` | yes | Target volume (0 = mute, 100 = max). |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/volUp

Volume step up by the configured `volumeStep` value (`AudioZoneV2`). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/volDown

Volume step down by the configured `volumeStep` value (`AudioZoneV2`). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/volstep/{n}

Volume step by N. Positive increases, negative decreases (e.g. `volstep/5` or `volstep/-5`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `n` | path | integer | yes | Step amount (positive = up, negative = down). |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/shuffle/{enabled}

Enable or disable shuffle.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `enabled` | path | integer, enum `[0, 1]` | yes | 1 = shuffle on, 0 = off. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/tts/{text}

Play text-to-speech announcement. URL-encode the text string (e.g. `Hello%20World`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `text` | path | string | yes | URL-encoded text to speak. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/playZoneFav/{id}

Play a zone favourite by slot ID.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `id` | path | integer | yes | Favourite slot index (1-based). |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/presence/on

Enable presence-triggered zone wake — zone wakes automatically when presence is detected in the assigned room (`AudioZoneV2` feature). **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/presence/off

Disable presence-triggered zone wake. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/enableairplay/{enabled}

Enable or disable AirPlay on this zone.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `enabled` | path | integer, enum `[0, 1]` | yes | 1 = on, 0 = off. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/enablespotifyconnect/{enabled}

Enable or disable Spotify Connect on this zone.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `enabled` | path | integer, enum `[0, 1]` | yes | 1 = on, 0 = off. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/bluetooth/{enabled}

Enable or disable Bluetooth on this zone.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `enabled` | path | integer, enum `[0, 1]` | yes | 1 = on, 0 = off. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/resetbluetoothpairings

Reset all Bluetooth pairings on this zone. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/volup

Master volume up (`CentralAudioZone`) — steps up master volume for all zones in the group. **Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/voldown

Master volume down (`CentralAudioZone`). **Response `200`:** `IoResponse`.

---

## Energy

Energy management and metering. `Meter` and `EFM` (Energy Flow Monitor) controls are read-only state containers — their values arrive via WebSocket state-update pushes after `jdev/sps/enablebinstatusupdate`; no write commands exist for them. `EnergyManager`/`EnergyManager2` support the commands below; managed-load sub-UUIDs are listed in the control's `details.loads` array.

### GET /jdev/sps/io/{uuid}/trigger/{priority}

Trigger load management (`EnergyManager`). Manually triggers the load-management cycle with the given priority; `0` releases a manual trigger.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `priority` | path | integer | yes | Priority level (0 = release). |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/turnOn/{loadId}

Force a managed load on (`EnergyManager`), overriding automatic scheduling.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `loadId` | path | integer | yes | Load index. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/turnOff/{loadId}

Force a managed load off (`EnergyManager`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `loadId` | path | integer | yes | Load index. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/{loadUUID}/activate

Activate a managed load (`EnergyManager2`) — forces the load into the active (on) state, overriding automatic scheduling.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `loadUUID` | path | string | yes | UUID of the managed load (from `details.loads`). |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/{loadUUID}/deactivate

Deactivate a managed load (`EnergyManager2`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `loadUUID` | path | string | yes | UUID of the managed load. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/{loadUUID}/automatic

Return a managed load to automatic scheduling (`EnergyManager2`).

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `loadUUID` | path | string | yes | UUID of the managed load. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/setMinSoc/{percent}

Set minimum battery state-of-charge (`EnergyManager2`), for the battery storage node.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `percent` | path | integer, `0`–`100` | yes | Minimum SoC in percent. |

**Response `200`:** `IoResponse`.

---

## Sensors

Presence, motion, analog and digital inputs. `InfoOnlyAnalog`/`InfoOnlyDigital` are purely read-only (state pushed via WebSocket after `jdev/sps/enablebinstatusupdate`, no write commands). `PresenceDetector` supports the commands below.

### GET /jdev/sps/io/{uuid}/presence/{active}

Manually set the presence-detection state.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `active` | path | integer, enum `[0, 1]` | yes | 1 = presence active, 0 = inactive. |

**Response `200`:** `IoResponse`.

### GET /jdev/sps/io/{uuid}/deactivate/{seconds}

Temporarily disable the presence detector for N seconds (e.g. while cleaning, to avoid unwanted triggering). Pass `0` to cancel an active disable override.

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `uuid` | path | string | yes | Control UUID. |
| `seconds` | path | integer, min `0` | yes | Disable duration in seconds (0 = cancel override). |

**Response `200`:** `IoResponse`.
