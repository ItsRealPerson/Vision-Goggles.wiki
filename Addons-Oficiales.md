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
| **Configuración In-Game (Cloth Config)** | Ajusta duración del humo (`smokeDurationSeconds`, `3–120s`, por defecto `16s`) y escala de la nube (`smokeCloudScale`, `0.75–1.50`, por defecto `1.0`) desde el juego o en `config/vision_tactical_ir_ballistics.json`. |

### Guía Paso a Paso: Combo Humo IR + Flashbang + Térmica
1. **Rompe la Línea de Visión Visual y Térmica:** Lanza una **Granada de Humo IR** a un paso estrecho. Al aterrizar (o tras el fusible aéreo de `5s`), despliega una cortina densa estilo CS2 de ~11–12 bloques que bloquea **tanto** la vista normal como la **Visión Térmica** (`isOccludedBySmoke`).
2. **Desorienta a Defensores con NVG:** Lanza una **Flashbang Anti-NVG** a través de ventanas (explosión de `30m` que rompe cristales). Quien mire hacia la detonación con NVG activo sufrirá glare direccional severo y ceguera.
3. **Interfiere Electrónica o Flanquea Invisible:** Usa una **Granada EMP** para provocar cortocircuito progresivo (`setExternalShortCircuitIntensity`) sin apagar las gafas enemigas, o equipa la **Capa Térmica Anti-FLIR** (Pechera o slot Back de Curios/Accessories) para ocultar tu calor al flanquear.
4. **Operaciones Nocturnas con TaCZ:** Equipa la mira **AN/PVS-30** (NVG) o **AN/PAS-13G** (FLIR) + el supresor anti-glare **SOCOM556-RC2**, cambia los modos de linterna de arma con **`Shift + H`** y marca rutas seguras con **Barras Químicas IR Adhesivas** (`60s` visibles solo con NVG).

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

### Guía Paso a Paso 1: Montar un Muro CCTV Multibloque y Reparar Cámaras
1. **Coloca el Base Monitor:** Instala una consola **Base Monitor** en tu sala de control. Gestiona tu frecuencia RF de 4 dígitos y alimenta las pantallas cercanas.
2. **Construye el Muro de Pantallas:** Coloca **Pantallas Tácticas** juntas en una pared cerca del Base Monitor: las pantallas desbloqueadas adyacentes se fusionan automáticamente en un gran muro multibloque y heredan la frecuencia del monitor.
   - *Consejo:* **Shift + Colocar** crea una pantalla aislada `1×1`; **Shift + Clic Derecho** bloquea/desbloquea la fusión; **Clic Derecho** alterna la cámara fijada (hasta **16 feeds simultáneos**).
3. **Empareja Cámaras Tácticas:** Inicia una **sesión de emparejamiento de 20 segundos** en el Base Monitor y haz **Clic Derecho** en cada **Cámara Táctica** (pared, suelo o techo) para vincularla a esa frecuencia RF de 4 dígitos (o enlaza una cámara directa con un **Controlador Lattice**).
4. **Repara una Cámara Dañada In-Situ:** Si un enemigo dispara a una cámara con proyectiles o armas TaCZ, el monitor mostrará **`CÁMARA DAÑADA`**. Acércate a la cámara y haz **Clic Derecho** con un **Lingote de Hierro**, **Lingote de Cobre** o **Redstone** para repararla al instante sin romperla ni volver a emparejarla.

### Guía Paso a Paso 2: Operaciones UAV / UGV de Largo Alcance (`VER` hasta 256m)
1. **Despliega y Enlaza:** Despliega un **Dron Táctico (UAV)** o **UGV** (el enlace portátil directo alcanza **`128m`**).
2. **Amplía a 256m con el Base Monitor:** Abre el **Base Monitor** y pulsa **`VER`** (`VIEW`) sobre cualquier UAV/UGV activo para obtener enlace RF directo de hasta **`256m`**.
3. **Supera Colinas con Repetidores RF:** Coloca **Mástiles Repetidores RF** en zonas elevadas (saltos de **`128m`**) para evitar pérdidas de señal por terreno.
4. **Vuela y Recarga:** Entra en vista FPV sin pérdida de FPS con **`V`**, fija altura con Auto-Hover (**`H`**), alterna térmica si lo necesitas y regresa a una **Base de Carga (Dock Pad)** para recarga automática RTH.

---

## Resumen de Dependencias

- **Obligatorias:** `vision_core` (`>= 2.0.0`), `vision_goggles` (`>= 2.0.0`), Architectury API (`>= 9.2.14`), GeckoLib 4 (`>= 4.4`), Cloth Config y Curios (Forge) / Fabric API + Accessories (Fabric).
- **Opcionales:** TaCZ (miras/supresor IR y daño balístico a cámaras), Embeddium/Sodium, Iris/Oculus.

> [!WARNING]
> **Oculus / Iris Shaders:** Con un shaderpack activo existen problemas no solo con la **linterna/iluminación dinámica**, sino también con el **humo volumétrico 3D de las granadas** (`IR & Ballistics` / `vision_core`) y el **shader/visor del dron UAV y del UGV** (`EagleEye & Drones`).
