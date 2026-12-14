🌐 [Español](Scripts-Lua) | **English**

# Lua Scripting Guide

**Vision Goggles** embeds a sandboxed **LuaJ 3.0.1** runtime (`LuaScriptEngine`) that lets players, modpack authors, and addon developers write custom HUD overlays, AR target trackers, shader uniform controllers, and thermal color palettes in `.lua` files—without compiling Java.

### Quick Navigation
1. [Creating, Installing & Reloading Scripts](#1-creating-installing--reloading-scripts) (includes **`/vg upload` Multiplayer Flow**)
2. [Module Structure & Lifecycle Callbacks](#2-module-structure--metadata)
3. [Sandbox & Quota Limits](#3-sandbox--quota-limits)
4. [Complete Lua API Reference](#4-complete-lua-api-reference) (`hud`, `world`, `player`, `sound`, `goggles`, `uniforms`)
5. [Copy-Paste Examples](#5-copy-paste-examples) (Minimal HUD, `worldToScreen` AR Markers, Thermal Mode Filter, Java Bridge)

---

## 1. Creating, Installing & Reloading Scripts

### Script Directory
Place your `.lua` files in:
```text
<minecraft-instance>/config/vision_goggles/modules/
```
On first launch, Vision Goggles automatically extracts a step-by-step guide (`00_GUIA_PASO_A_PASO.txt`) and 6 bundled example scripts (`01_radar_tactico_360.lua` through `06_suite_termica_flir.lua`).

> **Tip:** If you edit one of the bundled example scripts, add `-- [CUSTOM]` (or `-- [USER-CUSTOM]`) anywhere in the file so `LuaModuleManager` will not overwrite your changes on future mod updates.

### In-Game Commands
| Command | Permission | Description |
| :--- | :--- | :--- |
| `/vg reload` | OP (Level 2) | Reloads all `.lua` files from `config/vision_goggles/modules/` live and broadcasts them to all connected players. |
| `/vg upload <file.lua>` | OP (Level 2, Client) | Uploads a local `.lua` script (with tab-completion, max 64 KB) to the server, validates it in the sandbox, saves, reloads, and syncs to all players. |
| `/vg list` | Any | Lists all loaded Lua modules, their types, and resource IDs. |
| `/vg folder` | Client only | Opens `config/vision_goggles/modules/` in your OS file explorer. |
| `/vg` or `/vg gui` | Any | Opens the in-game Lua Script Viewer GUI. |

### Authoritative Multiplayer Synchronization
In multiplayer, **the server is authoritative** over active Lua scripts:
- On player join (and after `/vg reload` or `/vg upload`), the server sends its scripts GZIP-compressed (`SyncLuaScriptsPacket`, bounded to 2 MB uncompressed total and 64 KB per script to prevent zip-bombs).
- Clients replace active modules **in memory only** without overwriting their local folder; local `.lua` scripts added by non-admin players **will not run** on the server. On disconnect, the client automatically restores its local scripts for singleplayer.
- **Client Consent (`acceptServerLuaScripts`):** The client config option `acceptServerLuaScripts` (in `config/vision_goggles_client.json`, default `true`) allows players to opt out of executing Lua scripts synced from remote servers by setting it to `false`.
- Admins (OP level 2+) can push scripts from their client using `/vg upload <file.lua>`. The server enforces OP 2+ permissions, strict filename sanitization (`^[a-zA-Z0-9][a-zA-Z0-9._-]{0,60}\.lua$`, anti path-traversal), a 64 KB size cap, and sandboxed Lua syntax validation before saving and broadcasting to all connected players.

### Step-by-Step: Uploading & Syncing a Script on a Multiplayer Server (`/vg upload`)
1. Run `/vg folder` in-game to open your local `config/vision_goggles/modules/` folder.
2. Create a new file (e.g. `my_tactical_hud.lua`, <= 64 KB, filename matching `^[a-zA-Z0-9][a-zA-Z0-9._-]{0,60}\.lua$`) and include `-- [CUSTOM]` at the top.
3. As an admin (**OP Level 2+**), run:
   ```text
   /vg upload my_tactical_hud.lua
   ```
   The server validates permissions, filename, size, and Lua sandbox syntax, saves it into its `config/vision_goggles/modules/` directory, reloads, and broadcasts the GZIP-compressed bundle (`SyncLuaScriptsPacket`) to every connected player.
4. Verify with `/vg list` that your module ID appears on the server.
5. Flash an **Installation Script** with that module ID onto a **Programmable Module** in the **Modification Station** and install it into Modular / Pro Modular Goggles.

### Installing a Script on Goggles
A Lua module only executes when:
1. The player is wearing **Modular Vision Goggles** (or **Pro Modular Goggles**) and the visor is **active** (turned on with battery > 0).
2. The module's **Programmable Chip** (matching `id`) is physically installed in the goggles via the **Modification Station**.
3. If `required_module` is set to a hardware vision mode (e.g. `"nvg"`, `"thermal"`, `"bio"`, `"hydro"`), that hardware module must also be installed **and** currently selected as the active vision mode.

---

## 2. Module Structure & Metadata

Every `.lua` file must define a global table named `module`:

```lua
module = {
    id = "vision_goggles:my_hud",       -- ResourceLocation (default: "vision_goggles:custom_<filename>")
    name = "My Tactical HUD",           -- Display name (default: filename)
    type = "HUD",                       -- "HUD", "UTILITY", or "VISION_MODE" (default: "UTILITY")
    shader = nil,                       -- Optional PostChain shader: "nvg", "shaders/post/nvg.json", or "modid:name"
    battery_drain = 0.0,                -- Optional extra battery drain (float, default: 0.0)
    required_module = nil,              -- Optional required hardware module (e.g. "nvg", "thermal", "bio", "hydro")

    -- Optional global slot overrides (applied on load)
    -- modular_slots = 2,
    -- pro_slots = 4,

    onEnable = function(player) end,
    onDisable = function(player) end,
    onTick = function(player, batteryPct) end,
    onRenderHud = function(hud) end,
    onUpdateUniforms = function(player, uniforms) end,
    onThermalColor = function(entityType, isHostile) return nil end,
}
```

### Lifecycle Callbacks
| Callback | Signature | When It Runs |
| :--- | :--- | :--- |
| `onEnable` | `function(player)` | Once when the visor turns on or the module transitions from inactive to active. |
| `onDisable` | `function(player)` | Once when the visor turns off, goggles are removed, or modules are reloaded. |
| `onTick` | `function(player, batteryPct)` | Every client tick (20 Hz) while active. `batteryPct` is a float in `[0.0, 1.0]`. |
| `onRenderHud` | `function(hud)` | Every rendered frame while active. Use `hud.*` functions here to queue draw commands. |
| `onUpdateUniforms` | `function(player, uniforms)` | Every frame when a `VISION_MODE` shader is active, to drive GLSL shader uniforms. |
| `onThermalColor` | `function(entityType, isHostile)` | During thermal entity rendering. Return a hex string (`"#RRGGBB"` / `"#AARRGGBB"`), an integer ARGB color, or `nil` to keep the default palette. |

---

## 3. Sandbox & Quota Limits

To keep Minecraft safe and responsive, `LuaScriptEngine` enforces strict sandbox boundaries:

- **Instruction Quota:** Every script load and every callback invocation is capped at **`100,000` Lua VM instructions** (`SandboxedDebugLib.MAX_INSTRUCTIONS`). Exceeding this throws `ScriptQuotaExceededError` to prevent infinite loops or client freezes.
- **HUD Draw Command Cap:** Up to **`1,000` draw commands per frame** (`LuaHudCanvas.MAX_FRAME_COMMANDS`) across all active scripts.
- **Disabled Globals & Functions:** `luajava`, `package`, `require`, `io`, `loadfile`, `dofile`, `load`, `loadstring`, `debug`, `coroutine`, `collectgarbage`, and `string.dump` are set to `nil`.
- **Safe `os` Table:** Only `os.clock`, `os.time`, `os.difftime`, and `os.date` are exposed.
- **Pattern & String Limits (anti-ReDoS / anti-OOM):**
  - `string.find` / `match` / `gmatch` / `gsub`: subject length capped at **`128` chars** (`MAX_PATTERN_SUBJECT = 128`), pattern length capped at **`32` chars** (`MAX_PATTERN_LENGTH = 32`), and at most **`2` quantifiers** per pattern (`MAX_PATTERN_QUANTIFIERS = 2` — e.g. multi-quantifier patterns like `(%d+)-(%d+)` are rejected).
  - `string.rep`: output capped at **`64 KB`**.
- **Patched & Bounded `string.format`:** LuaJ 3.0.1's default `string.format` ignores floating-point precision (e.g. `%.0f`). Vision Goggles patches `string.format` with a `Locale.ROOT` formatter so `%.0f`, `%.1f`, `%02d`, etc. work accurately, with width and precision capped at **`<= 99`**.
- **Multiplayer Opt-In (`acceptServerLuaScripts`):** Clients can disable execution of server-synced Lua scripts by setting `acceptServerLuaScripts = false` in their client config.
- **Error Throttling:** Runtime errors inside callbacks are logged to `latest.log` at most once every 5 seconds per module.

---

## 4. Complete Lua API Reference

### Global Functions
| Function | Returns | Description |
| :--- | :--- | :--- |
| `getTime()` | `number` | Current client world time in **seconds** (`(gameTime + partialTick) / 20.0`), or epoch seconds on server. |
| `printLog(msg)` | `nil` | Prints `[Vision Goggles Lua] <msg>` to the Minecraft log. |

---

### `hud` — HUD Drawing Canvas
All colors accept `#RRGGBB` (opaque) or `#AARRGGBB` (with alpha) hex strings.

| Function | Parameters | Description |
| :--- | :--- | :--- |
| `hud.getWidth()` | — | Current GUI-scaled screen width in pixels. |
| `hud.getHeight()` | — | Current GUI-scaled screen height in pixels. |
| `hud.getTextWidth(text [, scale])` | `string, number` | Pixel width of `text` at optional `scale` (default `1.0`). |
| `hud.drawText(x, y, text [, color, scale])` | `int, int, string, string, number` | Draws text without shadow. Defaults: `color="#00FF00"`, `scale=1.0`. |
| `hud.drawRect(x, y, w, h [, color])` | `int, int, int, int, string` | Draws a filled rectangle. Default: `color="#FFFFFF"`. |
| `hud.drawProgressBar(x, y, w, h, progress [, color])` | `int, int, int, int, number, string` | Draws a bar with a dark translucent background and fill (`progress` clamped to `0.0..1.0`). Default: `color="#00FF88"`. |
| `hud.drawLine(x1, y1, x2, y2 [, color])` | `int, int, int, int, string` | Draws a 1px anti-aliased quad line between two screen coordinates. Default: `color="#FFFFFF"`. |
| `hud.drawCircle(cx, cy, radius [, color])` | `int, int, int, string` | Draws a 32-segment circle outline (`radius` clamped to `1..512`). Default: `color="#FFFFFF"`. |
| `hud.drawDisc(cx, cy, radius [, color])` | `int, int, int, string` | Draws a filled 32-segment disc (`radius` clamped to `1..512`). Default: `color="#FFFFFF"`. |
| `hud.showAlert(text [, color, durationSec])` | `string, string, number` | Displays a blinking tactical alert banner near the top-center of the screen. Defaults: `color="#FF3333"`, `durationSec=2.5`. |

---

### `world` — World & Entity Scanner
| Function | Returns | Description |
| :--- | :--- | :--- |
| `world.getTargetEntity([range, throughWalls])` | `table \| nil` | Raycasts for a `LivingEntity` under the crosshair. `range` clamped `1..64` (default `30`), `throughWalls` default `false`. |
| `world.getEntitiesInRadius([radius])` | `table[]` | Returns a 1-indexed array of all `LivingEntity` instances within `radius` blocks (clamped `1..64`, default `16`), excluding the local player. |
| `world.worldToScreen(x, y, z)` | `table \| nil` | Projects 3D world coordinates to 2D GUI-scaled screen coordinates. Returns `{ x, y, visible, behind, distance }`. |
| `world.raycastBlock([range])` | `table \| nil` | Raycasts for a block (clamped `1..64`, default `10`). Returns `{ id, name, x, y, z, light_level, can_see_sky, distance }`. |
| `world.getBlock(x, y, z)` | `string` | Returns the block registry ID (e.g. `"minecraft:stone"`) at `(x, y, z)`, or `"minecraft:air"` if unloaded. |
| `world.getLightAt(x, y, z)` | `int` | Returns raw brightness (`0..15`) at `(x, y, z)`. |
| `world.getLightAtPlayer()` | `int` | Returns raw brightness (`0..15`) at the player's feet. |
| `world.scanBlocks(radius, blockIds [, maxResults])` | `table[]` | Scans a sphere of `radius` (`1..16`, default `12`) for matching block IDs (`{"minecraft:diamond_ore", ...}` or `{["minecraft:diamond_ore"]=true}`), returning up to `maxResults` (`1..32`, default `12`) closest matches sorted by distance: `{ id, x, y, z, distance }`. |
| `world.getProjectilesInRadius([radius])` | `table[]` | Scans airborne non-owned projectiles within `radius` (`1..48`, default `24`). Returns `{ type, x, y, z, vx, vy, vz, distance, approaching }`. |
| `world.isRaining()` | `boolean` | `true` if it is currently raining. |
| `world.isThundering()` | `boolean` | `true` if a thunderstorm is active. |
| `world.getTimeOfDay()` | `number` | Current day time in ticks (`0..23999`). |

#### Entity Table Fields (`getTargetEntity` / `getEntitiesInRadius`)
| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | `string` | Localized display name of the entity. |
| `type` | `string` | Registry ID (e.g. `"minecraft:zombie"`). |
| `health`, `max_health` | `number` | Current and maximum health (rounded to 0.1). |
| `armor` | `int` | Entity armor value. |
| `x`, `y`, `z` | `number` | Frame-interpolated world position (feet). |
| `eye_y`, `height` | `number` | Interpolated eye Y coordinate and bounding-box height. |
| `pitch`, `yaw` | `number` | Entity rotation angles. |
| `distance` | `number` | Distance to the player in blocks (rounded to 0.1). |
| `is_hostile` | `boolean` | `true` for monsters / `Enemy` mobs. |
| `is_player` | `boolean` | `true` if the entity is a player. |
| `is_undead` | `boolean` | `true` if `MobType.UNDEAD`. |
| `emits_heat` | `boolean` | `true` if the entity produces a thermal signature (excludes cold/invisible entities). |
| `thermal_visible` | `boolean` | `true` if `emits_heat` is true **and** the entity has unobstructed thermal line-of-sight from the camera (`heat > 0.11`). |

---

### `player` — Local Player & Goggles State
| Category | Functions |
| :--- | :--- |
| **Position & Motion** | `getX()`, `getY()`, `getZ()`, `getYaw()`, `getPitch()`, `getSpeed()` (blocks/sec horizontal), `onGround()`, `isSprinting()`, `isCrouching()`, `isFlying()`, `isInWater()` |
| **Vitals & Effects** | `getHealth()`, `getMaxHealth()`, `getAbsorption()`, `getArmor()`, `getArmorDurabilityPct()` (`0.0..1.0` or `-1` if none), `getFoodLevel()`, `getSaturation()`, `getOxygen()` (`0..100`), `getEffects()` (array of `{ id, name, amplifier, duration, is_beneficial }`) |
| **Environment** | `getBiome()` (registry ID), `getDimension()` (`"overworld"`, `"the_nether"`, `"the_end"`), `getLightLevel()`, `isDay()` |
| **Goggles Hardware** | `hasGoggles()`, `isGogglesActive()`, `getBattery()` (`0.0..1.0`), `getGogglesType()`, `isProGoggles()`, `getMaxModules()`, `hasModule(id)`, `getInstalledModules()` (string array), `getSonarMode()` (`int`) |

---

### `sound`, `goggles` & `uniforms`
- **`sound.play(soundId [, pitch, volume])`** — Plays any registered `SoundEvent` (e.g. `"minecraft:block.note_block.hat"`).
- **`sound.playBeep([pitch])`** — Plays the Vision Goggles tactical blip sound.
- **`sound.playAlert()`** — Plays a high-pitched alert chime.
- **`sound.playClick()`** — Plays a UI click sound.
- **`goggles.getMaxModules(type)` / `goggles.setMaxModules(type, count)`** — Reads or updates max module slots (`type` = `"modular"` or `"pro"`). `setMaxModules` applies **in-memory only** outside authoritative mode (never calls `ModConfig.save()`).
- **`uniforms` (in `onUpdateUniforms(player, uniforms)`)**:
  - `uniforms.setFloat(name, val)`
  - `uniforms.setVec2(name, x, y)`
  - `uniforms.setVec3(name, r, g, b)`
  - `uniforms.setVec4(name, r, g, b, a)`

---

## 5. Copy-Paste Examples

### Example 1: Minimal Tactical HUD (Compass, Battery Bar & Low-Power Alert)
```lua
-- [CUSTOM]
local warnedLowBat = false

module = {
    id = "vision_goggles:compass_battery_hud",
    name = "Compass & Battery HUD",
    type = "HUD",

    onTick = function(player, batteryPct)
        if batteryPct < 0.15 and not warnedLowBat then
            warnedLowBat = true
            sound.playAlert()
            hud.showAlert("LOW BATTERY (< 15%)", "#FF3333", 2.5)
        elseif batteryPct >= 0.20 then
            warnedLowBat = false
        end
    end,

    onRenderHud = function(hud)
        local w = hud.getWidth()
        local yaw = (player.getYaw() % 360 + 360) % 360
        local dirs = { "S", "SW", "W", "NW", "N", "NE", "E", "SE" }
        local idx = math.floor(((yaw + 22.5) % 360) / 45) + 1
        local heading = string.format("%s %03.0f°", dirs[idx], yaw)

        local tw = hud.getTextWidth(heading, 1.0)
        hud.drawRect((w - tw) / 2 - 6, 8, tw + 12, 14, "#88000000")
        hud.drawText((w - tw) / 2, 11, heading, "#00FF88", 1.0)

        -- Battery bar in top-right
        local bat = player.getBattery()
        local barColor = bat > 0.25 and "#00FF88" or "#FF3333"
        local bx = w - 90
        hud.drawText(bx, 8, string.format("BAT %.0f%%", bat * 100), barColor, 0.85)
        hud.drawProgressBar(bx, 18, 80, 5, bat, barColor)
    end
}
```

### Example 2: AR Entity Marker with `worldToScreen`
```lua
-- [CUSTOM]
module = {
    id = "vision_goggles:ar_entity_markers",
    name = "AR Entity Markers",
    type = "HUD",

    onRenderHud = function(hud)
        local entities = world.getEntitiesInRadius(32)
        if not entities then return end

        for i = 1, #entities do
            local e = entities[i]
            local pos = world.worldToScreen(e.x, e.eye_y + 0.35, e.z)
            if pos and pos.visible and not pos.behind then
                local color = e.is_hostile and "#FF4444" or "#44CCFF"
                local label = string.format("%s [%.0fm]", e.name, e.distance)
                local tw = hud.getTextWidth(label, 0.75)

                hud.drawCircle(pos.x, pos.y + 8, 5, color)
                hud.drawText(pos.x - tw / 2, pos.y - 6, label, color, 0.75)
            end
        end
    end
}
```

### Example 3: Custom Thermal Palette & Line-of-Sight Tags (`emits_heat` / `thermal_visible`)
```lua
-- [CUSTOM]
module = {
    id = "vision_goggles:custom_flir_hud",
    name = "Custom FLIR Thermal Suite",
    type = "HUD",
    required_module = "thermal", -- Runs only when Thermal hardware is installed & active

    -- Override thermal entity heat colors (avoid #1144FF which maps to cold/black)
    onThermalColor = function(entityType, isHostile)
        if isHostile then
            return "#FF8800" -- Bright orange for hostiles
        end
        return "#00FFFF"     -- Warm cyan for neutral/passive mobs
    end,

    onRenderHud = function(hud)
        local entities = world.getEntitiesInRadius(40)
        if not entities then return end

        for i = 1, #entities do
            local e = entities[i]
            if e.emits_heat and e.thermal_visible then
                local pos = world.worldToScreen(e.x, e.eye_y + 0.4, e.z)
                if pos and pos.visible and not pos.behind then
                    local tag = e.is_hostile and "[HOT]" or "[BIO]"
                    local col = e.is_hostile and "#FFAA00" or "#00FFFF"
                    hud.drawText(pos.x - 14, pos.y - 8, tag .. string.format(" %.0fm", e.distance), col, 0.75)
                end
            end
        end
    end
}
```

### Example 4: Consuming Addon Java Tables (`VisionGogglesAPI.registerLuaGlobalTable`)
Satellite Java mods can expose custom data to Lua without depending on shaded `org.luaj.vm2.*` classes:

**Java (Addon Mod Initialization):**
```java
Map<String, Object> ballistics = new HashMap<>();
ballistics.put("getWindSpeed", (Supplier<Double>) () -> 4.2);
ballistics.put("computeDrop", (Function<Object, Object>) dist -> {
    double d = dist instanceof Number n ? n.doubleValue() : 0.0;
    return 0.0045 * d * d;
});
VisionGogglesAPI.registerLuaGlobalTable("ballistics", ballistics);
```

**Lua (`config/vision_goggles/modules/ballistics_hud.lua`):**
```lua
-- [CUSTOM]
module = {
    id = "vision_goggles:ballistics_hud",
    name = "Ballistics Computer HUD",
    type = "HUD",

    onRenderHud = function(hud)
        if not ballistics then return end -- Safe guard if addon is not installed

        local wind = ballistics.getWindSpeed()
        local target = world.getTargetEntity(64, false)
        hud.drawText(10, 10, string.format("WIND: %.1f m/s", wind), "#00FFAA", 0.9)

        if target then
            local drop = ballistics.computeDrop(target.distance)
            hud.drawText(10, 22, string.format("RNG: %.1fm | DROP: %.2fm", target.distance, drop), "#FFDD44", 0.9)
        end
    end
}
```
