🌐 [Español](Diferencias-v1-vs-v2) | **English**

# Vision Goggles — v1.0 vs v2.0 Comparison & Migration

**Vision Goggles v2.0.0** is a ground-up architectural evolution of `1.0.0` for Minecraft `1.20.1` (`Forge` & `Fabric`), expanding from a simple post-processing shader mod into a full tactical optics, dynamic lighting, 3D assembly, and Lua scripting platform.

---

## 1. At-a-Glance Comparison Table

| Feature / Subsystem | Vision Goggles `v1.0.0` | Vision Goggles `v2.0.0` |
|---|---|---|
| **Compiled Classes / JAR Size** | `52` classes (`236` JAR entries) | `580` classes (`800` JAR entries) |
| **Dynamic Lighting Engine** | Basic single-beam / legacy uniform arrays | **`GL_RGBA32F` light-data texture (`GL_TEXTURE14`)** supporting **64+ simultaneous spotlights** (`6×N` texels, 24 floats/light) |
| **Flashlight Optics & Volumetrics** | Flat cone falloff | **Optical Cookie texture (`GL_TEXTURE12`)** + **3D Volumetric Beams** (`VolumetricBeamRenderer`) + `10 Hz` Strobe |
| **Real-Time Shadows** | None | **`2×2` Shadow Map Atlas (`1024×1024`, 4× `512×512` tiles)** with **10-tick temporal tile caching** & entity AABB silhouettes |
| **Sodium / Embeddium / Xenon** | Limited / Vanilla-oriented | **Universal Sodium `0.5`/`0.6`, Embeddium, Xenon & Rubidium** shader patcher + `ReflectiveSodiumShadowBackend` |
| **Thermal Vision (`FLIR`)** | Screen-space color-keying (leaks/X-ray issues) | **Isolated `ThermalMask` FBO** with depth-blit occlusion, 1P weapon occlusion, Fresnel 3D gradients, Ironbow palette & Vanilla armor thermal insulation |
| **Night Vision (`NVG`)** | Server `MobEffects.NIGHT_VISION` potion | **100% client-side phosphor shader** (no potion icons/particles), P43 persistence, solar/muzzle-flash glare & water short-circuit |
| **3D Models & Animations** | 1 legacy `128×128` model, bow equip anim | **6 Tri-Lens `64×64` GeckoLib 4 models** with dynamic NBT module bones + 1P/3P equip & visor flip animations |
| **Crafting & Workbench** | `17` vanilla crafting table recipes | **Interactive 3D Modification Station** (`7` blueprints + addon pagination, 2 tabs, JEI integration, 0-XP repair) + 6 TEMS components |
| **Scripting Engine** | None | **Relocated Sandboxed LuaJ 3.0.1** (`shadow.org.luaj`) with CPU quota watchdog, AR `worldToScreen` & 6 bundled scripts |
| **Public Addon API** | None | **`VisionGogglesAPI` & `VisionGogglesClientAPI`** powering addons like **IR & Ballistics** and **EagleEye** |
| **Localization** | `12` languages (`64` keys) | **`16` languages (`254` keys)** — added `ja_jp`, `ko_kr`, `zh_cn`, `zh_tw` |
| **In-Game Guide & Controls** | Basic key toggle (`switch` key) | **Tactical Field Manual** (`tactical_manual`) + **Octagonal Radial Wheel (`Hold N`)** + `L`/`K`/`G`/`V`+Scroll |

---

## 2. Detailed Technical Breakdown

### Dynamic Lighting Engine (`GL_RGBA32F` — 64+ Spotlights)
- **v1.0:** Limited per-light uniform slots that did not scale to multiplayer squads or addon emitters.
- **v2.0:** `FlashlightUniforms` packs up to **64+ simultaneous dynamic spotlights** (auto-growing capacity starting at 16) into a `6 × N` **`GL_RGBA32F` data texture** bound to `GL_TEXTURE14` (24 floats per light: position, direction, right/up basis, inner/outer cones, color/intensity, shadow tile index, underwater flag, and local/wall/IR flags). Also uploads `IViewRotMat` so entities and armor are lit accurately instead of rendering black.

### Optical Cookie & 3D Volumetric Beams
- **v2.0** introduces a physical **optical cookie texture** (`flashlight_cookie.png` on `GL_TEXTURE12`) for realistic lens hotspots and outer rings, paired with **`VolumetricBeamRenderer`** for atmospheric 3D light cones and `BeamSway` / `RemoteBeamSmoother` for fluid 1P and multiplayer movement.

### Real-Time `2×2` Shadow Map Atlas with Temporal Caching
- `VisionShadowMapRenderer` renders real-time depth shadows for the **4 closest active flashlights** into a `1024×1024` **`2×2` shadow atlas** (`512×512` per tile on `GL_TEXTURE13`).
- **Temporal Tile Caching (`TILE_CACHE_REFRESH_TICKS = 10`):** Stationary lights reuse their cached depth tile until they move, rotate, or the 10-tick refresh interval expires, dramatically cutting GPU overhead.

### Universal Sodium `0.5` / `0.6`, Embeddium, Xenon & Rubidium Support
- `SodiumShaderPatcher`, `SodiumFlashlightUniforms`, and `ReflectiveSodiumShadowBackend` dynamically patch chunk shaders and render terrain shadows across **Sodium 0.5, Sodium 0.6, Embeddium, Xenon, and Rubidium**, with automatic fallback to `VanillaTerrainShadowBackend`.
- `IrisCompat` detects active **Iris / Oculus** shaderpacks to prevent `ExtendedShader` crashes and applies `3×3` anti-TAA smoothing in Thermal mode.

### Isolated `ThermalMask` FBO (FLIR Overhaul)
- **v1.0** relied on screen-space color-keying, which caused sky/water/glass artifacts and wall X-Ray leaks.
- **v2.0** renders living entities into a dedicated offscreen **`ThermalMask` FBO** (`ThermalEntityPainter`) with hardware depth-buffer blitting (`GL_DEPTH_BUFFER_BIT`), first-person weapon/hand occlusion (`occludeFirstPersonHand`), world-up 3D height + Fresnel shading, tiered Vanilla armor insulation tags (`thermal_insulation_{low,medium,high,full}`), and progressive gun barrel heat (`GunHeatTracker`).

### Sandboxed LuaJ 3.0.1 Scripting Engine
- Relocated under `dev.itsrealperson.vision_goggles.shadow.org.luaj` to prevent modpack split-package conflicts (e.g., Figura, Superb Warfare).
- Protected by `SandboxedDebugLib` (`ScriptQuotaExceededError` CPU watchdog), patched `string.format` precision, `LuaWorldScanner` (`world.worldToScreen` AR projection, `e.thermal_visible`), `LuaHudCanvas`, and **6 bundled tactical scripts** (`01_radar_tactico_360.lua` – `06_suite_termica_flir.lua`).

### Public Java Addon API
- **`VisionGogglesAPI`** (common/server-safe) & **`VisionGogglesClientAPI`** (client-only) allow external mods such as **Vision Tactical: IR & Ballistics** and **EagleEye** to:
  - Query equipped goggles, active modes, battery levels, and installed modules.
  - Register custom Modification Station blueprints (`registerStationBlueprint`) and addon modules (`registerAddonModule`).
  - Emit custom IR/visible spotlights (`emitInfraredSpot`), trigger NVG glare (`triggerOpticalGlare`), override thermal entity colors (`registerThermalEntityColorOverride`), render custom HUD layers (`registerHudOverlayLayer`), and expose Java-native Lua global tables (`registerLuaGlobalTable`) without LuaJ relocation issues.

### Performance & Localization Improvements
- **Zero-Allocation Hot Loops:** Eliminated per-frame object allocations in `VisionHUDOverlay` and `LuaWorldScanner` (reusable `float[]` buffers, `StringBuilder`, pre-interned `LuaString` keys, `MutableBlockPos`, squared-distance pre-checks).
- **Resident Shader Cache:** `PostChain` instances are prewarmed and cached (`SHADER_CACHE`) instead of closed/reloaded on toggle, preventing `ZipException` and eliminating toggle hitching.
- **16 Languages:** Expanded from 12 languages (`64` keys) to **16 languages (`254` keys, 100% parity)** including Japanese, Korean, Simplified Chinese, and Traditional Chinese.

---

## 3. Migrating from v1.0 to v2.0

- **Existing Worlds:** Safe to upgrade in-place. Retired `vital_info_module` and `environment_module` entries in legacy goggle NBT are silently ignored (`ModularGogglesItem.isRetiredModuleId`) without crashing or corrupting items.
- **Crafting Changes:** Goggles and the Tactical Flashlight are now assembled in the **Modification Station** rather than a vanilla crafting table. Craft a **Tactical Field Manual** or check **JEI** for updated TEMS component recipes.
- **Keybinds:** `key.vision_goggles.switch` has been replaced by the **Tactical Radial Wheel** (`Hold N`). New keys `L` (Flashlight), `K` (Beam Mode), and `G` (Biometric Mark Target) are available in Controls.
- **Config:** Client visual settings and server balance settings are now split; review `config/` if you customized `1.0.0` balance values.
