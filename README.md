<div align="center">

<img src="assets/desktop-icon.png" alt="Display TUI logo — Hyprland monitor configuration terminal UI" width="120" />

# Display TUI

**A fast, interactive terminal user interface (TUI) for configuring multi-monitor setups in Hyprland.**

Built with Rust, [ratatui](https://ratatui.rs/), and [crossterm](https://github.com/crossterm-rs/crossterm) — arrange displays visually, manage refresh rates, scaling, rotation, workspaces, and switch monitor layout presets from the terminal or via CLI.

[![Latest Release](https://img.shields.io/github/v/release/Henriklmao/display-tui?style=flat-square&color=blue)](https://github.com/Henriklmao/display-tui/releases)
[![AUR Version](https://img.shields.io/aur/version/display-tui?style=flat-square&color=1793d1&logo=archlinux)](https://aur.archlinux.org/packages/display-tui)
[![CI Status](https://img.shields.io/github/actions/workflow/status/Henriklmao/display-tui/rust.yml?branch=master&style=flat-square&label=CI)](https://github.com/Henriklmao/display-tui/actions/workflows/rust.yml)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-green.svg?style=flat-square)](LICENSE)
[![Built with Rust](https://img.shields.io/badge/Built%20with-Rust-orange?style=flat-square&logo=rust)](https://www.rust-lang.org/)

[Features](#features) • [Screenshots](#screenshots) • [Installation](#installation) • [Usage & CLI](#usage--cli) • [Configuration](#configuration--integration) • [Contributing](#contributions)

</div>

---

![Display TUI main dashboard showing the Hyprland multi-monitor layout map, display table, and interactive action bar](assets/preview.png)

> [!NOTE]
> **Full Hyprland Config Compatibility:** Supports both modern **Hyprland `0.55+` Lua (`hyprland.lua`)** and classic **Hyprlang (`.conf`)** configurations out of the box.

## Why Display TUI?

Managing multiple monitors in **Hyprland** (Wayland) often means manually calculating `(x, y)` coordinates, refresh rates, fractional scaling, and transforms in text files. **Display TUI** gives you a lightweight, keyboard- and mouse-driven terminal workspace with a live spatial monitor map, smart edge snapping, layout validation with one-key auto-fix, and named presets for instant profile switching.

*(Originally started as a fork of [otto-bus-dev/display-tui](https://github.com/otto-bus-dev/display-tui) — huge thanks for laying the foundation of the project.)*

---

## Features

### Visual Multi-Monitor Arrangement
- **Interactive Monitor Map:** Real-time spatial overview of all connected and disabled displays, including rotated portrait monitors.
- **Drag & Snap Positioning:** Drag monitors with your mouse or nudge with `h`/`j`/`k`/`l` and arrow keys (`↑`/`↓`/`←`/`→`) with automatic edge/center snapping and alignment guides.
- **Pending Move Confirmation:** Preview unconfirmed position changes with an on-monitor **Apply** button, right-click confirmation, or **Cancel all** (`Esc`/`q`) to revert.

### Complete Display Controls
- **Resolution & Refresh Rate Picker:** Browse supported modes with clear indicators for current and preferred display settings (`Enter` or double-click to apply).
- **Display Scaling & Rotation:** Adjust fractional/integer scaling (`50%`–`200%`) and cycle screen rotation (`normal`, `90°`, `180°`, `270°`).
- **Workspace Assignment & Power Toggle:** Assign default workspaces (`1`–`9`, `0` to clear) via keyboard or clickable popover picker, and enable/disable monitors (`e`/`d` or checkbox click).

### Layout Validation & Auto-Fix
- **Automatic Sanity Checks:** Detects overlapping monitors, detached/non-contiguous displays, duplicate workspace assignments, and missing `(0,0)` origin coordinates.
- **Visual Error Diagnostics:** Offending monitor edges blink red with a connector bridge pointing to the nearest anchor edge.
- **One-Key Auto-Fix & Override:** Press `Space` (or click **auto fix**) to automatically snap a disconnected monitor or normalize the origin, or press `f` to force save.

### Presets & Headless CLI
- **Preset Manager (`p`):** Save, apply, override, rename, and delete named monitor layouts with live background map preview and hardware-mismatch detection.
- **Scripting & Keybind CLI:** Apply presets headlessly (`display-tui -p <name>`), list saved presets (`-pl`), or launch directly into the preset menu (`-pm`).

### Full Mouse & Keyboard Ergonomics
- **Mouse-First & Vim-Friendly:** Clickable footer action buttons, direct cell editing (resolution, scale, rotation, workspace), hover glow, 1-second contextual tooltips, and scroll wheel support.
- **Built-In Keybindings Help (`K`):** Responsive two-column reference modal accessible anytime in View mode.

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Drag &amp; Snap Move Mode</strong><br />
      <sub>Live alignment guides with on-monitor Apply &amp; footer Cancel controls</sub><br /><br />
      <img src="assets/screenshots/move-snap.png" alt="Display TUI Move mode showing snap alignment guides and on-monitor Apply button" />
    </td>
    <td width="50%" align="center">
      <strong>Resolution &amp; Refresh Rate Picker</strong><br />
      <sub>Side-by-side layout map and display mode table</sub><br /><br />
      <img src="assets/screenshots/resolution-mode.png" alt="Display TUI Resolution mode listing resolutions and refresh rates beside the monitor map" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Monitor Layout Presets</strong><br />
      <sub>Manage profiles with live map preview &amp; hardware mismatch warnings</sub><br /><br />
      <img src="assets/screenshots/presets.png" alt="Display TUI Presets menu with live monitor layout preview and footer action buttons" />
    </td>
    <td width="50%" align="center">
      <strong>Validation &amp; One-Key Auto-Fix</strong><br />
      <sub>Highlights detached monitors and offers instant auto-fix</sub><br /><br />
      <img src="assets/screenshots/validation.png" alt="Display TUI Validation warning highlighting a disconnected monitor with auto-fix button" />
    </td>
  </tr>
</table>

<details>
<summary><strong>Preview: Interactive Keybindings Help Modal (<code>K</code>)</strong></summary>
<br />
<p align="center">
  <img src="assets/screenshots/help-modal.png" alt="Display TUI two-column Keybindings Help modal covering Global, View, Mouse, Move, and Resolution modes" />
</p>
</details>

---

## Requirements

- **Hyprland** (Wayland compositor with `hyprctl`)
- **Nerd Font** (recommended for status icons and UI markers — not installed automatically)
- **Rust & Cargo** *(only required when building from source)*

---

## Installation

### Arch Linux (AUR)

Install `display-tui` with your preferred AUR helper (`yay` or `paru`). AUR packages also install a `.desktop` entry and icon so you can open Display TUI from your application launcher.

| Package | Variant | Command |
| :--- | :--- | :--- |
| `display-tui` | Build stable release from source | `yay -S display-tui` / `paru -S display-tui` |
| `display-tui-bin` | Prebuilt binary (fastest) | `yay -S display-tui-bin` / `paru -S display-tui-bin` |
| `display-tui-git` | Latest `master` commit | `yay -S display-tui-git` / `paru -S display-tui-git` |

### AppImage (Universal Linux)

Download the latest universal `.AppImage` from the [Releases](https://github.com/Henriklmao/display-tui/releases) page:

> [!NOTE]
> Some Linux distributions require `fuse3` (or `fuse2`) to execute AppImages.

```bash
chmod +x display-tui-*.AppImage
./display-tui-*.AppImage

# Optional: move to your PATH for global access
sudo mv display-tui-*.AppImage /usr/local/bin/display-tui
```

### Build from Source

```bash
git clone https://github.com/Henriklmao/display-tui.git
cd display-tui
cargo build --release
sudo cp target/release/display-tui /usr/local/bin/
```

---

## Usage & CLI

Launch the interactive TUI in normal View mode:

```bash
display-tui
```

### Quick Keybindings & Mouse Reference

| Key / Action | Description |
| :--- | :--- |
| `k` / `j` or `↑` / `↓` | Select previous / next display (or click a row / monitor on the map) |
| `m` or **Drag** | Enter Move mode (`Enter`/`Esc`/`q` when done) or drag monitors with snapping (`Enter`/`Space`/right-click to apply pending move) |
| `r` or **Click resolution** | Open Resolution & refresh rate selector |
| `s` or **Click scale** | Open Display scale selector |
| `o` or **Click rotation** | Cycle display rotation (`normal` → `90°` → `180°` → `270°`) |
| `0`–`9` or **Click workspace** | Assign workspace to selected monitor (`0` clears) |
| `e` / `d` or **Click checkbox** | Enable / disable selected display |
| `p` | Open Preset manager (create, apply, override, rename, delete) |
| `w` | Validate and save configuration to Hyprland |
| `K` | Open keybindings & mouse help modal |
| `q` | Quit Display TUI |

> For the complete guide covering mouse interactions, validation rules, and presets, see [docs/usage.md](docs/usage.md).

### CLI Flags & Hotkey Automation

Display TUI includes a CLI for scripts, dock/bar widgets, and Hyprland keybinds:

```bash
display-tui --help        # Show CLI options (-h)
display-tui -pl           # List saved presets and hardware match status (-p -l)
display-tui -p my-setup   # Apply a preset headlessly and exit
display-tui -pm           # Open the TUI directly in the preset menu (-p -m)
```

#### Hyprland Keybind Examples (`hyprland.lua`)

```lua
-- Open the interactive preset switcher in a floating/new terminal
hl.bind("SUPER + CTRL + D", hl.dsp.exec_cmd("kitty display-tui -pm"))

-- Instantly switch to a saved monitor preset
hl.bind("SUPER + CTRL + 1", hl.dsp.exec_cmd("display-tui -p my-setup"))
```

---

## Configuration & Integration

Display TUI automatically detects your Hyprland configuration style and keeps your monitor setup synchronized.

### Hyprland Lua (`0.55+`)

If `~/.config/hypr/hyprland.lua` exists, Display TUI automatically detects your Lua monitor configuration file and updates it in place. If none exists yet, it writes to `~/.config/hypr/lua/monitors.lua` and adds the required `require("...")` statement to `hyprland.lua`.

To specify a custom Lua monitor config path in `~/.config/display-tui/config.json`:

```bash
mkdir -p ~/.config/display-tui
echo '{"lua_monitor_config": "~/.config/hypr/LaptopMonitor.lua"}' > ~/.config/display-tui/config.json
```

### Hyprlang (`.conf`)

For classic Hyprlang setups, Display TUI writes to `~/.config/hypr/monitors.conf` by default. You can override the target file path in `~/.config/display-tui/config.json`:

```bash
mkdir -p ~/.config/display-tui
echo '{"monitors_config_path": "~/.config/hypr/monitors.conf"}' > ~/.config/display-tui/config.json
```

Saved presets and monitor state are stored under `~/.config/display-tui/`.

---

## Contributions

Contributions, bug reports, and feature ideas are always welcome! Feel free to open an [issue](https://github.com/Henriklmao/display-tui/issues) or submit a pull request.

### Contributors

- **[otto-bus-dev](https://github.com/Henriklmao/display-tui/commits/master/?author=otto-bus-dev)** — Original creator of `display-tui`; core concept and initial implementation.
- **[Dan-Kingsley](https://github.com/Henriklmao/display-tui/commits/master/?author=Dan-Kingsley)** — Display rotation, arrow key navigation, snapping, and fine control in Move mode.

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0-or-later)** — see the [LICENSE](LICENSE) file for details.
