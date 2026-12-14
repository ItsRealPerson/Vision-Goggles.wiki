[Español](API) | 🌐 **English**

> [!IMPORTANT]
> **Branch `refactor/vision-core-split` (`vision_core` 2.0.0 + `vision_goggles` 2.0.0)**
> This documentation reflects the modular architecture on branch **`refactor/vision-core-split`**, where the graphics engine, dynamic lighting, 3D volumetric smoke, remote CCTV, and LuaJ sandbox live in standalone **`vision_core`**, while goggles, modules, battery, thermal vision, and HUD remain in **`vision_goggles`**.

# Vision Core & Vision Goggles — API Documentation (v2.0.0)

Technical reference for addon and satellite mod authors on **Minecraft 1.20.1** (Architectury Forge & Fabric, Java 17). All signatures below are verified directly against the v2.0.0 source code.

---

## Quick Navigation

1. [Gradle Setup (`common` + `forge` + `fabric`) & Mod Descriptors](#1-gradle-setup--mod-descriptors)
2. [Modular Architecture & Client / Server Separation](#2-modular-architecture--client--server-separation)
3. [Module 1 — `VisionCoreAPI` & `VisionCoreClientAPI` (`vision_core`)](#3-module-1--visioncoreapi--visioncoreclientapi)
   - [3.1. `GL_RGBA32F` Dynamic Lighting (128 lights, 24 volumetrics, 4×4 PCF Atlas)](#31-gl_rgba32f-dynamic-lighting)
   - [3.2. 3D Volumetric Smoke Engine](#32-3d-volumetric-smoke-engine)
   - [3.3. Remote CCTV Engine (`RemoteSceneCodec`, `RemoteSceneWorld`, `RemoteSceneRenderer`, `CoreFeedManager`)](#33-remote-cctv-engine)
   - [3.4. LuaJ Sandbox & `ClientSuppression`](#34-luaj-sandbox--clientsuppression)
4. [Module 2 — `VisionGogglesAPI` & `VisionGogglesClientAPI` (`vision_goggles`)](#4-module-2--visiongogglesapi--visiongogglesclientapi)
5. [Copy-Paste Java Examples](#5-copy-paste-java-examples)
   - [5.1. Dynamic Lights, Vehicle Headlights & IR Beams](#51-dynamic-lights-vehicle-headlights--ir-beams)
   - [5.2. Thermal Overrides, Exclusions, Heat Modifiers & EMP](#52-thermal-overrides-exclusions-heat-modifiers--emp)
   - [5.3. Exposing Java Functions to Lua (Zero `org.luaj` Conflict)](#53-exposing-java-functions-to-lua-zero-orgluaj-conflict)
   - [5.4. Direct `vision_core`: 3D Volumetric Smoke](#54-direct-vision_core-3d-volumetric-smoke)
   - [5.5. Direct `vision_core`: Remote CCTV (`RemoteSceneCodec`, `RemoteSceneRenderer`, `CoreFeedManager`)](#55-direct-vision_core-remote-cctv)
6. [Common Pitfalls & How to Avoid Them](#6-common-pitfalls--how-to-avoid-them)

---

## 1. Gradle Setup & Mod Descriptors

Publish both artifacts to `mavenLocal()` by running `./gradlew build publishToMavenLocal` in the `Vision Goggles` repository on branch `refactor/vision-core-split`.

- **Requirements:** Minecraft `1.20.1`, Java `17`, Forge `47.4.16+` / Fabric Loader `0.18.4+` (Architectury `9.2.14`).
- **Choose your dependency scope:**
  - **Engine only** *(lighting, 3D smoke, CCTV, Lua)*: depend only on `vision-core-*` (`vision_goggles` is **not** required).
  - **Engine + Goggles** *(thermal, EMP, HUD, modules, battery)*: depend on both `vision-core-*` and `vision-goggles-*`.

### `gradle.properties`

```properties
vision_core_version=2.0.0
vision_goggles_version=2.0.0
```

### Root `build.gradle` (inside `subprojects` / `allprojects`)

```groovy
repositories {
    mavenLocal()
}
```

### `common/build.gradle`

```groovy
dependencies {
    // Required: Vision Core common API (lights, 3D smoke, CCTV, Lua global tables)
    modCompileOnly "dev.itsrealperson:vision-core-common:${rootProject.vision_core_version}"

    // Optional: Vision Goggles common API (goggles, modules, thermal, EMP, HUD)
    modCompileOnly "dev.itsrealperson:vision-goggles-common:${rootProject.vision_goggles_version}"
}
```

### `forge/build.gradle`

```groovy
dependencies {
    // Use modImplementation so runClient/runServer loads them in dev
    modImplementation "dev.itsrealperson:vision-core-forge:${rootProject.vision_core_version}"
    modImplementation "dev.itsrealperson:vision-goggles-forge:${rootProject.vision_goggles_version}"
}
```

### `fabric/build.gradle`

```groovy
dependencies {
    modImplementation "dev.itsrealperson:vision-core-fabric:${rootProject.vision_core_version}"
    modImplementation "dev.itsrealperson:vision-goggles-fabric:${rootProject.vision_goggles_version}"
}
```

### `META-INF/mods.toml` (Forge) & `fabric.mod.json` (Fabric)

```toml
# META-INF/mods.toml (omit the vision_goggles block if your mod only uses vision_core)
[[dependencies.my_addon]]
    modId = "vision_core"
    mandatory = true
    versionRange = "[2.0.0,)"
    ordering = "AFTER"
    side = "BOTH"

[[dependencies.my_addon]]
    modId = "vision_goggles"
    mandatory = true
    versionRange = "[2.0.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

```json
// fabric.mod.json (omit "vision_goggles" if your mod only uses vision_core)
"depends": {
  "vision_core": ">=2.0.0",
  "vision_goggles": ">=2.0.0"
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

> **Dedicated server rule:** Never import `@Environment(EnvType.CLIENT)` classes from common or server code. Isolate client registration behind `EnvExecutor.runInEnv(Env.CLIENT, () -> MyAddonClient::init)`.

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
| `emitInfraredSpot(Vector3f worldPos, Vector3f direction, Vector3f rgbColor, float beamAngleRad, float range, float intensity)` | Emits a world-space IR beam with automatic block raycast; only rendered when `isNightVisionActive()` is `true`. Safe to call inside a frame emitter or client tick. |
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

Rendered with a procedural 100%-opaque-core radial texture, anti-warping view-space billboards, and **real Minecraft Lightmap** (compatible with *True Darkness*, dynamic flashlights, and thermal occlusion). Backed by `CoreSmokeSimulator` (`MAX_TOTAL_PUFFS = 1280`, `CLOUD_RADIUS = 6.4f`, `CLOUD_HEIGHT = 3.05f`).

| Method (`VisionCoreClientAPI`) | Description |
| :--- | :--- |
| `emitSmokePuffs(int sourceId, double x, double y, double z, boolean restingOnGround, float cloudScale)` | Emits world-anchored 3D smoke puffs with default neutral tactical tint (`0.96, 0.98, 1.00`). |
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
- **`CoreFeedManager` (Client):** FBO lifecycle manager (`MAX_FEEDS = 16`, `WIDTH = 256`, `HEIGHT = 144`, `FEED_FOV_DEG = 70.0`) and `System.nanoTime()` round-robin scheduler with automatic low-FPS throttling (< 30 FPS), automatic Iris/Oculus routing to `RemoteSceneRenderer`, and FPV return grace period (`notifyFpvReturnGracePeriod()`).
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

## 5. Copy-Paste Java Examples

### 5.1. Dynamic Lights, Vehicle Headlights & IR Beams

Register once during client initialization (`@Environment(EnvType.CLIENT)`):

```java
import dev.itsrealperson.vision_core.api.VisionCoreClientAPI;
import net.minecraft.client.Minecraft;
import net.minecraft.world.phys.Vec3;
import org.joml.Vector3f;

public final class MyLightsIntegration {
    public static void initClient() {
        VisionCoreClientAPI.registerFrameLightEmitter(partialTick -> {
            Minecraft mc = Minecraft.getInstance();
            if (mc.level == null) return;

            // 1. Vehicle Headlights (world-space, one-liner)
            for (MyVehicle v : activeVehicles()) {
                Vec3 fwd = v.getForwardVector(partialTick);
                Vec3 nose = v.getPosition(partialTick).add(0, 1.1, 0).add(fwd.scale(1.8));

                // Option A: Single wide/long center beam (saves 1 dynamic light slot)
                VisionCoreClientAPI.emitVehicleBeam(
                        nose, fwd, 56.0f, 52.0f,
                        1.0f, 0.96f, 0.88f, 1.35f
                );

                // Option B: Dual LED headlights (left + right)
                // Vec3 right = fwd.cross(new Vec3(0, 1, 0)).normalize();
                // VisionCoreClientAPI.emitVehicleBeam(nose.add(right.scale(-0.75)), fwd, 44.0f, 38.0f, 0.92f, 0.97f, 1.0f, 1.10f);
                // VisionCoreClientAPI.emitVehicleBeam(nose.add(right.scale( 0.75)), fwd, 44.0f, 38.0f, 0.92f, 0.97f, 1.0f, 1.10f);
            }

            // 2. Infrared Beam / IR Illuminator (visible ONLY while Night Vision is active)
            // Automatically raycasts against solid blocks!
            if (mc.player != null && isHoldingIrLaser(mc.player)) {
                Vec3 eye = mc.player.getEyePosition(partialTick);
                Vec3 look = mc.player.getViewVector(partialTick);
                VisionCoreClientAPI.emitInfraredSpot(
                        new Vector3f((float) eye.x, (float) eye.y, (float) eye.z),
                        new Vector3f((float) look.x, (float) look.y, (float) look.z),
                        new Vector3f(0.85f, 1.0f, 0.85f),       // phosphor-friendly IR tint
                        (float) Math.toRadians(6.0),            // narrow collimated beam
                        64.0f,                                  // max range in blocks
                        1.8f                                    // intensity
                );
            }

            // 3. Low-level Custom Spot (camera-relative coordinates)
            Vec3 cam = mc.gameRenderer.getMainCamera().getPosition();
            Vector3f relPos = new Vector3f((float) (0.0 - cam.x), (float) (70.0 - cam.y), (float) (0.0 - cam.z));
            float cosOuter = (float) Math.cos(Math.toRadians(28.0)); // coneInner parameter = outer edge cos
            float cosInner = (float) Math.cos(Math.toRadians(12.0)); // coneOuter parameter = inner core cos
            VisionCoreClientAPI.emitCustomSpot(
                    relPos, new Vector3f(0.0f, -1.0f, 0.0f),
                    new Vector3f(1.0f, 0.85f, 0.55f),
                    cosOuter, cosInner, 24.0f, 1.4f
            );
        });
    }
}
```

### 5.2. Thermal Overrides, Exclusions, Heat Modifiers & EMP

Requires `vision_goggles` (`@Environment(EnvType.CLIENT)`):

```java
import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;

public final class MyThermalAndEmpIntegration {
    public static void initClient() {
        // 1. Exclude cold mechanical entities (drones, turrets) from ThermalMask & Lua emits_heat
        VisionGogglesClientAPI.registerThermalExcludedEntity(e -> e instanceof MyDroneEntity);

        // 2. Override thermal RGB color (0xRRGGBB) for specific entities
        VisionGogglesClientAPI.registerThermalEntityColorOverride(
                e -> e instanceof MyReactorBoss,
                e -> 0x00FFFF // bright cyan (avoid dark blue #1144FF which maps to cold/black)
        );

        // 3. Scale heat signature [0.0..1.0] (e.g. stealth cloak reduces heat to 15%)
        VisionGogglesClientAPI.registerThermalEntityModifier((entity, baseHeat) ->
                hasThermalCloak(entity) ? baseHeat * 0.15f : baseHeat
        );
    }

    // Call each client tick while player is inside an EMP field:
    public static void tickEmpField(float empStrength01) {
        // Progressive electronic interference [0.0f, 1.0f] without forcing goggles off
        VisionGogglesClientAPI.setExternalShortCircuitIntensity(empStrength01);
    }

    // Call on flashbang detonation in FOV:
    public static void onFlashbangHit(float intensity) {
        VisionGogglesClientAPI.triggerOpticalGlare(intensity);
    }
}
```

### 5.3. Exposing Java Functions to Lua (Zero `org.luaj` Conflict)

Call during **common** mod initialization. Because `vision_core` relocates `org.luaj`, using `registerLuaGlobalTable` with standard Java functional interfaces guarantees zero `NoSuchMethodError` across mod boundaries:

```java
import dev.itsrealperson.vision_core.api.VisionCoreAPI;
import java.util.Map;
import java.util.function.BiFunction;
import java.util.function.Function;
import java.util.function.Supplier;

public final class MyLuaBridge {
    public static void initCommon() {
        VisionCoreAPI.registerLuaGlobalTable("my_addon", Map.of(
                "version", "1.0.0",
                "getWindSpeed", (Supplier<Double>) () -> currentWindSpeed(),
                "isJammerActive", (Supplier<Boolean>) () -> jammerActive(),
                "computeDrop", (Function<Object, Object>) distObj -> {
                    double d = distObj instanceof Number n ? n.doubleValue() : 0.0;
                    return 0.0045 * d * d;
                },
                "scale", (BiFunction<Object, Object, Object>) (a, b) -> {
                    double x = a instanceof Number n ? n.doubleValue() : 0.0;
                    double y = b instanceof Number n ? n.doubleValue() : 1.0;
                    return x * y;
                }
        ));
    }
}
```

Any Lua script can now call `my_addon.getWindSpeed()`, `my_addon.computeDrop(42.5)`, or `my_addon.scale(3, 2)` directly (always guard with `if not my_addon then return end`).

### 5.4. Direct `vision_core`: 3D Volumetric Smoke

Works with **`vision_core` only** (no `vision_goggles` needed):

```java
import dev.itsrealperson.vision_core.api.VisionCoreClientAPI;
import net.minecraft.world.phys.Vec3;

public final class MySmokeGrenadeClient {
    // Call each client tick while the grenade is emitting smoke:
    public static void tickSmoke(int entityId, double x, double y, double z,
                                 boolean onGround, int smokeAge, int maxSmokeTicks) {
        VisionCoreClientAPI.emitSmokePuffs(
                entityId, x, y, z, onGround,
                smokeAge, maxSmokeTicks,
                1.0f,                // cloudScale (1.0 = ~12.8m diameter CS2 curtain)
                0.92f, 0.96f, 1.00f  // custom RGB tint in [0..1]
        );
    }

    // Query line-of-sight occlusion or camera immersion alpha:
    public static boolean canSeeTarget(Vec3 eyePos, Vec3 targetPos) {
        return !VisionCoreClientAPI.isOccludedBySmoke(eyePos, targetPos);
    }

    public static float getCameraFogStrength(Vec3 eyePos) {
        return VisionCoreClientAPI.getSmokeImmersionAlpha(eyePos); // [0.0..1.0]
    }
}
```

### 5.5. Direct `vision_core`: Remote CCTV

Works with **`vision_core` only** (`RemoteSceneCodec` on server/common, `RemoteSceneRenderer` & `CoreFeedManager` on client):

```java
// --- SERVER / COMMON: encode a 39x21x39 scene snapshot ---
import dev.itsrealperson.vision_core.cctv.RemoteSceneCodec;

RemoteSceneCodec.Scene scene = new RemoteSceneCodec.Scene();
scene.originX = camPos.getX() - 19;
scene.originY = camPos.getY() - 10;
scene.originZ = camPos.getZ() - 19;
scene.sizeX = RemoteSceneCodec.DEFAULT_SCENE_SIZE_X; // 39
scene.sizeY = RemoteSceneCodec.DEFAULT_SCENE_SIZE_Y; // 21
scene.sizeZ = RemoteSceneCodec.DEFAULT_SCENE_SIZE_Z; // 39
// Populate scene.palette (Block.getId), scene.cells, scene.light, biome tints, dayTime, camX/Y/Z, yaw, pitch
byte[] compressedScene = RemoteSceneCodec.encodeScene(scene);
// Send compressedScene to watching clients via your network packet
```

```java
// --- CLIENT: feed RemoteSceneRenderer and render to a screen/monitor ---
import com.mojang.blaze3d.systems.RenderSystem;
import dev.itsrealperson.vision_core.client.cctv.CoreFeedManager;
import dev.itsrealperson.vision_core.client.cctv.RemoteSceneRenderer;

// 1. Inside your client packet handlers:
RemoteSceneRenderer.onSceneReceived(cameraPos.asLong(), compressedSceneBytes);
RemoteSceneRenderer.onEntitiesReceived(cameraPos.asLong(), compressedEntityBytes);

// 2. Inside your monitor/screen renderer:
int glTexId = RemoteSceneRenderer.getTextureId(cameraPos.asLong(), 384, 216);
if (glTexId > 0) {
    RenderSystem.setShaderTexture(0, glTexId);
    // Draw textured quad using glTexId
}

// 3. Optional: if using native nearby live FBO capture via CoreFeedManager:
CoreFeedManager.setNativeCaptureHandler((mc, sourceKey, targets, nowNs) -> {
    // Render camera viewpoint into main target, then blit to all targets:
    // CoreFeedManager.blitMainTargetToFeeds(mc, targets, nowNs);
    return true;
});
```

---

## 6. Common Pitfalls & How to Avoid Them

| Pitfall / Error | Cause | Solution |
| :--- | :--- | :--- |
| **`ClassNotFoundException` / `NoClassDefFoundError` on Dedicated Server** | Importing `VisionCoreClientAPI`, `VisionGogglesClientAPI`, `CoreFeedManager`, or `GuiGraphics` in common/server classes. | Keep all `@Environment(EnvType.CLIENT)` calls in a dedicated `*Client` class and invoke it via `EnvExecutor.runInEnv(Env.CLIENT, () -> MyModClient::init)`. |
| **`NoSuchMethodError` on `org.luaj.vm2.*`** | `vision_core` relocates `org.luaj` to `dev.itsrealperson.vision_core.shadow.org.luaj` in `shadowJar`. | Use `VisionCoreAPI.registerLuaGlobalTable(name, map)` with standard Java types (`Map`, `Supplier`, `Function`, `BiFunction`) instead of touching `LuaValue` / `Globals`. |
| **Forge `ResourcePackInfo` / missing `pack.mcmeta` warning** | Addon Forge JAR lacks `pack.mcmeta` at resource root. | Include a valid `pack.mcmeta` (`"pack_format": 15`) in `forge/src/main/resources/` (just like `core-forge` does). |
| **Dynamic lights not showing up** | Calling `emitVehicleBeam` or `emitCustomSpot` inside `ClientTickEvent` instead of the render frame callback. | Register a callback with `VisionCoreClientAPI.registerFrameLightEmitter(partialTick -> ...)` so lights are submitted right after `FlashlightUniforms.beginUpdate`. |
| **Stuck HUD / Shader / Flashlight suppression** | Exception thrown between `push*` and `pop*` calls. | Always wrap `pushFlashlightSuppression()` / `ClientSuppression.push(...)` in a `try { ... } finally { pop...(); }` block, and call `ClientSuppression.clearSource(MOD_ID)` on world unload. |
| **Entities turn solid black in Thermal Vision** | Returning dark blue (e.g. `#1144FF`) in `registerThermalEntityColorOverride` or Lua `onThermalColor` triggers `coldSignal` in `thermal.fsh`. | Use warm or bright cyan hues (`0xFF8800`, `0xFFBB00`, `0x00FFFF`) for custom thermal signatures. |
