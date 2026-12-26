# modern_hud

Minimalist dark HUD resource for FiveM (`Qbox` / `ox_lib`, with built-in support for `QBCore` and `ESX`).

- Clean status bar aligned above the standard rectangular GTA V minimap (HP, Armor, Hunger, Thirst, Stamina/Oxygen, Voice range)
- Frameless top-right server & player info (logo, server name, server ID, cash, bank)
- Frameless speedometer (KM/H or MPH, gear, flat RPM bar, fuel, seatbelt, lights, engine status)
- Direct database lookup via `oxmysql` + live framework updates
- Cinematic mode & `/hud` settings menu
- Standalone browser preview (`html/demo.html`)

## Requirements

- [ox_lib](https://github.com/overextended/ox_lib)
- [oxmysql](https://github.com/overextended/oxmysql)
- One of: `qbx_core` (default), `qb-core`, or `es_extended`
- Optional: `pma-voice`, `ox_fuel` / `LegacyFuel` / `cdn-fuel`

## Installation

1. Copy the `modern_hud` folder into your server's `resources` directory.
2. Add the resource to your `server.cfg` **after** `ox_lib`, `oxmysql`, and your framework:
   ```cfg
   ensure ox_lib
   ensure oxmysql
   ensure modern_hud
   ```
3. *(Optional)* Place your server logo at `html/logo.png`. If the file is absent, the logo hides automatically.

## Configuration

All settings are located in `config.lua`.

### Change server name (`Your server`)

```lua
Config.ServerName = 'Your server'
Config.LogoPath = 'logo.png'
Config.CurrencySymbol = '$'
```

### Switch framework

```lua
Config.Framework = 'qbox' -- 'qbox' | 'qbcore' | 'esx'
```

### Database connection (`oxmysql`)

The HUD reads player ID, cash, bank, hunger, and thirst from your database via `oxmysql` on load and keeps them synced live through framework events (plus optional periodic verification):

```lua
Config.Database = {
    enabled = true,
    syncInterval = 15000, -- ms; set 0 to disable periodic sync
    qboxTable = 'players',
    qbcoreTable = 'players',
    esxTable = 'users',
}
```

### Minimap alignment

Uses the standard GTA V minimap (no custom map textures required) clipped to a rectangle with a clean frame. If you want to adjust position or size for your resolution:

```lua
Config.CustomMap = {
    enabled = true,
    width = 0.150,
    height = 0.188888,
    offsetX = -0.0045,
    offsetY = 0.002,
    borderRadius = 8,
    showOnlyInVehicle = true,
}
```

After changing map offsets, run `/hud map` in-game to refresh immediately.

### Speedometer & fuel

```lua
Config.SpeedUnit = 'kmh'               -- 'kmh' | 'mph'
Config.CarHudPosition = 'bottom-right' -- 'bottom-right' | 'beside-map'
Config.FuelResource = 'ox_fuel'        -- 'ox_fuel' | 'LegacyFuel' | 'cdn-fuel' | 'native'
Config.EnableBlur = false              -- true enables backdrop-filter: blur(8px)
```

> **Note:** `Config.EnableBlur` defaults to `false` for FiveM CEF transparency safety. Enable it only if your server's CEF build renders `backdrop-filter` cleanly without black compositing boxes.

## Commands

| Command | Description |
| --- | --- |
| `/hud` | Opens the settings menu (`ox_lib` context menu) |
| `/hud toggle` | Toggles HUD visibility |
| `/hud show` / `/hud hide` | Explicitly shows or hides the HUD |
| `/hud cinema` | Toggles cinematic letterbox mode |
| `/hud map` | Re-applies minimap position & frame bounds |
| `/nuifix` | Safety command to clear stuck NUI focus |

## Browser Demo

Open `html/demo.html` directly in any web browser to preview and test all states (health, armor, hunger, thirst, stamina/oxygen, voice mode, vehicle test-drive simulator, car HUD position, cinematic mode, blur toggle).
