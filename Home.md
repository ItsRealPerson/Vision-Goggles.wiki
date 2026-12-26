# Vision Goggles Wiki (v2.0.0)

🌐 **English** | **Español** | **Official Downloads:** [Modrinth](https://modrinth.com/mod/vision-goggles) · [CurseForge (Official)](https://www.curseforge.com/minecraft/mc-mods/vision-goggles-was-taken/)

> [!IMPORTANT]
> **Version & Branch:** Documentation for **v2.0.0** on branch **`1.20.1`** (**Minecraft `1.20.1`** — Forge `47.4.16+` & Fabric `0.15.0+`, Java 17).
> The shared engine (`vision_core:1.0.0`) is now decoupled from gameplay optics (`vision_goggles:2.0.0`).

---

## English

Welcome to the official **Vision Goggles** wiki!
**Vision Goggles v2.0.0** is a modular tactical optics and night-vision mod for Minecraft 1.20.1 (Forge & Fabric / Architectury). Equip customizable goggles with Night Vision, Thermal Imaging, Biometric AR, Hydro Vision, Tactical Flashlights, a 3D Modification Station, and an embedded sandboxed **Lua Scripting** engine.

### What Do You Need to Install?

| Setup / Use Case | `vision_core` `1.0.0` | `vision_goggles` `2.0.0` | Addon JAR | Loader Dependencies |
| :--- | :---: | :---: | :---: | :--- |
| **Engine-only addon** *(vehicle headlights, 3D smoke, CCTV, Lua)* | ✅ Required | ❌ Optional | Your mod | Architectury API (+ Fabric API on Fabric) |
| **Base Vision Goggles** *(goggles, modules, flashlight, Lua HUD)* | ✅ Required | ✅ Required | — | Architectury, Cloth Config, GeckoLib 4, Curios *(Forge)* / Accessories *(Fabric)* |
| **IR & Ballistics Addon** *(IR smoke, flashbang, EMP, TaCZ scopes)* | ✅ Required | ✅ Required | ✅ `vision_tactical` | Same as Base + optional TaCZ |
| **EagleEye & Drones Addon** *(CCTV walls, Base Monitor, UAV/UGV)* | ✅ Required | ✅ Required | ✅ `vision_tactical_eagleeye` | Same as Base + optional TaCZ |

> [!WARNING]
> **Oculus / Iris Shaders:** Active shaderpacks do not only break the **dynamic flashlight/lighting**—they also cause issues with **3D volumetric grenade smoke** (`IR & Ballistics` / `vision_core`) and **UAV drone / UGV visor shaders** (`EagleEye & Drones`). Core vision modes remain crash-safe.

### Quick Index by Role

- **Players:**
  - **[User Guide](User-Guide)** — Installation, 6 goggles, 10 modules, 3D Modification Station, controls, `/vglights` showcase, and compatibility.
  - **[Official Addons](Official-Addons)** — Step-by-step playbooks for **IR & Ballistics** and **EagleEye & Drones** (CCTV walls, camera repair, 256m UAV/UGV links).
- **Server Admins & Modpack Authors:**
  - **[User Guide — Configuration](User-Guide#9-configuration)** — Server-synced balance config (`ConfigSyncPacket`) and client visuals.
  - **[Lua Scripting — Multiplayer Sync & `/vg upload`](Lua-Scripting#1-creating-installing--reloading-scripts)** — Authoritative server script sync, `/vg upload`, `/vg reload`, and client opt-out (`acceptServerLuaScripts`).
- **Addon & Lua Developers:**
  - **[API Reference (EN)](API-EN)** — Copy-paste Gradle setup, dynamic lights & vehicle beams, 3D smoke, remote CCTV, thermal/EMP hooks, and `registerLuaGlobalTable`.
  - **[Lua Scripting](Lua-Scripting)** — Complete LuaJ sandbox API (`hud`, `world`, `player`, `sound`, `uniforms`) with ready-to-use examples.
  - **[Changelog: v1.0 vs v2.0](Changelog-v1-vs-v2)** — Breaking changes, `vision_core` split, and shader/shadow upgrades.

---

## Español

¡Bienvenido a la wiki oficial de **Vision Goggles**!
**Vision Goggles v2.0.0** es un mod modular de óptica táctica y visión nocturna para Minecraft 1.20.1 (Forge y Fabric / Architectury). Equipa gafas personalizables con Visión Nocturna, Visión Térmica, AR Biométrico, Visión Hidro, Linternas Tácticas, Estación de Modificación 3D y un motor integrado de **Scripts Lua** en sandbox.

### ¿Qué Necesitas Instalar?

| Escenario / Uso | `vision_core` `1.0.0` | `vision_goggles` `2.0.0` | JAR del Addon | Dependencias del Loader |
| :--- | :---: | :---: | :---: | :--- |
| **Addon solo de motor** *(faros de vehículos, humo 3D, CCTV, Lua)* | ✅ Obligatorio | ❌ Opcional | Tu mod | Architectury API (+ Fabric API en Fabric) |
| **Vision Goggles Base** *(gafas, módulos, linterna, HUD Lua)* | ✅ Obligatorio | ✅ Obligatorio | — | Architectury, Cloth Config, GeckoLib 4, Curios *(Forge)* / Accessories *(Fabric)* |
| **Addon IR & Ballistics** *(humo IR, flashbang, EMP, miras TaCZ)* | ✅ Obligatorio | ✅ Obligatorio | ✅ `vision_tactical` | Mismas que Base + TaCZ opcional |
| **Addon EagleEye & Drones** *(muros CCTV, Base Monitor, UAV/UGV)* | ✅ Obligatorio | ✅ Obligatorio | ✅ `vision_tactical_eagleeye` | Mismas que Base + TaCZ opcional |

> [!WARNING]
> **Oculus / Iris Shaders:** Los shaderpacks activos no solo afectan a la **linterna/iluminación dinámica**, sino también al **humo volumétrico 3D de las granadas** (`IR & Ballistics` / `vision_core`) y al **shader/visor del dron UAV y del UGV** (`EagleEye & Drones`). Los modos de visión base evitan crashes.

### Índice Rápido por Rol

- **Jugadores:**
  - **[Guía de Usuario](Guia-de-Usuario)** — Instalación, 6 gafas, 10 módulos, Estación de Modificación 3D, controles, pruebas `/vglights` y compatibilidad.
  - **[Addons Oficiales](Addons-Oficiales)** — Guías paso a paso para **IR & Ballistics** y **EagleEye & Drones** (muros CCTV, reparación de cámaras, enlaces UAV/UGV de 256m).
- **Administradores de Servidor y Creadores de Modpacks:**
  - **[Guía de Usuario — Configuración](Guia-de-Usuario#9-configuración)** — Balance sincronizado por servidor (`ConfigSyncPacket`) y visuales de cliente.
  - **[Scripts Lua — Sincronización y `/vg upload`](Scripts-Lua#1-crear-instalar-y-recargar-scripts)** — Sincronización autoritativa en servidor, `/vg upload`, `/vg reload` y opción cliente `acceptServerLuaScripts`.
- **Desarrolladores de Addons y Scripts Lua:**
  - **[Referencia de API (ES)](API)** — Configuración Gradle lista para copiar, luces dinámicas y faros de vehículos, humo 3D, CCTV remoto, hooks térmicos/EMP y `registerLuaGlobalTable`.
  - **[Scripts Lua](Scripts-Lua)** — Referencia completa de la API LuaJ en sandbox (`hud`, `world`, `player`, `sound`, `uniforms`) con ejemplos listos para usar.
  - **[Diferencias: v1.0 vs v2.0](Diferencias-v1-vs-v2)** — Novedades, separación de `vision_core` y mejoras de shaders/sombras.
