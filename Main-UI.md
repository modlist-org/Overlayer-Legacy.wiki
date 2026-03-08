# Main UI

<p align="center">
<img width="818" height="259" alt="Main UI" src="https://github.com/user-attachments/assets/005fd8a0-246d-469c-9549-f556f3d288bf" />
</p>

This section describes the configuration settings and text management tools available in the **Overlayer** interface.

## Localization

Users can switch between language packs to localize the interface.

| Option | Description |
|---|---|
| **Select Language** | Use the `<` and `>` buttons or the language selection box to switch between available languages. The selected language also displays its native name and the translators who contributed to that language pack. |
| **Reload Language Pack** | Reloads the current localization file without restarting the application. |

> [!NOTE]
> **Reload Language Pack** is especially useful when creating or editing translations because changes can be applied immediately.

## Text Management

Text management tools allow users to create and organize overlay text elements.

| Action | Description |
|------|-------------|
| **+ Create New Text** | Opens a dialog to create a new text element on the screen. |
| **Import Text** | Loads previously exported **JSON text configuration files**. |
| **Show As** | Toggles the display mode between **Name** and **Display Text**. |

> [!TIP]
> Exported text configurations can be shared or backed up and later reloaded using **Import Text**.

## Extra Menu

The **Extra Menu** provides additional interface and behavior settings for the mod.

| Setting | Description |
|---|---|
| **Disable Logo** | Enables or disables the main logo displayed in the UI. |
| **Change Font** | Allows the in-game font to be customized. |
| **Auto Update** | Automatically downloads and installs updates when a new version is available. |
| **Allow Beta Version** | Allows beta versions to be included in automatic updates. |
| **Tooltip** | Enables tooltip display within the interface. |
| **Legacy Theme** | Uses the default Unity **ImGUI** interface style instead of the custom theme. |
| **Show True Auto Judgment** | Patches the game so the Error Meter still displays judgment while Auto Play is active. |
| **Auto Pivot** | Automatically adjusts pivot settings where applicable. |
| **MovingMan Editor** | Enables the **MovingMan** editor interface. |
| **ColorRange Editor** | Enables the **ColorRange** editor interface. |
| **EasedValue Editor** | Enables the **EasedValue** editor interface. |
| **FPS Update Rate** | Controls how frequently the FPS display updates. |
| **FrameTime Update Rate** | Controls how frequently the frame time display updates. |
| **System Tag Update Rate** | Controls the update frequency of system tag information. |

> [!IMPORTANT]
> Some options affect UI behavior and may require the interface to refresh or reload to fully apply.

## Text List

This section displays all created text objects and allows them to be managed directly from the interface.

| Control | Description |
|---|---|
| **Enable / Disable** | Toggles whether the text object is active. Disabled texts remain in the list but are not displayed. |
| **Edit (✏)** | Opens the text configuration editor for the selected entry. |
| **Duplicate (⧉)** | Creates a copy of the selected text configuration. |
| **Delete (✖)** | Removes the text. Holding **Shift** while clicking deletes it immediately without confirmation. |
| **Text Name / Preview** | The list can display either the configured **text name** or a **preview of the displayed text**, depending on settings. |

### Preview Behavior

| Case | Display |
|---|---|
| Empty text | `[ empty ]` |
| Inactive text | `[ inactive ]` |
| Long text | Truncated for readability |

> [!NOTE]
> When **Display Text mode** is enabled, the preview shows the actual rendered text (rich tags removed for readability).

### Reordering

Text entries can be reordered by **dragging the `-==-` handle** next to each item.

> [!TIP]
> Reordering changes the **rendering order** of overlay texts.

## Social & Support

| Platform | Description |
|---|---|
| **Discord** | Join the community for support, discussion, and updates. |
| **GitHub** | Access the source code, report bugs, or contribute to the project. |

## Version

Version information displayed in the interface is retrieved directly from the **GitHub repository**.

The system checks the repository to determine the latest available versions and displays them in the UI.

| Type | Description |
|---|---|
| **Stable Version** | The latest officially released stable version. |
| **Beta Version** | A preview version that may contain experimental features or changes. |

> [!IMPORTANT]
> Version information is updated automatically based on the data available on GitHub.