# Structure File — Overview

This page documents the top-level fields of the `LoxAPP3.json` structure file — everything outside the per-control-type `controls` object, which is documented separately under `docs/structure-file/controls/*.md`.

## General Info

A Smart Home is a set of various sensors and actuators that are linked together by the Miniserver. Rooms and Categories are used to group these sensors and actuators (referred to as controls from here on). Besides those controls and the rooms and categories they belong to, there is other global and external information, like the weather server or info about the Miniserver itself. These different types of information lay out the basic structure of the structure file.

## lastModified

Since the structure file can grow rather large, it is not a good idea to download a completely new version every time the UI is built up. Once you download the structure file, cache it and save the `lastModified` attribute value. Every time you reconnect, use the command `jdev/sps/LoxAPPversion3` to compare whether the structure you've cached is still up to date.

## msInfo

The `msInfo` area contains static information on the Miniserver and its configuration. While some of these are pretty self-explanatory, the need for others might be unclear at first.

- `serialNr`
  - Serial number of this Miniserver.
- `msName`
  - Name of the Miniserver as specified in the configuration document.
- `projectName`
  - Name of the configuration document used for this Miniserver.
- `localUrl`
  - IP & port used to connect to this Miniserver inside its local network.
- `remoteUrl`
  - URL/IP & port using which the Miniserver is globally reachable.
- `hostname`
  - Miniserver hostname including domain.
  - Only present when the Miniserver is set to DHCP.
  - Since V13.3.
- `tempUnit`
  - Gives info on what temperature unit is used by this Miniserver.
    - 0 = °C
    - 1 = °F
- `currency`
  - A string containing the currency symbol to use (€, $, …).
- `squareMeasureligh`
  - The unit of area (for rooms).
  - *(spelled this way in the official PDF documentation itself, not an extraction error — the trailing "ligh" looks like a typo for `squareMeasure` on Loxone's part. Verify the literal key name against a live `LoxAPP3.json` before relying on it in code.)*
- `location`
  - The address of this Miniserver, where it is located. This info is also used for calculating the sunrise & sunset as well as for the cloud weather.
- `latitude`, `longitude` and `altitude`
  - Since 12.16.14: resolved coordinates and altitude based on the `location` provided.
- `heatPeriodStart`
  - DEPRECATED
    - Replaced by the command `jdev/sps/calendargetheatperiod`.
  - Month and day when the heating period starts each year, used by the intelligent room controller.
- `heatPeriodEnd`
  - DEPRECATED
    - Replaced by the command `jdev/sps/calendargetheatperiod`.
  - End of the heating period.
- `coolPeriodStart`
  - DEPRECATED
    - Replaced by the command `jdev/sps/calendargetcoolperiod`.
  - Start of the cooling period.
- `coolPeriodEnd`
  - DEPRECATED
    - Replaced by the command `jdev/sps/calendargetcoolperiod`.
  - End of the cooling period.
- `catTitle`
  - Top-level name for all the categories; some configurations may use a different kind of grouping.
- `roomTitle`
  - Some configurations handle the location grouping differently — they might not want to call it "Room" but "Zone" or alike.
- `miniserverType`
  - 0 → Miniserver (Gen 1)
  - 1 → Miniserver Go (Gen 1)
  - 2 → Miniserver (Gen 2)
  - 3 → Miniserver Go (Gen 2)
  - 4 → Miniserver Compact
- `sortByRating`
  - Indicates whether or not the controls are to be sorted based on their rating, which was specified in the config using the stars (0-5).
- `currentUser`
  - `name`
  - `uuid` — used e.g. to identify the user in user management.
  - `isAdmin`
  - `changePassword` — whether the user is allowed to change the password via the web service.
  - `userRights`
    - List of permissions available for this user.
    - Some of these may already be present in the JWT returned during auth.
    - Others set here can be requested explicitly using `getJWT`.
    - See "Communicating with the Miniserver" for more details (Permissions & Tokens section).

## globalStates

This section lists all states that affect not only a single control but the whole Miniserver. The UUIDs here can be used to look up the corresponding state values that arrive with all the other controls' state updates.

- `sunrise`
  - Seconds since midnight; time when the sun will rise at the Miniserver's location.
- `sunset`
  - Minutes since midnight; time when the sun will go down.
- `favColorSequences`
  - An array of color sequences that have been marked as favorites in any Light Controller V2.
- `favColors`
  - An array of colors that have been marked as favorites in any Light Controller V2.
- `notifications`
  - Push notifications are also sent to open WebSocket connections (if the user is allowed & registered for these notifications).
  - Shape:

    ```json
    {
      "uid": "String",       // unique message id
      "ts": 0,                // unix timestamp
      "type": 10,             // type, 10 = normal message
      "title": "String",     // title
      "message": "String",   // message
      "data": {               // additional data
        "lvl": 0,             // level, 1 = Info, 2 = Error, 3 = SystemError
        "uuid": "String"     // optional uuid (from Control, e.g. Alarm)
      }
    }
    ```

- `miniserverTime`
  - The current date, time & UTC offset of the Miniserver (e.g. `"2017-07-03 13:01:36 +02:00:00"`).
  - Updates only when the time is changed (e.g. shift to/from daylight saving time or manual time change).
- `liveSearch`
  - JSON with current information about device learning via the app.
- `modifications`
  - Structural changes made via API (not via Loxone Config) are published as text events using this UUID.

## operatingModes

Operating Modes are used by the Miniserver to respond to time-based events, like a weekday, weekend, vacation, or alike. This is mostly used in Daytimers and the intelligent room controllers.

## rooms

This section lists all the rooms used to group the controls in the configuration.

- `uuid`
  - Unique identifier for this room on this Miniserver.
- `name`
- `image`
  - Icon for this room.
- `defaultRating`
  - Based on this number, the rooms are sorted in the UI (depending on the `sortByRating` attribute in `msInfo`).

## cats

Just like rooms group controls based on their location, categories (`cats`) group them logically.

- `type`
  - Categories can be given a type, which provides semantic info on what the controls in this category are for:
    - `lights`
    - `indoortemperature`
    - `shading`
    - `media`
- `color`
  - Categories can be given a color in the UI.
- `colorShade`
  - Since V17.0.
  - Shade of the UI color, which can be used for drawing the icon with a second color.
  - Optional (currently only used for the light color).

## weatherServer

If a Cloud Weather is configured, this section is added to the structure file.

### states

There are only two states listed here, `actual` and `forecast`. Along with the state updates of the other controls, the weather updates are also delivered. See the corresponding section in the "Communicating with the Miniserver" document for details on how to parse the weather state events.

- `actual`
  - The current weather data for the moment.
- `forecast`
  - The weather data for the future (for the next 96 hours).

### format

A list of what (C-style) formats to use for the different states:

- `relativeHumidity`
- `temperature`
- `windSpeed`
- `precipitation`
- `barometricPressure`

### weatherTypeTexts

Each forecast and the actual weather situation has a type that is visualized differently. This section gives user-friendly texts for each of these weather situations.

### weatherFieldTypes

Available since Miniserver 8. Returns the possible weather field types. These types are the same as in Loxone Config (e.g. Temperature).

## times

Available since Miniserver 8. Returns a list of possible time fields. These types are the same as in Loxone Config (e.g. "Minutes until sunset").

## caller

Available since Miniserver 8. Returns a list of configured caller services in Loxone Config.

## autopilot

Available since Miniserver 8. This section is used for the autopilot generator configuration. An autopilot is a rule which can be created on the app side and is executed on the Miniserver as soon as all events of the rule are matched. The API isn't publicly available.

## mediaServer

This section is present as soon as one or more Loxone Music Servers (or Casatunes Servers) are in use on this Miniserver. They are generically referred to as `mediaServer`, and each one is identified by a UUID.

- `type`
  - 2 = Loxone Audioserver / Miniserver Compact (see `subtype`)
  - 1 = Loxone Music Server
  - 0 = Casatunes
- `subtype` (only available for `type` 2)
  - 0 (or missing) = Loxone Audioserver
  - 1 = Miniserver Compact
- `host`
  - IP and port used for communicating with the server.
- `MAC`
  - MAC address of the server.
  - Available since 11.1.
- `localIP`
  - Local resolved IP address.
  - Only for Audioserver/Miniserver Compact.

### Loxone Audioserver

DIN-rail mounted Loxone Audioserver with a more powerful API. Clients connect directly to the Audioserver, just like with the Loxone Music Server. When remote, a proxy on the Loxone Miniserver is used.

### Miniserver Compact

The Miniserver Compact contains the audio service of the Loxone Audioserver; while the API remains the same, it is reachable on the same host as the Miniserver. For external connections, there is still a proxy to be used, as remote-connect will only make the HTTPS/WSS port reachable, not the port for the audio web socket.

### Loxone Music Server

The Loxone Music Server provides a powerful API to clients that are connected directly to it. Examples include:

- Adding/removing and browsing external services like Spotify or Google Music.
- Browsing the music stored directly on the Music Server.
- Creating playlists.
- Browsing web radio stations.
- Modifying per-zone favorites.

This API is not covered in this documentation and is not publicly available as of now.

## messageCenter

Available since Miniserver 10.0. This section is used for the Systemstatus, the ultimate troubleshooting guide for your Smart Home.

### States

- `changed`
  - Unix timestamp of when the Systemstate entries were last modified.

## Controls

Controls are a term that covers both actuators and sensors, simple in- or outputs, and complex block controls like an intelligent room controller.

### Mandatory fields

- `name`
- `type`
  - This attribute identifies what kind of control this is (Jalousie, Daytimer, …).
  - An empty string as `type` indicates a control that should not be visualized.
- `uuidAction`
  - Unique identifier for this control.
- `defaultRating`
  - Just like rooms and categories, controls can also be rated.
- `isSecured`
  - Whether or not the visualization password has to be entered for this control.

### Optional fields

The optional fields might differ between the various types of controls, as well as between different controls of the same type. More detailed information can be found in the documentation for the different types of controls.

- `room`
  - UUID of the room this control belongs to.
- `cat`
  - UUID of the category this control belongs to.
- `states`
  - List of state UUIDs for the control.
- `securedDetails`
  - Indicates that there is sensitive information available. See Secured Details below.
- `details`
  - Visualization details, like the format or `jLockable`.
- `statistic`
  - If a control is scheduled for recording its values to a statistic, this attribute contains all info necessary. See Statistic below.
- `restrictions`
  - Available since 11.0.
  - Bitmap providing info on restrictions for this block:
    - 0 = referenced only (internal) — if this bit is set, the control must only be shown e.g. inside the system-scheme block, but not in a room's list of controls.
    - 1 = read only (internal) — not allowed to send any commands, only visualizes values.
    - 2..3 = reserved.
    - 4 = referenced only (external) — just like bit #0, but for external connections.
    - 5 = read only (external) — same as bit #1.
- `hasControlNotes`
  - Available since 11.0.
  - This flag indicates that there are notes/help texts assigned to this control.
  - The web service `jdev/sps/io/{controlUUID}/controlnotes` returns these notes in plaintext.
  - The string has a maximum length of 500 characters.
- `preset`
  - Available since 11.3.
  - Only added if the control uses a preset.
  - `uuid` — UUID of the preset; to be used in commands like `/dev/sps/resettodefaultall/[preset uuid]`.
  - `name` — name of the preset that can be used for display.
- `links`
  - Available since 11.3.
  - UUID array of linked controls.
  - The order of the UUIDs is the order defined in Loxone Config.

### Locking and Unlocking Controls

Available since version 11.3.2.11.

All controls can potentially be (un)locked via API calls and provide their current lock state via a status. Controls that are locked can't be controlled via API or logic inputs, just like when the Reset input is active.

#### Which controls can be (un)locked via API?

Whether or not a control supports locking via API calls is defined in a control's `details` section, via the boolean attribute `jLockable`.

#### How to know a control is locked and why?

Whether or not a control is locked is provided by the `jLocked` status via Status Updates. This is a text status that, if locked, provides a JSON containing the following attributes:

- `locked`
  - 0 -> not locked
  - 1 -> locked by visu
  - 2 -> locked by logic
- `reason`
  - Text describing the reason for the lock.

Note: if the status is an empty string, it has to be assumed that the control is not locked. This may be used so that less data is transmitted.

#### How to (un)lock a control via API?

- Locking via JSON Get request
  - Only available for admins.
  - `/jdev/sps/io/{controlUuid}/lockcontrol/{0,1,true,false}/{uriEncodedReason}`
    - Reason is optional.
- Unlocking via Get request
  - Only available for admins.
  - Can be used alternatively to a POST request with the `lock` attribute set to `false`.
  - `/jdev/sps/io/{controlUuid}/unlockcontrol`

### Statistic

Each control that has statistics enabled will provide the following info in its `statistic` attribute:

- `frequency`
  - How often the statistic is written.
  - interval (8-11)
    - New as of Version 11.0.
    - Will periodically write down the current value.
    - When a value remains unchanged, no value will be written.
  - average (2-6)
    - Deprecated as of Version 12.0.
  - Possible values:
    - 0 = none
    - 1 = every change
    - 2 = average per minute
    - 3 = average per 5 minutes
    - 4 = average per 10 minutes
    - 5 = average per 30 minutes
    - 6 = average per hour
    - 7 = \<Reserved\>
    - 8 = Interval, 5 Minutes
    - 9 = Interval, 10 Minutes
    - 10 = Interval, 30 Minutes
    - 11 = Interval, 60 Minutes
    - 12 = Interval, 15 Minutes
- `outputs`
  - An array of outputs for which statistic data is recorded.
  - Each output has the following attributes:
    - `id` = index, what datapoint-row is used for this output (0-6)
    - `name`
    - `format` = format specifier for analog values
    - `uuid`
    - `visuType`
      - 0 = line chart
      - 1 = digital
      - 2 = bar chart

#### Example

The statistic info for a line chart showing the hourly current CO2 sensor values in PPM:

```json
{
    "frequency": 10,
    "outputs": [
        {
            "id": 0,
            "name": "CO2 Sensor Tree",
            "format": "%.0fppm",
            "uuid": "12917710-0034-43af-ffff11707f41df48",
            "visuType": 0
        }
    ]
}
```

#### Commands

- `jdev/sps/getstatsdate`
  - Date of the `statistics.json` file.
  - Gets set after requesting the file at least once.
- `statistics.json`
  - Contains info of all stored statistics.
  - Also available via HTTP request: `{ip}/stats/statistics.json`.
  - Request valid via WebSocket.
  - Via HTTP: `stats/statistics.json`.
- `statistics.json/{controlUUID}`
  - Filtered statistic file.
  - Available since 6.1.10.16.
  - Also available via HTTP request: `{ip}/stats/statistics.json/{controlUUID}`.
- `statisticdata.xml/{controlUUID}/{date}`
  - XML file containing the statistics.
  - `{date}` = `YYYYMM` or `YYYYMMDD`.
  - Also available via HTTP request: `{ip}/stats/statisticdata.xml/{controlUUID}/{date}`.
- `binstatisticdata/{controlUUID}/{date}`
  - Returns a binary "stream", format below.
  - `{date}` = `YYYYMM` or `YYYYMMDD`.

#### BinaryFormat

`binstatisticdata` can be downloaded via WebSocket. It is structured as follows:

- `ts` — Uint32 (4 bytes)
  - Seconds since 1.1.2009 in local Miniserver time.
- `values` — Float64 (8 bytes)
  - The number of values can be found in the `LoxAPP3.json` for each control (property `statistic`, length of the `outputs` array).
  - If multiple outputs are available (e.g. a meter), the order is the same as in the `outputs` array of the control's statistic details.

### StatisticV2

With the introduction of the energy flow monitor, a new way of handling statistics was introduced. Meters may also support this new statistic handling.

If a control supports the new handling, the `statisticV2` property must be set on the control, containing the structure below.

#### Structure

- `groups`
  - Values with equal frequency are grouped together — e.g. the actual storage power is in one group and the total stored/used energy is in a second group.
  - `id` — the ID of a group, used for the `getStatistics` request.
  - `mode` — the recording mode of the statistics:
    - 0 = none
    - 1 = every change (max 1 per minute)
    - 7 = every change
    - 8 = current value recorded every 5 minutes
    - 9 = current value recorded every 10 minutes
    - 10 = current value recorded every 30 minutes
    - 11 = current value recorded every 60 minutes
    - 12 = current value recorded every 15 minutes
  - `accumulated` — if present and `true`, indicates that this is an accumulated meter value, such as energy produced by a solar panel. These values are incremented over time, so to display a sensible graph the diff between values must be shown.
  - `dataPoints` — array of dataPoints that are part of this statistic group (see dataPoint below). The order of the dataPoints in this array represents the order in which they are returned when requested via `getStatistics` without filtering by outputs.

dataPoint fields:

- `title` — user-friendly name to show in a graph.
- `format` — the format to use when showing the value of the datapoint.
- `output` — the name of the output/state used for recording the values.

#### Example

The statistics entry of a grid meter keeping track of the consumption/production exported to or consumed:

```json
{
    "groups": [
        {
            "id": "1",
            "mode": 1,
            "activeSince": 19989888,
            "dataPoints": [
                {
                    "title": "Current",
                    "format": "%.3 kW",
                    "output": "actual"
                }
            ]
        },
        {
            "id": "2",
            "mode": 2,
            "accumulated": true,
            "dataPoints": [
                {
                    "title": "Grid export",
                    "format": "%.3 kWh",
                    "output": "totalNeg"
                },
                {
                    "title": "Grid Import",
                    "format": "%.3 kWh",
                    "output": "total"
                }
            ]
        }
    ]
}
```

(`activeSince` is a Unix UTC timestamp.)

#### Commands

Unlike the commands of the previous statistic handling, where data could only be transferred via a WebSocket connection, these commands work using HTTP GET requests.

**Acquiring info about statistic data**

Get info about the statistics of a control.

Request: `jdev/sps/getStatisticInfo/{controlUuid}`

Value field of the answer:

```json
[{"id":2,"activeSince":1661990400},{"id":1,"activeSince":1661990400}]
```

- `id` — statistic group ID.
- `activeSince` — Unix UTC timestamp, specifies since what date statistics are available.

**Acquiring raw statistic data**

Request: `dev/sps/getStatistic/{controlUuid}/raw/{fromUnixUtc}/{toUnixUtc}/{dataPointUnit}/{groupId}/{outputName, e.g. actual}`

- Returns the statistic data as recorded on the Miniserver during the specified timespan (including from & until).
- `{fromUnixUtc}` — from what point in time onward the statistic is requested. Unix timestamp in UTC, not local device or Miniserver time.
  - e.g. start of a day: 2022.09.01 00:00:00 in Austria (GMT+2) is `1661983200`; 2022.09.01 00:00:00 in US (PA) (GMT-4) is `1661961600`.
- `{untilUnixUtc}` — end time of the statistic, still included in the dataset.
  - e.g. end of a day: 2022.09.01 23:59:59 in Austria (GMT+2) is `1662069599`; 2022.09.01 23:59:59 in US (PA) (GMT-4) is `1662047999`.
- `{dataPointUnit}`:
  - `all` = all available data points
  - `hour` = a new datapoint for each hour (e.g. sum of 00:00:00 until 00:59:59)
  - `day` = a new datapoint for each day (e.g. sum of 00:00:00 until 23:59:59)
  - `month` = a new datapoint for each month (e.g. sum of 1.2.2022 00:00:00 until 28.2.2022 23:59:59)
  - `year` = a new datapoint for each year
- `{groupId}` — which statistic group is requested.
- `{outputName}` — optional; if not provided, all outputs of the group are returned. The name of the output for which the statistic is requested.

Result: binary content — see Binary Result below.

**Acquiring preprocessed statistic data**

Request: `dev/sps/getStatistic/{controlUuid}/diff/{fromUnixUtc}/{untilUnixUtc}/{dataPointUnit}/{groupId}/{outputName, e.g. total}`

- Returns a statistic datapoint for each `{dataPointUnit}`, summing the difference between the recorded values between `{fromUnixUtc}` and `{untilUnixUtc}`.
- `{fromUnixUtc}`, `{untilUnixUtc}`, `{dataPointUnit}`, `{groupId}`, `{outputName}` — same semantics as for the raw statistic data request above.

Result: binary content — see Binary Result below.

**Examples**

- Request the hourly energy production of a production meter (where >0 means production) from a Miniserver located in Austria on 1.9.2022:
  - Request: `getStatistic/diff/1661983200/1662069599/hour/1/total`
  - Response: binary array of `[unixUtcTimeStamp][hourlyValueDiff]` entries, e.g.:
    - `1661983200;0` = 0 kWh von 00:00:00 bis einschließlich 00:59:59
    - `1661986800;0` = 0 kWh von 01:00:00 bis einschließlich 01:59:59
    - …
    - `1662004800;6,5` = 6,5 kWh von 12:00:00 bis einschließlich 12:59:59
    - …
    - `1662066000;0` = 0 kWh von 23:00:00 bis einschließlich 23:59:59
- Request the energy export power levels of a grid meter (where <0 means export, >0 means import) of a Miniserver located in Austria in August 2022:
  - Request: `getStatistic/raw/1661983200/1662069599/all/1/actual`
  - Response: binary array of `[unixUtcTimeStamp][rawValue]` entries, e.g.:
    - `1661983200;3,2` = at 00:00:00, 3,2 kW were consumed from the grid
    - `1661983262;2,9` = at 00:01:02, 2,9 kW were consumed from the grid
    - …
    - `1662004833;-6,5` = at 12:00:33, 6,5 kW were exported to the grid
    - …
- Energy stored into a battery daily throughout August 2022 in Austria (GMT+2):
  - Request: `getStatistic/diff/1659304800/1661983199/day/1/totalNeg`
  - Response: binary array of `[unixUtcTimeStamp][dailyValueDiff]` entries, e.g.:
    - `1659304800;6,5` = 6,5 kWh stored on 2022.08.01 from 00:00:00 to 23:59:59
    - …
    - `1661896800;12,1` = 12,1 kWh stored on 2022.08.31 from 00:00:00 to 23:59:59

(The source examples use German decimal-comma notation, e.g. `6,5` = 6.5. Reproduced verbatim above; verify against a live Miniserver before parsing.)

#### Binary Result

`binstatisticdata` can be downloaded via WebSocket. It is structured as follows:

- `ts` — Uint32 (4 bytes): Unix timestamp in UTC.
- `values` — Float64 (8 bytes): the number of values per datapoint depends on the number of outputs requested; if multiple outputs were requested, the values are listed in the order of the request.

### Secured Details

If the `securedDetails` flag is set, this indicates that a control has sensitive information available, such as credentials for accessing an Intercom's video stream. This sensitive information needs to be requested using a separate, encrypted request.

#### Commands

- `jdev/sps/io/{controlUUID}/securedDetails`
  - Returns all `securedDetails` of the control.

### Control History

Available since version 14.5.?.? (version number left incomplete in the source documentation).

Some control blocks support tracking a history, providing insight into why the block is currently operating the way it does (e.g. why did the shading just close?).

Blocks supporting the control block history provide a `hasHistory: true` flag within their `details` property. If this is missing or `false`, the block does not support it.

#### Commands

- `jdev/sps/io/{controlUUID}/gethistory`
  - Returns a JSON array containing the history entries.

#### Data Structure

Array of JSON objects; each object contains the following properties:

- `ts` — Unix timestamp of the entry.
- `what` — string indicating the action that was performed, e.g. "Lights off".
- `trigger` — string indicating the reason the action was performed, e.g. "Input off".
- `impacts` — array of strings describing what happened due to the trigger; may be empty or missing if the trigger had no direct impact.
- `triggerType` — see Trigger Types below.
- `triggerUuid` — optional; depending on the type, a UUID may identify e.g. the user who performed the action, which can be used to link to user management to adopt permissions.

### Trigger Types

Trigger types provide a non-user-friendly string identifying the cause of the action.

- `user` — user interacted with the block using the app.
- `control` — another control caused the change of behavior (e.g. via input or a central block).
- `logic` — the control itself.
- `automaticRule` — an automatic designer rule triggered it.
- `scene` — a scene triggered it.
- `centralGw` — trigger came from a central block on another Miniserver in a client-gateway system; `trigger` may be empty if the name couldn't be looked up by the Miniserver.
- `device` — a device connected to a block triggered it.
- `generic` — may be something identifiable by `triggerUuid` (e.g. a memory flag) but may not be visualized.
