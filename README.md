# RecoilMe

A universal recoil control macro for mouse input. Configure per-weapon recoil compensation with an intuitive dark-themed GUI.

## Getting Started

1. Run `RecoilMe.exe`
2. Accept the Terms of Service on first launch
3. Configure your weapon recoil values
4. Press **F1** or click **ACTIVATE** to enable

## Tabs

### PRIMARY
Configure recoil for your primary weapon. Supports two weapon slots (Primary 1 & Primary 2) with independent settings.

### SECONDARY
Configure recoil for your secondary weapon. Also supports two slots (Secondary 1 & Secondary 2) with their own settings.

### CREDITS
Info about the developer and Discord invite link.

## Recoil Sliders

Each weapon slot has four sliders:

| Slider | Range | Description |
|--------|-------|-------------|
| **Right** | 0 to 99.99 | Horizontal compensation to the right |
| **Left** | -99.99 to 0 | Horizontal compensation to the left |
| **Down** | 0 to 99.99 | Vertical compensation downward |
| **Up** | -99.99 to 0 | Vertical compensation upward |

You can drag the sliders or type values directly into the number fields.

## Settings (Per Slot)

Each weapon slot has its own independent settings:

- **Aim Key** — Which mouse button(s) must be held for recoil to activate:
  - Primary slots: `None`, `Left + Right Mouse`, `Left Mouse`
  - Secondary slots: `None`, `Left + Right Mouse`, `Right Mouse`, `Left Mouse`
- **Switch Key** — How to switch between primary/secondary weapons:
  - `1 / 2 Keys` — Press 1 for primary, 2 for secondary
  - `3 / 4 Keys` — Press 3 for primary, 4 for secondary
  - `Q (Toggle)` — Press Q to toggle between them
- **Delay** — Time in milliseconds between each recoil tick (0 = fastest)
- **Rename** — Click the rename button to give custom names to your weapon slots

## Hotkeys

| Key | Action |
|-----|--------|
| **F1** | Toggle recoil ON/OFF |
| **F2** | Reset all values to zero |
| **1/2** (or configured switch key) | Switch active weapon |

## Visualizer

The target display on the right shows a live preview of your recoil offset. Dots move based on your slider values so you can see the direction and magnitude of compensation.

## Configs

- **Save Config** — Save all weapon values and settings to an `.ini` file
- **Load Config** — Load a previously saved config
- **Reset All** — Zero out everything and deactivate

The currently loaded config name is displayed below the buttons. Your settings are also auto-saved on exit and restored on next launch.

## Discord

Join the Discord for support, configs, and updates: [discord.gg/ZCb4A7yYzA](https://discord.gg/ZCb4A7yYzA)

## Terms of Service

By using this application you agree to the TOS presented on first launch. Use at your own risk. See the CREDITS tab or the Discord for full terms.