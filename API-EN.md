🌐 [Español](API) | **English**

# Vision Goggles — Official API Documentation (v2.0.0)

Technical and practical reference guide for addon and satellite mod authors compatible with **Vision Goggles** (Minecraft 1.20.1, Architectury Forge & Fabric, Java 17).

> **Stability policy:** The public API in `dev.itsrealperson.vision_goggles.api` is stable as of version `2.0.0`. Any future breaking change will first be marked with `@Deprecated(since = "<version>", forRemoval = true)` and kept for at least one minor release cycle before removal.

---

## Table of Contents

1. [Installation and Gradle Dependency](#1-installation-and-gradle-dependency)
2. [Client vs. Server Separation](#2-client-vs-server-separation)
3. [`VisionGogglesAPI` Reference (Common / Server)](#3-visiongogglesapi-reference-common--server)
4. [`VisionGogglesClientAPI` Reference (Client Only)](#4-visiongogglesclientapi-reference-client-only)
5. [`ClientSuppression` Reference (Layered Suppression)](#5-clientsuppression-reference-layered-suppression)
6. [Complete Java Code Examples](#6-complete-java-code-examples)

---

## 1. Installation and Gradle Dependency

Vision Goggles is published to your local Maven repository (`mavenLocal()`) when running `./gradlew build publishToMavenLocal` in the main project.

### Requirements
- **Minecraft:** `1.20.1`
- **Java:** `17`
- **Supported loaders:** Forge `47.4.16+` / Fabric Loader `0.18.4+` (Architectury `9.2.14`)
- **Maven coordinates:**
  - Group: `dev.itsrealperson`
  - Common artifact: `vision-goggles-common`
  - Version: `2.0.0`

### `build.gradle` Configuration (Architectury Project)

```groovy
repositories {
    mavenLocal()
}
```

In `common/build.gradle`:

```groovy
dependencies {
    modCompileOnly "dev.itsrealperson:vision-goggles-common:2.0.0"
}
```

In `forge/build.gradle` and `fabric/build.gradle` (if you need to compile or test with the mod at runtime):

```groovy
dependencies {
    // Compile against the common API
    modCompileOnly "dev.itsrealperson:vision-goggles-common:2.0.0"

    // Optional: if you want to load the mod in runClient/runServer
    // modLocalRuntime "dev.itsrealperson:vision-goggles-forge:2.0.0"  // in forge/
    // modLocalRuntime "dev.itsrealperson:vision-goggles-fabric:2.0.0" // in fabric/
}
```

### Important Note on `shadowJar` and Lua (`org.luaj`)

Vision Goggles bundles LuaJ 3.0.1 by relocating the `org.luaj` package to `dev.itsrealperson.vision_goggles.shadow.org.luaj` inside its final JAR.

- **Recommended:** Always use `VisionGogglesAPI.registerLuaGlobalTable(String, Map<String, Object>)`, which only uses standard Java types (`Map`, `Supplier`, `Function`, `BiFunction`, primitives, and `String`). This prevents any `NoSuchMethodError` or class conflicts at runtime.
- **If your addon also bundles `org.luaj`:** Add the same relocation rule in your `shadowJar` task or avoid exposing `org.luaj.vm2.*` types in your bridges to Vision Goggles:

```groovy
shadowJar {
    relocate 'org.luaj', 'dev.itsrealperson.vision_goggles.shadow.org.luaj'
}
```

---

## 2. Client vs. Server Separation

| Class | Package | Side | Primary Use |
| :--- | :--- | :--- | :--- |
| `VisionGogglesAPI` | `dev.itsrealperson.vision_goggles.api` | **Common (Client & Server)** | Query equipped goggles, battery, modules; register module items, Modification Station blueprints, and Lua scripts/tables. Never imports `net.minecraft.client.*`. |
| `VisionGogglesClientAPI` | `dev.itsrealperson.vision_goggles.api` | **Client Only (`@Environment(EnvType.CLIENT)`)** | Local optical state, external scope/visor overrides, IR and custom spotlights, NVG glare, EMP interference, thermal exclusions/colors/modifiers, HUD layers, and client suppression. |
| `ClientSuppression` | `dev.itsrealperson.vision_goggles.api` | **Client Only** | Reference-counted suppression registry per layer (`HUD`, `SHADER`, `VISION_RENDER`, `KEYBINDS`). |

> **Dedicated server safety rule:** Never reference or import `VisionGogglesClientAPI` or `ClientSuppression` from common or server code. In Architectury, isolate client calls behind `EnvExecutor.runInEnv(Env.CLIENT, () -> ...)` or inside your client initializer class.

---

## 3. `VisionGogglesAPI` Reference (Common / Server)

**Public constant:**
- `public static final String MOD_ID = "vision_goggles"`

**Thread safety:** Registration methods (`registerAddonModule`, `registerExternalLuaScript`, `registerLuaGlobalTable`, `registerStationBlueprint`) are *thread-safe* and may be invoked during mod initialization. Methods that read or modify `Player` or `ItemStack` must be called on the owning game thread (server or client).

### 3.1. Goggles & Vision State

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `hasEquippedGoggles(Player player)` | `player`: player (may be `null`) | `boolean` | Returns `true` if the player has goggles equipped in the head slot (`EquipmentSlot.HEAD`) or in Curios/Accessories. |
| `getEquippedGoggles(Player player)` | `player`: player (may be `null`) | `ItemStack` | Returns the equipped goggles `ItemStack`, or `ItemStack.EMPTY` if none are worn. |
| `isGogglesActive(ItemStack stack)` | `stack`: goggles stack | `boolean` | Returns `true` if the stack is a `VisionGogglesItem` and has its active NBT flag enabled. |
| `isVisionActive(Player player)` | `player`: player | `boolean` | Returns `true` if the player has goggles equipped, powered on, and with battery `> 0`. |
| `getActiveVisionMode(Player player)` | `player`: player | `VisionMode` (nullable) | Returns the active optical mode (`NIGHT_VISION`, `THERMAL`, `HYDRO`, `BIOMETRIC`), or `null` if vision is off. |

### 3.2. Modules & Installation

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `hasModuleInstalled(ItemStack stack, String moduleId)` | `stack`: goggles<br>`moduleId`: full or short ID | `boolean` | Checks whether the stack has a hardware, addon, or Lua module installed. |
| `hasModule(Player player, String moduleId)` | `player`: player<br>`moduleId`: module ID | `boolean` | Checks whether the player's equipped goggles contain `moduleId` (including utility modules on `ModularGogglesItem`). |
| `hasModule(ItemStack stack, ModuleType type)` | `stack`: modular goggles<br>`type`: `ModuleType` (`SOLAR`, `ZOOM`, `SONAR`, `BATTERY_EXPANSION`, `FLASHLIGHT`) | `boolean` | Checks whether the modular stack has a native `ModuleType` installed. |
| `installModule(ItemStack stack, String moduleId)` | `stack`: goggles (modified in-place)<br>`moduleId`: module ID | `boolean` | Attempts to install a module into a `ModularGogglesItem` (or a registered addon module into any `VisionGogglesItem`) if compatible and a slot is available. |
| `registerAddonModule(Item item, String moduleId)` | `item`: module item<br>`moduleId`: canonical ID (e.g., `"my_addon:lidar"`) | `void` | Registers an external module item so it can be installed and removed in the Modification Station. |
| `getRegisteredAddonModuleId(Item item)` | `item`: item to query | `String` (nullable) | Returns the registered ID for `item`, or `null` if not registered. |
| `getRegisteredAddonModuleItem(String moduleId)` | `moduleId`: ID (`namespace:path` or `path`) | `Item` (nullable) | Returns the `Item` registered for `moduleId`, or `null`. |
| `isRegisteredAddonModule(String moduleId)` | `moduleId`: module ID | `boolean` | Returns `true` if `moduleId` was registered via `registerAddonModule`. |

### 3.3. Flashlight & Battery

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `isFlashlightActive(Player player)` | `player`: player | `boolean` | Returns `true` if the player has an active Tactical Flashlight (hand or torso) or a powered modular flashlight module with battery. |
| `getActiveFlashlightMode(Player player)` | `player`: player | `FlashlightMode` (nullable) | Returns the player's active flashlight mode, or `null` if off. |
| `getBattery(ItemStack stack)` | `stack`: goggles or flashlight | `int` | Current battery charge (non-negative). If no battery NBT exists yet, returns `getMaxBattery(stack)`. |
| `getMaxBattery(ItemStack stack)` | `stack`: goggles or flashlight | `int` | Maximum battery capacity, or `0` if the item is unsupported. |
| `getBatteryRatio(ItemStack stack)` | `stack`: goggles or flashlight | `float` | Normalized charge in `[0.0f, 1.0f]`. |
| `drainBattery(ItemStack stack, int amount)` | `stack`: item to modify<br>`amount`: positive units to subtract | `boolean` | Drains battery from the stack. Returns `true` if power was consumed, `false` if already empty or invalid. |

### 3.4. Modification Station & Lua Scripts

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `registerStationBlueprint(StationBlueprints.Blueprint blueprint)` | `blueprint`: 3D blueprint definition | `void` | Registers a custom 3D assembly blueprint in the Modification Station. |
| `registerExternalLuaScript(String fileName, String luaSource)` | `fileName`: file name (appends `.lua` if missing)<br>`luaSource`: Lua source code | `void` | Registers an external Lua script so `LuaModuleManager` writes it to the scripts folder and loads it on startup/reload. |
| `getRegisteredExternalLuaScripts()` | — | `Map<String, String>` | Unmodifiable view of all external Lua scripts registered by addons. |
| `registerLuaGlobalTable(String tableName, Map<String, Object> members)` | `tableName`: global name in Lua<br>`members`: map of keys to Java values/callbacks | `void` | Exposes a global table in the Lua engine using only standard Java types (`Map`, `Supplier`, `Function`, etc.), without exposing relocated LuaJ classes. |

---

## 4. `VisionGogglesClientAPI` Reference (Client Only)

**Thread safety:** Registration methods (`registerFrameLightEmitter`, `registerThermalEntityModifier`, `registerThermalEntityColorOverride`, `registerThermalExcludedEntity`, `registerHudOverlayLayer`) use `CopyOnWriteArrayList` and are safe during client initialization. Optical queries and light emissions must run on the client render/tick thread.

### 4.1. Local Optical State, Battery & Zoom

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `isVisionActive()` | — | `boolean` | `true` if the local visor is lowered with an active mode or an external override is active. |
| `isNightVisionActive()` | — | `boolean` | `true` if the active mode (visor or external optic) is `VisionMode.NIGHT_VISION`. Alias: `isLocalNightVisionActive()`. |
| `isThermalActive()` | — | `boolean` | `true` if the active mode is `VisionMode.THERMAL` or the thermal shader is active. Alias: `isLocalThermalActive()`. |
| `isThermalShaderActive()` | — | `boolean` | `true` if the thermal `PostChain` is currently active. |
| `isBiometricActive()` | — | `boolean` | `true` if the active mode is `VisionMode.BIOMETRIC`. |
| `isHydroActive()` | — | `boolean` | `true` if the active mode is `VisionMode.HYDRO`. |
| `getActiveVisionMode()` | — | `VisionMode` (nullable) | Returns the active `VisionMode` on the local client, or `null` if inactive. Alias: `getLocalActiveMode()`. |
| `getBatteryPercent()` | — | `float` | Current battery percentage of the local player's goggles in `[0.0, 100.0]`. |
| `isZoomActive()` | — | `boolean` | `true` if local optical zoom is enabled. |
| `getZoomFactor()` | — | `float` | Current magnification factor (`1.0f` when not zoomed). |

### 4.2. External Vision Override (Weapon Scopes / Optics)

Allows an external mod to enable a full-screen optical mode or clip it to a circular/elliptical lens without altering the rest of the screen or the world lightmap.

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `setExternalVisionOverride(@Nullable VisionMode mode)` | `mode`: mode to force, or `null` to clear | `void` | Enables a full-screen optical override (`scopeRadius = 0.0f`). |
| `setExternalVisionOverride(@Nullable VisionMode mode, float scopeRadius)` | `mode`: mode or `null`<br>`scopeRadius`: normalized radius (`> 0.0f` clips to a circular lens) | `void` | Enables an optical override with a circular/elliptical aperture. Passing `null` restores normal vision. |
| `setExternalVisionScopeBounds(float centerU, float centerV, float radiusU, float radiusV)` | OpenGL UV coordinates `[0.0, 1.0]` | `void` | Live-updates the lens center and semi-axes for the current frame (ideal for 3D scopes with recoil). |
| `clearExternalVisionScopeBounds()` | — | `void` | Resets dynamic UV bounds to center `(0.5, 0.5)` and falls back to the scalar radius. |
| `getExternalVisionOverride()` | — | `VisionMode` (nullable) | Returns the active external optical override, or `null`. |
| `getExternalVisionScopeRadius()` | — | `float` | Circular mask radius (`0.0f` = full screen). Alias: `getExternalScopeRadius()`. |
| `getExternalScopeCenterU()` / `getExternalScopeCenterV()` | — | `float` | Active lens UV X/Y center (defaults to `0.5f`). |
| `getExternalScopeRadiusU()` / `getExternalScopeRadiusV()` | — | `float` | Active lens horizontal/vertical UV semi-axis (`0.0f` when using scalar radius). |

### 4.3. NVG Glare & EMP / Short-Circuit Interference

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `triggerOpticalGlare(float intensity)` | `intensity`: intensity `> 0.0f` | `void` | Triggers an immediate optical flash/glare in NVG (IR lasers, flares, explosions). |
| `triggerNvgGlare(float intensity)` | `intensity`: intensity `> 0.0f` | `void` | Triggers a muzzle-flash-style glare pulse (`triggerMuzzleFlash`). |
| `setExternalShortCircuitIntensity(float intensity)` | `intensity`: value clamped to `[0.0f, 1.0f]` | `void` | Applies electronic short-circuit/EMP interference without turning off the goggles (`0.0f` disables it). |
| `getExternalShortCircuitIntensity()` | — | `float` | Returns the current external interference intensity in `[0.0f, 1.0f]`. |

### 4.4. Dynamic Lighting, IR Beams & Custom Spotlights

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `registerFrameLightEmitter(Consumer<Float> emitter)` | `emitter`: callback receiving `partialTick` | `void` | Registers a per-frame emitter invoked right after `FlashlightUniforms.beginUpdate(...)`. Recommended for exact per-frame interpolation. |
| `emitInfraredSpot(Vector3f worldPos, Vector3f direction, Vector3f rgbColor, float beamAngleRad, float range, float intensity)` | `worldPos`: world origin<br>`direction`: direction<br>`rgbColor`: linear RGB color<br>`beamAngleRad`: beam angle in radians<br>`range`: range in blocks<br>`intensity`: intensity | `void` | Emits a collimated infrared beam visible **only when `isNightVisionActive()` is `true`**. Raycasts against solid blocks to clamp range. If called outside `registerFrameLightEmitter`, it is queued for the next frame. |
| `emitCustomSpot(Vector3f relPos, Vector3f dir, Vector3f color, float coneInner, float coneOuter, float range, float intensity)` | `relPos`: camera-relative position<br>`dir`: normalized direction<br>`color`: linear RGB<br>`coneInner`: cosine of outer penumbra edge<br>`coneOuter`: cosine of inner core<br>`range`: range<br>`intensity`: intensity | `void` | Emits a visible custom spotlight directly into `FlashlightUniforms` (public equivalent of `FlashlightUniforms.addCustomSpot`). |
| `emitVehicleBeam(Vec3 pos, Vec3 dir, float range, float outerDegrees, float r, float g, float b, float intensity)` | `pos`: world-space origin<br>`dir`: world-space direction (auto-normalized)<br>`range`: reach in blocks (`1–64m`)<br>`outerDegrees`: outer cone half-angle in degrees (`5°–65°`)<br>`r, g, b`: linear RGB<br>`intensity`: intensity | `void` | One-line convenience helper for vehicle headlights: converts `pos` to camera-relative space and computes `cosOuter`/`cosInner` automatically. Ideal for **1 single wide & long beam** (1 spotlight slot and 1 shadow tile per vehicle). |
| `pushFlashlightSuppression()` / `popFlashlightSuppression()` | — | `void` | Temporarily suppresses flashlight uniforms (`VisionFlashlightCount = 0`) for isolated offscreen passes (e.g., CCTV cameras). Always pair in a `try / finally` block. |
| `isFlashlightRenderingSuppressed()` | — | `boolean` | Returns `true` while flashlight suppression is active. |

### 4.5. Thermal Vision (Exclusions, Modifiers & Colors)

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `registerThermalExcludedEntity(Predicate<LivingEntity> matcher)` | `matcher`: predicate returning `true` for cold entities | `void` | Excludes entities from thermal emission (drones, turrets, robots). They are omitted from `ThermalMask` and report `emits_heat = false` in the Lua scanner. |
| `isThermalExcludedEntity(LivingEntity entity)` | `entity`: entity to evaluate | `boolean` | Returns `true` if any predicate excludes `entity` from thermal emission. |
| `registerThermalEntityModifier(BiFunction<LivingEntity, Float, Float> modifier)` | `modifier`: `(entity, baseHeat) -> modifiedHeat` | `void` | Modifies an entity's base heat signature before rendering it into the thermal mask. |
| `applyThermalEntityModifiers(LivingEntity entity, float baseHeat)` | `entity`: entity<br>`baseHeat`: base heat `[0.0f, 1.0f]` | `float` | Evaluates all registered modifiers and clamps the result to `[0.0f, 1.0f]`. |
| `registerThermalEntityColorOverride(Predicate<LivingEntity> matcher, ToIntFunction<LivingEntity> colorProvider)` | `matcher`: entity filter<br>`colorProvider`: returns `0xRRGGBB` | `void` | Overrides the thermal RGB color for entities matching `matcher`. |
| `registerThermalEntityColorOverride(Function<LivingEntity, Integer> override)` | `override`: `entity -> 0xRRGGBB` or `null` | `void` | Single-function overload; return `null` if it does not apply to the entity. |
| `resolveThermalEntityColorOverride(LivingEntity entity)` | `entity`: entity to evaluate | `Integer` (nullable) | Resolves the first matching custom `0xRRGGBB` color, or `null`. |

### 4.6. Custom HUD Overlay Layers

| Method / Interface | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `registerHudOverlayLayer(BiConsumer<GuiGraphics, Float> layer)` | `layer`: `(guiGraphics, partialTicks)` | `void` | Registers a simple HUD layer rendered while the local visor is active. |
| `registerHudOverlayLayer(IHudModule layer)` | `layer`: `IHudModule` implementation | `void` | Registers a full HUD module with conditional `shouldRender(player, goggles)` control. |
| `registerHudOverlayLayer(HudOverlayLayer renderer)` | `renderer`: `(gui, goggles, partialTicks, width, height)` | `void` | Functional overload that renders whenever goggles are active. |

### 4.7. Client Subsystem Suppression (Shortcuts in `VisionGogglesClientAPI`)

| Method | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| `pushSuppression(ClientSuppression.Layer layer, String source)` | `layer`: layer to suppress<br>`source`: calling mod ID | `void` | Increments the suppression reference count for `layer` attributed to `source`. |
| `popSuppression(ClientSuppression.Layer layer, String source)` | `layer`: layer<br>`source`: mod ID | `void` | Decrements the suppression reference count for `layer` and `source`. |
| `isSuppressed(ClientSuppression.Layer layer)` | `layer`: layer to query | `boolean` | Returns `true` if at least one source is suppressing `layer`. |
| `clearSuppressionSource(String source)` | `source`: mod ID | `void` | Clears all suppressions held by `source` across all layers. |

---

## 5. `ClientSuppression` Reference (Layered Suppression)

`ClientSuppression` is a *thread-safe*, reference-counted client registry designed for addons that take over the screen (FPV drones, remote cameras, turrets). Multiple sources can suppress the same layer simultaneously; the layer remains suppressed until every source calls `pop`.

### `ClientSuppression.Layer` Enum
- `HUD`: Hides Vision Goggles' own HUD (battery, biometric, Lua layers).
- `SHADER`: Disables the post-processing `PostChain` (NVG, thermal, etc.).
- `VISION_RENDER`: Suppresses vision render state (lightmap, visor, first-person hand occlusion).
- `KEYBINDS`: Blocks Vision Goggles keybinds (toggle visor, zoom, flashlight, radial menu).

### Static Methods
- `ClientSuppression.push(Layer layer, String source)`
- `ClientSuppression.pop(Layer layer, String source)`
- `ClientSuppression.isActive(Layer layer)`
- `ClientSuppression.clearSource(String source)`
- `ClientSuppression.clearAll()`

---

## 6. Complete Java Code Examples

### 6.1. Common Initialization: Addon Module + Global Lua Table

```java
package com.example.myaddon;

import dev.itsrealperson.vision_goggles.api.VisionGogglesAPI;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;

import java.util.Map;
import java.util.function.Function;
import java.util.function.Supplier;

public final class MyAddonCommonIntegration {

    public static final String ADDON_ID = "my_addon";
    public static final String LIDAR_MODULE_ID = ADDON_ID + ":lidar";

    public static void init(Item lidarModuleItem) {
        // 1. Register an installable item in the Modification Station
        VisionGogglesAPI.registerAddonModule(lidarModuleItem, LIDAR_MODULE_ID);

        // 2. Expose a global Lua table without depending on org.luaj
        VisionGogglesAPI.registerLuaGlobalTable("my_addon", Map.of(
                "version", "1.0.0",
                "getWindSpeed", (Supplier<Double>) () -> 4.25,
                "formatRange", (Function<Object, String>) dist -> String.format("%.1f m", ((Number) dist).doubleValue())
        ));
    }

    public static boolean canUseLidar(Player player) {
        ItemStack goggles = VisionGogglesAPI.getEquippedGoggles(player);
        return VisionGogglesAPI.isVisionActive(player)
                && VisionGogglesAPI.hasModuleInstalled(goggles, LIDAR_MODULE_ID)
                && VisionGogglesAPI.drainBattery(goggles, 2);
    }
}
```

### 6.2. Client Initialization: IR Tactical Spotlight, Thermal Exclusion, EMP & Suppression

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.ClientSuppression;
import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;
import net.minecraft.client.Minecraft;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.phys.Vec3;
import org.joml.Vector3f;

public final class MyAddonClientIntegration {

    private static final String SOURCE_ID = "my_addon";

    public static void initClient() {
        // 1. Exclude drones/robots from thermal vision (emits_heat = false)
        VisionGogglesClientAPI.registerThermalExcludedEntity(
                entity -> entity.getType().toShortString().contains("drone")
        );

        // 2. Custom thermal color (e.g., tagged entities in bright cyan)
        VisionGogglesClientAPI.registerThermalEntityColorOverride(
                entity -> entity.getTags().contains("my_addon_ally"),
                entity -> 0x00FFFF
        );

        // 3. Emit a per-frame IR tactical spotlight (visible only under Night Vision)
        VisionGogglesClientAPI.registerFrameLightEmitter(partialTick -> {
            Minecraft mc = Minecraft.getInstance();
            if (mc.player == null || !VisionGogglesClientAPI.isNightVisionActive()) {
                return;
            }
            Vec3 eye = mc.player.getEyePosition(partialTick);
            Vec3 look = mc.player.getViewVector(partialTick);

            VisionGogglesClientAPI.emitInfraredSpot(
                    new Vector3f((float) eye.x, (float) eye.y, (float) eye.z),
                    new Vector3f((float) look.x, (float) look.y, (float) look.z),
                    new Vector3f(0.85f, 1.0f, 0.85f),
                    (float) Math.toRadians(12.0), // beam angle
                    48.0f,                        // range in blocks
                    1.35f                         // intensity
            );
        });
    }

    // 4. Trigger temporary EMP interference (call each client tick and decay to 0.0f)
    public static void applyEmpInterference(float intensity) {
        VisionGogglesClientAPI.setExternalShortCircuitIntensity(intensity);
        if (intensity > 0.7f) {
            VisionGogglesClientAPI.triggerOpticalGlare(intensity);
        }
    }

    // 5. Suppress Vision Goggles HUD and shader when opening a remote camera
    public static void openRemoteCamera() {
        VisionGogglesClientAPI.pushSuppression(ClientSuppression.Layer.HUD, SOURCE_ID);
        VisionGogglesClientAPI.pushSuppression(ClientSuppression.Layer.SHADER, SOURCE_ID);
        VisionGogglesClientAPI.pushSuppression(ClientSuppression.Layer.KEYBINDS, SOURCE_ID);
    }

    public static void closeRemoteCamera() {
        VisionGogglesClientAPI.clearSuppressionSource(SOURCE_ID);
    }
}
```

### 6.3. IR Spotlight & Weapon-Mounted Tactical Light (`emitInfraredSpot` and `emitCustomSpot`)

Register a per-frame emitter with `registerFrameLightEmitter` to project both an **IR illuminator** (visible only under Night Vision) and a **visible tactical spotlight** mounted on a weapon or accessory.

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;
import net.minecraft.client.Minecraft;
import net.minecraft.world.phys.Vec3;
import org.joml.Vector3f;

public final class WeaponLightEmitterExample {

    public static void register() {
        VisionGogglesClientAPI.registerFrameLightEmitter(partialTick -> {
            Minecraft mc = Minecraft.getInstance();
            if (mc.player == null || mc.level == null) {
                return;
            }

            Vec3 eye = mc.player.getEyePosition(partialTick);
            Vec3 look = mc.player.getViewVector(partialTick).normalize();
            Vec3 camPos = mc.gameRenderer.getMainCamera().getPosition();

            // 1. Rail-mounted IR illuminator (visible only when the local player has NVG active)
            if (VisionGogglesClientAPI.isNightVisionActive()) {
                VisionGogglesClientAPI.emitInfraredSpot(
                        new Vector3f((float) eye.x, (float) eye.y - 0.12f, (float) eye.z),
                        new Vector3f((float) look.x, (float) look.y, (float) look.z),
                        new Vector3f(0.80f, 1.00f, 0.85f), // greenish IR tint
                        (float) Math.toRadians(14.0),      // beam aperture in radians
                        55.0f,                             // max range in blocks
                        1.40f                              // intensity
                );
            }

            // 2. Visible tactical spotlight (requires camera-relative origin and cone cosines)
            Vector3f relPos = new Vector3f(
                    (float) (eye.x - camPos.x),
                    (float) (eye.y - 0.15 - camPos.y),
                    (float) (eye.z - camPos.z)
            );
            float outerCos = (float) Math.cos(Math.toRadians(22.0)); // outer penumbra edge
            float innerCos = (float) Math.cos(Math.toRadians(10.0)); // inner core edge

            VisionGogglesClientAPI.emitCustomSpot(
                    relPos,
                    new Vector3f((float) look.x, (float) look.y, (float) look.z),
                    new Vector3f(1.00f, 0.96f, 0.88f), // warm white
                    outerCos,                          // coneInner (outer penumbra cosine)
                    innerCos,                          // coneOuter (inner core cosine)
                    36.0f,                             // range in blocks
                    1.25f                              // intensity
            );
        });
    }
}
```

### 6.4. EMP Grenade (Short-Circuit Interference with Decay) & Flashbang (External Glare)

Apply water-like electronic short-circuit interference without turning off the goggles (`setExternalShortCircuitIntensity`) with smooth per-tick decay, and trigger NVG optical glare (`triggerOpticalGlare` / `triggerNvgGlare`) on flashbang detonation or weapon muzzle flash.

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;

public final class EmpAndFlashbangClientHandler {

    private static float empIntensity = 0.0f;

    /** Call from your S2C packet handler when an EMP grenade detonates near the player. */
    public static void onEmpDetonation(float distanceBlocks, float maxRadius) {
        if (distanceBlocks >= maxRadius) {
            return;
        }
        float falloff = 1.0f - (distanceBlocks / maxRadius);
        empIntensity = Math.min(1.0f, Math.max(empIntensity, falloff));
        VisionGogglesClientAPI.setExternalShortCircuitIntensity(empIntensity);
    }

    /** Call from your S2C packet handler when a flashbang detonates. */
    public static void onFlashbangDetonation(float intensity) {
        // Intense optical flash in NVG (flares, flashbangs, IR lasers)
        VisionGogglesClientAPI.triggerOpticalGlare(intensity);
    }

    /** Call when firing a weapon with muzzle flash near the NVG visor. */
    public static void onWeaponMuzzleFlash() {
        VisionGogglesClientAPI.triggerNvgGlare(0.65f);
    }

    /** Call once per client tick (ClientTickEvent) to smoothly decay EMP interference. */
    public static void onClientTick() {
        if (empIntensity > 0.0f) {
            empIntensity = Math.max(0.0f, empIntensity - 0.025f); // ~2 seconds from 1.0
            VisionGogglesClientAPI.setExternalShortCircuitIntensity(empIntensity);
        }
    }
}
```

### 6.5. Custom Thermal Vision (Highlight Targets, Modify Heat & Exclude Drones/Smoke)

Combine thermal exclusions (`registerThermalExcludedEntity`), heat signature modifiers (`registerThermalEntityModifier`), and RGB color overrides (`registerThermalEntityColorOverride`).

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.monster.Enemy;

public final class ThermalCustomizationExample {

    public static void register() {
        // 1. Exclude cold drones or smoke-screen entities from the thermal mask
        //    (omitted from ThermalMask and reported with emits_heat = false in Lua)
        VisionGogglesClientAPI.registerThermalExcludedEntity(entity -> {
            String typeId = entity.getType().toShortString();
            return typeId.contains("drone") || typeId.contains("smoke_cloud");
        });

        // 2. Dampen thermal signature for entities wearing a thermal cloak
        VisionGogglesClientAPI.registerThermalEntityModifier((LivingEntity entity, Float baseHeat) -> {
            if (entity.getTags().contains("thermal_cloak")) {
                return baseHeat * 0.20f;
            }
            return baseHeat;
        });

        // 3. Highlight marked hostiles (bright red) and allies (cyan) in thermal vision
        VisionGogglesClientAPI.registerThermalEntityColorOverride(
                entity -> entity.getTags().contains("hvt_target") && entity instanceof Enemy,
                entity -> 0xFF2222
        );
        VisionGogglesClientAPI.registerThermalEntityColorOverride(entity -> {
            if (entity.getTags().contains("squad_ally")) {
                return 0x00FFFF;
            }
            return null; // null = keep default thermal color
        });
    }
}
```

### 6.6. Server-Side Management (Check Goggles, Modules, Installation & Battery)

Dedicated-server-safe example using only `VisionGogglesAPI` (never imports client classes).

```java
package com.example.myaddon.server;

import dev.itsrealperson.vision_goggles.api.VisionGogglesAPI;
import dev.itsrealperson.vision_goggles.util.ModuleType;
import dev.itsrealperson.vision_goggles.util.VisionMode;
import net.minecraft.network.chat.Component;
import net.minecraft.server.level.ServerPlayer;
import net.minecraft.world.item.ItemStack;

public final class ServerGogglesManagerExample {

    private static final String RECON_MODULE_ID = "my_addon:recon_scanner";

    /** Installs a module into the player's equipped goggles (e.g., command or station). */
    public static boolean tryInstallReconModule(ServerPlayer player) {
        if (!VisionGogglesAPI.hasEquippedGoggles(player)) {
            player.sendSystemMessage(Component.literal("No goggles equipped."));
            return false;
        }
        ItemStack goggles = VisionGogglesAPI.getEquippedGoggles(player);
        if (VisionGogglesAPI.hasModuleInstalled(goggles, RECON_MODULE_ID)) {
            return true;
        }
        return VisionGogglesAPI.installModule(goggles, RECON_MODULE_ID);
    }

    /** Executes a server-side scan validating optical mode, modules, and battery. */
    public static boolean performServerScan(ServerPlayer player) {
        if (!VisionGogglesAPI.isVisionActive(player)) {
            return false;
        }

        VisionMode mode = VisionGogglesAPI.getActiveVisionMode(player);
        ItemStack goggles = VisionGogglesAPI.getEquippedGoggles(player);

        boolean hasRecon = VisionGogglesAPI.hasModule(player, RECON_MODULE_ID);
        boolean hasZoom = VisionGogglesAPI.hasModule(goggles, ModuleType.ZOOM);
        float batteryRatio = VisionGogglesAPI.getBatteryRatio(goggles);

        if (mode == VisionMode.THERMAL && hasRecon && hasZoom && batteryRatio >= 0.15f) {
            return VisionGogglesAPI.drainBattery(goggles, 25);
        }
        return false;
    }
}
```

### 6.7. Exposing Java Functions to Lua Scripts (`registerLuaGlobalTable`) + Example `.lua` Script

Expose a global table using standard Java types (no `org.luaj` dependency) and register a `.lua` script that consumes that table directly on the goggles HUD.

**Java side (common initialization):**

```java
package com.example.myaddon.lua;

import dev.itsrealperson.vision_goggles.api.VisionGogglesAPI;

import java.util.Map;
import java.util.function.Function;
import java.util.function.Supplier;

public final class LuaBridgeExample {

    public static void init() {
        VisionGogglesAPI.registerLuaGlobalTable("tactical_net", Map.of(
                "version", "1.2.0",
                "getSquadCount", (Supplier<Integer>) () -> 4,
                "getThreatLevel", (Supplier<String>) () -> "ELEVATED",
                "formatMeters", (Function<Object, String>) v -> String.format("%.1fm", ((Number) v).doubleValue())
        ));

        // Optional: register a bundled Lua script that Vision Goggles will write and load
        VisionGogglesAPI.registerExternalLuaScript("tactical_net_hud.lua", """
                module = {
                    id = "my_addon:tactical_net_hud",
                    name = "Tactical Net HUD",
                    version = "1.0.0"
                }

                function on_hud_render(ctx)
                    if not tactical_net then return end
                    local count = tactical_net.getSquadCount()
                    local threat = tactical_net.getThreatLevel()
                    local rangeText = tactical_net.formatMeters(142.5)

                    hud.draw_text("SQUAD: " .. tostring(count) .. " | THREAT: " .. threat, 12, 12, 0xFF00FFAA)
                    hud.draw_text("NEXT WP: " .. rangeText, 12, 24, 0xFFFFFFFF)
                end
                """);
    }
}
```

### 6.8. Temporary Layered Suppression (`ClientSuppression`) for CCTV Cameras / FPV Drones

Use reference-counted `ClientSuppression` when a player enters a remote camera or FPV drone, and `pushFlashlightSuppression` / `popFlashlightSuppression` inside a `try / finally` block to isolate offscreen render passes.

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.ClientSuppression;
import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;

public final class DroneFpvSuppressionExample {

    private static final String SOURCE = "my_addon:fpv_drone";

    /** Call when entering an FPV drone or CCTV camera view. */
    public static void enterDroneView() {
        ClientSuppression.push(ClientSuppression.Layer.HUD, SOURCE);
        ClientSuppression.push(ClientSuppression.Layer.SHADER, SOURCE);
        ClientSuppression.push(ClientSuppression.Layer.VISION_RENDER, SOURCE);
        ClientSuppression.push(ClientSuppression.Layer.KEYBINDS, SOURCE);
    }

    /** Call when exiting the FPV view normally. */
    public static void exitDroneView() {
        ClientSuppression.pop(ClientSuppression.Layer.HUD, SOURCE);
        ClientSuppression.pop(ClientSuppression.Layer.SHADER, SOURCE);
        ClientSuppression.pop(ClientSuppression.Layer.VISION_RENDER, SOURCE);
        ClientSuppression.pop(ClientSuppression.Layer.KEYBINDS, SOURCE);
    }

    /** Safety net on world disconnect or if the drone is destroyed. */
    public static void onDisconnectOrAbort() {
        ClientSuppression.clearSource(SOURCE);
    }

    /** Offscreen CCTV camera render pass isolated from the player's flashlight. */
    public static void renderOffscreenCctvFrame(Runnable renderScene) {
        VisionGogglesClientAPI.pushFlashlightSuppression();
        try {
            renderScene.run();
        } finally {
            VisionGogglesClientAPI.popFlashlightSuppression();
        }
    }
}
```

### 6.9. Custom HUD Overlay Layer (`HudOverlayLayer`) Drawing Indicators Over the Visor

Register a `VisionGogglesClientAPI.HudOverlayLayer` to draw custom telemetry over the visor whenever the goggles are active.

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;
import dev.itsrealperson.vision_goggles.util.VisionMode;
import net.minecraft.client.Minecraft;
import net.minecraft.client.gui.GuiGraphics;
import net.minecraft.world.item.ItemStack;

public final class CustomHudOverlayExample {

    public static void register() {
        VisionGogglesClientAPI.registerHudOverlayLayer((GuiGraphics gui, ItemStack goggles, float partialTicks, int width, int height) -> {
            Minecraft mc = Minecraft.getInstance();
            if (mc.font == null) {
                return;
            }

            VisionMode mode = VisionGogglesClientAPI.getActiveVisionMode();
            float battery = VisionGogglesClientAPI.getBatteryPercent();
            String modeLabel = mode != null ? mode.name() : "OFF";
            String line = String.format("OPTIC: %s | BAT: %.0f%%", modeLabel, battery);

            int x = width - mc.font.width(line) - 10;
            int y = 10;
            gui.fill(x - 4, y - 3, width - 6, y + 11, 0x88000000);
            gui.drawString(mc.font, line, x, y, 0xFF55FF88, false);
        });
    }
}
```

### 6.10. Vehicle Headlights (1 Wide & Long Beam, 2 Spotlights & Presets)

Register a per-frame emitter via `VisionGogglesClientAPI.registerFrameLightEmitter(partialTick -> ...)` and interpolate the vehicle's position and rotation with `entity.getPosition(partialTick)` and `entity.getViewYRot(partialTick)`.

#### Option A (Recommended — 1 Single Wide & Long Beam with `emitVehicleBeam`)

For cars, jeeps, bikes, or convoys with multiple simultaneous vehicles, the cleanest and most efficient approach is emitting **1 single beam centered on the front of the vehicle** via `VisionGogglesClientAPI.emitVehicleBeam(...)` (`range = 50–55m`, `outerDegrees = 45°–52°`). It takes **world-space** `Vec3` coordinates, computes `cosOuter`/`cosInner` automatically from degrees, and consumes **only 1 spotlight slot and 1 shadow tile per vehicle**.

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;
import net.minecraft.client.Minecraft;
import net.minecraft.util.Mth;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.phys.AABB;
import net.minecraft.world.phys.Vec3;

import java.util.Comparator;
import java.util.List;

public final class SingleBeamVehicleHeadlightExample {

    private static final double MAX_SEARCH_RADIUS = 80.0;

    public static void register() {
        VisionGogglesClientAPI.registerFrameLightEmitter(SingleBeamVehicleHeadlightExample::emitNearbyVehicles);
    }

    private static void emitNearbyVehicles(float partialTick) {
        Minecraft mc = Minecraft.getInstance();
        if (mc.level == null || mc.gameRenderer == null || mc.gameRenderer.getMainCamera() == null) {
            return;
        }

        Vec3 camPos = mc.gameRenderer.getMainCamera().getPosition();
        AABB searchBox = new AABB(camPos, camPos).inflate(MAX_SEARCH_RADIUS);

        List<Entity> vehicles = mc.level.getEntities((Entity) null, searchBox,
                SingleBeamVehicleHeadlightExample::isVehicleWithHeadlightsOn);
        vehicles.sort(Comparator.comparingDouble(e -> e.distanceToSqr(camPos)));

        for (Entity vehicle : vehicles) {
            Vec3 center = vehicle.getPosition(partialTick);
            float yRot = vehicle.getViewYRot(partialTick);
            float xRot = Mth.lerp(partialTick, vehicle.xRotO, vehicle.getXRot());

            Vec3 forward = Vec3.directionFromRotation(xRot, yRot).normalize();
            // Centered front bumper origin (+1.8m forward, +0.9m height)
            Vec3 frontCenter = center.add(forward.scale(1.8)).add(0.0, 0.9, 0.0);
            // Slightly pitched downward (+5° pitch) to illuminate the road ahead
            Vec3 beamDir = Vec3.directionFromRotation(xRot + 5.0f, yRot);

            // One-liner: 52m reach, 48° outer half-angle (96° full cone), warm/xenon tint
            VisionGogglesClientAPI.emitVehicleBeam(
                    frontCenter, beamDir,
                    52.0f, 48.0f,
                    1.0f, 0.94f, 0.82f,
                    1.45f
            );
        }
    }

    private static boolean isVehicleWithHeadlightsOn(Entity entity) {
        // Example: return entity instanceof MyVehicleEntity v && v.areHeadlightsEnabled();
        return false;
    }
}
```

#### Option B (2 Simultaneous Spotlights — Left and Right for Trucks / Large Vehicles)

When the vehicle is wide (trucks, armored vehicles, trains) and needs two physically separated light origins, call `VisionGogglesClientAPI.emitCustomSpot(...)` (or `emitVehicleBeam(...)` twice) for left and right headlights:

```java
package com.example.myaddon.client;

import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;
import net.minecraft.client.Minecraft;
import net.minecraft.util.Mth;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.phys.AABB;
import net.minecraft.world.phys.Vec3;
import org.joml.Vector3f;

import java.util.Comparator;
import java.util.List;

public final class VehicleHeadlightsExample {

    // Warm white / xenon tint (linear RGB)
    private static final Vector3f HEADLIGHT_COLOR = new Vector3f(1.0f, 0.94f, 0.82f);
    // coneInner = cos(outer penumbra 34°), coneOuter = cos(inner core 16°)
    private static final float CONE_INNER = (float) Math.cos(Math.toRadians(34.0));
    private static final float CONE_OUTER = (float) Math.cos(Math.toRadians(16.0));
    private static final float RANGE = 42.0f;
    private static final float INTENSITY = 1.35f;
    private static final double MAX_SEARCH_RADIUS = 64.0;

    public static void register() {
        VisionGogglesClientAPI.registerFrameLightEmitter(VehicleHeadlightsExample::emitNearbyVehicleHeadlights);
    }

    private static void emitNearbyVehicleHeadlights(float partialTick) {
        Minecraft mc = Minecraft.getInstance();
        if (mc.level == null || mc.gameRenderer == null || mc.gameRenderer.getMainCamera() == null) {
            return;
        }

        Vec3 camPos = mc.gameRenderer.getMainCamera().getPosition();
        AABB searchBox = new AABB(camPos, camPos).inflate(MAX_SEARCH_RADIUS);

        // Replace `MyVehicleEntity` with your vehicle base class and filter for enabled headlights
        List<Entity> vehicles = mc.level.getEntities((Entity) null, searchBox,
                e -> isVehicleWithHeadlightsOn(e));

        // Sort by distance to camera so the closest vehicles get priority
        vehicles.sort(Comparator.comparingDouble(e -> e.distanceToSqr(camPos)));

        for (Entity vehicle : vehicles) {
            Vec3 center = vehicle.getPosition(partialTick);
            float yRot = vehicle.getViewYRot(partialTick);
            float xRot = Mth.lerp(partialTick, vehicle.xRotO, vehicle.getXRot());

            float yawRad = yRot * Mth.DEG_TO_RAD;
            Vec3 forward = Vec3.directionFromRotation(xRot, yRot).normalize();
            Vec3 right = new Vec3(-Mth.cos(yawRad), 0.0, -Mth.sin(yawRad));
            Vec3 up = new Vec3(0.0, 1.0, 0.0);

            // Left headlight: center + forward * 1.8 - right * 0.65 + up * 0.9
            Vec3 leftWorld = center
                    .add(forward.scale(1.8))
                    .subtract(right.scale(0.65))
                    .add(up.scale(0.9));

            // Right headlight: center + forward * 1.8 + right * 0.65 + up * 0.9
            Vec3 rightWorld = center
                    .add(forward.scale(1.8))
                    .add(right.scale(0.65))
                    .add(up.scale(0.9));

            // Slightly pitched downward (+6° pitch) to illuminate the road ahead
            Vec3 beamVec = Vec3.directionFromRotation(xRot + 6.0f, yRot).normalize();
            Vector3f beamDir = new Vector3f((float) beamVec.x, (float) beamVec.y, (float) beamVec.z);

            Vector3f leftRel = new Vector3f(
                    (float) (leftWorld.x - camPos.x),
                    (float) (leftWorld.y - camPos.y),
                    (float) (leftWorld.z - camPos.z)
            );
            Vector3f rightRel = new Vector3f(
                    (float) (rightWorld.x - camPos.x),
                    (float) (rightWorld.y - camPos.y),
                    (float) (rightWorld.z - camPos.z)
            );

            VisionGogglesClientAPI.emitCustomSpot(leftRel, beamDir, HEADLIGHT_COLOR, CONE_INNER, CONE_OUTER, RANGE, INTENSITY);
            VisionGogglesClientAPI.emitCustomSpot(rightRel, beamDir, HEADLIGHT_COLOR, CONE_INNER, CONE_OUTER, RANGE, INTENSITY);
        }
    }

    private static boolean isVehicleWithHeadlightsOn(Entity entity) {
        // Example: return entity instanceof MyVehicleEntity v && v.areHeadlightsEnabled();
        return false;
    }
}
```

#### Option C — Recommended Vehicle Headlight Presets Table

| Headlight Mode | API Method | Range (`range`) | Half-Angle (`outerDegrees`) | Linear RGB Color | Intensity | Recommended Use |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Low Beam** | `emitVehicleBeam` | `38.0f` | `48.0f` | `(1.00, 0.94, 0.84)` | `1.30f` | Urban / standard driving with wide road-shoulder coverage. |
| **High Beam** | `emitVehicleBeam` | `58.0f` | `36.0f` | `(1.00, 0.98, 0.92)` | `1.65f` | Open highway and long-distance throw (up to `64.0f` max). |
| **Amber Fog Lights** | `emitVehicleBeam` | `26.0f` | `56.0f` | `(1.00, 0.72, 0.25)` | `1.20f` | Very wide low-mounted cone for fog/rain (up to `65°` max). |
| **Tactical Blackout IR** | `emitInfraredSpot` | `50.0f` | `42°` (`0.733f rad`) | `(0.65, 1.00, 0.65)` | `1.40f` | Stealth night driving: invisible to naked eye, visible only with **NVG** active. |

> **Note on limits, shadows, and `RGBA32F` pipeline:** `emitVehicleBeam` safely supports up to **`64.0f` blocks of range** and **`65°` outer half-angle** (`cosOuter >= 0.42`, with shadow frustum FOV up to `135°` and shadow far plane up to `66m` without distortion). The dynamic lighting pipeline uses a `GL_RGBA32F` data texture (`10 × N` pixels on `GL_TEXTURE14`) with up to **128 active lights**, **24 volumetric beams**, and **16 real-time shadow-casting spotlights** (4×4 atlas with sticky caching). Using **1 single wide & long beam** per vehicle doubles the number of vehicles that can cast shadows simultaneously in convoys.

