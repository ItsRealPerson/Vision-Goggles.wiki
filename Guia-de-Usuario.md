🌐 **Español** | [English](User-Guide)

# Vision Goggles — Guía de Usuario (v2.0.0)

Bienvenido a la guía completa para jugadores de **Vision Goggles v2.0.0** para Minecraft **1.20.1** (`Forge` y `Fabric`).

> **Referencia dentro del juego:** Puedes craftear el **Manual Táctico de Campo** (`Libro + Panel de Cristal + Pepita de Hierro`) en cualquier momento para consultar todas las gafas, módulos, modos de linterna y controles directamente en el juego en 16 idiomas.

### Índice Rápido
1. [Instalación y Requisitos](#1-instalación-y-requisitos) · 2. [Familia de Gafas](#2-familia-de-gafas) · 3. [Módulos](#3-módulos-10-módulos-activos-de-hardware-y-utilidad) · 4. [Linterna Táctica](#4-linterna-táctica-y-modos-de-haz) · 5. [Estación de Modificación](#5-estación-de-modificación-banco-de-trabajo-3d) · 6. [Baterías](#6-baterías-y-gestión-de-energía) · 7. [Controles](#7-controles-y-teclas) · 8. [Compatibilidad](#8-compatibilidad-sodium-embeddium-xenon-iris-y-oculus) · 9. [Configuración](#9-configuración) · 10. [Flujos Prácticos y Presets `/vglights`](#10-flujos-prácticos-y-presets-vglights)

---

## 1. Instalación y Requisitos

| Requisito | Forge `1.20.1` | Fabric `1.20.1` |
|---|---|---|
| **Java** | Java 17 | Java 17 |
| **Cargador (Loader)** | Minecraft Forge `1.20.1` | Fabric Loader + Fabric API `1.20.1` |
| **Dependencias Obligatorias** | Architectury API, Cloth Config, GeckoLib 4, **Curios API** | Architectury API, Cloth Config, GeckoLib 4, **Accessories** |
| **Integraciones Opcionales** | JEI, Embeddium / Xenon / Rubidium, Oculus | JEI, Sodium, Iris |

1. Coloca las dependencias obligatorias de tu cargador en la carpeta `mods/`.
2. Añade los `.jar` de **Vision Core `2.0.0`** (en compilaciones de la rama `refactor/vision-core-split`) y **Vision Goggles `2.0.0`** correspondientes (`forge` o `fabric`) en `mods/`.
3. Inicia Minecraft `1.20.1`. Consulta **[Addons Oficiales](Addons-Oficiales)** para **IR & Ballistics** y **EagleEye & Drones**.

---

## 2. Familia de Gafas

Las 6 gafas y la Linterna Táctica se ensamblan pieza por pieza en la **Estación de Modificación** (ya no en la mesa de crafteo vanilla). Mantén **Clic Derecho** con las gafas en la mano para equiparlas con animación 3D, o colócalas directamente en el slot de **Casco** o en el slot de cabeza de **Curios / Accessories**.

| Gafas | Batería Base | Rol y Características Principales |
|---|---|---|
| **Gafas de Visión Nocturna (`NVG`)** | `6000` ticks (5 min) | Amplificación de fósforo 100% cliente (sin iconos ni partículas de poción), persistencia P43, deslumbramiento por sol/explosiones/fogonazos de armas y auto-gating DSP. |
| **Gafas Térmicas (`FLIR`)** | `9000` ticks (7.5 min) | Máscara FBO aislada `ThermalMask` con oclusión por profundidad, paleta de calor Ironbow, gradientes 3D, firmas de bloques calientes/criogénicos y aislamiento térmico por tiers en armaduras Vanilla. |
| **Gafas Biométricas** | `4500` ticks (3.75 min) | Escáner AR en 2 niveles hasta `32m` (`18m–10m` bajo el agua): marco IFF + vida en periferia; marco reforzado Cian/Oro con distancia, mini-iconos de arma/armadura y Vector de Apuntado (`[! AIM !]`) al mirar directo o marcar con `G`. |
| **Gafas Hidro (`HYDRO`)** | `6000` ticks (5 min) | Visión subacuática escalada por profundidad (`140m` en superficie `Y>=56` hasta `24m` en `Y<=-40`), **Rebreather Táctico 2× O2**, **Propulsión Hidrodinámica +20%** y **Minado Subacuático** sin penalización (con consumo extra de batería bajo el agua). |
| **Gafas Modulares** | `6000` ticks (5 min) | Chasis personalizable con **2 ranuras de módulos** (configurable). Permite combinar modos de visión, pods tácticos y chips Lua programables. |
| **Gafas Pro Modulares** | `6000` ticks (5 min) | Chasis táctico avanzado en obsidiana mate y titanio oscuro con **4 ranuras de módulos** (configurable) y placas blindadas. Mejorar `Modulares → Pro Modulares` conserva todos los módulos NBT instalados. |

> **Cortocircuito por Agua:** Sumergir los ojos en agua con **Visión Nocturna** o **Térmica** activas provoca `2.0s` (`40` ticks) de parpadeo electrónico antes de apagarse automáticamente. El modo **Hidro** es resistente al agua y no se ve afectado.

---

## 3. Módulos (10 Módulos Activos de Hardware y Utilidad)

Instala o extrae módulos limpiamente desde la pestaña *Modificar / Reparar* de la **Estación de Modificación**. Cada módulo instalado aparece dinámicamente en 3D sobre las gafas Modulares y Pro Modulares.

### Módulos de Visión
- **Módulo NVG** (`nvg_module`): Añade el modo Visión Nocturna.
- **Módulo Térmico** (`thermal_module`): Añade el modo Visión Térmica FLIR.
- **Módulo Hidro** (`hydro_module`): Añade el modo Visión Hidro y su suite submarina.
- **Módulo Biométrico** (`bio_module`): Añade el modo Biométrico con fijado de objetivos AR.

### Módulos de Utilidad y Tácticos
- **Módulo de Zoom** (`zoom_module`): Desbloquea el zoom óptico continuo (`1.0x – 8.0x`) con `V` + Rueda del ratón, y bloqueo de zoom `2.5x` en la Rueda Radial.
- **Módulo Solar** (`solar_module`): Recarga la batería automáticamente de día bajo cielo abierto (`1.5` batería/seg por defecto, escalado según la durabilidad de las gafas).
- **Módulo de Expansión de Batería** (`battery_expansion_module`): Multiplica la capacidad máxima de batería por `1.5×` (configurable).
- **Módulo de Sonar** (`sonar_module`): Radar acústico con 3 filtros (*Todos*, *Jugadores*, *No-Muertos*) y proyección 3D de ecos (`[ECHO Xm]`) a través de paredes.
- **Módulo de Linterna** (`flashlight_module`): Pod de linterna lateral acoplado al casco que funciona de forma independiente al modo de visión de las gafas.
- **Módulo Programable** (`programmable_module`): Cartucho LuaJ 3.0.1 en el riel izquierdo que se graba mediante un **Script de Instalación** (`installation_script`) para ejecutar scripts personalizados de HUD/AR/Shaders.

---

## 4. Linterna Táctica y Modos de Haz

La **Linterna Táctica** (`tactical_flashlight`) puede llevarse en la **Mano Principal**, **Mano Secundaria** o equipada en el **slot `body` (torso) de Curios / Accessories** para iluminar con las manos libres. También puedes usar el **Módulo de Linterna** montado en gafas modulares.

| Modo | Alcance | Perfil del Haz | Efecto Especial y Glare NVG |
|---|---|---|---|
| **Focalizado (`Focused`)** | `52m` | Haz estrecho de largo alcance | Alto deslumbramiento NVG (`2.0`) — ideal para detección lejana. |
| **Amplio (`Wide`)** | `32m` | Haz abierto de alcance medio | Deslumbramiento NVG medio (`1.0`) — iluminación equilibrada. |
| **Cercano (`Close`)** | `18m` | Muy amplio y brillante a corta distancia | Bajo deslumbramiento a distancia (`0.6`) — combate cercano e interiores. |
| **Estrobo (`10 Hz`)** | `30m` | Pulso táctico rápido a `10 Hz` | Aplica **Lentitud II** a mobs hostiles y frena la detonación de **Creepers** en `24` bloques; genera destellos desorientadores contra NVG. |

> **Realismo Térmico:** Los haces de luz visible se suprimen automáticamente mientras la **Visión Térmica (`FLIR`)** está activa y se reanudan al cambiar de modo.

---

## 5. Estación de Modificación (Banco de Trabajo 3D)

Craftea y coloca la **Estación de Modificación** (`modification_station`) para fabricar y mantener todo el equipo táctico. Su interfaz acoplada a la izquierda en 2 pestañas mantiene visible el tapete de corte 3D:

1. **Pestaña Ensamblar**:
   - Selecciona cualquiera de los 7 planos principales (más planos paginados de addons externos).
   - **Clic Izquierdo** en un ingrediente para colocar 1 pieza sobre el tapete 3D; **Clic Derecho** para retirar 1.
   - Pulsa **Ensamblar** para ver la construcción 3D en 3 etapas de `3.0s` (chasis neutro → encaje del lente → giro `360°` de las gafas terminadas).
2. **Pestaña Modificar / Reparar**:
   - **Instalar Módulos / Grabar Scripts Lua**: Combina gafas + módulo (o Script de Instalación) conservando todos los datos NBT previos.
   - **Extraer Módulos**: Retira módulos instalados limpiamente sin destruir las gafas.
   - **Reparar Durabilidad (0 XP)**: Repara con **Piezas Eléctricas** (`+35%`) o un **Marco Táctico** (`100%`). Por debajo del `30%` de durabilidad aparecen grietas progresivas en el lente (`cracked_lens.png`) y disminuye la eficiencia solar.

---

## 6. Baterías y Gestión de Energía

- **Protección de Warmup:** Al bajar el visor o equipar las gafas existe una ventana de calentamiento de `16` ticks (`0.8s`) sin consumo de batería hasta que el visor está completamente bajado.
- **Recarga Inteligente:** Mantén pulsada `N` para abrir la **Rueda Radial Táctica** y usar **Recarga Inteligente de Batería**, consumiendo **Baterías NVG** (`nvg_battery`) o ítems de batería extra configurados (por defecto: Lingote de Hierro `10%`, Lingote de Cobre `25%`) desde cualquier lugar del inventario.
- **Desgaste por Daño:** Un `25%` del daño recibido (configurable) se transfiere a la durabilidad de las gafas equipadas.

---

## 7. Controles y Teclas

Todas las teclas se pueden reasignar en **Controles → Vision Goggles**.

| Tecla / Acción | Función |
|---|---|
| `N` *(Toque rápido)* | Subir / bajar el visor de las gafas (encender/apagar visión) |
| `N` *(Mantener)* | Abrir **Rueda Radial Táctica** (cambiar modo de visión, bloquear zoom `2.5x`, alternar linterna, filtro de sonar, recarga inteligente) |
| `V` + Rueda del ratón | Zoom óptico continuo (`1.0x – 8.0x`, requiere Módulo de Zoom) |
| `L` | Encender / apagar Linterna Táctica (mano/torso) o Módulo de Linterna |
| `K` | Cambiar modo de haz de linterna (*Focalizado / Amplio / Cercano / Estrobo*) |
| `G` | Marcar / desmarcar objetivo en **AR Biométrico** (`Shift + G` o pulsar `G` al vacío limpia las marcas) |
| `Clic Derecho` *(Mantener)* | Equipar gafas desde la mano con animación 3D |

---

## 8. Compatibilidad (Sodium, Embeddium, Xenon, Iris y Oculus)

- **Sodium `0.5` / `0.6`, Embeddium, Xenon y Rubidium:** Soporte nativo completo para focos dinámicos, cookie óptica, haces volumétricos y sombras de terreno en tiempo real.
- **JEI (Just Enough Items):** Categorías dedicadas de *Ensamblaje* y *Modificación* con vista previa NBT en vivo.
- **Shaderpacks de Iris / Oculus:**
  - Los modos de visión (`NVG`, `Térmico`, `Biométrico`, `Hidro`) detectan automáticamente shaderpacks activos (`IrisCompat`) aplicando bypasses seguros contra crashes y suavizado `3×3` anti-TAA en modo Térmico.
  - **Limitaciones:** Con un shaderpack de Iris/Oculus activo, las incompatibilidades no afectan solo a la **Linterna / iluminación dinámica** (focos y sombras world-space), sino también al **humo volumétrico 3D de las granadas** (`IR & Ballistics` / `vision_core`) y al **shader/visor del dron UAV y del UGV** (`EagleEye & Drones`).

---

## 9. Configuración

La configuración se divide en **Visuales de Cliente** (local) y **Balance de Servidor** (sincronizado automáticamente al cliente mediante `ConfigSyncPacket`), editable desde **Cloth Config** o los archivos JSON en `config/`:

- **Config de Cliente:** Tema de color de fósforo NVG (*Verde*, *Blanco*, *Cian*), mostrar coordenadas, saturación, contador de oxígeno y aviso de durabilidad baja.
- **Config Común / Servidor:** Duración de batería por modo, `batteryDrainMultiplier`, `batteryStandbyDrain`, `batteryExpansionMultiplier`, `solarChargeRate`, `extraBatteryItems`, `gogglesDurability`, `damageTransferRatio`, alcance/intensidad de glare NVG, `maxSimultaneousFlashlights` y ranuras `modularMaxModules` (`2`) / `proModularMaxModules` (`4`).

---

## 10. Flujos Prácticos y Presets `/vglights`

### Flujo A: Tus Primeros 5 Minutos (Del Banco a Gafas Pro Modulares)
1. Craftea y coloca la **Estación de Modificación** (`modification_station`).
2. Abre la pestaña **Ensamblar**, selecciona **Gafas Modulares**, haz **Clic Izquierdo** en cada ingrediente para colocarlo en el tapete 3D y pulsa **Ensamblar** (animación de `3.0s`).
3. Cambia a la pestaña **Modificar / Reparar** e instala un **Módulo NVG** + **Módulo de Linterna** (o **Módulo de Zoom**).
4. Mantén **Clic Derecho** para equipar las gafas, toca **`N`** para bajar el visor y mantén **`N`** para abrir la **Rueda Radial Táctica** y alternar modos o usar la **Recarga Inteligente**.
5. Más adelante, mejora **Gafas Modulares → Gafas Pro Modulares** en la Estación para desbloquear **4 ranuras de módulos** conservando todos los módulos NBT instalados.

### Flujo B: Probar e Inspeccionar Luces Dinámicas con `/vglights`
`vision_core` incluye el comando cliente `/vglights <cantidad> [modo]` (`0` a `128` focos simultáneos, hasta 24 conos volumétricos y atlas de sombras PCF 4×4):

| Comando Preset | Patrón Visual | Uso Recomendado |
| :--- | :--- | :--- |
| `/vglights 16 grid` | Cuadrícula aérea `4×4` con colores contrastados | Comprobar nitidez de sombras y separación cromática |
| `/vglights 12 sweep` | Torres de reflectores giratorios (`32m` de alcance) | Probar sombras dinámicas y haces volumétricos |
| `/vglights 24 concert` | Focos neón cruzados hacia el cielo desde el suelo | Demostración nocturna de haces volumétricos |
| `/vglights 16 convoy` | Convoy orbital de vehículos con doble faro (`24m`) | Probar interpolación de faros de vehículos en movimiento |
| `/vglights 12 ring` | Anillo perimetral de focos alrededor del jugador | Comprobación rápida de iluminación 360° |
| `/vglights 32 random` | Focos aleatorios deterministas (`12–24m`) | Prueba de estrés para GPU / Embeddium / Sodium |
| `/vglights 0` | Apaga todos los focos de prueba | Limpiar la escena al instante |
