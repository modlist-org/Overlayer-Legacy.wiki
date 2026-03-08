# Overlayer

**Overlayer** is a mod for ***A Dance of Fire and Ice*** that allows players to display in-game information on screen using customizable overlay text. The system is designed to give players full control over how gameplay data is presented while playing.

The core concept of Overlayer is a **tag-based text system**. Overlay text can contain special placeholders written in the `{Tag}` format. When the game is running, these tags are dynamically replaced with real-time game data. Any part of the text that is not a tag is rendered exactly as written.

> [!IMPORTANT]
> Only text inside `{}` is treated as a tag.
> Everything outside of tags is rendered exactly as written.

> [!NOTE]
> If a tag does not exist or is not recognized, it will be displayed as plain text.  
> Example: `{NotExist}` will appear exactly as `{NotExist}`.

For example:

```
Bpm: {CurBpm}
```

When displayed in-game, this may appear as:

```
Bpm: 200
```

In this case, `{CurBpm}` is replaced with the current BPM value of the level. This tag-based system allows players to freely combine normal text and dynamic gameplay values in a single overlay line.

> [!TIP]
> You can freely mix text and tags.
> Example: `Current BPM → {CurBpm}`

## Tag Arguments

Most tags support optional arguments that can be passed using the `:` syntax inside the tag.

```
{Tag:Argument}
```

This allows additional control over how the value is displayed.

> [!CAUTION]
> Arguments are interpreted differently depending on the tag.  
> Using an unsupported argument may result in unexpected output.

For most numeric tags, the argument is used to control **decimal precision** (how many digits appear after the decimal point).

For example:

```
{Bpm:2}
```

This will display the BPM value with up to two decimal places.

If the value contains more decimals than allowed, it will be **rounded accordingly**.

Example internal value:

```
299.99999
```

Using:

```
{Bpm:0}
```

will display:

```
300
```

> [!NOTE]
> Most numeric tags interpret the argument as **decimal precision**.
> However, some special tags may use arguments differently.

> [!TIP]
> `{Tag:0}` is commonly used when you want a **clean integer value**.

---

Overlayer is designed to be flexible and highly customizable. In addition to defining the displayed text, users can configure detailed text properties such as:

* **Font**
* **Color**
* **Size**
* **position**
* **Alignment**
* ...

These settings allow users to style overlays according to their preferences.

# Why We Use Overlayer
### Powerful Customization

Overlayer provides a system that allows users to freely configure the information displayed on screen. Instead of relying on a fixed interface, users can design overlays directly using text, tags, and visual settings. This makes it possible to build a HUD tailored to their own needs.

Creating a custom HUD may take some effort, but it provides significantly more flexibility than a fixed interface.

## [JavaScript Module](https://github.com/modlist-org/Overlayer.Scripting) Support

Overlayer supports **JavaScript-based modules**. This allows functionality to be extended beyond simple text overlays. Through scripting, developers can implement custom logic, dynamic behavior, and advanced overlay features.

With this capability, Overlayer can be used not only for displaying visual information but also for building complex tools, automation systems, and experimental features.

> [!IMPORTANT]
> JavaScript modules enable advanced customization.  
> In some cases, they can interact with or modify internal game code, allowing extensions beyond the basic `{Tag}` system.