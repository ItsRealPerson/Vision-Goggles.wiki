[Español](API) | 🌐 **English**

> [!IMPORTANT]
> **Branch `refactor/vision-core-split` (`vision_core` 2.0.0 + `vision_goggles` 2.0.0)**
> This documentation reflects the modular architecture on branch **`refactor/vision-core-split`**, where the graphics engine, dynamic lighting, 3D volumetric smoke, remote CCTV, and LuaJ sandbox live in standalone **`vision_core`**, while goggles, modules, battery, thermal vision, and HUD remain in **`vision_goggles`**.

# Vision Core & Vision Goggles — API Documentation (v2.0.0)

Technical reference for addon and satellite mod authors on **Minecraft 1.20.1** (Architectury Forge & Fabric, Java 17).

---

## Table of Contents

1. [Gradle Setup & Mod Descriptors (`mods.toml` / `fabric.mod.json`)](#1-gradle-setup--mod-descriptors)
2. [Modular Architecture & Client / Server Separation](#2-modular-architecture--client--server-separation)
3. [Module 1 — `VisionCoreAPI` & `VisionCoreClientAPI` (`vision_core`)](#3-module-1--visioncoreapi--visioncoreclientapi)
   - [3.1. `GL_RGBA32F` Dynamic Lighting (128 lights, 24 volumetrics, 4×4 PCF Atlas)](#31-gl_rgba32f-dynamic-lighting)
   - [3.2. 3D Volumetric Smoke Engine](#32-3d-volumetric-smoke-engine)
   - [3.3. Remote CCTV Engine (`RemoteSceneCodec`, `RemoteSceneWorld`, `RemoteSceneRenderer`, `CoreFeedManager`)](#33-remote-cctv-engine)
   - [3.4. LuaJ Sandbox & `ClientSuppression`](#34-luaj-sandbox--clientsuppression)
4. [Module 2 — `VisionGogglesAPI` & `VisionGogglesClientAPI` (`vision_goggles`)](#4-module-2--visiongogglesapi--visiongogglesclientapi)
5. [Concise Java Code Examples](#5-concise-java-code-examples)

---

## 1. Gradle Setup & Mod Descriptors

Publish both artifacts to `mavenLocal()` by running `./gradlew build publishToMavenLocal` on branch `refactor/vision-core-split`.

- **Requirements:** Minecraft `1.20.1`, Java `17`, Forge `47.4.16+` / Fabric Loader `0.18.4+` (Architectury `9.2.14`).
- **Maven Coordinates (`dev.itsrealperson`, version `2.0.0`):**
  - Engine only (lighting, 3D smoke, CCTV, Lua): `vision-core-common:2.0.0` (does **not** require `vision_goggles`).
  - Engine + Goggles/Thermal/EMP/HUD: `vision-core-common:2.0.0` + `vision-goggles-common:2.0.0`.

### `common/build.gradle`

```groovy
repositories { mavenLocal() }

dependencies {
    // Option A: Vision Core engine only (vehicles, 3D smoke, CCTV, dynamic lights, Lua)
    modCompileOnly "dev.itsrealperson:vision-core-common:2.0.0"

    // Option B: Also depend on Vision Goggles (goggles, modules, battery, thermal, EMP, HUD)
    modCompileOnly "dev.itsrealperson:vision-goggles-common:2.0.0"
}
```

### `mods.toml` (Forge) & `fabric.mod.json` (Fabric)

```toml
# META-INF/mods.toml (vision_core only; add a second block with modId="vision_goggles" if using Module 2)
[[dependencies.my_addon]]
    modId = "vision_core"
    mandatory = true
    versionRange = "[2.0.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

```json
// fabric.mod.json (add "vision_goggles": ">=2.0.0" only if using Module 2)
"depends": {
  "vision_core": ">=2.0.0"
}
```

---

## 2. Modular Architecture & Client / Server Separation

| Class | Package | Side | Responsibility |
| :--- | :--- | :--- | :--- |
| `VisionCoreAPI` | `dev.itsrealperson.vision_core.api` | **Common** | `MOD_ID = "vision_core"`, `API_VERSION = "2.0.0"`, Lua global table registration. |
| `VisionCoreClientAPI` | `dev.itsrealperson.vision_core.api` | **Client-only** | Dynamic lights (`emitCustomSpot`, `emitInfraredSpot`, `emitVehicleBeam`), 3D smoke, NVG providers, offscreen flashlight suppression. |
| `ClientSuppression` | `dev.itsrealperson.vision_core.api` | **Client-only** | Reference-counted suppression per layer (`HUD`, `SHADER`, `VISION_RENDER`, `KEYBINDS`). |
| `RemoteSceneCodec` | `dev.itsrealperson.vision_core.cctv` | **Common** | Compressed binary codec (`Deflater.BEST_SPEED`) for 3D block scenes and remote entity snapshots. |
| `RemoteSceneWorld`, `RemoteSceneRenderer`, `CoreFeedManager` | `dev.itsrealperson.vision_core.client.cctv` | **Client-only** | Virtual `BlockAndTintGetter`, offscreen VBO renderer (Embeddium/Iris safe), and `nanoTime` round-robin scheduler. |
| `VisionGogglesAPI` | `dev.itsrealperson.vision_goggles.api` | **Common** | Equipped goggles, modules, battery, Modification Station blueprints, and external Lua scripts. |
| `VisionGogglesClientAPI` | `dev.itsrealperson.vision_goggles.api` | **Client-only** | Local optical state, external scope overrides, NVG glare, EMP, thermal exclusions/colors/modifiers, HUD, and delegation to `VisionCoreClientAPI`. |

> **Dedicated server rule:** Never import `@Environment(EnvType.CLIENT)` classes from common or server code. Isolate client calls via `EnvExecutor.runInEnv(Env.CLIENT, () -> ...)`.

---

## 3. Module 1 — `VisionCoreAPI` & `VisionCoreClientAPI`

### 3.1. `GL_RGBA32F` Dynamic Lighting

`vision_core`'s lighting engine packs light data into a **`10×N` `GL_RGBA32F` texture** supporting:
- Up to **128 dynamic lights** and **24 volumetric cones**.
- **4×4 shadow atlas (16 shadow maps)** with **Hardware PCF (`sampler2DShadow`)**, *sticky tiles* (flicker-free persistent allocation), and **exact cone AABB** culling.

| Method (`VisionCoreClientAPI`) | Description |
| :--- | :--- |
| `registerFrameLightEmitter(Consumer<Float> emitter)` | Registers a per-frame callback (`partialTick`) invoked at the start of `LevelRenderer.renderLevel` right after `FlashlightUniforms.beginUpdate`. |
| `emitCustomSpot(Vector3f relPos, Vector3f dir, Vector3f color, float coneInner, float coneOuter, float range, float intensity)` | Emits a custom spotlight in camera-relative coordinates (`coneInner` = outer edge cos, `coneOuter` = inner core cos). |
| `emitInfraredSpot(Vector3f worldPos, Vector3f direction, Vector3f rgbColor, float beamAngleRad, float range, float intensity)` | Emits a world-space IR beam with automatic block raycast; only rendered when `isNightVisionActive()` is `true`. |
| `emitVehicleBeam(Vec3 pos, Vec3 dir, float range, float outerDegrees, float r, float g, float b, float intensity)` | One-line world-space helper for vehicle headlights. Clamped to `MAX_VEHICLE_BEAM_RANGE` (`64.0f`) and `outerDegrees` in `[5.0f, 65.0f]`. |
| `registerNightVisionProvider(BooleanSupplier provider)` / `isNightVisionActive()` | Decouples Night Vision detection (used to gate `emitInfraredSpot`) without requiring `vision_goggles`. |
| `pushFlashlightSuppression()` / `popFlashlightSuppression()` / `isFlashlightRenderingSuppressed()` | Temporarily forces `u_VGLightCount = 0` for isolated offscreen passes (e.g. CCTV). Always pair in `try / finally`. |

**Recommended `emitVehicleBeam` presets:**

| Preset | `range` | `outerDegrees` | Color `(r, g, b)` | `intensity` | Use case |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1 wide/long beam** | `56.0f` | `52.0f` | `(1.0f, 0.96f, 0.88f)` | `1.35f` | Light vehicle / saves 1 light slot |
| **2 headlights (LED)** | `44.0f` | `38.0f` | `(0.92f, 0.97f, 1.0f)` | `1.10f` | Separate left + right headlight pair |
| **Searchlight / Long-range** | `64.0f` | `20.0f` | `(1.0f, 0.98f, 0.92f)` | `1.55f` | Turrets, helicopters, boats |

### 3.2. 3D Volumetric Smoke Engine

Rendered with a procedural 100%-opaque-core radial texture, anti-warping view-space billboards, and **real Minecraft Lightmap** (fully compatible with *True Darkness*, dynamic flashlights, and thermal occlusion).

| Method (`VisionCoreClientAPI`) | Description |
| :--- | :--- |
| `emitSmokePuffs(int sourceId, double x, double y, double z, boolean restingOnGround, float cloudScale)` | Emits world-anchored 3D smoke puffs with default neutral tactical tint (`CoreSmokeSimulator`). |
| `emitSmokePuffs(int sourceId, double x, double y, double z, boolean restingOnGround, float cloudScale, float r, float g, float b)` | Same as above with custom RGB tint in `[0..1]`. |
| `emitSmokePuffs(int sourceId, double x, double y, double z, boolean restingOnGround, int smokeAge, int maxSmokeTicks, float cloudScale, float r, float g, float b)` | Timed emitter variant (e.g. smoke grenades) with `smokeAge / maxSmokeTicks` tapering. |
| `isOccludedBySmoke(Vec3 from, Vec3 to)` | Returns `true` if the line of sight between `from` and `to` is occluded by active 3D smoke clouds. |
| `getSmokeImmersionAlpha(Vec3 eyePos)` | Returns a smooth `[0..1]` immersion alpha based on how deeply `eyePos` is enveloped in smoke. |

### 3.3. Remote CCTV Engine

Generic engine decoupled from specific blocks or networking, keyed by `long feedKey` or `ResourceLocation`:

- **`RemoteSceneCodec` (Common):** `encodeScene(Scene)` / `decodeScene(byte[])` (default `39×21×39` volume, `Block.getId(state)` palette, `(sky << 4) | block` light, biome tints, camera pose) and `encodeEntities(EntityFrame)` / `decodeEntities(byte[])` (up to `48` entities with pose, equipment, and animations). Helpers: `daylight(long dayTime)`, `skyColor(long dayTime)`.
- **`RemoteSceneWorld` (Client):** Lightweight `BlockAndTintGetter` backed by `RemoteSceneCodec.Scene` to bake block/fluid meshes without touching `ClientLevel` or `ClientChunkCache`.
- **`RemoteSceneRenderer` (Client):** Bakes VBOs (`solidVbo` / `translucentVbo`) and renders scenes + interpolated entities at ~20 FPS into an offscreen `TextureTarget` (Embeddium/Sodium & Oculus/Iris compatible).
  - `onSceneReceived(long|Object key, byte[] compressedBytes)`
  - `onEntitiesReceived(long|Object key, byte[] rawBytes)`
  - `getTextureId(long|Object key [, int w, int h])` / `getTextureAspect(long|Object key)`
  - `renderPending(Minecraft mc)` / `hasPendingWork()` / `pruneStale()` / `clear()`
- **`CoreFeedManager` (Client):** FBO lifecycle manager (`MAX_FEEDS = 16`, `WIDTH = 256`, `HEIGHT = 144`, `FEED_FOV_DEG = 70.0`) and `System.nanoTime()` round-robin scheduler with automatic low-FPS throttling (< 30 FPS), automatic Iris/Oculus routing to `RemoteSceneRenderer`, skipping of non-native feeds in the native capture scheduler, and post-allocation `GL_READ_FRAMEBUFFER` binding with error logging.
  - `setNativeCaptureHandler(NativeCaptureHandler)`
  - `touch(long|Object displayKey, long|Object sourceKey, Vec3 displayWorldPos, ...)` / `release(long|Object displayKey)`
  - `clientTick(Minecraft)` / `renderPendingCapture(Minecraft)` / `blitMainTargetToFeeds(Minecraft, List<FeedTarget>, long)` / `clear()`

> **Packaging note:** `core-forge` ships a valid `pack.mcmeta` (`pack_format = 15`) so Forge loads `vision_core` without `ResourcePackInfo` warnings.

### 3.4. LuaJ Sandbox & `ClientSuppression`

- **`VisionCoreAPI.registerLuaGlobalTable(String tableName, Map<String, Object> members)`**: Exposes a global Lua table using only standard Java types (`Map`, `Supplier`, `Function`, `BiFunction`, primitives, `String`).
  > **`shadowJar` relocation:** `vision_core` relocates `org.luaj` to **`dev.itsrealperson.vision_core.shadow.org.luaj`**. Always use `registerLuaGlobalTable` to avoid cross-mod `NoSuchMethodError`.
- **`ClientSuppression` (`HUD`, `SHADER`, `VISION_RENDER`, `KEYBINDS`):**
  - `push(Layer, String source)` / `pop(Layer, String source)` / `isActive(Layer)` / `clearSource(String source)` / `clearAll()`.

---

## 4. Module 2 — `VisionGogglesAPI` & `VisionGogglesClientAPI`

### `VisionGogglesAPI` (Common / Server — `MOD_ID = "vision_goggles"`)

- **Goggles & Vision:** `hasEquippedGoggles(Player)`, `getEquippedGoggles(Player)`, `isGogglesActive(ItemStack)`, `isVisionActive(Player)`, `getActiveVisionMode(Player)`.
- **Modules:** `hasModuleInstalled(ItemStack, String)`, `hasModule(Player, String)`, `hasModule(ItemStack, ModuleType)`, `installModule(ItemStack, String)`, `registerAddonModule(Item, String)`, `getRegisteredAddonModuleId(Item)`, `getRegisteredAddonModuleItem(String)`, `isRegisteredAddonModule(String)`.
- **Flashlight & Battery:** `isFlashlightActive(Player)`, `getActiveFlashlightMode(Player)`, `getBattery(ItemStack)`, `getMaxBattery(ItemStack)`, `getBatteryRatio(ItemStack)`, `drainBattery(ItemStack, int)`.
- **Station & Lua:** `registerStationBlueprint(StationBlueprints.Blueprint)`, `registerExternalLuaScript(String fileName, String luaSource)`, `getRegisteredExternalLuaScripts()`, `registerLuaGlobalTable(String, Map<String, Object>)` *(delegates to `VisionCoreAPI`)*.

### `VisionGogglesClientAPI` (Client-only)

- **Optical State & External Scopes:** `setExternalVisionOverride(VisionMode [, float scopeRadius])`, `setExternalVisionScopeBounds(centerU, centerV, radiusU, radiusV)`, `clearExternalVisionScopeBounds()`, `isVisionActive()`, `isNightVisionActive()`, `isThermalActive()`, `isThermalShaderActive()`, `isBiometricActive()`, `isHydroActive()`, `getActiveVisionMode()`, `getBatteryPercent()`, `isZoomActive()`, `getZoomFactor()`.
- **Glare & EMP:** `triggerOpticalGlare(float intensity)`, `triggerNvgGlare(float intensity)`, `setExternalShortCircuitIntensity(float intensity)` (`[0.0f, 1.0f]`, short-circuit interference without turning off goggles), `getExternalShortCircuitIntensity()`.
- **Thermal Vision:**
  - `registerThermalExcludedEntity(Predicate<LivingEntity>)` — excludes cold entities (drones, turrets, robots) from `ThermalMask` and `emits_heat`.
  - `registerThermalEntityModifier(BiFunction<LivingEntity, Float, Float>)` — modifies heat signature in `[0..1]`.
  - `registerThermalEntityColorOverride(Predicate<LivingEntity>, ToIntFunction<LivingEntity>)` and `registerThermalEntityColorOverride(Function<LivingEntity, Integer>)` — overrides thermal RGB color `0xRRGGBB`.
- **HUD & Suppression:** `registerHudOverlayLayer(BiConsumer<GuiGraphics, Float> | IHudModule | HudOverlayLayer)`, `pushSuppression` / `popSuppression` / `isSuppressed` / `clearSuppressionSource` *(delegate to `ClientSuppression`)*.
- **Compatibility delegation to `vision_core`:** `registerFrameLightEmitter`, `emitCustomSpot`, `emitInfraredSpot`, `emitVehicleBeam`, `pushFlashlightSuppression`, `popFlashlightSuppression`, `isFlashlightRenderingSuppressed` delegate directly to `VisionCoreClientAPI`.

---

## 5. Concise Java Code Examples

### 5.1. Vehicle Headlights (1 wide/long beam & 2 headlights) — `vision_core` only

```java
VisionCoreClientAPI.registerFrameLightEmitter(partialTick -> {
    for (MyVehicle v : activeVehicles()) {
        Vec3 fwd = v.getForwardVector(partialTick);

        // Option A: 1 wide, long-range center beam (saves 1 light slot)
        Vec3 nose = v.getPosition(partialTick).add(0, 1.1, 0).add(fwd.scale(1.8));
        VisionCoreClientAPI.emitVehicleBeam(nose, fwd, 56.0f, 52.0f, 1.0f, 0.96f, 0.88f, 1.35f);

        // Option B: 2 independent headlights (left + right)
        // Vec3 right = fwd.cross(new Vec3(0, 1, 0)).normalize();
        // VisionCoreClientAPI.emitVehicleBeam(nose.add(right.scale(-0.75)), fwd, 44.0f, 38.0f, 0.92f, 0.97f, 1.0f, 1.10f);
        // VisionCoreClientAPI.emitVehicleBeam(nose.add(right.scale( 0.75)), fwd, 44.0f, 38.0f, 0.92f, 0.97f, 1.0f, 1.10f);
    }
});
```

### 5.2. 3D Volumetric Smoke — `vision_core` only

```java
// Inside your entity/grenade clientTick:
VisionCoreClientAPI.emitSmokePuffs(
    grenade.getId(), grenade.getX(), grenade.getY(), grenade.getZ(),
    grenade.onGround(), grenade.getSmokeAge(), 320, 1.0f,
    0.92f, 0.96f, 1.0f // RGB in [0..1]
);

// Query optical occlusion or camera immersion:
boolean blocked = VisionCoreClientAPI.isOccludedBySmoke(eyePos, targetPos);
float fogAlpha  = VisionCoreClientAPI.getSmokeImmersionAlpha(eyePos);
```

### 5.3. Remote CCTV Feed — `vision_core` only

```java
// When receiving compressed bytes from server (encoded via RemoteSceneCodec.encodeScene/encodeEntities):
RemoteSceneRenderer.onSceneReceived(cameraPos.asLong(), sceneBytes);
RemoteSceneRenderer.onEntitiesReceived(cameraPos.asLong(), entityBytes);

// When rendering your client monitor/screen:
int glTexId = RemoteSceneRenderer.getTextureId(cameraPos.asLong(), 384, 216);
if (glTexId > 0) {
    RenderSystem.setShaderTexture(0, glTexId);
    // draw monitor quad
}
```

### 5.4. Thermal & EMP — `vision_goggles`

```java
// Exclude mechanical drones from thermal heat and tint special entities:
VisionGogglesClientAPI.registerThermalExcludedEntity(e -> e instanceof MyDroneEntity);
VisionGogglesClientAPI.registerThermalEntityColorOverride(
    e -> e instanceof MyReactorMob,
    e -> 0x00FFFF // bright cyan
);

// Progressive EMP interference without turning off goggles:
VisionGogglesClientAPI.setExternalShortCircuitIntensity(empStrength01);
```

### 5.5. Lua Global Table (No `org.luaj` dependency) — `vision_core` only

```java
VisionCoreAPI.registerLuaGlobalTable("my_addon", Map.of(
    "version", "1.0.0",
    "getThreatLevel", (Supplier<Double>) () -> currentThreatLevel(),
    "ping", (Function<String, Boolean>) target -> sendPing(target)
));
```
