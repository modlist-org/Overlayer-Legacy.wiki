# Tile Tags

> This document lists all tags from the `Tile` class.

## Tile Information

These tags provide information about the **current tile position and tile counts** during gameplay.

| Tag | Description |
|-----|-------------|
| `LeftTile` | Number of tiles remaining |
| `CurTile` | Index of the current tile |
| `TotalTile` | Total number of tiles in the level |
| `StartTile` | Tile index where the current play started |
| `StartProgress` | Progress percentage when the play started |
| `IsStarted` | Whether the level has started |

> [!NOTE]
> `StartTile` and `StartProgress` are recorded **when gameplay begins**, and remain unchanged for the rest of the play.

## MarginScale

| Tag | Description |
|-----|-------------|
| `MarginScale` | Current hit margin scale applied to the tile |

## Tile Angles

These tags describe the **geometry of the current tile**.

| Tag | Description |
|-----|-------------|
| `TileAngle` | Angle length of the current tile (degrees) |
| `TileEntryAngle` | Entry angle of the current tile (degrees) |
| `TileExitAngle` | Exit angle of the current tile (degrees) |

> [!NOTE]
> Angle values are converted from radians to **degrees** for display.