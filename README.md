# Loxone Protocol Documentation (unofficial)

An independent, unofficial markdown conversion of Loxone's publicly available Miniserver PDF manuals (firmware v17.0), made for fast reference by AI coding agents and humans alike. **This is not published, reviewed, or endorsed by Loxone** — it's a personal conversion of their public documentation, kept as close to the source wording as possible (see "Notes on this conversion" below). For anything load-bearing, cross-check against Loxone's own PDFs or a live Miniserver.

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

## Loxone Config / LoxPLAN programming

- [`loxplan-function-blocks.md`](loxplan-function-blocks.md) — a different layer from everything else here: not the Miniserver's runtime API, but the internal visual PLC-style programming environment inside the Loxone Config desktop app, reconstructed by reading 19 of Loxone's own official sample project files (`.Loxone`/`.LoxPLAN` XML, ~2014 vintage — not officially documented anywhere). Catalogs ~60-70 function block types with real usage patterns (alarms, blinds, heating, KNX/EIB, AV macros, multi-Miniserver links, etc.). Flagged unofficial/dated for the same reason as `community/` below.

## Control type index

<details>
<summary>All 72 files (click to expand)</summary>

- [`aalemergency.md`](structure-file/controls/aalemergency.md)
- [`aalsmartalarm.md`](structure-file/controls/aalsmartalarm.md)
- [`accontrol.md`](structure-file/controls/accontrol.md)
- [`alarm.md`](structure-file/controls/alarm.md)
- [`alarmclock.md`](structure-file/controls/alarmclock.md)
- [`alarmchain.md`](structure-file/controls/alarmchain.md)
- [`application.md`](structure-file/controls/application.md)
- [`audiozone.md`](structure-file/controls/audiozone.md)
- [`audiozonev2.md`](structure-file/controls/audiozonev2.md)
- [`carcharger.md`](structure-file/controls/carcharger.md)
- [`central-objects.md`](structure-file/controls/central-objects.md)
- [`climatecontroller.md`](structure-file/controls/climatecontroller.md)
- [`climatecontrollerus.md`](structure-file/controls/climatecontrollerus.md)
- [`colorpicker.md`](structure-file/controls/colorpicker.md)
- [`colorpickerv2.md`](structure-file/controls/colorpickerv2.md)
- [`daytimer.md`](structure-file/controls/daytimer.md)
- [`dimmer.md`](structure-file/controls/dimmer.md)
- [`energyflowmonitor.md`](structure-file/controls/energyflowmonitor.md)
- [`energymanager.md`](structure-file/controls/energymanager.md)
- [`energymanager2.md`](structure-file/controls/energymanager2.md)
- [`fronius.md`](structure-file/controls/fronius.md)
- [`gate.md`](structure-file/controls/gate.md)
- [`heatmixer.md`](structure-file/controls/heatmixer.md)
- [`hourcounter.md`](structure-file/controls/hourcounter.md)
- [`infoonlyanalog.md`](structure-file/controls/infoonlyanalog.md)
- [`infoonlydigital.md`](structure-file/controls/infoonlydigital.md)
- [`infoonlytext.md`](structure-file/controls/infoonlytext.md)
- [`intelligent-room-controller-v2.md`](structure-file/controls/intelligent-room-controller-v2.md)
- [`intelligent-room-controller.md`](structure-file/controls/intelligent-room-controller.md)
- [`intercom.md`](structure-file/controls/intercom.md)
- [`intercomv2.md`](structure-file/controls/intercomv2.md)
- [`irrigation.md`](structure-file/controls/irrigation.md)
- [`jalousie.md`](structure-file/controls/jalousie.md)
- [`lightcontroller.md`](structure-file/controls/lightcontroller.md)
- [`lightcontrollerv2.md`](structure-file/controls/lightcontrollerv2.md)
- [`lightscenergb.md`](structure-file/controls/lightscenergb.md)
- [`loadmanager.md`](structure-file/controls/loadmanager.md)
- [`mailbox.md`](structure-file/controls/mailbox.md)
- [`meter.md`](structure-file/controls/meter.md)
- [`msshortcut.md`](structure-file/controls/msshortcut.md)
- [`nfc-code-touch.md`](structure-file/controls/nfc-code-touch.md)
- [`poolcontroller.md`](structure-file/controls/poolcontroller.md)
- [`powerunit.md`](structure-file/controls/powerunit.md)
- [`presencedetector.md`](structure-file/controls/presencedetector.md)
- [`pulseat.md`](structure-file/controls/pulseat.md)
- [`pushbutton.md`](structure-file/controls/pushbutton.md)
- [`pvproductionforecast.md`](structure-file/controls/pvproductionforecast.md)
- [`radio.md`](structure-file/controls/radio.md)
- [`remote.md`](structure-file/controls/remote.md)
- [`sauna.md`](structure-file/controls/sauna.md)
- [`sequential.md`](structure-file/controls/sequential.md)
- [`slider.md`](structure-file/controls/slider.md)
- [`smokealarm.md`](structure-file/controls/smokealarm.md)
- [`solarpumpcontroller.md`](structure-file/controls/solarpumpcontroller.md)
- [`spotpriceoptimizer.md`](structure-file/controls/spotpriceoptimizer.md)
- [`statusmonitor.md`](structure-file/controls/statusmonitor.md)
- [`steakthermo.md`](structure-file/controls/steakthermo.md)
- [`switch.md`](structure-file/controls/switch.md)
- [`systemscheme.md`](structure-file/controls/systemscheme.md)
- [`textinput.md`](structure-file/controls/textinput.md)
- [`textstate.md`](structure-file/controls/textstate.md)
- [`timedswitch.md`](structure-file/controls/timedswitch.md)
- [`tracker.md`](structure-file/controls/tracker.md)
- [`updownleftright-analog.md`](structure-file/controls/updownleftright-analog.md)
- [`updownleftright-digital.md`](structure-file/controls/updownleftright-digital.md)
- [`valueselector.md`](structure-file/controls/valueselector.md)
- [`ventilation.md`](structure-file/controls/ventilation.md)
- [`wallbox2.md`](structure-file/controls/wallbox2.md)
- [`wallboxmanager.md`](structure-file/controls/wallboxmanager.md)
- [`webpage.md`](structure-file/controls/webpage.md)
- [`window.md`](structure-file/controls/window.md)
- [`windowmonitor.md`](structure-file/controls/windowmonitor.md)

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
- The **Quick Reference** table is generated independently from the raw PDF text as a cross-check, but is skipped on the handful of control types with 3 or fewer total fields (e.g. `heatmixer.md`) — for those, the table would just repeat the full section below it verbatim, so it's omitted rather than shown twice.

## Support

If these docs save you time, you can support the work with a coffee: [buymeacoffee.com/lubosstrejcek](https://buymeacoffee.com/lubosstrejcek).
