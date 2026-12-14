🌐 **Español** | [English](Changelog-v1-vs-v2)

# Vision Goggles — Diferencias v1.0 vs v2.0 y Migración

**Vision Goggles v2.0.0** es una evolución arquitectónica completa respecto a `1.0.0` para Minecraft `1.20.1` (`Forge` y `Fabric`), pasando de un mod básico de shaders post-proceso a una plataforma integral de óptica táctica, iluminación dinámica, ensamblaje 3D y scripting Lua.

> [!IMPORTANT]
> **Arquitectura Modular (`refactor/vision-core-split`):** En la rama `refactor/vision-core-split`, el motor gráfico/iluminación, el humo volumétrico 3D, el motor CCTV remoto y el sandbox LuaJ se empaquetan en **`vision_core` `2.0.0`** (independiente), mientras que las gafas, módulos, batería, visión térmica y HUD permanecen en **`vision_goggles` `2.0.0`**.

---

## 1. Tabla Comparativa Rápida

| Característica / Subsistema | Vision Goggles `v1.0.0` | Vision Goggles `v2.0.0` (`+ vision_core 2.0.0`) |
|---|---|---|
| **Arquitectura** | Mod monolítico único (`52` clases) | **Split modular (`refactor/vision-core-split`)**: motor **`vision_core` `2.0.0`** + **`vision_goggles` `2.0.0`** |
| **Motor de Iluminación Dinámica** | Arrays de uniforms limitados / haz simple | **Textura de datos `GL_RGBA32F` (`10×N`, `GL_TEXTURE14`)** para **128 luces dinámicas** y **24 conos volumétricos** + `emitVehicleBeam` |
| **Óptica y Volumetría de Linterna** | Cono plano básico | **Cookie óptica (`GL_TEXTURE12`)** + **Haces Volumétricos 3D** (jitter IGN, difuso wrap-Lambert N·L) + Estrobo `10 Hz` |
| **Sombras en Tiempo Real** | Ninguna | **Atlas de Sombras `4×4` (16 shadow maps)** con **Hardware PCF (`sampler2DShadow`)**, Poisson 8-tap / PCSS 4-tap, **sticky tiles**, culling AABB exacto y presupuesto dinámico por FPS |
| **Motores Compartidos (`vision_core`)** | Ninguno | **Humo Volumétrico 3D (`CoreSmokeSimulator`)** con lightmap real + **Motor CCTV Remoto (`CoreFeedManager` / `RemoteSceneRenderer`, hasta 16 feeds)** |
| **Sodium / Embeddium / Xenon** | Limitado / enfocado a Vanilla | **Soporte universal Sodium `0.5`/`0.6`, Embeddium, Xenon y Rubidium** + `ReflectiveSodiumShadowBackend` |
| **Visión Térmica (`FLIR`)** | Color-keying en pantalla (fugas / X-Ray) | **Máscara FBO aislada `ThermalMask`** con depth-blit, oclusión de arma 1P, gradientes Fresnel 3D, Ironbow y aislamiento de armaduras Vanilla |
| **Visión Nocturna (`NVG`)** | Poción servidor `MobEffects.NIGHT_VISION` | **Shader de fósforo 100% cliente** (sin iconos/partículas), persistencia P43, glare solar/fogonazos y cortocircuito en agua |
| **Modelos 3D y Animaciones** | 1 modelo `128×128`, animación de arco | **6 modelos Tri-Lente `64×64` GeckoLib 4** con huesos modulares NBT dinámicos + animaciones 1P/3P + Estación de Modificación estilo 16px Minecraft |
| **Crafteo y Banco de Trabajo** | `17` recetas en mesa vanilla | **Estación de Modificación 3D** (`7` planos + paginación para addons, 2 pestañas, JEI, reparación sin XP) + 6 componentes TEMS |
| **Motor de Scripting** | Ninguno | **LuaJ 3.0.1 Sandboxed reubicado** (`vision_core.shadow.org.luaj`) con watchdog de CPU, límites anti-ReDoS, sync autoritativo servidor→cliente (`/vg upload`, `acceptServerLuaScripts`), AR `worldToScreen` y 6 scripts incluidos |
| **API Pública y Ecosistema** | Ninguna | **`VisionCoreAPI` / `VisionGogglesAPI`** impulsando **[Addons Oficiales](Addons-Oficiales)**: **IR & Ballistics** y **EagleEye & Drones** |
| **Localización** | `12` idiomas (`64` claves) | **`16` idiomas (`254` claves)** — añadidos `ja_jp`, `ko_kr`, `zh_cn`, `zh_tw` |
| **Guía In-Game y Controles** | Tecla básica de cambio (`switch`) | **Manual Táctico de Campo** (`tactical_manual`) + **Rueda Radial Octogonal (`Mantener N`)** + `L`/`K`/`G`/`V`+Rueda |

---

## 2. Desglose Técnico Detallado

### Split Modular (`vision_core` 2.0.0 — rama `refactor/vision-core-split`)
- Los subsistemas reutilizables de renderizado y scripting se extrajeron al módulo independiente **`vision_core`** (con `pack.mcmeta` en `core-forge` para evitar avisos `ResourcePackInfo`):
  - **Iluminación Dinámica y Atlas de Sombras `4×4`** (`FlashlightUniforms`, `VisionShadowMapRenderer`, `SodiumShaderPatcher`).
  - **Motor de Humo Volumétrico 3D** (`CoreSmokeSimulator` — núcleo 100% opaco, lightmap real de Minecraft, oclusión térmica/visual).
  - **Motor CCTV Remoto** (`RemoteSceneCodec`, `RemoteSceneWorld`, `RemoteSceneRenderer`, `CoreFeedManager` — hasta 16 feeds, enrutamiento Iris/Oculus y captura nativa protegida).
  - **Sandbox LuaJ 3.0.1 Endurecido** (`dev.itsrealperson.vision_core.shadow.org.luaj`) + `ClientSuppression`.

### Iluminación Dinámica y Atlas de Sombras `4×4` en Tiempo Real
- **v1.0:** Limitado a pocos focos en uniforms fijos y sin sombras.
- **v2.0:** `FlashlightUniforms` empaqueta hasta **128 luces dinámicas simultáneas** y **24 conos volumétricos** en una textura de datos `10 × N` **`GL_RGBA32F`** (`GL_TEXTURE14`), sube `IViewRotMat` para iluminar entidades/armaduras con precisión y ofrece `emitVehicleBeam` para faros de vehículos.
- **Atlas de Sombras `4×4` (16 shadow maps en `GL_TEXTURE13`):** Actualizado con **Hardware PCF (`sampler2DShadow`)**, muestreo Poisson rotado de 8 taps + búsqueda PCSS lineal de 4 taps, RPDB acotado, difuso wrap-Lambert N·L, **sticky tiles** (sin parpadeos), **culling AABB exacto del cono** y presupuesto de tiles dinámico según FPS.

### Cookie Óptica y Haces Volumétricos 3D
- **v2.0** incorpora una **cookie óptica física** (`flashlight_cookie.png` en `GL_TEXTURE12`), **`VolumetricBeamRenderer`** con jitter Interleaved Gradient Noise (IGN) y `BeamSway` / `RemoteBeamSmoother` para movimiento fluido en 1ª persona y multijugador.

### Soporte Universal Sodium `0.5` / `0.6`, Embeddium, Xenon y Rubidium
- `SodiumShaderPatcher`, `SodiumFlashlightUniforms` y `ReflectiveSodiumShadowBackend` parchean dinámicamente los shaders de chunks y renderizan sombras de terreno en **Sodium 0.5, Sodium 0.6, Embeddium, Xenon y Rubidium**, con fallback automático a `VanillaTerrainShadowBackend`.
- `IrisCompat` detecta shaderpacks activos de **Iris / Oculus** para evitar crashes en `ExtendedShader` y aplica suavizado `3×3` anti-TAA en modo Térmico. *(Nota: con un shaderpack activo siguen fallando la linterna/iluminación dinámica, el humo volumétrico 3D de las granadas en `IR & Ballistics` / `vision_core` y el shader/visor del dron UAV y del UGV en `EagleEye & Drones`.)*

### Máscara Térmica FBO Aislada (`ThermalMask`)
- **v1.0** dependía de color-keying sobre el framebuffer principal, generando artefactos en agua/cristal y fugas tipo X-Ray.
- **v2.0** renderiza entidades vivas en un **FBO dedicado `ThermalMask`** (`ThermalEntityPainter`) con blit de profundidad hardware (`GL_DEPTH_BUFFER_BIT`), oclusión de mano/arma en 1ª persona (`occludeFirstPersonHand`), sombreado 3D Fresnel + altura mundial, tags de aislamiento térmico para armaduras Vanilla (`thermal_insulation_{low,medium,high,full}`) y calor progresivo de cañón (`GunHeatTracker`).

### Sandbox LuaJ 3.0.1 y Sincronización Autoritativa Multijugador
- Reubicado en `dev.itsrealperson.vision_core.shadow.org.luaj` (en `refactor/vision-core-split`) para evitar conflictos de paquetes en modpacks.
- Protegido por `SandboxedDebugLib` (cuota de `100,000` instrucciones), límites anti-ReDoS (`MAX_PATTERN_SUBJECT = 128`, `MAX_PATTERN_LENGTH = 32`, `MAX_PATTERN_QUANTIFIERS = 2`, `string.rep <= 64 KB`), `string.format` acotado con `Locale.ROOT`, `LuaWorldScanner` (`world.worldToScreen`, `e.thermal_visible`), `LuaHudCanvas` y **6 scripts tácticos incluidos**.
- **Sincronización Autoritativa Servidor→Cliente:** Paquete GZIP `SyncLuaScriptsPacket` (límite 2 MB), `/vg upload <archivo.lua>` (OP 2+, sanitización de nombres, tope 64 KB) y consentimiento de cliente (`acceptServerLuaScripts`).

### API Pública Java y Satélites Oficiales
- **`VisionCoreAPI` / `VisionCoreClientAPI`** y **`VisionGogglesAPI` / `VisionGogglesClientAPI`** impulsan los **[Addons Oficiales](Addons-Oficiales)** (**Vision Tactical: IR & Ballistics** y **Vision Tactical: EagleEye & Drones**) con registro de tablas Lua nativas en Java (`registerLuaGlobalTable`), luces de vehículo/IR, humo 3D, CCTV remoto, exclusiones/colores térmicos e interferencia EMP progresiva.

### Rendimiento y Localización
- **Hot Loops sin Asignaciones:** Eliminadas asignaciones por frame en `VisionHUDOverlay` y `LuaWorldScanner` (buffers reutilizables `float[]`, `StringBuilder`, claves `LuaString` preinternadas, `MutableBlockPos` y filtrado por distancia al cuadrado).
- **Caché Residente de Shaders:** Las cadenas `PostChain` se precalientan y mantienen en memoria (`SHADER_CACHE`) en lugar de cerrarse/recargarse al alternar modos, evitando `ZipException` y tirones.
- **16 Idiomas:** Ampliado de 12 idiomas (`64` claves) a **16 idiomas (`254` claves, 100% paridad)**, incorporando japonés, coreano, chino simplificado y chino tradicional.

---

## 3. Migración desde v1.0 a v2.0

- **Mundos Existentes:** Actualización segura sobre mundos previos. Los módulos retirados (`vital_info_module` y `environment_module`) en NBT legacy son ignorados silenciosamente (`ModularGogglesItem.isRetiredModuleId`) sin corromper ítems ni provocar crashes.
- **Cambios de Crafteo:** Las gafas y la Linterna Táctica ahora se ensamblan en la **Estación de Modificación** en lugar de la mesa vanilla. Craftea el **Manual Táctico de Campo** o consulta **JEI** para ver los nuevos componentes TEMS.
- **Controles:** La tecla `key.vision_goggles.switch` se sustituye por la **Rueda Radial Táctica** (`Mantener N`). Se añaden las teclas `L` (Linterna), `K` (Modo de Haz) y `G` (Marcar Objetivo Biométrico).
- **Configuración:** Los ajustes visuales de cliente y el balance de servidor ahora están separados; revisa `config/` si habías personalizado valores de `1.0.0`.
