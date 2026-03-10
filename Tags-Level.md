# Level Tags

> This document lists all tags from the `Level` class.

## Level Name

These tags return the **level name text displayed in-game**.

| Tag | Description |
|-----|-------------|
| `LevelNameText` | Current level name text without rich tags |
| `LevelNameTextRaw` | Current level name text including original rich tags |

> [!NOTE]
> Custom levels may contain broken rich tags.  
> Overlayer automatically fixes some known issues when reading the raw text.

## Title / Author / Artist

These tags return metadata from the level file.

| Tag | Description |
|-----|-------------|
| `Title(int, string)` | Level title |
| `Author(int, string)` | Level author |
| `Artist(int, string)` | Music artist |
| `TitleRaw(int, string)` | Raw title including rich tags |
| `AuthorRaw(int, string)` | Raw author including rich tags |
| `ArtistRaw(int, string)` | Raw artist including rich tags |

### Optional parameters

```
{Title:maxLength,afterTrimStr}
```

## Text Colors

These tags return the **default text colors defined by the level** and the **current UI color scheme used for the level name**.

| Tag | Description |
|-----|-------------|
| `DefaultTextColor(bool)` | Default text color defined by the level |
| `DefaultTextShadowColor(bool)` | Default text shadow color defined by the level |
| `LevelNameTextColor(bool)` | Current level name text color |
| `LevelNameTextShadowColor(bool)` | Current level name text shadow color |

### Parameter

| Parameter | Description |
|-----------|-------------|
| `bool noAlpha` | If `true`, returns the color **without the alpha channel** |

Example:

```
{LevelNameTextColor:true}
```

> [!NOTE]
> `LevelNameTextColor` and `LevelNameTextShadowColor` reflect the **current visual color scheme**, which may differ from the level's default colors.