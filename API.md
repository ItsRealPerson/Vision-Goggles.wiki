🌐 **Español** | [English](API-EN)

> [!IMPORTANT]
> **Rama `refactor/vision-core-split` (`vision_core` 2.0.0 + `vision_goggles` 2.0.0)**
> Esta documentación corresponde a la arquitectura modular de la rama **`refactor/vision-core-split`**, donde el motor gráfico, iluminación dinámica, humo volumétrico 3D, CCTV remoto y sandbox LuaJ viven en **`vision_core`** (independiente), mientras que las gafas, módulos, batería, visión térmica y HUD permanecen en **`vision_goggles`**.

# Vision Core & Vision Goggles — Documentación de la API (v2.0.0)

Referencia técnica para creadores de addons y mods satélites en **Minecraft 1.20.1** (Architectury Forge & Fabric, Java 17). Todas las firmas mostradas han sido verificadas directamente contra el código fuente v2.0.0.

---

## Índice Rápido

1. [Configuración Gradle (`common` + `forge` + `fabric`) y Descriptores](#1-configuración-gradle-y-descriptores)
2. [Arquitectura Modular y Separación Cliente / Servidor](#2-arquitectura-modular-y-separación-cliente--servidor)
3. [Módulo 1 — `VisionCoreAPI` & `VisionCoreClientAPI` (`vision_core`)](#3-módulo-1--visioncoreapi--visioncoreclientapi)
   - [3.1. Iluminación Dinámica `GL_RGBA32F` (128 luces, 24 volumétricos, Atlas 4×4 PCF)](#31-iluminación-dinámica-gl_rgba32f)
   - [3.2. Motor de Humo Volumétrico 3D](#32-motor-de-humo-volumétrico-3d)
   - [3.3. Motor CCTV Remoto (`RemoteSceneCodec`, `RemoteSceneWorld`, `RemoteSceneRenderer`, `CoreFeedManager`)](#33-motor-cctv-remoto)
   - [3.4. Sandbox LuaJ y `ClientSuppression`](#34-sandbox-luaj-y-clientsuppression)
4. [Módulo 2 — `VisionGogglesAPI` & `VisionGogglesClientAPI` (`vision_goggles`)](#4-módulo-2--visiongogglesapi--visiongogglesclientapi)
5. [Ejemplos de Código Java (Listos para Copiar)](#5-ejemplos-de-código-java)
   - [5.1. Luces Dinámicas, Faros de Vehículos y Haces IR](#51-luces-dinámicas-faros-de-vehículos-y-haces-ir)
   - [5.2. Overrides Térmicos, Exclusiones, Modificadores de Calor y EMP](#52-overrides-térmicos-exclusiones-modificadores-de-calor-y-emp)
   - [5.3. Exponer Funciones Java a Lua (Cero Conflictos de `org.luaj`)](#53-exponer-funciones-java-a-lua-cero-conflictos-de-orgluaj)
   - [5.4. Uso Directo de `vision_core`: Humo Volumétrico 3D](#54-uso-directo-de-vision_core-humo-volumétrico-3d)
   - [5.5. Uso Directo de `vision_core`: CCTV Remoto (`RemoteSceneCodec`, `RemoteSceneRenderer`, `CoreFeedManager`)](#55-uso-directo-de-vision_core-cctv-remoto)
6. [Errores Comunes y Cómo Evitarlos](#6-errores-comunes-y-cómo-evitarlos)

---

## 1. Configuración Gradle y Descriptores

Publica ambos artefactos en `mavenLocal()` ejecutando `./gradlew build publishToMavenLocal` en el repositorio `Vision Goggles` sobre la rama `refactor/vision-core-split`.

- **Requisitos:** Minecraft `1.20.1`, Java `17`, Forge `47.4.16+` / Fabric Loader `0.18.4+` (Architectury `9.2.14`).
- **Elige el alcance de tu dependencia:**
  - **Solo motor** *(iluminación, humo 3D, CCTV, Lua)*: depende solo de `vision-core-*` (**no** requiere `vision_goggles`).
  - **Motor + Gafas** *(térmica, EMP, HUD, módulos, batería)*: depende de `vision-core-*` y `vision-goggles-*`.

### `gradle.properties`

```properties
vision_core_version=2.0.0
vision_goggles_version=2.0.0
```

### `build.gradle` raíz (dentro de `subprojects` / `allprojects`)

```groovy
repositories {
    mavenLocal()
}
```

### `common/build.gradle`

```groovy
dependencies {
    // Obligatorio: API común de Vision Core (luces, humo 3D, CCTV, tablas globales Lua)
    modCompileOnly "dev.itsrealperson:vision-core-common:${rootProject.vision_core_version}"

    // Opcional: API común de Vision Goggles (gafas, módulos, térmica, EMP, HUD)
    modCompileOnly "dev.itsrealperson:vision-goggles-common:${rootProject.vision_goggles_version}"
}
```

### `forge/build.gradle`

```groovy
dependencies {
    // Usa modImplementation para que runClient/runServer carguen ambos mods en desarrollo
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

### `META-INF/mods.toml` (Forge) y `fabric.mod.json` (Fabric)

```toml
# META-INF/mods.toml (omite el bloque vision_goggles si tu mod solo usa vision_core)
[[dependencies.mi_addon]]
    modId = "vision_core"
    mandatory = true
    versionRange = "[2.0.0,)"
    ordering = "AFTER"
    side = "BOTH"

[[dependencies.mi_addon]]
    modId = "vision_goggles"
    mandatory = true
    versionRange = "[2.0.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

```json
// fabric.mod.json (omite "vision_goggles" si tu mod solo usa vision_core)
"depends": {
  "vision_core": ">=2.0.0",
  "vision_goggles": ">=2.0.0"
}
```

---

## 2. Arquitectura Modular y Separación Cliente / Servidor

| Clase | Paquete | Lado | Responsabilidad |
| :--- | :--- | :--- | :--- |
| `VisionCoreAPI` | `dev.itsrealperson.vision_core.api` | **Común** | `MOD_ID = "vision_core"`, `API_VERSION = "2.0.0"`, registro de tablas globales Lua. |
| `VisionCoreClientAPI` | `dev.itsrealperson.vision_core.api` | **Solo Cliente** | Luces dinámicas (`emitCustomSpot`, `emitInfraredSpot`, `emitVehicleBeam`), humo 3D, proveedores NVG y supresión offscreen. |
| `ClientSuppression` | `dev.itsrealperson.vision_core.api` | **Solo Cliente** | Supresión con conteo de referencias por capa (`HUD`, `SHADER`, `VISION_RENDER`, `KEYBINDS`). |
| `RemoteSceneCodec` | `dev.itsrealperson.vision_core.cctv` | **Común** | Codec binario comprimido (`Deflater.BEST_SPEED`) de escenas 3D y snapshots de entidades remotas. |
| `RemoteSceneWorld`, `RemoteSceneRenderer`, `CoreFeedManager` | `dev.itsrealperson.vision_core.client.cctv` | **Solo Cliente** | Mundo virtual `BlockAndTintGetter`, renderizador VBO offscreen (compatible con Embeddium/Iris) y planificador `nanoTime`. |
| `VisionGogglesAPI` | `dev.itsrealperson.vision_goggles.api` | **Común** | Gafas equipadas, módulos, batería, planos de la Estación de Modificación y scripts Lua externos. |
| `VisionGogglesClientAPI` | `dev.itsrealperson.vision_goggles.api` | **Solo Cliente** | Estado óptico local, miras externas, glare NVG, EMP, exclusiones/colores/modificadores térmicos, HUD y delegación a `VisionCoreClientAPI`. |

> **Regla de servidor dedicado:** Nunca importes clases `@Environment(EnvType.CLIENT)` desde paquetes comunes o de servidor. Aísla la inicialización cliente mediante `EnvExecutor.runInEnv(Env.CLIENT, () -> MiAddonClient::init)`.

---

## 3. Módulo 1 — `VisionCoreAPI` & `VisionCoreClientAPI`

### 3.1. Iluminación Dinámica `GL_RGBA32F`

El motor de iluminación de `vision_core` empaqueta los datos de luz en una textura **`GL_RGBA32F` de `10×N` texels** con:
- Hasta **128 luces dinámicas** simultáneas y **24 conos volumétricos**.
- **Atlas de sombras 4×4 (16 shadow maps)** con **Hardware PCF (`sampler2DShadow`)**, *sticky tiles* (asignación persistente sin parpadeos) y **AABB exacto del cono** para *frustum/shadow culling*.

| Método (`VisionCoreClientAPI`) | Descripción |
| :--- | :--- |
| `registerFrameLightEmitter(Consumer<Float> emitter)` | Registra un callback por frame (`partialTick`) invocado al inicio de `LevelRenderer.renderLevel` tras `FlashlightUniforms.beginUpdate`. |
| `emitCustomSpot(Vector3f relPos, Vector3f dir, Vector3f color, float coneInner, float coneOuter, float range, float intensity)` | Emite un foco personalizado en coordenadas relativas a la cámara (`coneInner` = coseno borde exterior, `coneOuter` = coseno núcleo interior). |
| `emitInfraredSpot(Vector3f worldPos, Vector3f direction, Vector3f rgbColor, float beamAngleRad, float range, float intensity)` | Emite un haz/foco IR en coordenadas de mundo con *raycast* automático; solo visible cuando `isNightVisionActive()` es `true`. Puede llamarse en el emisor de frame o en tick cliente. |
| `emitVehicleBeam(Vec3 pos, Vec3 dir, float range, float outerDegrees, float r, float g, float b, float intensity)` | Helper de una línea para faros de vehículos en coordenadas de mundo. Límites: `range` hasta `MAX_VEHICLE_BEAM_RANGE` (`64.0f`), `outerDegrees` en `[5.0f, 65.0f]`. |
| `registerNightVisionProvider(BooleanSupplier provider)` / `isNightVisionActive()` | Desacopla la detección de visión nocturna (usada para habilitar `emitInfraredSpot`) sin depender de `vision_goggles`. |
| `pushFlashlightSuppression()` / `popFlashlightSuppression()` / `isFlashlightRenderingSuppressed()` | Suprime temporalmente `u_VGLightCount = 0` en pases offscreen (ej. CCTV). Emparejar siempre en `try / finally`. |

**Presets recomendados para `emitVehicleBeam`:**

| Preset | `range` | `outerDegrees` | Color `(r, g, b)` | `intensity` | Uso |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1 foco largo/ancho** | `56.0f` | `52.0f` | `(1.0f, 0.96f, 0.88f)` | `1.35f` | Vehículo ligero / ahorro de 1 slot de luz |
| **2 focos (cruce / LED)** | `44.0f` | `38.0f` | `(0.92f, 0.97f, 1.0f)` | `1.10f` | Par izquierdo + derecho en faros reales |
| **Reflector / Largo alcance** | `64.0f` | `20.0f` | `(1.0f, 0.98f, 0.92f)` | `1.55f` | Torretas, helicópteros, barcos |

### 3.2. Motor de Humo Volumétrico 3D

Renderizado con textura radial procedural de núcleo 100% opaco, *billboards* en espacio de vista sin deformación y **Lightmap real de Minecraft** (compatible con *True Darkness*, linternas dinámicas y ocultación térmica). Respaldado por `CoreSmokeSimulator` (`MAX_TOTAL_PUFFS = 1280`, `CLOUD_RADIUS = 6.4f`, `CLOUD_HEIGHT = 3.05f`).

| Método (`VisionCoreClientAPI`) | Descripción |
| :--- | :--- |
| `emitSmokePuffs(int sourceId, double x, double y, double z, boolean restingOnGround, float cloudScale)` | Emite humo 3D anclado al mundo con tinte táctico neutro por defecto (`0.96, 0.98, 1.00`). |
| `emitSmokePuffs(int sourceId, double x, double y, double z, boolean restingOnGround, float cloudScale, float r, float g, float b)` | Igual al anterior con tinte RGB personalizado en `[0..1]`. |
| `emitSmokePuffs(int sourceId, double x, double y, double z, boolean restingOnGround, int smokeAge, int maxSmokeTicks, float cloudScale, float r, float g, float b)` | Variante temporizada (ej. granadas de humo) con atenuación progresiva según `smokeAge / maxSmokeTicks`. |
| `isOccludedBySmoke(Vec3 from, Vec3 to)` | Devuelve `true` si la línea de visión entre `from` y `to` está bloqueada por nubes de humo activas. |
| `getSmokeImmersionAlpha(Vec3 eyePos)` | Devuelve un alfa suave en `[0..1]` según cuán sumergida está la cámara dentro del humo. |

### 3.3. Motor CCTV Remoto

Motor genérico desacoplado de bloques o paquetes de red específicos, identificado por `long feedKey` o `ResourceLocation`:

- **`RemoteSceneCodec` (Común):** `encodeScene(Scene)` / `decodeScene(byte[])` (volumen por defecto `39×21×39`, paleta de `Block.getId(state)`, luz `(sky << 4) | block`, tintes de bioma, pose de cámara) y `encodeEntities(EntityFrame)` / `decodeEntities(byte[])` (hasta `48` entidades con pose, equipamiento y animaciones). Utilidades: `daylight(long dayTime)`, `skyColor(long dayTime)`.
- **`RemoteSceneWorld` (Cliente):** Implementación ligera de `BlockAndTintGetter` sobre `RemoteSceneCodec.Scene` para hornear mallas de bloques y fluidos sin tocar `ClientLevel` ni `ClientChunkCache`.
- **`RemoteSceneRenderer` (Cliente):** Hornea VBOs (`solidVbo` / `translucentVbo`) y dibuja escenas + entidades interpoladas a ~20 FPS en un `TextureTarget` offscreen (compatible con Embeddium/Sodium y Oculus/Iris).
  - `onSceneReceived(long|Object key, byte[] compressedBytes)`
  - `onEntitiesReceived(long|Object key, byte[] rawBytes)`
  - `getTextureId(long|Object key [, int w, int h])` / `getTextureAspect(long|Object key)`
  - `renderPending(Minecraft mc)` / `hasPendingWork()` / `pruneStale()` / `clear()`
- **`CoreFeedManager` (Cliente):** Gestor de FBOs (`MAX_FEEDS = 16`, `WIDTH = 256`, `HEIGHT = 144`, `FEED_FOV_DEG = 70.0`) y planificador *round-robin* por `System.nanoTime()` con degradación automática si FPS < 30, enrutamiento automático a `RemoteSceneRenderer` con Iris/Oculus y periodo de gracia al salir de FPV (`notifyFpvReturnGracePeriod()`).
  - `setNativeCaptureHandler(NativeCaptureHandler)`
  - `touch(long|Object displayKey, long|Object sourceKey, Vec3 displayWorldPos, ...)` / `release(long|Object displayKey)`
  - `clientTick(Minecraft)` / `renderPendingCapture(Minecraft)` / `blitMainTargetToFeeds(Minecraft, List<FeedTarget>, long)` / `clear()`

> **Nota de empaquetado:** `core-forge` incluye un `pack.mcmeta` válido (`pack_format = 15`) para evitar avisos de `ResourcePackInfo` al cargar `vision_core` en Forge.

### 3.4. Sandbox LuaJ y `ClientSuppression`

- **`VisionCoreAPI.registerLuaGlobalTable(String tableName, Map<String, Object> members)`**: Expone una tabla global al sandbox LuaJ usando solo tipos estándar de Java (`Map`, `Supplier`, `Function`, `BiFunction`, primitivos, `String`).
  > **Relocación `shadowJar`:** `vision_core` reloca `org.luaj` a **`dev.itsrealperson.vision_core.shadow.org.luaj`**. Usa siempre `registerLuaGlobalTable` para evitar `NoSuchMethodError` entre mods.
- **`ClientSuppression` (`HUD`, `SHADER`, `VISION_RENDER`, `KEYBINDS`):**
  - `push(Layer, String source)` / `pop(Layer, String source)` / `isActive(Layer)` / `clearSource(String source)` / `clearAll()`.

---

## 4. Módulo 2 — `VisionGogglesAPI` & `VisionGogglesClientAPI`

### `VisionGogglesAPI` (Común / Servidor — `MOD_ID = "vision_goggles"`)

- **Gafas y Visión:** `hasEquippedGoggles(Player)`, `getEquippedGoggles(Player)`, `isGogglesActive(ItemStack)`, `isVisionActive(Player)`, `getActiveVisionMode(Player)`.
- **Módulos:** `hasModuleInstalled(ItemStack, String)`, `hasModule(Player, String)`, `hasModule(ItemStack, ModuleType)`, `installModule(ItemStack, String)`, `registerAddonModule(Item, String)`, `getRegisteredAddonModuleId(Item)`, `getRegisteredAddonModuleItem(String)`, `isRegisteredAddonModule(String)`.
- **Linterna y Batería:** `isFlashlightActive(Player)`, `getActiveFlashlightMode(Player)`, `getBattery(ItemStack)`, `getMaxBattery(ItemStack)`, `getBatteryRatio(ItemStack)`, `drainBattery(ItemStack, int)`.
- **Estación y Lua:** `registerStationBlueprint(StationBlueprints.Blueprint)`, `registerExternalLuaScript(String fileName, String luaSource)`, `getRegisteredExternalLuaScripts()`, `registerLuaGlobalTable(String, Map<String, Object>)` *(delega a `VisionCoreAPI`)*.

### `VisionGogglesClientAPI` (Solo Cliente)

- **Estado Óptico y Miras Externas:** `setExternalVisionOverride(VisionMode [, float scopeRadius])`, `setExternalVisionScopeBounds(centerU, centerV, radiusU, radiusV)`, `clearExternalVisionScopeBounds()`, `isVisionActive()`, `isNightVisionActive()`, `isThermalActive()`, `isThermalShaderActive()`, `isBiometricActive()`, `isHydroActive()`, `getActiveVisionMode()`, `getBatteryPercent()`, `isZoomActive()`, `getZoomFactor()`.
- **Glare y EMP:** `triggerOpticalGlare(float intensity)`, `triggerNvgGlare(float intensity)`, `setExternalShortCircuitIntensity(float intensity)` (`[0.0f, 1.0f]`, efecto de cortocircuito sin apagar las gafas), `getExternalShortCircuitIntensity()`.
- **Visión Térmica:**
  - `registerThermalExcludedEntity(Predicate<LivingEntity>)` — excluye entidades frías (drones, torretas, robots) de `ThermalMask` y `emits_heat`.
  - `registerThermalEntityModifier(BiFunction<LivingEntity, Float, Float>)` — ajusta la firma de calor `[0..1]`.
  - `registerThermalEntityColorOverride(Predicate<LivingEntity>, ToIntFunction<LivingEntity>)` y `registerThermalEntityColorOverride(Function<LivingEntity, Integer>)` — sobrescribe el color térmico `0xRRGGBB`.
- **HUD y Supresión:** `registerHudOverlayLayer(BiConsumer<GuiGraphics, Float> | IHudModule | HudOverlayLayer)`, `pushSuppression` / `popSuppression` / `isSuppressed` / `clearSuppressionSource` *(delegan a `ClientSuppression`)*.
- **Compatibilidad hacia `vision_core`:** `registerFrameLightEmitter`, `emitCustomSpot`, `emitInfraredSpot`, `emitVehicleBeam`, `pushFlashlightSuppression`, `popFlashlightSuppression`, `isFlashlightRenderingSuppressed` delegan directamente a `VisionCoreClientAPI`.

---

## 5. Ejemplos de Código Java

### 5.1. Luces Dinámicas, Faros de Vehículos y Haces IR

Registra el emisor una sola vez durante la inicialización cliente (`@Environment(EnvType.CLIENT)`):

```java
import dev.itsrealperson.vision_core.api.VisionCoreClientAPI;
import net.minecraft.client.Minecraft;
import net.minecraft.world.phys.Vec3;
import org.joml.Vector3f;

public final class MisLucesIntegracion {
    public static void initClient() {
        VisionCoreClientAPI.registerFrameLightEmitter(partialTick -> {
            Minecraft mc = Minecraft.getInstance();
            if (mc.level == null) return;

            // 1. Faros de vehículo (coordenadas de mundo, en una línea)
            for (MiVehiculo v : vehiculosActivos()) {
                Vec3 fwd = v.getForwardVector(partialTick);
                Vec3 morro = v.getPosition(partialTick).add(0, 1.1, 0).add(fwd.scale(1.8));

                // Opción A: 1 foco central ancho y largo (ahorra 1 slot de luz)
                VisionCoreClientAPI.emitVehicleBeam(
                        morro, fwd, 56.0f, 52.0f,
                        1.0f, 0.96f, 0.88f, 1.35f
                );

                // Opción B: 2 faros LED independientes (izquierdo y derecho)
                // Vec3 right = fwd.cross(new Vec3(0, 1, 0)).normalize();
                // VisionCoreClientAPI.emitVehicleBeam(morro.add(right.scale(-0.75)), fwd, 44.0f, 38.0f, 0.92f, 0.97f, 1.0f, 1.10f);
                // VisionCoreClientAPI.emitVehicleBeam(morro.add(right.scale( 0.75)), fwd, 44.0f, 38.0f, 0.92f, 0.97f, 1.0f, 1.10f);
            }

            // 2. Haz / Iluminador Infrarrojo (visible SOLO con Visión Nocturna activa)
            // Hace raycast automático contra bloques sólidos
            if (mc.player != null && llevaLaserIr(mc.player)) {
                Vec3 ojos = mc.player.getEyePosition(partialTick);
                Vec3 mirada = mc.player.getViewVector(partialTick);
                VisionCoreClientAPI.emitInfraredSpot(
                        new Vector3f((float) ojos.x, (float) ojos.y, (float) ojos.z),
                        new Vector3f((float) mirada.x, (float) mirada.y, (float) mirada.z),
                        new Vector3f(0.85f, 1.0f, 0.85f),       // tinte IR para fósforo
                        (float) Math.toRadians(6.0),            // haz colimado estrecho
                        64.0f,                                  // alcance en bloques
                        1.8f                                    // intensidad
                );
            }

            // 3. Foco personalizado de bajo nivel (coordenadas relativas a la cámara)
            Vec3 cam = mc.gameRenderer.getMainCamera().getPosition();
            Vector3f relPos = new Vector3f((float) (0.0 - cam.x), (float) (70.0 - cam.y), (float) (0.0 - cam.z));
            float cosOuter = (float) Math.cos(Math.toRadians(28.0)); // parámetro coneInner = coseno borde exterior
            float cosInner = (float) Math.cos(Math.toRadians(12.0)); // parámetro coneOuter = coseno núcleo interior
            VisionCoreClientAPI.emitCustomSpot(
                    relPos, new Vector3f(0.0f, -1.0f, 0.0f),
                    new Vector3f(1.0f, 0.85f, 0.55f),
                    cosOuter, cosInner, 24.0f, 1.4f
            );
        });
    }
}
```

### 5.2. Overrides Térmicos, Exclusiones, Modificadores de Calor y EMP

Requiere `vision_goggles` (`@Environment(EnvType.CLIENT)`):

```java
import dev.itsrealperson.vision_goggles.api.VisionGogglesClientAPI;

public final class MiIntegracionTermicaYEmp {
    public static void initClient() {
        // 1. Excluir entidades mecánicas frías (drones, torretas) de ThermalMask y emits_heat en Lua
        VisionGogglesClientAPI.registerThermalExcludedEntity(e -> e instanceof MiDronEntity);

        // 2. Sobrescribir color térmico RGB (0xRRGGBB) en entidades específicas
        VisionGogglesClientAPI.registerThermalEntityColorOverride(
                e -> e instanceof MiJefeReactor,
                e -> 0x00FFFF // cian brillante (evita azul oscuro #1144FF porque se mapea a frío/negro)
        );

        // 3. Escalar firma de calor [0.0..1.0] (ej. capa de sigilo reduce calor al 15%)
        VisionGogglesClientAPI.registerThermalEntityModifier((entity, baseHeat) ->
                tieneCapaTermica(entity) ? baseHeat * 0.15f : baseHeat
        );
    }

    // Llamar cada tick cliente mientras el jugador esté dentro de un campo EMP:
    public static void tickCampoEmp(float intensidad01) {
        // Interferencia electrónica progresiva [0.0f, 1.0f] sin apagar las gafas
        VisionGogglesClientAPI.setExternalShortCircuitIntensity(intensidad01);
    }

    // Llamar al detonar una flashbang dentro del FOV:
    public static void onImpactoFlashbang(float intensidad) {
        VisionGogglesClientAPI.triggerOpticalGlare(intensidad);
    }
}
```

### 5.3. Exponer Funciones Java a Lua (Cero Conflictos de `org.luaj`)

Llámalo durante la inicialización **común** de tu mod. Como `vision_core` reloca `org.luaj`, usar `registerLuaGlobalTable` con interfaces funcionales estándar de Java garantiza cero errores `NoSuchMethodError` entre mods:

```java
import dev.itsrealperson.vision_core.api.VisionCoreAPI;
import java.util.Map;
import java.util.function.BiFunction;
import java.util.function.Function;
import java.util.function.Supplier;

public final class MiPuenteLua {
    public static void initCommon() {
        VisionCoreAPI.registerLuaGlobalTable("mi_addon", Map.of(
                "version", "1.0.0",
                "getWindSpeed", (Supplier<Double>) () -> velocidadVientoActual(),
                "isJammerActive", (Supplier<Boolean>) () -> inhibidorActivo(),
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

Cualquier script Lua podrá invocar `mi_addon.getWindSpeed()`, `mi_addon.computeDrop(42.5)` o `mi_addon.scale(3, 2)` directamente (protege siempre con `if not mi_addon then return end`).

### 5.4. Uso Directo de `vision_core`: Humo Volumétrico 3D

Funciona solo con **`vision_core`** (no necesita `vision_goggles`):

```java
import dev.itsrealperson.vision_core.api.VisionCoreClientAPI;
import net.minecraft.world.phys.Vec3;

public final class MiGranadaHumoCliente {
    // Llamar cada tick cliente mientras la granada emite humo:
    public static void tickHumo(int entityId, double x, double y, double z,
                                boolean enSuelo, int edadHumo, int duracionMaxTicks) {
        VisionCoreClientAPI.emitSmokePuffs(
                entityId, x, y, z, enSuelo,
                edadHumo, duracionMaxTicks,
                1.0f,                // cloudScale (1.0 = cortina CS2 de ~12.8m de diámetro)
                0.92f, 0.96f, 1.00f  // tinte RGB personalizado en [0..1]
        );
    }

    // Consultar oclusión de línea de visión o densidad de niebla en cámara:
    public static boolean puedeVerObjetivo(Vec3 ojos, Vec3 objetivo) {
        return !VisionCoreClientAPI.isOccludedBySmoke(ojos, objetivo);
    }

    public static float densidadNieblaCamara(Vec3 ojos) {
        return VisionCoreClientAPI.getSmokeImmersionAlpha(ojos); // [0.0..1.0]
    }
}
```

### 5.5. Uso Directo de `vision_core`: CCTV Remoto

Funciona solo con **`vision_core`** (`RemoteSceneCodec` en servidor/común, `RemoteSceneRenderer` y `CoreFeedManager` en cliente):

```java
// --- SERVIDOR / COMÚN: codificar un snapshot de escena 39x21x39 ---
import dev.itsrealperson.vision_core.cctv.RemoteSceneCodec;

RemoteSceneCodec.Scene scene = new RemoteSceneCodec.Scene();
scene.originX = camPos.getX() - 19;
scene.originY = camPos.getY() - 10;
scene.originZ = camPos.getZ() - 19;
scene.sizeX = RemoteSceneCodec.DEFAULT_SCENE_SIZE_X; // 39
scene.sizeY = RemoteSceneCodec.DEFAULT_SCENE_SIZE_Y; // 21
scene.sizeZ = RemoteSceneCodec.DEFAULT_SCENE_SIZE_Z; // 39
// Rellenar scene.palette (Block.getId), scene.cells, scene.light, tintes de bioma, dayTime, camX/Y/Z, yaw, pitch
byte[] sceneComprimida = RemoteSceneCodec.encodeScene(scene);
// Enviar sceneComprimida a los clientes observadores por tu paquete de red
```

```java
// --- CLIENTE: alimentar RemoteSceneRenderer y dibujar en pantalla/monitor ---
import com.mojang.blaze3d.systems.RenderSystem;
import dev.itsrealperson.vision_core.client.cctv.CoreFeedManager;
import dev.itsrealperson.vision_core.client.cctv.RemoteSceneRenderer;

// 1. Dentro de tus handlers de paquetes en cliente:
RemoteSceneRenderer.onSceneReceived(cameraPos.asLong(), bytesEscenaComprimida);
RemoteSceneRenderer.onEntitiesReceived(cameraPos.asLong(), bytesEntidadesComprimidas);

// 2. Dentro del renderer de tu monitor/pantalla:
int glTexId = RemoteSceneRenderer.getTextureId(cameraPos.asLong(), 384, 216);
if (glTexId > 0) {
    RenderSystem.setShaderTexture(0, glTexId);
    // Dibujar el quad texturizado usando glTexId
}

// 3. Opcional: si usas captura nativa en vivo cercana con CoreFeedManager:
CoreFeedManager.setNativeCaptureHandler((mc, sourceKey, targets, nowNs) -> {
    // Renderizar desde la cámara al target principal y luego copiar a los targets:
    // CoreFeedManager.blitMainTargetToFeeds(mc, targets, nowNs);
    return true;
});
```

---

## 6. Errores Comunes y Cómo Evitarlos

| Error / Síntoma | Causa | Solución |
| :--- | :--- | :--- |
| **`ClassNotFoundException` / `NoClassDefFoundError` en Servidor Dedicado** | Importar `VisionCoreClientAPI`, `VisionGogglesClientAPI`, `CoreFeedManager` o `GuiGraphics` en clases comunes/servidor. | Aísla todo código `@Environment(EnvType.CLIENT)` en una clase `*Client` dedicada e invócala con `EnvExecutor.runInEnv(Env.CLIENT, () -> MiModClient::init)`. |
| **`NoSuchMethodError` en `org.luaj.vm2.*`** | `vision_core` reloca `org.luaj` a `dev.itsrealperson.vision_core.shadow.org.luaj` en `shadowJar`. | Usa `VisionCoreAPI.registerLuaGlobalTable(nombre, mapa)` con tipos Java estándar (`Map`, `Supplier`, `Function`, `BiFunction`) en lugar de tocar `LuaValue` o `Globals`. |
| **Aviso de `ResourcePackInfo` / falta de `pack.mcmeta` en Forge** | El JAR de Forge del addon no incluye `pack.mcmeta` en la raíz de recursos. | Incluye un `pack.mcmeta` válido (`"pack_format": 15`) en `forge/src/main/resources/` (igual que `core-forge`). |
| **Las luces dinámicas no aparecen** | Llamar a `emitVehicleBeam` o `emitCustomSpot` dentro de `ClientTickEvent` en vez del callback de frame. | Registra un callback en `VisionCoreClientAPI.registerFrameLightEmitter(partialTick -> ...)` para emitir justo después de `FlashlightUniforms.beginUpdate`. |
| **HUD / Shader / Linterna atascados en modo suprimido** | Una excepción interrumpió la ejecución entre `push*` y `pop*`. | Envuelve siempre `pushFlashlightSuppression()` / `ClientSuppression.push(...)` en `try { ... } finally { pop...(); }` y llama a `ClientSuppression.clearSource(MOD_ID)` al descargar el mundo. |
| **Entidades negras sólidas en Visión Térmica** | Devolver azul oscuro (ej. `#1144FF`) en `registerThermalEntityColorOverride` o `onThermalColor` activa `coldSignal` en `thermal.fsh`. | Usa tonos cálidos o cian brillante (`0xFF8800`, `0xFFBB00`, `0x00FFFF`) para firmas térmicas personalizadas. |
