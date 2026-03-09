# Tags

In **Overlayer**, tags are the core mechanism that allows dynamic gameplay information to be displayed within overlay text. They act as placeholders in your text, which are replaced in real-time with actual game data while the game is running. This system gives players flexibility to mix static text with dynamic values.

> [!IMPORTANT]
> Some tags, such as `XAccuracy`, `Combo`, and other real-time gameplay stats, can only be used in **Playing Text**.  
> Outside of gameplay, they will be displayed literally, e.g., `{XAccuracy}`.

## Tag Format

All tags in Overlayer use the `{Tag}` format. Only text inside curly braces is treated as a tag; anything outside is displayed as-is.

```
{Tag}
```

For example:

```
Bpm: {CurBpm}
```

When rendered in-game, it might appear as:

```
Bpm: 200
```

Here, `{CurBpm}` is replaced with the current BPM value of the level.

> [!IMPORTANT]
> Only text within `{}` is treated as a tag. All other text is static.

> [!NOTE]
> If a tag is not recognized, it will simply be displayed as literal text. For example, `{NotExist}` appears exactly as `{NotExist}`.

## Tag Arguments

Many tags support **optional arguments** to control how the value is displayed. Arguments are specified using either the colon (`:`) or parentheses (`()`) syntax:

```
{Tag:Argument}
{Tag(Arg1, Arg2)}
```

Arguments are interpreted depending on the tag. For numeric tags, they typically control **decimal precision**, but some tags may have unique argument rules.

Example using colon:

```
{CurBpm:2}
```

This displays the BPM value with up to 2 decimal places.

Example using parentheses with two arguments:

```
{Tag(10, "-")}
```

This allows passing multiple parameters at once, e.g., limiting string length and specifying a trim suffix.

> [!TIP]
> Using `{Tag:0}` is a common way to force an integer display without decimals.

### Frequently Used Tag Parameters

Many tags support the following optional parameters.

When a tag shows parameters like:

```
(int, string)
```

they correspond to the parameters listed below.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `maxLength` | int | `-1` | Maximum length of the returned string. If the value is negative, no trimming is applied. |
| `afterTrimStr` | string | `"..($LeftCount)"` | String appended to the result if it is trimmed. |

These parameters are applied using:

```
string.Trim(maxLength, afterTrimStr)
```

Behavior:

- If the returned string length is **greater than `maxLength`**, it will be trimmed.
- The value of `afterTrimStr` will then be **appended to the trimmed result**.
- If `maxLength` is **negative**, the string is returned **without modification**.

> [!TIP]
> `$LeftCount` inside `afterTrimStr` will be replaced with the **number of characters that were removed** during trimming.

Example:

```
{TagName:2,...}
```

Example result:

```
Original value: "Perfect"
Result: "Pe..."
```

## Summary

Tags in Overlayer are placeholders written as {Tag}. Some tags support optional arguments to control how their value is displayed. This page explains **how the system works**; individual tag references are listed on their dedicated pages.
