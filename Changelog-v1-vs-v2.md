🌐 [Español](Diferencias-v1-vs-v2) | **English**

# Vision Goggles — v1.0 vs v2.0 Comparison & Migration

**Vision Goggles v2.0.0** is a ground-up architectural evolution of `1.0.0` for Minecraft `1.20.1` (`Forge` & `Fabric`), expanding from a simple post-processing shader mod into a full tactical optics, dynamic lighting, 3D assembly, and Lua scripting platform.

> [!IMPORTANT]
> **Modular Architecture (`refactor/vision-core-split`):** On branch `refactor/vision-core-split`, the graphics/lighting engine, 3D volumetric smoke, remote CCTV engine, and LuaJ sandbox are packaged as standalone **`vision_core` `2.0.0`**, while goggles, modules, battery, thermal vision, and HUD live in **`vision_goggles` `2.0.0`**.

---

## 1. At-a-Glance Comparison Table

| Feature / Subsystem | Vision Goggles `v1.0.0` | Vision Goggles `v2.0.0` (`+ vision_core 2.0.0`) |
|---|---|---|
| **Architecture** | Monolithic single mod (`52` classes) | **Modular split (`refactor/vision-core-split`)**: standalone **`vision_core` `2.0.0`** engine + **`vision_goggles` `2.0.0`** |
| **Dynamic Lighting Engine** | Basic single-beam / legacy uniform arrays | **`GL_RGBA32F` light-data texture (`10×N`, `GL_TEXTURE14`)** supporting **128 dynamic lights** & **24 volumetric cones** + `emitVehicleBeam` |
| **Flashlight Optics & Volumetrics** | Flat cone falloff | **Optical Cookie (`GL_TEXTURE12`)** + **3D Volumetric Beams** (IGN jitter, wrap-Lambert N·L diffuse) + `10 Hz` Strobe |
| **Real-Time Shadows** | None | **`4×4` Shadow Map Atlas (16 shadow maps)** with **Hardware PCF (`sampler2DShadow`)**, 8-tap Poisson / 4-tap PCSS blocker search, **sticky tiles**, exact cone AABB culling & FPS-scaled tile budget |
| **Shared Engines (`vision_core`)** | None | **3D Volumetric Smoke (`CoreSmokeSimulator`)** with real lightmap + **Remote CCTV Engine (`CoreFeedManager` / `RemoteSceneRenderer`, up to 16 feeds)** |
| **Sodium / Embeddium / Xenon** | Limited / Vanilla-oriented | **Universal Sodium `0.5`/`0.6`, Embeddium, Xenon & Rubidium** shader patcher + `ReflectiveSodiumShadowBackend` |
| **Thermal Vision (`FLIR`)** | Screen-space color-keying (leaks/X-Ray issues) | **Isolated `ThermalMask` FBO** with depth-blit occlusion, 1P weapon occlusion, Fresnel 3D gradients, Ironbow palette & Vanilla armor thermal insulation |
| **Night Vision (`NVG`)** | Server `MobEffects.NIGHT_VISION` potion | **100% client-side phosphor shader** (no potion icons/particles), P43 persistence, solar/muzzle-flash glare & water short-circuit |
| **3D Models & Animations** | 1 legacy `128×128` model, bow equip anim | **6 Tri-Lens `64×64` GeckoLib 4 models** with dynamic NBT module bones + 1P/3P equip & visor flip animations + 16px Minecrafty Modification Station |
| **Crafting & Workbench** | `17` vanilla crafting table recipes | **Interactive 3D Modification Station** (`7` blueprints + addon pagination, 2 tabs, JEI integration, 0-XP repair) + 6 TEMS components |
| **Scripting Engine** | None | **Relocated Sandboxed LuaJ 3.0.1** (`vision_core.shadow.org.luaj`) with CPU quota watchdog, anti-ReDoS pattern limits, server-authoritative GZIP sync (`/vg upload`, `acceptServerLuaScripts`), AR `worldToScreen` & 6 bundled scripts |
| **Public Addon API & Ecosystem** | None | **`VisionCoreAPI` / `VisionGogglesAPI`** powering **[Official Addons](Official-Addons)**: **IR & Ballistics** and **EagleEye & Drones** |
| **Localization** | `12` languages (`64` keys) | **`16` languages (`254` keys)** — added `ja_jp`, `ko_kr`, `zh_cn`, `zh_tw` |
| **In-Game Guide & Controls** | Basic key toggle (`switch` key) | **Tactical Field Manual** (`tactical_manual`) + **Octagonal Radial Wheel (`Hold N`)** + `L`/`K`/`G`/`V`+Scroll |

---

## 2. Detailed Technical Breakdown

### Modular Split (`vision_core` 2.0.0 — branch `refactor/vision-core-split`)
- Reusable rendering and scripting systems were extracted into standalone **`vision_core`** (with `pack.mcmeta` in `core-forge` to eliminate `ResourcePackInfo` warnings):
  - **Dynamic Lighting & `4×4` Shadow Atlas** (`FlashlightUniforms`, `VisionShadowMapRenderer`, `SodiumShaderPatcher`).
  - **3D Volumetric Smoke Engine** (`CoreSmokeSimulator` — 100%-opaque core, real Minecraft lightmap, thermal/LOS occlusion).
  - **Remote CCTV Engine** (`RemoteSceneCodec`, `RemoteSceneWorld`, `RemoteSceneRenderer`, `CoreFeedManager` — up to 16 feeds, Iris/Oculus routing, native capture safety).
  - **Hardened LuaJ 3.0.1 Sandbox** (`dev.itsrealperson.vision_core.shadow.org.luaj`) + `ClientSuppression`.

### Dynamic Lighting & Real-Time `4×4` Shadow Atlas
- **v1.0:** Limited per-light uniform slots with no shadows.
- **v2.0:** `FlashlightUniforms` packs up to **128 simultaneous dynamic lights** and **24 volumetric cones** into a `10 × N` **`GL_RGBA32F`** data texture (`GL_TEXTURE14`), uploading `IViewRotMat` for accurate entity/armor shading and exposing `emitVehicleBeam` for vehicle headlights.
- **`4×4` Shadow Map Atlas (16 shadow maps on `GL_TEXTURE13`):** Upgraded to **Hardware PCF (`sampler2DShadow`)**, rotated 8-tap Poisson PCF + 4-tap linear PCSS blocker search, clamped RPDB, wrap-Lambert N·L diffuse, **sticky tiles** (flicker-free allocation), **exact cone AABB frustum culling**, and dynamic FPS-scaled dirty tile budgets.

### Optical Cookie & 3D Volumetric Beams
- **v2.0** introduces a physical **optical cookie texture** (`flashlight_cookie.png` on `GL_TEXTURE12`), **`VolumetricBeamRenderer`** with Interleaved Gradient Noise (IGN) jitter, and `BeamSway` / `RemoteBeamSmoother` for fluid 1P and multiplayer movement.

### Universal Sodium `0.5` / `0.6`, Embeddium, Xenon & Rubidium Support
- `SodiumShaderPatcher`, `SodiumFlashlightUniforms`, and `ReflectiveSodiumShadowBackend` dynamically patch chunk shaders and render terrain shadows across **Sodium 0.5, Sodium 0.6, Embeddium, Xenon, and Rubidium**, with automatic fallback to `VanillaTerrainShadowBackend`.
- `IrisCompat` detects active **Iris / Oculus** shaderpacks to prevent `ExtendedShader` crashes and applies `3×3` anti-TAA smoothing in Thermal mode. *(Note: active shaderpacks still break dynamic flashlight/lighting, 3D volumetric grenade smoke in `IR & Ballistics` / `vision_core`, and UAV drone / UGV visor shaders in `EagleEye & Drones`.)*

### Isolated `ThermalMask` FBO (FLIR Overhaul)
- **v1.0** relied on screen-space color-keying, which caused sky/water/glass artifacts and wall X-Ray leaks.
- **v2.0** renders living entities into a dedicated offscreen **`ThermalMask` FBO** (`ThermalEntityPainter`) with hardware depth-buffer blitting (`GL_DEPTH_BUFFER_BIT`), first-person weapon/hand occlusion (`occludeFirstPersonHand`), world-up 3D height + Fresnel shading, tiered Vanilla armor insulation tags (`thermal_insulation_{low,medium,high,full}`), and progressive gun barrel heat (`GunHeatTracker`).

### Sandboxed LuaJ 3.0.1 & Authoritative Multiplayer Sync
- Relocated under `dev.itsrealperson.vision_core.shadow.org.luaj` (on `refactor/vision-core-split`) to prevent modpack split-package conflicts.
- Protected by `SandboxedDebugLib` (`100,000` instruction quota), anti-ReDoS pattern/string limits (`MAX_PATTERN_SUBJECT = 128`, `MAX_PATTERN_LENGTH = 32`, `MAX_PATTERN_QUANTIFIERS = 2`, `string.rep <= 64 KB`), bounded `Locale.ROOT` `string.format`, `LuaWorldScanner` (`world.worldToScreen`, `e.thermal_visible`), `LuaHudCanvas`, and **6 bundled tactical scripts**.
- **Server-Authoritative Sync:** GZIP-compressed `SyncLuaScriptsPacket` (2 MB cap), `/vg upload <file.lua>` (OP 2+, sanitized filenames, 64 KB cap), and client opt-in (`acceptServerLuaScripts`).

### Public Java Addon API & Official Satellites
- **`VisionCoreAPI` / `VisionCoreClientAPI`** + **`VisionGogglesAPI` / `VisionGogglesClientAPI`** power **[Official Addons](Official-Addons)** (**Vision Tactical: IR & Ballistics** and **Vision Tactical: EagleEye & Drones**) with Java-native Lua table registration (`registerLuaGlobalTable`), vehicle/IR lighting, 3D smoke, remote CCTV, thermal exclusions/overrides, and progressive EMP interference.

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
