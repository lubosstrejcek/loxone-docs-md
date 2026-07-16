# WallboxManager

Control type for the Wallbox Energy Manager (WBEM), which coordinates a tree of Wallbox nodes and manages shared/limited charging power across them.

## Quick Reference

| Field | Section | Summary |
|---|---|---|
| nodes | Details | array of nodes to be shown in this manager, see separate section below for |
| Properties (properties in [brackets] are optional) | Details | uuid → identiﬁes this node in the WBEM, used in getNodeState-Command |
| priceEco | States | *(no description in source)* |
| pricePrio | States | *(no description in source)* |
| priceHour | States | *(no description in source)* |
| Peco | States | *(no description in source)* |
| Pmax | States | *(no description in source)* |
| Cp | States | Current Power, power actually used by the wallboxes |
| Ap | States | Assigned Power, power assigned to the wallboxes to be used. |
| actual0 … actualN | States | for each top node of the Manager there is a state of the current assigned |
| limitedBy0 … limitedByN | States | for each top node of the Manager there is a state of the current limited by |
| getNodeValue/{nodeUuidList} | Commands | {nodeUuidList} |

## Covered Config Items

- Wallbox Manager

## Details

- nodes
  - array of nodes to be shown in this manager, see separate section below for more infos

A node provides information about a wallbox or strand that is to be shown in the Wallbox Manager. Nodes can be built up in a tree hierarchy, where one node could contain other nodes. A node can either be a Wallbox itself, or a collection of nodes.

- Properties (properties in [brackets] are optional)
  - uuid → identifies this node in the WBEM, used in getNodeState-Command
  - nodeType → identifies the type of node, the following values exist
    - Wallbox
    - Group
  - title → name to show on the node.
  - icon → the source path of the icon to use for this node
  - [fuse]
    - Fuse power when the node is a group
  - [actualState]
    - name of the state-property of the WBM representing the live value for this node.
    - only available for root-level nodes, child nodes need to use the getNodeState-command with their uuid to request state-values.
  - [limitedByState]
    - name of the state property of the WBM representing the limitedby value for this node
    - only available for root-level nodes, child nodes need to use the getNodeState-command with their uuid to request state-values.
  - [ctrlUuid]
    - uuid of the control represented by this node. Used to request statistics or the states.
    - If the ctrlUuid is missing, it means that the statistics for this node need to be collected from its child nodes.
  - [nodes]
    - List of child-nodes represented by this node.

## States

- priceEco
- pricePrio

- priceHour
- Peco
- Pmax
- Cp
  - Current Power, power actually used by the wallboxes
- Ap
  - Assigned Power, power assigned to the wallboxes to be used.
- actual0 … actualN
  - for each top node of the Manager there is a state of the current assigned power
  - returns the assigned power (not the actually used power)
  - the “actualState” property of the nodes provide info on what state-property delivers the state for that node.
- limitedBy0 … limitedByN
  - for each top node of the Manager there is a state of the current limited by bitmask
  - returns the limitedByMask (see limitedBy below for bits)
  - the “limitedByState” property of the nodes provide info on what state-property delivers the state for that node.

## Commands

- `getNodeValue/{nodeUuidList}`
  - `{nodeUuidList}`
  - List of nodeUuids separated by a semicolon “;” or comma ‘,’
    - returns a JSON object, where the nodeUuid is the key and the value is a JSON with the output values for the node requested
      - `{ "node1uuid": { "fuse": 1 }, "node2uuid": {"assigned": 2,"used":1.5}}`
      - `{"node1uuid": {"assignedl": 0, limitedBy: 1}}`
    - `[fuse]`
      - when node is a strand the maximum fuse power
    - `assigned`
      - Assigned power
    - `used`
      - actual used power
      - Combined usedpower when its a strand
    - `[limitedBy]`
      - When there is a limit on a wallbox
      - Reason why there is a charging limit
      - Bitmask
      - Bits:
        - `none = 0x00`
          - No limit
        - `eco = 0x01`
          - Peco
        - `strand = 0x02`
          - This strand
        - `parentStrand = 0x04`
          - Maximum of a parent (must not be the direct parent)
        - `Pmax = 0x08`
          - General Pmax
    - `[demand]`
      - Boolean flag that is set when Wallbox has a demand (connected and charging activated)
    - `[priority]`
      - Boolean flag when Wallbox has a priority demand
