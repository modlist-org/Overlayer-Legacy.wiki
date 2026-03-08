# Text Config

<img width="716" height="835" alt="image" src="https://github.com/user-attachments/assets/e23825a3-3817-4e22-a4ab-8d4346290db7" />

The **Text Config** panel allows editing of individual overlay text elements.

Two UI modes are available:

- **Simple** – Basic and commonly used settings.
- **Advanced** – Provides additional detailed configuration options.

> [!NOTE]
> This section describes only the options visible in **Simple mode**.  
> Additional options available in **Advanced mode** are described in a later section.

## Mode Selection

| Mode | Description |
|---|---|
| **Simple** | Displays essential text configuration options. |
| **Advanced** | Displays all available configuration options for detailed control. |

Switching the mode changes which fields are visible in the editor.

## Basic Settings (Simple Mode)

| Setting | Description |
|---|---|
| **Active** | Enables or disables the text object in the scene. |
| **Drag** | Allows the text object to be repositioned directly on the screen using the mouse. |
| **Name** | The internal name used to identify the text configuration. |

## Transform

| Setting | Description |
|---|---|
| **Position** | Sets the on-screen position of the text element. |

## Font

| Setting | Description |
|---|---|
| **Font** | Selects the font used to render the text. |
| **Font Size** | Controls the size of the rendered text. |

## Colors

Each color setting can be enabled to edit its properties.

| Setting | Description |
|---|---|
| **Text Color** | Controls the main color of the text. |
| **Shadow Color** | Controls the shadow color of the text. |
| **Outline Color** | Controls the outline color of the text. |

> [!NOTE]
> Disabling a color option only hides the editor for that color.  
> The previously configured color value remains applied.

## Alignment

| Setting | Description |
|---|---|
| **Alignment** | Controls how the text is aligned relative to its pivot point. |

A visual alignment selector is also available for quickly choosing the desired alignment.

## Text Content

| Field | Description |
|---|---|
| **Playing Text** | The text displayed while the game is actively playing. |
| **Not Playing Text** | The text displayed when the game is paused or not playing. |

> [!NOTE]  
> Tags can be used within the text fields to display dynamic game information.  
> Some tags only work while the game is actively playing.

> [!TIP]
> Undo(Ctrl+Z) and redo (Ctrl+Y/Ctrl+Shift+Z) are supported, and the tag list can be accessed from the buttons at the top of the editor.

## Actions

| Action | Description |
|---|---|
| **Export** | Saves the current text configuration as a JSON file. |
| **Reset** | Resets all settings to their default values. |
| **Destroy** | Permanently deletes the text element. |

> [!CAUTION]
> **Reset** restores all settings to their default values.  
> **Destroy** permanently removes the text object from the scene and cannot be undone.  
> Use these options carefully.

# Advanced

<img width="561" height="582" alt="Advanced UI" src="https://github.com/user-attachments/assets/fe457dfb-e871-4bf7-afe1-06c4e486d99c" />

The areas highlighted with **red boxes** in the image indicate settings that are only visible in **Advanced mode**.

This section describes the options that are only available when **Advanced mode** is enabled in the **Text Config** editor.

> [!NOTE]
> Advanced mode exposes additional transformation, typography, and visual effect controls that are hidden in **Simple mode**.  
> **Auto Pivot** is always enabled in **Simple mode**, while in **Advanced mode** it follows the global **Auto Pivot** setting from the Extra Menu.

## Transform

| Setting | Description |
|---|---|
| **Scale** | Adjusts the **Unity RectTransform scale** of the text object on the X and Y axes. |
| **Pivot** | Defines the **RectTransform pivot point** used for positioning, rotation, and scaling. |
| **Rotation** | Rotates the text object by modifying its **RectTransform rotation**. |

> [!TIP]
> When **Auto Pivot** is enabled in the Extra Menu, alignment changes may automatically adjust the pivot position.

---

> [!NOTE]
> The options in this section adjust **TextMeshPro (TMP)** rendering and typography parameters.

## Shadow

| Setting | Description |
|---|---|
| **Shadow Offset** | Controls the positional offset of the shadow relative to the text. |
| **Shadow Dilate** | Adjusts the thickness expansion of the shadow. |
| **Shadow Softness** | Controls how soft or blurred the shadow appears. |

## Outline

| Setting | Description |
|---|---|
| **Outline Width** | Controls the thickness of the text outline. |

## Typography

| Setting | Description |
|---|---|
| **Line Spacing** | Adjusts the vertical spacing between lines of text. |

## Font Fallback

Fallback fonts are used when the primary font does not contain certain characters.

| Setting | Description |
|---|---|
| **Enable Fallback Fonts** | Enables the use of additional fonts when characters are missing from the main font. |
| **Fallback Font List** | A list of fonts that will be checked if a character is not found in the primary font. |

Buttons allow adding or removing fallback fonts from the list.

> [!IMPORTANT]
> Fallback fonts are useful when displaying multilingual text or special symbols not supported by the primary font.