🌐 [Español](Guia-de-Usuario) | **English**

# Vision Goggles — User Guide (v2.0.0)

Welcome to the complete player guide for **Vision Goggles v2.0.0** for Minecraft **1.20.1** (`Forge` & `Fabric`).

> **In-Game Reference:** You can craft the **Tactical Field Manual** (`Book + Glass Pane + Iron Nugget`) at any time to browse all goggles, modules, flashlight modes, and controls directly in-game in 16 languages.

### Quick Navigation
1. [Installation & Requirements](#1-installation--requirements) · 2. [Goggles Family](#2-goggles-family) · 3. [Modules](#3-modules-10-active-hardware--utility-modules) · 4. [Tactical Flashlight](#4-tactical-flashlight--beam-modes) · 5. [Modification Station](#5-modification-station-3d-workbench) · 6. [Batteries](#6-batteries--power-management) · 7. [Controls](#7-controls--keybinds) · 8. [Compatibility](#8-compatibility-sodium-embeddium-xenon-iris--oculus) · 9. [Configuration](#9-configuration) · 10. [In-Game Workflows & `/vglights` Presets](#10-in-game-workflows--vglights-presets)

---

## 1. Installation & Requirements

| Requirement | Forge `1.20.1` | Fabric `1.20.1` |
|---|---|---|
| **Java** | Java 17 | Java 17 |
| **Mod Loader** | Minecraft Forge `1.20.1` | Fabric Loader + Fabric API `1.20.1` |
| **Required Dependencies** | Architectury API, Cloth Config, GeckoLib 4, **Curios API** | Architectury API, Cloth Config, GeckoLib 4, **Accessories** |
| **Optional Integrations** | JEI, Embeddium / Xenon / Rubidium, Oculus | JEI, Sodium, Iris |

1. Install the required dependencies for your loader into your `mods/` folder.
2. Drop **Vision Core `2.0.0`** (on builds from branch `refactor/vision-core-split`) and **Vision Goggles `2.0.0`** for your loader (`forge` or `fabric`) into `mods/`.
3. Launch Minecraft `1.20.1`. See **[Official Addons](Official-Addons)** for **IR & Ballistics** and **EagleEye & Drones**.

---

## 2. Goggles Family

All 6 goggles and the Tactical Flashlight are assembled piece-by-piece in the **Modification Station** (not in a vanilla crafting table). Hold **Right-Click** with goggles in hand to equip them with a 3D animation, or place them directly into your **Helmet** or **Curios/Accessories** head slot.

| Goggles | Default Battery | Role & Highlights |
|---|---|---|
| **Night Vision Goggles (`NVG`)** | `6000` ticks (5 min) | Pure client-side phosphor amplification (no vanilla potion icons/particles), P43 persistence, solar/explosion/muzzle-flash glare, and DSP auto-gating. |
| **Thermal Goggles (`FLIR`)** | `9000` ticks (7.5 min) | Depth-occluded `ThermalMask` FBO with Ironbow heat palette, world-up 3D gradients, combustion/cryogenic block signatures, and tiered Vanilla armor thermal insulation. |
| **Biometric Goggles** | `4500` ticks (3.75 min) | Two-tier Screen-Space AR scanning up to `32m` (`18m–10m` underwater): clean IFF frame + HP on peripheral targets; reinforced Cyan/Gold frame with distance, held-item/armor mini-icons, and Aim/Gaze Vector (`[! AIM !]`) when focused or marked with `G`. |
| **Hydro Goggles** | `6000` ticks (5 min) | Depth-scaled underwater visibility (`140m` near surface `Y>=56` down to `24m` at `Y<=-40`), **2× O2 Tactical Rebreather**, **+20% Hydrodynamic Swim Propulsion**, and **Aqua-Mine** (removes underwater mining penalty; extra water battery drain). |
| **Modular Goggles** | `6000` ticks (5 min) | Customizable chassis with **2 module slots** (configurable). Supports mixing vision modes, utility pods, and programmable Lua chips. |
| **Pro Modular Goggles** | `6000` ticks (5 min) | Stealth obsidian/dark titanium-slate upgraded chassis with **4 module slots** (configurable) and reinforced armor plates. Upgrading `Modular → Pro Modular` preserves all installed NBT modules. |

> **Water Short-Circuit:** Submerging your eyes in water with **Night Vision** or **Thermal** active triggers a `2.0s` (`40` ticks) electronic short-circuit flicker before auto-shutoff. **Hydro Vision** is waterproof and unaffected.

---

## 3. Modules (10 Active Hardware & Utility Modules)

Install or extract modules cleanly in the **Modification Station** (*Modify / Repair* tab). Installed modules dynamically appear as 3D attachments on Modular and Pro Modular goggles.

### Vision Modules
- **NVG Module** (`nvg_module`): Adds Night Vision mode.
- **Thermal Module** (`thermal_module`): Adds FLIR Thermal Vision mode.
- **Hydro Module** (`hydro_module`): Adds Hydro Vision mode + underwater tactical suite.
- **Biometric Module** (`bio_module`): Adds Biometric AR Target Lock-On mode.

### Utility & Tactical Modules
- **Zoom Module** (`zoom_module`): Unlocks continuous optical zoom (`1.0x – 8.0x`) via `V` + Mouse Wheel, plus `2.5x` zoom lock in the Radial Wheel.
- **Solar Module** (`solar_module`): Recharges battery automatically during daytime under open sky (`1.5` battery/sec by default, scaled by goggle durability).
- **Battery Expansion Module** (`battery_expansion_module`): Multiplies maximum battery capacity by `1.5×` (configurable).
- **Sonar Module** (`sonar_module`): Acoustic radar with 3 filters (*All*, *Players*, *Undead*) and 3D echo projection (`[ECHO Xm]`) through walls.
- **Flashlight Module** (`flashlight_module`): Right-rail helmet flashlight pod that operates independently of the goggles' active vision mode.
- **Programmable Module** (`programmable_module`): Left-rail LuaJ 3.0.1 chip flashed using an **Installation Script** (`installation_script`) to run custom HUD/AR/Shader scripts.

---

## 4. Tactical Flashlight & Beam Modes

The **Tactical Flashlight** (`tactical_flashlight`) can be held in your **Main Hand**, **Off-Hand**, or equipped in your **Curios / Accessories `body` (torso) slot** for hands-free illumination. You can also use the **Flashlight Module** mounted on modular goggles.

| Mode | Range | Beam Profile | Special Effect & NVG Glare |
|---|---|---|---|
| **Focused** | `52m` | Narrow long-range spotlight | High NVG glare (`2.0`) — ideal for long-distance spotting. |
| **Wide** | `32m` | Broad flood beam | Medium NVG glare (`1.0`) — balanced area illumination. |
| **Close** | `18m` | Very wide, bright close-range | Low distance glare (`0.6`) — CQB & indoor clearing. |
| **Strobe (`10 Hz`)** | `30m` | Rapid `10 Hz` tactical pulse | Applies **Slowness II** to hostile mobs and suppresses **Creeper detonation** within `24` blocks; delivers disorienting NVG glare pulses. |

> **Thermal Realism:** Visible flashlight beams are automatically suppressed while **Thermal Vision (`FLIR`)** is active and resume cleanly when you switch back.

---

## 5. Modification Station (3D Workbench)

Craft and place the **Modification Station** (`modification_station`) to manufacture and maintain all tactical gear. Its left-docked 2-tab UI keeps the 3D cutting mat visible on screen:

1. **Assemble Tab**:
   - Select any of the 7 core blueprints (plus paginated blueprints from installed addons).
   - **Left-Click** an ingredient card to place 1 part onto the 3D cutting mat; **Right-Click** to remove 1.
   - Click **Assemble** to watch the 3-stage `3.0s` 3D construction animation (neutral chassis → lens snap → 360° finished goggles).
2. **Modify / Repair Tab**:
   - **Install Modules / Flash Lua Scripts**: Insert goggles + module (or Installation Script) to upgrade without losing existing NBT data.
   - **Extract Modules**: Cleanly remove installed modules without destroying the goggles.
   - **Repair Durability (0 XP)**: Repair with **Electrical Parts** (`+35%`) or a **Tactical Frame** (`100%`). Below `30%` durability, goggles show progressive optical lens cracks (`cracked_lens.png`) and reduced solar efficiency.

---

## 6. Batteries & Power Management

- **Warmup Protection:** Flipping the visor down or equipping goggles grants a `16`-tick (`0.8s`) warmup window with zero battery drain until the visor is fully seated.
- **Smart Recharge:** Hold `N` to open the **Tactical Radial Wheel** and trigger **Smart Battery Recharge** to pull power from **NVG Batteries** (`nvg_battery`) or configured extra battery items (by default: Iron Ingot `10%`, Copper Ingot `25%`) anywhere in your inventory.
- **Low Durability:** Incoming damage transfers `25%` (configurable) to equipped goggles.

---

## 7. Controls & Keybinds

All keybinds can be remapped in Minecraft's **Controls → Vision Goggles** menu.

| Key / Input | Action |
|---|---|
| `N` *(Quick Tap)* | Flip goggles visor up/down (toggle active vision) |
| `N` *(Hold)* | Open **Tactical Radial Wheel** (switch vision modes, toggle `2.5x` zoom lock, flashlight, sonar filter, smart battery recharge) |
| `V` + Mouse Wheel | Continuous optical zoom (`1.0x – 8.0x`, requires Zoom Module) |
| `L` | Toggle Tactical Flashlight (hand/torso) or Modular Flashlight Pod |
| `K` | Cycle Flashlight Beam Mode (*Focused / Wide / Close / Strobe*) |
| `G` | Mark / unmark target in **Biometric AR** (`Shift + G` or `G` at empty space clears all marks) |
| `Right-Click` *(Hold)* | Equip goggles from hand with 3D animation |

---

## 8. Compatibility (Sodium, Embeddium, Xenon, Iris & Oculus)

- **Sodium `0.5` / `0.6`, Embeddium, Xenon & Rubidium:** Full native support for dynamic spotlights, cookie optics, volumetric beams, and real-time terrain shadows.
- **JEI (Just Enough Items):** Dedicated *Assemble* and *Modify* recipe categories with live NBT previews.
- **Iris / Oculus Shaderpacks:**
  - Vision modes (`NVG`, `Thermal`, `Biometric`, `Hydro`) automatically detect active shaderpacks (`IrisCompat`) and apply crash-safe bypasses + `3×3` anti-TAA smoothing in Thermal mode.
  - **Limitations:** While an Iris/Oculus shaderpack is active, incompatibilities affect not only the **Dynamic Flashlight / dynamic lighting** (world-space spotlights & shadows), but also **3D volumetric grenade smoke** (`IR & Ballistics` / `vision_core`) and **UAV drone / UGV visor shaders** (`EagleEye & Drones`).

---

## 9. Configuration

Configuration is split into **Client Visuals** (local) and **Server Balance** (synced automatically to clients on join via `ConfigSyncPacket`), accessible through **Cloth Config** (Mod Menu / Forge Mods screen) or JSON files in `config/`:

- **Client Config:** NVG phosphor color theme (*Green*, *White*, *Cyan*), coordinates toggle, saturation, oxygen counter, and low-durability warning.
- **Common / Server Config:** Per-mode battery durations, `batteryDrainMultiplier`, `batteryStandbyDrain`, `batteryExpansionMultiplier`, `solarChargeRate`, `extraBatteryItems`, `gogglesDurability`, `damageTransferRatio`, NVG glare range/intensity, `maxSimultaneousFlashlights`, and `modularMaxModules` (`2`) / `proModularMaxModules` (`4`).

---

## 10. In-Game Workflows & `/vglights` Presets

### Workflow A: First 5 Minutes (Workbench to Pro Modular Loadout)
1. Craft and place the **Modification Station** (`modification_station`).
2. Open the **Assemble** tab, pick **Modular Goggles**, **Left-Click** each ingredient card onto the 3D cutting mat, and click **Assemble** (`3.0s` animation).
3. Switch to the **Modify / Repair** tab and install an **NVG Module** + **Flashlight Module** (or **Zoom Module**).
4. Hold **Right-Click** to equip the goggles, tap **`N`** to flip the visor down, and hold **`N`** to open the **Tactical Radial Wheel** to switch modes or trigger **Smart Battery Recharge**.
5. Later, upgrade **Modular Goggles → Pro Modular Goggles** in the Modification Station to unlock **4 module slots** while keeping all installed NBT modules intact.

### Workflow B: Testing & Benchmarking Dynamic Lights (`/vglights`)
`vision_core` includes the client-side command `/vglights <count> [mode]` (`0` to `128` simultaneous spotlights, up to 24 volumetric cones, 4×4 PCF shadow atlas):

| Command Preset | Visual Pattern | Best For |
| :--- | :--- | :--- |
| `/vglights 16 grid` | Overhead color-coded `4×4` spotlight grid | Checking crisp shadows and color separation |
| `/vglights 12 sweep` | Concentric rotating searchlight towers (`32m` range) | Testing dynamic shadow updates & volumetric cones |
| `/vglights 24 concert` | Ground-level neon beams crossing overhead | Showcasing volumetric lighting at night |
| `/vglights 16 convoy` | Orbiting dual-headlight vehicle convoy (`24m` range) | Testing moving vehicle headlight interpolation |
| `/vglights 12 ring` | Circular perimeter spotlights around the player | Quick 360° lighting check |
| `/vglights 32 random` | Deterministic scattered spotlights (`12–24m` range) | GPU / Embeddium / Sodium stress testing |
| `/vglights 0` | Turns off all test spotlights | Resetting the scene immediately |
