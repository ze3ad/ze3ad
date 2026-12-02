<div align="center">

# Ziad

### I build Wayland desktops that feel fast, intentional, and a little dangerous.

`C` · `Wayland` · `wlroots` · `GTK4` · `Lua` · `QML` · `Gentoo`

<br/>

<a href="https://github.com/ze3ad/comitia">Comitia</a> ·
<a href="https://github.com/ze3ad/tapet">Tapet</a> ·
<a href="https://github.com/ze3ad/arcesso">Arcesso</a>

</div>

---

## `whoami`

```bash
ziad@wayland
------------
name:      Ziad
focus:     Linux desktop engineering
stack:     C / Wayland / wlroots / GTK4 / Lua / shell
os:        Gentoo (OpenRC)
mission:   build a desktop where every piece has a purpose
aesthetic: purple, sharp, minimal, animated
```

I'm Ziad - I like building the layers most people take for granted: compositors, launchers, wallpaper daemons, theming pipelines, and the small glue that makes a desktop feel like one system instead of twenty random apps.

---

## What I'm Building

<table>
<tr>
<td width="33%" valign="top">

### [Comitia](https://github.com/ze3ad/comitia)
**The compositor core.**

A fast, configurable Wayland compositor built on wlroots/scenefx.

- tiling + float layouts
- custom zone layouts
- animations/effects
- hot reload config
- IPC via `smsg`

</td>
<td width="33%" valign="top">

### [Tapet](https://github.com/ze3ad/tapet)
**The wallpaper/theme engine.**

Wayland wallpaper daemon + picker that pushes visual changes across the desktop.

- per-monitor layer-shell surfaces
- GStreamer/gdk-pixbuf media
- Quickshell picker
- pywal theming hooks

</td>
<td width="33%" valign="top">

### [Arcesso](https://github.com/ze3ad/arcesso)
**The launcher.**

Lightweight GTK4 layer-shell launcher with Lua config.

- fast app search
- clean no-icon UI
- Lua config
- pywal-wired colors

</td>
</tr>
</table>

---

## The Desktop Loop

```text
 wallpaper / mood
        |
        v
     [ Tapet ] ---- pywal/colors ----> [ Arcesso ]
        |                                 |
        +------------ themes ------------>+
        |
        v
    [ Comitia ] <---- smsg / rules / binds / layouts ---- you
        |
        v
  a desktop that actually feels like yours
```

I care about the whole loop: input -> compositor -> layout -> visuals -> tooling -> vibe.

---

## Toolbox

| Layer | Tools |
|---|---|
| **Languages** | C, Lua, shell, QML |
| **Wayland/Desktop** | wlroots, scenefx, GTK4, gtk4-layer-shell, Quickshell |
| **Workflow** | Meson, Ninja, Git, IPC/scripts, dotfiles |
| **System** | Gentoo Linux, OpenRC, Wayland sessions |
| **Taste** | keyboard-driven UX, low latency, sharp visuals, purple accents |

---

## Principles

- **Fast over flashy.** Animations should explain state, not waste frames.
- **Configurable over rigid.** Good defaults, but your workflow wins.
- **Small tools, strong glue.** Compositor, launcher, wallpaper daemon - each focused, all connected.
- **Hackable by default.** If I can't script it, inspect it, or bend it, it's not done.

---

## Right Now

- pushing **Comitia** further: layouts, UX details, polish, docs
- wiring pywal/theme propagation cleanly across the stack
- refining **Tapet** and **Arcesso** into a tight desktop trio
- building a setup that feels like a custom instrument, not a default install

---

<div align="center">

### Ziad / ze3ad

*Building a Wayland desktop, one sharp edge at a time.*

</div>
