🌐 **Español** | [English](Changelog-v1-vs-v2)

# Vision Goggles — Diferencias v1.0 vs v2.0 y Migración

**Vision Goggles v2.0.0** es una evolución arquitectónica completa respecto a `1.0.0` para Minecraft `1.20.1` (`Forge` y `Fabric`), pasando de un mod básico de shaders post-proceso a una plataforma integral de óptica táctica, iluminación dinámica, ensamblaje 3D y scripting Lua.

---

## 1. Tabla Comparativa Rápida

| Característica / Subsistema | Vision Goggles `v1.0.0` | Vision Goggles `v2.0.0` |
|---|---|---|
| **Clases Compiladas / Tamaño JAR** | `52` clases (`236` entradas JAR) | `580` clases (`800` entradas JAR) |
| **Motor de Iluminación Dinámica** | Arrays de uniforms limitados / haz simple | **Textura de datos `GL_RGBA32F` (`GL_TEXTURE14`)** para **64+ focos simultáneos** (`6×N` texels, 24 floats/foco) |
| **Óptica y Volumetría de Linterna** | Cono plano básico | **Cookie óptica (`GL_TEXTURE12`)** + **Haces Volumétricos 3D** (`VolumetricBeamRenderer`) + Estrobo `10 Hz` |
| **Sombras en Tiempo Real** | Ninguna | **Atlas de Sombras `2×2` (`1024×1024`, 4 tiles de `512×512`)** con **caché temporal de 10 ticks** y siluetas AABB |
| **Sodium / Embeddium / Xenon** | Limitado / enfocado a Vanilla | **Soporte universal Sodium `0.5`/`0.6`, Embeddium, Xenon y Rubidium** + `ReflectiveSodiumShadowBackend` |
| **Visión Térmica (`FLIR`)** | Color-keying en pantalla (fugas / X-Ray) | **Máscara FBO aislada `ThermalMask`** con depth-blit, oclusión de arma 1P, gradientes Fresnel 3D, Ironbow y aislamiento de armaduras Vanilla |
| **Visión Nocturna (`NVG`)** | Poción servidor `MobEffects.NIGHT_VISION` | **Shader de fósforo 100% cliente** (sin iconos/partículas), persistencia P43, glare solar/fogonazos y cortocircuito en agua |
| **Modelos 3D y Animaciones** | 1 modelo `128×128`, animación de arco | **6 modelos Tri-Lente `64×64` GeckoLib 4** con huesos modulares NBT dinámicos + animaciones 1P/3P de equipado y visor |
| **Crafteo y Banco de Trabajo** | `17` recetas en mesa vanilla | **Estación de Modificación 3D** (`7` planos + paginación para addons, 2 pestañas, JEI, reparación sin XP) + 6 componentes TEMS |
| **Motor de Scripting** | Ninguno | **LuaJ 3.0.1 Sandboxed reubicado** (`shadow.org.luaj`) con watchdog de CPU, AR `worldToScreen` y 6 scripts incluidos |
| **API Pública para Addons** | Ninguna | **`VisionGogglesAPI` y `VisionGogglesClientAPI`** para addons como **IR & Ballistics** y **EagleEye** |
| **Localización** | `12` idiomas (`64` claves) | **`16` idiomas (`254` claves)** — añadidos `ja_jp`, `ko_kr`, `zh_cn`, `zh_tw` |
| **Guía In-Game y Controles** | Tecla básica de cambio (`switch`) | **Manual Táctico de Campo** (`tactical_manual`) + **Rueda Radial Octogonal (`Mantener N`)** + `L`/`K`/`G`/`V`+Rueda |

---

## 2. Desglose Técnico Detallado

### Motor de Iluminación Dinámica (`GL_RGBA32F` — 64+ Focos)
- **v1.0:** Limitado a pocos focos en uniforms fijos, sin escalabilidad para escuadras multijugador o emisores externos.
- **v2.0:** `FlashlightUniforms` empaqueta hasta **64+ focos dinámicos simultáneos** (capacidad auto-escalable desde 16) en una textura de datos `6 × N` **`GL_RGBA32F`** enlazada en `GL_TEXTURE14` (24 floats por foco: posición, dirección, ejes right/up, conos interno/externo, color/intensidad, índice de tile de sombra, flag de agua y flags local/pared/IR). Además sube `IViewRotMat` para iluminar correctamente entidades y armaduras.

### Cookie Óptica y Haces Volumétricos 3D
- **v2.0** incorpora una **cookie óptica física** (`flashlight_cookie.png` en `GL_TEXTURE12`) para proyectar anillos y punto caliente realistas, junto con **`VolumetricBeamRenderer`** para haces volumétricos 3D atmosféricos y `BeamSway` / `RemoteBeamSmoother` para movimiento fluido en 1ª persona y multijugador.

### Atlas de Sombras `2×2` en Tiempo Real con Caché Temporal
- `VisionShadowMapRenderer` renderiza sombras de profundidad en tiempo real para las **4 linternas activas más cercanas** dentro de un **atlas `2×2` de `1024×1024`** (`512×512` por tile en `GL_TEXTURE13`).
- **Caché Temporal por Tile (`TILE_CACHE_REFRESH_TICKS = 10`):** Las luces estacionarias reutilizan su tile de profundidad hasta que se mueven, rotan o expira el refresco de 10 ticks, reduciendo drásticamente el coste en GPU.

### Soporte Universal Sodium `0.5` / `0.6`, Embeddium, Xenon y Rubidium
- `SodiumShaderPatcher`, `SodiumFlashlightUniforms` y `ReflectiveSodiumShadowBackend` parchean dinámicamente los shaders de chunks y renderizan sombras de terreno en **Sodium 0.5, Sodium 0.6, Embeddium, Xenon y Rubidium**, con fallback automático a `VanillaTerrainShadowBackend`.
- `IrisCompat` detecta shaderpacks activos de **Iris / Oculus** para evitar crashes en `ExtendedShader` y aplica suavizado `3×3` anti-TAA en modo Térmico.

### Máscara Térmica FBO Aislada (`ThermalMask`)
- **v1.0** dependía de color-keying sobre el framebuffer principal, generando artefactos en agua/cristal y fugas tipo X-Ray.
- **v2.0** renderiza entidades vivas en un **FBO dedicado `ThermalMask`** (`ThermalEntityPainter`) con blit de profundidad hardware (`GL_DEPTH_BUFFER_BIT`), oclusión de mano/arma en 1ª persona (`occludeFirstPersonHand`), sombreado 3D Fresnel + altura mundial, tags de aislamiento térmico para armaduras Vanilla (`thermal_insulation_{low,medium,high,full}`) y calor progresivo de cañón (`GunHeatTracker`).

### Motor de Scripts LuaJ 3.0.1 Sandboxed
- Reubicado en `dev.itsrealperson.vision_goggles.shadow.org.luaj` para evitar conflictos de paquetes en modpacks (como Figura o Superb Warfare).
- Protegido por `SandboxedDebugLib` (watchdog `ScriptQuotaExceededError`), `string.format` parcheado, `LuaWorldScanner` (proyección AR `world.worldToScreen`, `e.thermal_visible`), `LuaHudCanvas` y **6 scripts tácticos incluidos** (`01_radar_tactico_360.lua` – `06_suite_termica_flir.lua`).

### API Pública Java para Addons
- **`VisionGogglesAPI`** (común/servidor) y **`VisionGogglesClientAPI`** (cliente) permiten que addons como **Vision Tactical: IR & Ballistics** y **EagleEye** puedan:
  - Consultar gafas equipadas, modos activos, batería y módulos instalados.
  - Registrar planos propios en la Estación de Modificación (`registerStationBlueprint`) y módulos de addon (`registerAddonModule`).
  - Emitir focos IR/visibles (`emitInfraredSpot`), disparar glare NVG (`triggerOpticalGlare`), personalizar colores térmicos de entidades (`registerThermalEntityColorOverride`), dibujar capas HUD (`registerHudOverlayLayer`) y registrar tablas globales Lua (`registerLuaGlobalTable`) sin depender de clases relocadas de LuaJ.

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
