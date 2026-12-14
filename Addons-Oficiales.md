🌐 **Español** | [English](Official-Addons)

# Ecosistema de Addons Oficiales (`vision_core:2.0.0`)

Ambos mods satélites oficiales están diseñados para **Minecraft 1.20.1** (Forge y Fabric vía Architectury) y dependen de **`vision_core:2.0.0`** + **`vision_goggles:2.0.0`** (rama `refactor/vision-core-split`).

---

## 1. Vision Tactical: IR & Ballistics (`main`)

Repositorio: [Vision-Tactical-IR-Ballistics](https://github.com/ItsRealPerson/Vision-Tactical-IR-Ballistics)

Contra-óptica, granadas tácticas, sigilo térmico y miras TaCZ impulsados por los motores de humo 3D e iluminación dinámica de `vision_core`.

| Característica | Detalles |
| :--- | :--- |
| **Granada de Humo Volumétrico 3D IR** | Delegada a `vision_core:2.0.0` (`CoreSmokeSimulator`). Cortina táctica estilo CS2 de ~11–12 bloques con núcleo 100% opaco, estela anclada al mundo, ignición tras aterrizar + fusible aéreo de 5s, lightmap real de Minecraft (compatible con *True Darkness*), render `AFTER_WEATHER` y oclusión térmica/visual. |
| **Flashbang Anti-NVG** | Detonación de 30m que atraviesa y rompe cristales, con comprobación direccional de FOV para glare/ceguera y sobrecarga NVG. |
| **Granada EMP** | Induce interferencia progresiva de cortocircuito en las gafas (`setExternalShortCircuitIntensity`) sin apagarlas por completo. |
| **Barras Químicas IR Adhesivas** | 60s de luz IR visible solo con NVG; se adhieren a superficies a la altura de impacto con iluminación IR en tiempo real. |
| **Capa Térmica Anti-FLIR** | Oculta la firma de calor en Visión Térmica (slot de Pechera o Back en Curios/Accessories). |
| **Miras TaCZ y Linterna de Arma** | Gunpack incluido `vision_tactical_ir_pack` (**Mira NVG AN/PVS-30**, **Mira FLIR AN/PAS-13G**, **Supresor Anti-Glare SOCOM556-RC2**) + ciclo de modos de linterna de arma con **`Shift + H`**. |
| **Configuración In-Game (Cloth Config)** | Ajusta duración y escala del humo y parámetros tácticos directamente desde el juego. |

---

## 2. Vision Tactical: EagleEye & Drones (`master`)

Repositorio: [Vision-Tactical-EagleEye-Drones](https://github.com/ItsRealPerson/Vision-Tactical-EagleEye-Drones)

Vigilancia ISR, redes CCTV remotas, enlace de datos AR Lattice OS y micro-drones FPV/UGV impulsados por el motor CCTV remoto de `vision_core`.

| Característica | Detalles |
| :--- | :--- |
| **Motor CCTV Remoto** | Delegado a `vision_core:2.0.0` (`CoreFeedManager`, `RemoteSceneRenderer`, `RemoteSceneCodec`). Soporta hasta **16 cámaras remotas simultáneas** con ciclado determinista, compatibilidad con Embeddium/Sodium e Iris/Oculus, y `CameraAccessor` con puesta a cero de `eyeHeight` en captura nativa. |
| **Cámaras Destructibles y Reparación** | Las cámaras tácticas pueden ser dañadas por proyectiles y disparos de TaCZ, muestran estado `CÁMARA DAÑADA` fiable (leyendo el `BlockState` vivo del cliente) y se reparan in-situ. Las cámaras de pared alinean su lente hacia afuera para evitar auto-oclusión. |
| **Base Monitor y Pantallas Multibloque** | Las pantallas CCTV multibloque requieren una estación **Base Monitor** cercana para operar. El Base Monitor permite enlaces RF (`VER`) a UAV y UGV hasta **256m** (ampliable con **Mástiles Repetidores RF**). |
| **Drones FPV Autónomos y UGV** | Enlace FPV sin caída de FPS (`V`), auto-hover (`H`), override térmico y exclusión térmica mecánica (drones/UGV no emiten calor biológico). Cargas útiles: **Recon**, **EMP**, **HE**, **Drop** y **Captura con Red**. |
| **Infraestructura Táctica** | **Base de Carga (Dock Pad)** con RTH automático, **Inhibidor RF (Jammer)**, **Mástil Repetidor RF**, **Maletín de Dron** y **Puente Lua de Lattice**. |

---

## Resumen de Dependencias

- **Obligatorias:** `vision_core` (`>= 2.0.0`), `vision_goggles` (`>= 2.0.0`), Architectury API (`>= 9.2.14`), GeckoLib 4 (`>= 4.4`), Cloth Config y Curios (Forge) / Fabric API + Accessories (Fabric).
- **Opcionales:** TaCZ (miras/supresor IR y daño balístico a cámaras), Embeddium/Sodium, Iris/Oculus.
