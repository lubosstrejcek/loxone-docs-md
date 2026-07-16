# EnergyFlowMonitor

Models a Loxone Energy Flow Monitor — a tree of "nodes" (grid, storage, production, load, wallbox, group) that visualizes live and historical energy flow, plus commands to query per-node values.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| nodes | Details | array of nodes to be shown in this monitor, see separate section below for |
| actualFormat | Details | the format to use for displaying actual values, e.g. “%.3f kW” for the currently |
| totalFormat | Details | used for both total & totalNeg values. |
| storageFormat | Details | Unit for Storage |
| rest | Details | Show Rest of root node |
| [restName] | Details | Rest name of root node |
| [restIcon] | Details | Icon path of root node rest |
| Properties (properties in [brackets] are optional) | Details | uuid → identiﬁes this node in the EFM, used in getNodeState-Command |
| Ppwr | States | Current production power (unit as defined in the settings of the block) |
| Gpwr | States | Current grid power (unit as defined in the settings of the block) |
| Spwr | States | Current storage power (unit as defined in the settings of the block) |
| Pre | States | Price export per kWh |
| Pri | States | Price import per kWh |
| CO2 | States | CO2 Factor (Kg/kWh) |
| actual0 … actualN | States | for each node that the EFM itself delivers the live state, there is such a state. |
| getNodeValue/{viewType}/{nodeUuidList} | Commands | returns a JSON object, where the nodeUuid is the key and the value is a JSON |
| get/{viewType} | Commands | returns a JSON object, with data values which where calculated by the EFM |

## Covered Config Items

- Energy Flow Monitor

## Details

- nodes
  - array of nodes to be shown in this monitor, see the Node section below for more info
- actualFormat
  - the format to use for displaying actual values, e.g. "%.3f kW" for the currently consumed power.
- totalFormat
  - used for both total & totalNeg values.
  - the format to use for displaying accumulated values, e.g. "%.3f kWh" for showing the total energy consumption of a day/hour/…
- storageFormat
  - Unit for Storage
- rest
  - Show Rest of root node
- [restName]
  - Rest name of root node
- [restIcon]
  - Icon path of root node rest
  - e.g. `"IconsFilled/power-grid.svg"`

## Node

A node provides information about a meter or group that is to be shown in the energy flow monitor. Nodes can be built up in a tree hierarchy, where one node could contain other nodes.

Only meters supporting the new statistic handling are supported to be used in this block.

### Properties

Properties in `[brackets]` are optional.

- uuid
  - identifies this node in the EFM, used in the `getNodeState` command
- nodeType
  - identifies the type of node, the following values exist:
    - Grid
      - "actual" < 0 = currently exporting to grid
        - accumulated value available via "totalNeg"
      - "actual" > 0 = currently consuming from the grid
        - accumulated value available via "total"
    - Storage
      - "actual" < 0 = storage is being charged/filled
        - accumulated value available via "totalNeg"
      - "actual" > 0 = storage is being used (discharged, relieved)
        - accumulated value available via "total"
    - Production
      - "actual" < 0 = not producing, but consuming
        - accumulated value available via "totalNeg"
        - e.g. solar panels that heat up to melt snow/ice
      - "actual" > 0 = producing, delivering
        - accumulated value available via "total"
    - Load
      - "actual" < 0 = not consuming, but providing
        - e.g. a battery or solar energy is located behind this meter - invalid configuration?
        - accumulated value available via "totalNeg"
      - "actual" > 0 = consuming
        - accumulated value available via "total"
    - Wallbox
      - same as consumption
    - Group
- title
  - name to show on the node.
- icon
  - the source path of the icon to use for this node
- [actualEfmState]
  - name of the state-property of the EFM representing the live value for this node.
  - only available for root-level nodes, child nodes need to use the `getNodeState` command with their uuid to request state-values.
- [ctrlUuid]
  - uuid of the control represented by this node. Used to request statistics or the states.
  - If the ctrlUuid is missing, it means that the statistics for this node need to be collected from its child nodes.
- [nodes]
  - List of child-nodes represented by this node.
- [rest]
  - Show the rest
- [restName]
  - Rest name of root node
- [restIcon]
  - Icon path of root node rest

## States

- Ppwr
  - Current production power (unit as defined in the settings of the block)
- Gpwr
  - Current grid power (unit as defined in the settings of the block)
- Spwr
  - Current storage power (unit as defined in the settings of the block)
- Pre
  - Price export per kWh
- Pri
  - Price import per kWh
- CO2
  - CO2 Factor (Kg/kWh)
- actual0 … actualN
  - for each node that the EFM itself delivers the live state, there is such a state.
  - returns the actual value, e.g. the current production power.
  - the "actualEfmState" property of the nodes provides info on what state-property delivers the state for that node.

## Commands

- `getNodeValue/{viewType}/{nodeUuidList}`
  - returns a JSON object, where the nodeUuid is the key and the value is a JSON object with the output values for the node requested
    ```
    {"node1uuid": {"total": 5.6, "totalNeg": "2.1"}, "node2uuid": {"total": 1,2}}
    {"node1uuid": {"actual": 1}, "node2uuid": {"actual": -1, storage: 50}}
    ```
  - this command is used to avoid live status updates of all nodes for all viewTypes, as this would cause unnecessary data transfers.
  - `{nodeUuidList}`
    - List of nodeUuids separated by a semicolon `;`
  - `{viewType}` can either be
    - actual → e.g. the current consumption power
    - day → e.g. the energy consumed on the current day
    - week → e.g. the energy consumed in the current week
    - month → e.g. the energy consumption of the current month
    - year → e.g. the energy production of the current year
    - lifetime → total/lifetime
- `get/{viewType}`
  - returns a JSON object, with data values which were calculated by the EFM
    - Actual request contains Gpwr, Ppwr, Spwr, Cpwr (Power of loads), Rest
    - Day, week, month, ... contain Export, Import, Production, Charge, Discharge, Consumption and Income
  - `{viewType}` can either be
    - see `getNodeValue`

## Statistics

For this control, the new statistic handling has been implemented, see StatisticV2.
