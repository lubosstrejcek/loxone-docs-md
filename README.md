# Loxone Protocol Documentation

Official Loxone documentation (Miniserver firmware v17.0, current as of 2026-07-15), converted from PDF to markdown for fast reference by AI coding agents working on this project. Source PDFs came from loxone.com/kb and the user's Downloads folder; the originals are not kept in this repo.

Each file is self-contained — you should be able to open just the one file you need without reading the rest of this index first.

## Protocol & wire format

- [`communicating-with-the-miniserver.md`](communicating-with-the-miniserver.md) — the core protocol doc: connection setup, WebSocket message framing, command encryption (RSA/AES), token-based authentication, structure-file caching, error codes. **Start here** for anything about talking to a Miniserver over HTTP or WebSocket.
- [`usermanagement.md`](usermanagement.md) — webservices for creating/editing/deleting Miniserver users and user-groups, NFC tags, access codes, permission bit-flags.
- [`required-ports-and-domains.md`](required-ports-and-domains.md) — every port/domain a Loxone product uses (Miniserver discovery, HTTP/HTTPS, FTP, cloud/remote-connect). Relevant to this project's mDNS discovery and firewall-adjacent debugging.

## Structure file format (`LoxAPP3.json`)

This is **documentation of the format**, not a copy of the file itself — a Miniserver's actual `LoxAPP3.json` contains that installation's real device UUIDs, room names, and (for `msInfo`) GPS coordinates, so no example/sample file is included here. Fetch your own via `GET /data/LoxAPP3.json` (see `communicating-with-the-miniserver.md`) if you need a real one to look at.

- [`structure-file/overview.md`](structure-file/overview.md) — the top-level fields of the structure file: `msInfo`, `globalStates`, `rooms`, `cats`, `weatherServer`, `mediaServer`, `messageCenter`, plus the shared `Controls` concepts (mandatory/optional fields, locking, Statistic/StatisticV2). Read this before diving into an individual control type.
- [`structure-file/controls/*.md`](structure-file/controls/) — one file per Loxone Control type (72 total) as it appears in the structure file's `controls` object: its `details`, `states` (live values), and `Commands` (what you can send it). Each file leads with a **Quick Reference** table (field / section / one-line summary), independently generated straight from the source PDF text rather than from the prose below it, as a built-in cross-check. Named by the control's type string (e.g. `Wallbox2` → `wallbox2.md`). Full list below.

## Related APIs

- [`api-commands.md`](api-commands.md) — SET/GET/MENU-style commands used by Loxone Touch and Intercom devices to drive function blocks.
- [`operating-mode-schedule.md`](operating-mode-schedule.md) — API for reading/writing the calendar of operating-mode schedule entries.
- [`pms-access-api.md`](pms-access-api.md) — the separate PMS & Access API (hotel/hospitality integration: reservations, room access codes, door opening) — an OpenAPI 3.0.3 spec, not part of the Miniserver WebSocket protocol above.

## Control type index

<details>
<summary>All 72 control types (click to expand)</summary>

AalEmergency, AalSmartAlarm, ACControl, Alarm, AlarmClock, AlarmChain, Application, AudioZone, AudioZoneV2, CarCharger, Central Objects (CentralAlarm/CentralAudioZone/CentralGate/CentralJalousie/CentralLightController/CentralWindow/CentralPresence), ClimateController, ClimateControllerUS, ColorPicker, ColorPickerV2, Daytimer, Dimmer, EnergyFlowMonitor, EnergyManager, EnergyManager2, Fronius, Gate, Heatmixer, Hourcounter, InfoOnlyAnalog, InfoOnlyDigital, InfoOnlyText, Intelligent Room Controller, Intelligent Room Controller v2, Intercom, IntercomV2, Irrigation, Jalousie, LightController, LightControllerV2, LightsceneRGB, LoadManager, MailBox, Meter, MsShortcut, NFC Code Touch, PoolController, PowerUnit, PresenceDetector, PulseAt, Pushbutton, PVProductionForecast, Radio, Remote, Sauna, Sequential, Slider, SmokeAlarm, SolarPumpController, SpotPriceOptimizer, StatusMonitor, SteakThermo, Switch, SystemScheme, TextInput, TextState, TimedSwitch, Tracker, UpDownLeftRight analog, UpDownLeftRight digital, ValueSelector, Ventilation, Wallbox2, WallboxManager, Webpage, Window, WindowMonitor

</details>

## Community / unofficial

- [`community/README.md`](community/README.md) — index for the `community/` subfolder. **Everything under `community/` is unofficial and community-sourced** (reverse-engineered by a third party from the Loxone app bundle and an open-source AudioServer reimplementation), NOT official Loxone documentation like everything above. Treat it with more skepticism and cross-check against the official docs where they overlap.
  - [`community/miniserver-api.md`](community/miniserver-api.md) — community reference for the App↔MiniServer protocol; includes a cross-check against `communicating-with-the-miniserver.md`'s auth flow.
  - [`community/audioserver-api.md`](community/audioserver-api.md) — community reference for the App/MiniServer↔AudioServer protocol (audio zone control, playlists, playback, pairing) — not covered by any official PDF.
  - [`community/audioserver-admin-api.md`](community/audioserver-admin-api.md) — community reference for the AudioServer's browser-based Admin UI REST API.

## Notes on this conversion

- Converted from PDF via `pdftotext -layout` + a Python cleanup pass, then reviewed by AI agents against the raw extracted text for accuracy (field names and command syntax were prioritized over prose polish).
- A handful of typos/inconsistencies that exist in Loxone's *own* source PDFs were deliberately preserved rather than silently "corrected" (e.g. `StatusMonitor`'s `numDef` vs. `numCdef`, `Ventilation`'s `hasIndorHumidity`, `Fronius`'s non-sequential bitmask values) — these are flagged inline in their respective files. Treat any such flag as "verify against a live Miniserver before relying on it," not as a conversion error.
- `structure-file/controls/wallbox2.md` and `wallboxmanager.md` got extra scrutiny since this project's own code integrates with a Loxone 11kW Wallbox — every field was cross-checked against the raw source.
