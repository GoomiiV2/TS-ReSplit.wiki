The PAD file is used to store AI nav waypoints and pickup locations for the levels.

The file is normally located in the ``pad\data\level35.raw`` folder of a level pak, where ``level35`` is the level name.

[This file handles the loading and parsing of this format](https://github.com/GoomiChan/TS-ReSplit/blob/master/TS%20ReSplit/Assets/Scripts/TSLoader/TS2Pad.cs)

## Header

| Name | Offset | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| ID | 0 | uint | |
| NumPathingNodes | 4 | uint | How many nodes are in this file |
| NumPathingLinks | 12 | uint | How many links are in this file |

## Node

| Name | Offset | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| ID | 0 | uint | |
| UNK1 | 4 | uint | Unknown |
| UNK2 | 8 | uint | Unknown |
| Position | 12 | float[3] | 3 floats for the X, Y, Z position of the node |
| UNK3 | 24 | uint | Unkown |
| UNK4 | 28 | uint | Unkown |

## Link

| Name | Offset | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| Flags | 0 | uint | |
| ParentNodeID| 4 | uint | ID of the node that this link is from|
| ChildNodeID| 8 | uint | ID of the node that this is a link to|
| UNK1 | 12 | uint | Unkown |
| UNK2 | 16 | uint | Unkown |

# File Layout

```csharp
Header Head;
Node Nodes[Head.NumPathingNodes]
Link Links[Head.NumPathingLinks];

uint ExtraNodesOffset;
Node ExtraNodes[ExtraNodesOffset];
```

# Notes