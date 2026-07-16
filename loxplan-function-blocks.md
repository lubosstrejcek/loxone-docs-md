# LoxPLAN function blocks (from official sample projects)

> **⚠️ Empirically derived, not an official spec — and old.** Everything below comes from reading the
> XML of 19 official Loxone Config sample project files published on Loxone's own Knowledge Base
> ([Videos & Sample Files](https://www.loxone.com/enen/kb/videos-sample-files/), see also
> [Loxone Config Introduction](https://www.loxone.com/enen/kb/loxone-config-introduction/)). The
> `.Loxone`/`.LoxPLAN` project file format itself is **not documented anywhere in Loxone's official
> PDFs** — this page exists because we opened the files as plain XML and read them. The samples date
> to **~2014**. Current Loxone Config (v17+) may have renamed, replaced, or added to this function
> block set — treat every block name/attribute here as "this existed in 2014", not as current fact.
> Cross-check against a current Loxone Config install before relying on any of it. This is a different
> layer from the rest of `docs/`: everywhere else here documents the **Miniserver's runtime JSON
> structure-file / WebSocket API** (what a client app talks to); this page documents **LoxPLAN**, the
> internal visual PLC-style programming environment inside the Loxone Config desktop app used to
> *build* the logic that produces that structure file. A LoxPLAN function block roughly compiles down
> to a `Control` (see [`structure-file/overview.md`](structure-file/overview.md)) plus internal wiring
> the Miniserver executes — the two vocabularies overlap in concept (`LightController`, `AutoJalousie`
> etc. exist on both sides) but are not the same document.

## What LoxPLAN is

Per Loxone's own Config Introduction page: Loxone Config is configuration software that maps control
tasks for the Miniserver "in the form of PLC logic". It lets you create programs for the Miniserver,
store them as `.LoxPLAN` files, simulate them offline, generate an automatic user interface, configure
logging/statistics/notifications, test online against a live Miniserver, and print documentation. Every
function block has a built-in "i" help button documenting its own inputs/outputs/parameters. Project
files are capped at 5MB.

A `.Loxone`/`.LoxPLAN` file is plain UTF-8 XML (with a BOM), rooted at `<ControlList>`. Each function
block instance is a `<C Type="BlockType" U="uuid" Title="..." ...>` element, with block-specific
parameters as further XML attributes and, for larger blocks, nested child elements (`<Co>` for
connector/pin references, `<In>` for wired inputs, `<Entry>` for calendar/schedule entries, `<Display>`
for UI text). Every new project starts from an identical ~280-element boilerplate skeleton — icon
libraries, calendar/time system objects, and empty place/category placeholders — present verbatim in
every sample examined; the catalog below only lists blocks beyond that skeleton.

## Sample files analyzed

All 19 are real Loxone Config projects (not simplified for teaching, though several are annotated with
in-canvas `Text` comment blocks explaining the wiring — a few, per Loxone's own file listing, are
explicitly built as demos: the Demo Case default config and several KB tutorials).

| Sample | Loxone KB description |
|---|---|
| Alarm and lighting | Using the Central block with lighting controllers and the burglar alarm block to flash lights when the alarm triggers |
| Alarm zoning | Using multiple burglar alarm blocks to create alarm zones throughout a house |
| iButton Access | How iButtons work for access control |
| Automatic blind control | Blinds that adjust themselves according to the sun's position |
| Grouped blind control | Controlling blinds in groups using the Central block |
| Shading and heating | Using blinds to control room temperature |
| Heating control | Controlling heating and setting up an intelligent room controller |
| Heating with a thermal store | A more complex heating system including a thermal store |
| EIB KNX – Miniserver for logic | Using the Miniserver to make all logic decisions in a KNX installation |
| EIB KNX – Miniserver as user interface | A simple, easy-to-use UI for a KNX installation |
| Communication between Miniservers | How multiple Miniservers send information to each other |
| Home cinema | Macros for multiple AV devices (sources, volume, etc.) |
| Integrating Sonos with Loxone | Sonos integration using essential control buttons |
| Loxone Music Server | Configuring a Miniserver to work with the Loxone Music Server |
| Lighting control with scenes | Lighting control using scenes with the Lighting Controller block |
| Using the timer block | The timer in both analogue and digital mode |
| Gate control | Gate and access system control |
| Demo Case Default Configuration | Default config shipped with the physical Loxone Demo Case |
| Smart Home UK | Full real-world project for a typical 3-bed UK home |

Each entry below lists the function block `Type` values that are *specific to that sample* (i.e. the
project-wide boilerplate skeleton has already been excluded), what each block appears to do, the
automation pattern the sample demonstrates, and anything that stood out. The underlying XML doesn't
expose block-to-block wiring/connection data in an easily-attributable form, so wiring is inferred from
block presence, `Title`/parameter values, and (where present) installer `Text` annotations — not
confirmed against actual signal connections.

---

### Alarm and lighting
**Function blocks used:**
- `Comm1wire` — Loxone 1-Wire Extension bus driver, connects 1-Wire sensors and the iButton reader.
- `Online` — health/status of an extension or paired device.
- `Lox1wireFamily` — declares a recognized 1-Wire device family/class (e.g. DS18B20 temp sensor, DS1990 iButton).
- `Lox1wireDevice` — one physical 1-Wire device instance (identified by ROM ID), here an iButton key.
- `Lox1wiresensor` — live input reporting when the paired 1-Wire device is presented/read.
- `LoxDIMM` — Loxone Dimmer Extension, providing dimmable output channels.
- `SysTemp` — internal temperature diagnostic of an extension.
- `Dimmer` — a dimmable lighting output channel.
- `LoxAIR` — Loxone Air (wireless) Extension base.
- `LoxAIRDevice` — a paired wireless Air device (RGBW dimmer).
- `LoxAIRAactor` — an individual output/actor channel on an Air device.
- `Alarm` — burglar alarm logic block, handles zones/entries and arm/disarm state.
- `Switch2Button` — two-state pushbutton input.
- `Memory` — stored boolean flag, here "Alarm triggered".
- `LightController` — intelligent lighting-scene controller managing several light circuits.
- `Central` — group/central-command block fanning one trigger out to multiple assigned outputs; here `AssignedOutputs` lists two `LightController` UUIDs.

**Pattern demonstrated:** the 1-Wire iButton reader arms/disarms the `Alarm` block. When it trips, a `Memory` flag ("Alarm triggered") is set, which drives a `Central` block. That `Central` block — `Triple="true"`, `AssignedOutputs` pointing at two separate `LightController` instances — is the mechanism for one alarm event to command multiple independent lighting controllers at once: the standard way to make all house lighting flash as a visual alarm indicator without wiring the alarm output to every individual dimmer.

**Notable:** the alarm event goes through `Central` into whole `LightController` instances, never directly to raw `Dimmer`/`LoxAIRAactor` outputs — confirming `Central` broadcasts into controller blocks, not raw actors. The sample iButton uses the generic placeholder ROM ID `1800000000000000` rather than a real code.

### Alarm zoning
**Function blocks used:**
- `LoxMORE` — general-purpose Loxone Extension providing bus I/O.
- `Online`, `SysTemp` — extension status/diagnostics.
- `Comm1wire`, `Lox1wireFamily`, `Lox1wireDevice`, `Lox1wiresensor` — 1-Wire bus + iButton reader (as above).
- `Alarm` — used twice, as two independent zone instances ("First Floor Zone", "Ground Floor Zone").
- `Memory` — per-zone triggered flags plus whole-house "alarm mode"/"disarm mode" flags.
- `Switch2Button` — retractive switch used to arm a zone.

**Pattern demonstrated:** detection is split into two separate `Alarm` blocks, one per floor, each with its own `Memory` "triggered" flag, so each zone can be monitored/armed independently. Each zone arms locally via a retractive switch; separate whole-house `Memory` flags coordinate an overall armed state, with disarm via iButton. A shared sounder (external output, not in this delta) is implied to trigger if *either* zone's `Alarm` block fires — an OR-style escalation from zone detection to a single whole-house response.

**Notable:** zoning is achieved purely by instantiating multiple `Alarm` blocks, not any zone parameter on the block itself (`Nio`/`Entries` are identical between the two zone instances) — the zoning logic lives entirely in how `Memory` flags and switches are wired around separate `Alarm` instances.

### iButton Access
**Function blocks used:**
- `VirtualOut`/`VirtualOutCmd` — a virtual output sending a command to an external address/protocol; here `wol://` (Wake-on-LAN) with a MAC address payload.
- `WeatherServer`/`WeatherData` — Loxone's online weather service and one extracted data channel.
- `Tracker` — event/history logging block, used for access logging.
- `Comm1wire`, `Lox1wireFamily`, `Lox1wireDevice` (×3), `Lox1wiresensor` — three named iButtons on a shared 1-Wire extension, one per registered person.
- `WipingRelay` — timed pulse output, briefly energizes a door strike/lock release.
- `PushButton`, `And`/`Or`/`Xor`, `Memory`, `Greater`, `AnalogMultiplexer2`, `PulseGen` — supporting logic/UI glue for an unrelated window/rain + status-LED sub-demo bundled into the same file.

**Pattern demonstrated:** each registered person gets their own `Lox1wireDevice`/`Lox1wiresensor` pair on a shared 1-Wire bus; any of their reads feeds a shared `WipingRelay` that pulses the door strike for a fixed duration on a valid touch — per-person identity is kept distinct at the device level (enabling later logging/permissions) while the release logic itself is shared. A `Tracker` block logs access events.

**Notable:** this file is not solely about iButton access — it bundles Wake-on-LAN, weather data, and a window/rain/LED sub-demo into the same project, illustrating that Loxone's own KB sample files often combine multiple unrelated feature demos in one project rather than isolating a single pattern. All three iButtons share the placeholder ROM ID `1800000000000000`.

### Automatic blind control
**Function blocks used:**
- `VirtualIn` — user/app-facing inputs ("Auto Shade" enable, "Summer OP" mode, "Target Temperature").
- `WeatherServer`/`WeatherData` — weather feed (rain, temperature, etc.).
- `Comm1wire`/`Online`/`Lox1wireFamily`/`Lox1wireDevice`/`Lox1wireAsensor` — 1-Wire extension with an analog temperature sensor (rescaled with a baked-in Celsius→Fahrenheit-style remap on the sensor block itself).
- `AutoJalousie` — the core automatic blind/shading block, positions a blind based on sun angle and inputs.
- `NotEqual`/`Less`/`And` — comparator/gate blocks combining sensor/state conditions.
- `PushButton` — manual override.
- `Memory` — latches open/closed state, summer-operation state, "automatic shading" state.
- `Central` — group-control block driving a set of assigned blind outputs together.
- `IRoomcontrol` — intelligent room heating/cooling controller, exposing heat/cool demand and mode outputs.

**Pattern demonstrated:** weather data (rain, temperature) is combined with logic gates so `AutoJalousie` only auto-operates when it isn't raining and outside temperature is above freezing. `Memory` blocks latch state across evaluation cycles; a `VirtualIn` toggle and manual `PushButton` let the app/installer override automatic behavior. An `IRoomcontrol` block is also present, hinting that room cooling demand can additionally trigger automatic shading.

**Notable:** the presence of a full `IRoomcontrol` inside a sample nominally about sun-position blind control shows shading and room climate control are treated as coupled from the start — foreshadowing the dedicated "Shading and heating" sample below.

### Grouped blind control
**Function blocks used:**
- `VirtualIn` — group-level command inputs ("Blinds Group Front", "Blinds Group Sides").
- `JalousieUpDown2` — the per-blind actuator control block (up/down, slat/tilt) for each physical blind.
- `Central` (×2, `Triple="true"`) — one per facade group, each with `AssignedOutputs` referencing its group's blinds.

**Pattern demonstrated:** each blind is its own `JalousieUpDown2` instance; two `Central` blocks then group them by facade — "Front" (French Doors + Windows Front) and "Sides" (Windows Left + Windows Right). This is the canonical Loxone group-control idiom: a `Central` block references target blind UUIDs via `AssignedOutputs` so one command fans out to a whole group while each blind keeps independent manual control.

**Notable:** `Triple="true"` on the `Central` blocks implies a three-state central control mode (e.g. up/down/stop) rather than a single-command central.

### Shading and heating
**Function blocks used:**
- `VirtualIn` — "All Blinds" master control.
- `Central` (`Triple="true"`) — fans a command out to "Front Blinds" and "Side Blinds" `AutoJalousie` outputs.
- `IRoomcontrol` — "Heating Controls" room controller with `OverrideHeat`/`OverrideCool` enabled.
- `Memory` — "Zone demand shading" latch.
- `AutoJalousie` — sun-tracking blind blocks used as shading actuators.

**Pattern demonstrated:** the room's heating/cooling controller (`IRoomcontrol`) drives the automatic blinds rather than shading being purely sun-position-driven: when the room is in a cooling period and temperature exceeds target, cooling demand is captured in the `Memory` block and used to trigger `AutoJalousie` as passive/free cooling before active air conditioning.

**Notable:** an in-canvas `Text` note explicitly frames this as a cost-avoidance strategy — shading as a substitute for "costly" active cooling before falling back to HVAC.

### Heating control
**Function blocks used:**
- `EIBactor`/`EIBtextsensor`/`EIBextsensor`/`EIBsensor` — KNX/EIB bus actuator/sensor blocks (output command, text-value read, scaled analog read, basic switch read).
- `VirtualIn` — "Boost Duration" app-writable input.
- `WeatherServer`/`WeatherData` — weather feed.
- `Mailer` — email notification block (present but unconfigured — no SMTP server set).
- `Tracker` — history logging.
- `IRoomcontrol` — per-room heat/cool demand and mode, one per room (Kitchen, Lounge).
- `Memory` — per-room demand flags ("Heating Demand", "DHW Demand").
- `DayTimer` — weekly schedule ("Schedule").
- `2Point` — simple on/off hysteresis controller (e.g. boiler output).
- `PushButton` — "On Holiday" trigger.
- `MultiFuncSW` — multi-function switch cycling several output states from one button ("Towel Rail Boost").
- `Mult` — arithmetic multiplier.

**Pattern demonstrated:** two rooms each get their own `IRoomcontrol` feeding a `Memory` "Heating Demand" flag, driven by a shared `DayTimer` schedule. Heat sources/circuits (DHW, UFH, boiler, electric towel rail) are each controlled through simple `2Point`/`MultiFuncSW` logic. KNX/EIB blocks show `IRoomcontrol` can be fed by third-party KNX bus sensors/actuators, not only native Loxone I/O.

**Notable:** the project mixes native Loxone room control with a full KNX/EIB integration on the same objects, plus outdoor weather data and an unconfigured `Mailer` — going beyond the minimal "intelligent room controller" description, suggesting this sample doubles as a general KNX-interop reference.

### Heating with a thermal store
**Function blocks used:**
- `LoxMORE`/`Online`/`SysTemp` — physical Extension module + status/diagnostics.
- `VirtualIn` — "Enable Automatic Mode".
- `Memory` — per-circuit heating demand, per-zone demand in kW, store target temp, "Run ASHP"/"Run Boiler" flags, totalled demand.
- `Heatmixer` — dedicated mixing-valve controller modulating a 3-way valve to a target flow temperature; one per mixed circuit (radiators, UFH).
- `DayTimer` — "Hot Water Schedule".
- `IRoomcontrol` — one per zone (Lounge, Kitchen, Bedroom, Ensuite).
- `Radio` — Automatic/On/Off manual test-override selector per pump.
- `AnalogMultiplexer`/`AnalogMultiplexer2` — analog selectors switching pumps between manual/automatic and picking the active demand source.
- `Minmax` — derives required store target temperature from competing demands.
- `GreaterEqual`/`Greater` — threshold comparisons (run ASHP; run boiler+ASHP together above a capacity threshold).
- `2Point` — on/off hysteresis controller for a heat source.
- `And`/`Or` — logic gates combining run conditions.
- `AnalogScaler` — rescales zone heat demand into a kW figure.
- `Add4` — sums up to four analog inputs to total demand across zones.

**Pattern demonstrated:** two heat sources (Air Source Heat Pump + boiler) feed a thermal store; two mixed secondary circuits (radiators, UFH) are each regulated by a `Heatmixer`. Per-zone `IRoomcontrol` demand is converted to kW, summed, and compared against source capacity to decide whether the ASHP alone, boiler alone, or both together should run. The store's own target temperature is derived from whichever demand (DHW/radiator/UFH) is currently active. `Radio` + `AnalogMultiplexer` around each pump form a reusable manual/automatic test-override pattern.

**Notable:** embedded `Text` comments narrate the control strategy step by step ("Then based on whether there is demand or not the sources are powered up"), indicating this file was deliberately built as a teaching example rather than a real installation.

### EIB KNX – Miniserver for logic
**Function blocks used:**
- `EIBactor` — sends telegrams to a KNX group address.
- `EIBsensor` — listens for telegrams (rocker switch inputs).
- `LightController` — aggregates multiple light outputs into scenes, owns switching/dimming decisions.

**Pattern demonstrated:** raw KNX push-button telegrams are read via `EIBsensor` and fed straight into a `LightController`, which owns all scene/mood logic; its outputs then drive `EIBactor` blocks pushing final commands back to KNX actuators. This is the minimal "Miniserver as the brain" shape: KNX supplies only I/O, all logic centralized in one Loxone block.

**Notable:** a dimming actor uses `EIBType="5"` (4-byte float/percentage) while plain switch actors omit `EIBType` — `EIBType` distinguishes an on/off datapoint from a dimming-percentage datapoint on the same block type.

### EIB KNX – Miniserver as user interface
**Function blocks used:**
- `EIBactor` (×6) — sends commands to KNX devices in response to UI interaction.
- `EIBsensor` (×4, suffixed "FB" = feedback) — reads status/position feedback telegrams back from KNX devices.
- `EibDimmer` — visualization control presenting a dimmer widget in the Loxone app.
- `EIBPush` — visualization control presenting a simple push/switch widget.
- `EIBJalousie` — visualization control presenting a blind/shutter widget (up/down, short/long press).

**Pattern demonstrated:** unlike the "logic" sample, KNX devices/ETS keep making the actual decisions here — the Miniserver only mirrors state. Each physical function gets a matched `EIBactor`(out)/`EIBsensor`-FB(in) pair, wrapped by a dedicated visualization block. No aggregating logic block is present — pure passthrough/presentation.

**Notable:** blinds use two separate KNX group addresses/actors, "Blind Control Short" and "Blind Control Long" — the common KNX idiom of separate short-press (step/stop) vs long-press (move) telegrams for one shutter.

### Communication between Miniservers
**Function blocks used:**
- `Gateway` — declares this project as the server/host side of an inter-Miniserver link (`Concentrator="true"`), secured with an encryption `Key`.
- `GatewayClient` — declares this project as the client side connecting out to a `Gateway` on another Miniserver (`ConcentratorClient="true"`), referencing the remote `Gateway`'s UUID via `Uo`, authenticated with a matching `Key`.
- `IRoomcontrol` — per-room heating/cooling controller.
- `Memory` — local flags; when carrying an `Ext` attribute pointing at another block's UUID (with `ExtUsed="1"` on the source side), acts as the live link exposing/consuming a value shared across the two Miniserver projects.
- `PushButton` — "On Holiday" input setting a `Memory` flag.
- `Alarm` — burglar alarm block.

**Pattern demonstrated:** two separate Miniserver project files (main house + annex) are linked at the protocol level — the main file's `Gateway` block is the encrypted server endpoint, the annex file's `GatewayClient` connects as client (cross-referenced by UUID via `Uo`). Each side then exposes selected `Memory` flags (heating zone-demand, alarm state, holiday mode) as `Ext`/`ExtUsed` pairs, letting local outputs on one physical Miniserver drive logic on the other as if they were local variables — e.g. aggregating boiler demand across both buildings, or propagating an alarm trigger to the annex.

**Notable:** `Text` blocks contain explicit installer commentary spelling out wiring intent in plain English — unusually direct documentation, useful since the XML otherwise exposes no wiring data. `Gateway` and `GatewayClient` carry distinct hex `Key` values, confirming the link is authenticated/encrypted, not plaintext. This is the only sample exercising `Gateway`/`GatewayClient` — the multi-Miniserver topology mechanism that neither the official PDFs nor `community/miniserver-api.md` document at all.

### Home cinema
**Function blocks used:**
- `RC`/`RCkey` — a virtual remote-control template holding one child block per learned button, used both as an on-screen remote and as the reference source for IR playback.
- `VirtualOut`/`VirtualOutCmd` — HTTP POST commands (Yamaha's proprietary XML control protocol) to an AVR and a Blu-ray player, one `VirtualOutCmd` per discrete action.
- `Comm232`/`Lox232actor` — RS232 extension driving a projector over serial with plain-text commands.
- `Comm485`/`CommIR`/`LoxIRsnddevice`/`LoxIRrcvdevice` — IR extension + module providing IR blaster/receiver hardware.
- `LoxIRactor` — one block per remote button, referencing a learned `RCkey` via `RefKey`.
- `Radio2` — multi-state selector exposing named macro buttons ("Watch TV", "Watch Sky on Big Screen", "Watch BluRay on Big Screen", "All Off").
- `Memory` — intermediate macro/sequence state, numbered as steps.
- `OnPulseDelay` — timed delays between macro steps.
- `Switch2Button` — physical keypad/button inputs feeding the macros.
- `Application` — deep-links into iOS apps (Sky Plus, Spotify) from the touch UI.

**Pattern demonstrated:** "Watch X" macros are built as numbered, sequenced `Memory` steps chained with `OnPulseDelay` blocks, so powering a device on, waiting, then switching its source happens in a controlled order — necessary because AVRs/projectors need warm-up time before accepting commands. A single `Radio2` selector exposes the finished macros as one-button scene triggers. Three transport mechanisms cover three device types: HTTP/XML for IP-connected gear, RS232 for the projector, IR blasting for the non-networked satellite box.

**Notable:** the IR control path is a two-layer indirection — an `RC`/`RCkey` pair first models the physical remote and its buttons, then separate `LoxIRactor` blocks reference those keys by UUID (`RefKey`) to become actual triggerable outputs; the keys themselves are never wired directly to anything.

### Integrating Sonos with Loxone
**Function blocks used:**
- `VirtualOut`/`VirtualOutCmd` — targets the Sonos device's UPnP endpoint (`http://<ip>:1400`), issuing raw SOAP/XML bodies against the `AVTransport` and `RenderingControl` UPnP services.
- `VirtualIn` — five inputs (Play/Pause, Volume Up/Down, Track Previous/Next, Repeat, Shuffle) for feedback/state pushed back from Sonos/an app.
- `Switch2Button`/`PushButton`/`PushButton2Sel` — physical/GUI button inputs mapped onto the commands.
- `And` — combinational gates, likely building exclusive-selection interlocks between play-mode buttons.

**Pattern demonstrated:** Sonos has no native Loxone function block, so control is achieved entirely through the generic `VirtualOut`/`VirtualOutCmd` HTTP mechanism, replicating Sonos's own UPnP SOAP API — each action is its own hardcoded XML `VirtualOutCmd`. Since `SetPlayMode` only accepts an enumerated mode string, the four shuffle/repeat combinations are modeled as four separate discrete commands rather than two independent toggles.

**Notable:** relative volume ("Volume Up"/"Volume Down") uses `SetRelativeVolume` with fixed ±5 adjustments baked directly into the XML payload, rather than reading live volume and computing an offset in-program.

### Loxone Music Server
**Function blocks used:**
- `MediaServer` — the central Loxone Music Server object.
- `MediaClient` — one per audio zone/room, exposing Power, Volume, MaxVolume, Source, PlayState, Mute, SongName, SourceList, Shuffle, Repeat, Progress, Duration, Album, Artist, Genre, Cover, ServerState — the recommended full-featured zone control block.
- `VirtualOut`/`VirtualOutCmd` — three lower-level integration paths shown alongside the modern `MediaClient` approach: the Music Server's own HTTP API (Standby, doorbell chime), Wake-on-LAN (`wol://` to power the server on from cold), and raw Telnet (port 23) zone commands (a legacy/alternate matrix-amp-style protocol).
- `RC`/`RCkey`/`LoxIRsensor` (+ `Comm485`/`CommIR`/`LoxIRsnddevice`/`LoxIRrcvdevice`) — an Apple remote's IR codes learned and read back to drive playback locally.
- `Comm1wire`/`Lox1wireFamily`/`Lox1wireDevice`/`Lox1wiresensor` — a 1-Wire iButton used to arm/disarm the alarm.
- `Alarm`/`Tracker` — house alarm state machine and its event log, linked to a dedicated "Alarm" `MediaClient` zone.
- `Doorcontroller` — front door intercom/video block, also used to trigger audio paging.
- `Radio` — playlist selector exposing named presets ("Mum's Favourites", "Dad's Metal", "Playlists Off").
- `Central`, `Memory`, `Equal`, `And`, `Not`, `OnOffDelay`, `PulseGen` — supporting logic/UI glue (a PIR-triggered timed playback zone, alarm-arming state, etc.).

**Pattern demonstrated:** `MediaServer` + `MediaClient` is the canonical, fully-integrated way to control a Loxone Music Server: one `MediaClient` per zone gives simultaneous access to transport, volume, source, and now-playing metadata without any manual HTTP/text scripting. Real-world triggers are layered on top — a dedicated "Alarm" zone activated on alarm trigger, a PIR-triggered zone playing for a fixed period via `OnOffDelay`, iButton-based arm/disarm, doorbell paging, and an Apple remote decoded through the standard IR extension. Legacy/manual approaches (raw Telnet, HTTP standby, WOL) are documented as fallbacks/supplements.

**Notable:** the file is unusually documentation-heavy — a dozen-plus `Text` blocks scattered throughout purely as installer-facing comments, suggesting it was purpose-built as a teaching reference rather than a real installation.

### Lighting control with scenes
**Function blocks used:**
- `LightController` — core "Lighting Controller" block (`Nio="59"`); aggregates individual lighting outputs as named inputs to build/recall scenes.
- `Dimmer` — conventional 0–10V/relay dimmer channels.
- `LoxDMXdevice`/`LoxDMXactor` — DMX-connected RGBW fixtures and their RGB actor channels.
- `Central` — a "triple" central button linked to the `LightController` via `AssignedOutputs`.
- `VirtualIn` — "All Lights Off" external override input.

**Pattern demonstrated:** a minimal canonical example of `LightController`: conventional dimmers and DMX RGBW actors are both fed into the same controller as named inputs, so scenes can mix both technologies transparently. A single `Central` "triple" button is bound to the controller for scene-cycling/all-off control from one physical switch.

**Notable:** only 4 of the controller's many possible input slots are named/used, and some `Dimmer` channels are left with default titles — a deliberately trimmed-down illustrative setup rather than a full real project.

### Using the timer block
**Function blocks used:**
- `DayTimer` — the Timer/Schedule block; outputs either a digital on/off state, or (when `Analog="true"`) a numeric value on a weekly time program. Two instances: "Alarm Clock" (digital) and "Timer / schedule" (`Analog="true"`, `DefValue="4"`).
- `Memory` — RS-latch storing "Alarm clock triggered", fed by the digital timer's output.
- `PushButton` — "On Holiday" override.
- `OnPulseDelay` — pulse/delay timer shaping an output pulse.
- `MultiFuncSW` — maps repeated presses of one input to several actions.

**Pattern demonstrated:** two `DayTimer` blocks side by side, each captioned, contrast the block's two operating modes — a plain digital timer that switches something on/off on a weekly schedule and latches the event into a `Memory` bit, versus an analogue timer that outputs a changing numeric value (e.g. a setpoint) at different times of day.

**Notable:** the file contains substantial content unrelated to timers (an iKettle network integration, DMX kitchen lighting, a Music Server zone, a full `LightController`), suggesting this sample was extracted from a larger multi-purpose demo project rather than a clean, minimal timer-only file.

### Gate control
**Function blocks used:**
- `Doorcontroller` — intercom/door-station controller block, holding video (camera URL/credentials) and audio-host config, with named outputs ("Gate", "Light").
- `Door` — a door/gate entity block (two "Garage / Gate" instances).
- `VirtualUdpIn`/`VirtualUdpInCmd` — a virtual UDP listener with a regex-matched command extracted from incoming UDP telegrams ("Doorbell"), integrating a non-native intercom device over the network.
- `Caller` — phonebook-style contact entries for household members who can call in.
- `CallerVirtualIn` — a virtual digital input tied to a specific DTMF/keypad code (`CallerKey`) recognized during a call, letting each person trigger an action (e.g. open the gate) via touch-tones.
- `OutputRefLM` — reference block linking back to a specific `Caller` entry.
- `DayTimer` — schedule restricting when automatic gate actions are allowed.
- `OffDelay`/`OnPulseDelay` — delay/pulse shaping for the "pulse to open" signal sent to the gate motor.
- `Switch2Button` — a two-button (rocker-style) physical input.

**Pattern demonstrated:** a video-intercom-driven gate/garage access system — `Doorcontroller` ties into a physical door station (camera + audio) and drives "Gate"/"Light" outputs, while per-person `Caller` entries with individual DTMF codes let household members open the gate remotely by pressing a digit during a phone call. `PushButton`s + `And` gates + `OutputRefLM` appear to track who's home and route calls/notifications accordingly.

**Notable:** the doorbell/intercom integration uses a raw `VirtualUdpIn`/`VirtualUdpInCmd` regex pattern-match on incoming UDP text rather than a native device driver — showing how third-party intercom hardware without direct Loxone support can still be integrated. Two near-duplicate `Door` ("Garage / Gate") blocks are present, suggesting either a leftover revision or genuinely separate gate/garage entities.

### Demo Case Default Configuration
**Function blocks used:**
- `Devicemonitor` — monitors health/status of all connected Miniserver extensions/devices.
- `AutoPilot` — automatic diagnostic/self-test block.
- `LoxAIR` — wireless "Air" (EnOcean-based) Extension base module.
- `LoxTree` — the 2-wire Tree Extension bus-master module.
- `TreeDevice`/`TreeSensor`/`TreeAsensor`/`TreeAactor` — a physical Tree-bus device and its digital/analog input and output channels (RGB + white LED coving fitting).
- `LightController` — living-room lighting-scene controller.
- `IRoomcontrol`/`Heatmixer2` — thermostat and mixing-valve controller ("Intelligent temperature controller").
- `AutoJalousie` — automatic blind/shading control.
- `Central` — two nested master control blocks ("Living Room Whole House" feeding "Whole House").
- `Alarm`/`SmokeAlarm` — burglar and fire/water-leak alarm blocks.

**Pattern demonstrated:** rather than modeling a real house, this file is a tour of nearly every major Loxone subsystem crammed onto one small demo board — online weather, the wireless Air extension, the 2-wire Tree extension with motion/brightness sensors and RGBW coving lighting, a full `LightController`, an `IRoomcontrol` thermostat driving a `Heatmixer2` mixing valve, `AutoJalousie` automatic blinds, and both burglar and smoke/water alarm systems — all tied into two nested `Central` blocks so a salesperson has one-touch demo buttons for the whole board.

**Notable:** diagnostic/system-health blocks (`Devicemonitor`, `AutoPilot`, `Notification`) are prominent, fitting a demo board that must reliably "look healthy" during live sales presentations rather than a real household program.

### Smart Home UK
**Function blocks used:**
- `LoxMORE` — basic Loxone I/O Extension modules.
- `CommDMX`/`LoxDMXdevice`/`LoxDMXactor` — DMX Extension module and RGB/white DMX output channels (kitchen and ensuite mood/indirect lighting).
- `Comm1wire`/`Lox1wireFamily`/`Lox1wireDevice`/`Lox1wireAsensor` — 1-Wire bus master and per-room physical temperature probes.
- `LoxDIMM`/`Dimmer` — Dimmer Extension and its 0–10V output channels.
- `LightController` — per-room lighting-scene controller (one per bedroom, living room, kitchen/dining, ensuite, hall, landing, etc.).
- `IRoomcontrol` — per-room intelligent heating/cooling thermostat, one instance per room.
- `Memory` — per-room "Heat Demand" flags, plus alarm/exit-function flags.
- `2Point` — on/off hysteresis controller, likely driving a boiler/pump.
- `DayTimer` — analogue schedule ("Hot Water Schedule") setting DHW target temperature by time of day.
- `Central` — a whole-house master block fanning a command out to every room's `LightController`.
- `PushButton` — "Away Mode".
- `DoubleClick` — detects a double-press pattern for a distinct action (a door-exit function).
- `Alarm` — house burglar/intrusion alarm block.

**Pattern demonstrated:** a complete, room-by-room program for a real 3-bed house — each room gets a paired `LightController` (scene lighting) and `IRoomcontrol` (thermostat), with the thermostat's heat-demand output latched into a per-room `Memory` bit, presumably combined downstream to call the central heating plant. A 1-Wire Extension supplies actual room temperatures via per-room probes, a `DayTimer`-driven `2Point` controller runs the hot-water cylinder schedule, and a single `Central` block gives one whole-house lighting master switch. Security uses `Alarm` plus an "Away Mode" `PushButton` and `DoubleClick` logic to arm/disarm without false-triggering on the way out.

**Notable:** the project mixes three separate physical wiring technologies for one ordinary house — native Dimmer Extension channels, DMX-addressed RGBW fixtures, and 1-Wire temperature probes running alongside `IRoomcontrol`'s own sensing — illustrating that even a "typical" home project commonly spans multiple bus technologies rather than standardizing on one.

---

## Cross-cutting observations

- **`Central` is the group-control idiom.** Across every sample that uses it, `Central` never drives
  raw actors directly — only other controller/aggregator blocks (`LightController`, `AutoJalousie`,
  `JalousieUpDown2`) via an `AssignedOutputs` list of UUIDs. `Triple="true"` shows up on multi-state
  centrals (up/down/stop-style), suggesting a plain central defaults to a simpler on/off/toggle mode.
- **`Memory` is the de facto state/variable mechanism.** Used everywhere for latching triggered/armed/
  demand flags, and — via `Ext`/`ExtUsed`/`Uo` attributes — as the mechanism for sharing values across
  a `Gateway`/`GatewayClient` Miniserver-to-Miniserver link (see "Communication between Miniservers").
- **Unsupported third-party devices (Sonos, iKettle) are integrated via `VirtualOut`/`VirtualOutCmd`**,
  hand-replicating the device's own HTTP/UPnP/Telnet protocol as literal command strings per action —
  there's no abstraction layer, just raw protocol replication.
- **KNX/EIB integration has two distinct patterns**, shown side by side across the two EIB samples:
  "Miniserver for logic" (KNX is pure I/O, Loxone owns all decision logic via `LightController` etc.)
  vs. "Miniserver as UI" (KNX/ETS owns the logic, the Miniserver only mirrors state via
  actor+feedback-sensor pairs wrapped in dedicated visualization blocks like `EibDimmer`/`EIBPush`/
  `EIBJalousie`).
- **`Gateway`/`GatewayClient` is the multi-Miniserver link primitive** — an encrypted, `Key`-authenticated
  server/client pair, with selected `Memory` values exposed across the link via `Ext`/`ExtUsed`. Neither
  the official PDFs nor `community/miniserver-api.md` in this repo document this mechanism at all; this
  sample is the only source for it here.
- **Macro/sequencing pattern:** multi-step automations (home cinema "Watch X" macros, thermal-store
  source selection) are built from numbered `Memory` steps chained with `OnPulseDelay`/timing blocks
  rather than any dedicated "sequence" block — plain state + delay primitives do the sequencing.
