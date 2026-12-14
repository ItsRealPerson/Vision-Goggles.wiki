🌐 **Español** | [English](Lua-Scripting)

# Guía de Scripts Lua

**Vision Goggles** integra un motor **LuaJ 3.0.1** en sandbox (`LuaScriptEngine`) que permite a jugadores, creadores de modpacks y desarrolladores de addons programar superposiciones HUD, radares AR de entidades, controladores de uniforms para shaders y paletas térmicas personalizadas en archivos `.lua`, sin necesidad de compilar Java.

### Índice Rápido
1. [Crear, Instalar y Recargar Scripts](#1-crear-instalar-y-recargar-scripts) (incluye flujo **`/vg upload` en Servidor**)
2. [Estructura del Módulo y Callbacks](#2-estructura-del-módulo-y-metadatos)
3. [Límites de Cuota y Sandbox](#3-límites-de-cuota-y-sandbox)
4. [Referencia Completa de la API Lua](#4-referencia-completa-de-la-api-lua) (`hud`, `world`, `player`, `sound`, `goggles`, `uniforms`)
5. [Ejemplos Listos para Copiar y Pegar](#5-ejemplos-listos-para-copiar-y-pegar) (HUD Mínimo, Marcadores AR `worldToScreen`, Filtro por Modo Térmico, Puente Java)

---

## 1. Crear, Instalar y Recargar Scripts

### Carpeta de Scripts
Coloca tus archivos `.lua` en:
```text
<instancia-minecraft>/config/vision_goggles/modules/
```
En el primer inicio, Vision Goggles genera automáticamente la guía paso a paso (`00_GUIA_PASO_A_PASO.txt`) y 6 scripts de ejemplo incluidos (`01_radar_tactico_360.lua` hasta `06_suite_termica_flir.lua`).

> **Consejo:** Si modificas alguno de los scripts de ejemplo incluidos, agrega `-- [CUSTOM]` (o `-- [USER-CUSTOM]`) en cualquier parte del archivo para evitar que `LuaModuleManager` sobrescriba tus cambios al actualizar el mod.

### Comandos en el Juego
| Comando | Permiso | Descripción |
| :--- | :--- | :--- |
| `/vg reload` | OP (Nivel 2) | Recarga todos los archivos `.lua` de `config/vision_goggles/modules/` en caliente y sincroniza los scripts con todos los jugadores conectados. |
| `/vg upload <archivo.lua>` | OP (Nivel 2, Cliente) | Sube un script `.lua` local (con autocompletado, máx. 64 KB) al servidor, lo valida en sandbox, lo guarda, recarga y sincroniza con todos los jugadores. |
| `/vg list` | Cualquiera | Lista todos los módulos Lua cargados, sus tipos y sus IDs. |
| `/vg folder` | Solo cliente | Abre `config/vision_goggles/modules/` en el explorador de archivos del sistema. |
| `/vg` o `/vg gui` | Cualquiera | Abre la interfaz gráfica del visor de scripts Lua. |

### Sincronización Autoritativa en Multijugador
En servidores multijugador, **el servidor es autoritativo** sobre los scripts Lua activos:
- Al conectarse un jugador (y tras `/vg reload` o `/vg upload`), el servidor envía sus scripts comprimidos con GZIP (`SyncLuaScriptsPacket`, con límite anti zip-bomb de 2 MB totales y 64 KB por script).
- El cliente reemplaza sus módulos activos **solo en memoria** sin sobrescribir su carpeta local; cualquier `.lua` colocado localmente por un jugador sin permisos **no se ejecuta** en el servidor. Al desconectarse, el cliente restaura automáticamente sus scripts locales para un jugador.
- **Consentimiento del cliente (`acceptServerLuaScripts`)**: La opción cliente `acceptServerLuaScripts` (en `config/vision_goggles_client.json`, por defecto `true`) permite rechazar los scripts Lua enviados por servidores remotos cuando se establece en `false`.
- Los administradores (OP nivel 2+) pueden subir scripts desde su cliente con `/vg upload <archivo.lua>`. El servidor valida permisos, sanitización estricta de nombre (`^[a-zA-Z0-9][a-zA-Z0-9._-]{0,60}\.lua$`, anti path-traversal), límite de 64 KB y compilación en sandbox antes de guardar y propagar a todos los jugadores.

### Paso a Paso: Subir y Sincronizar un Script en Servidor Multijugador (`/vg upload`)
1. Ejecuta `/vg folder` dentro del juego para abrir tu carpeta local `config/vision_goggles/modules/`.
2. Crea un archivo nuevo (ej. `mi_hud_tactico.lua`, <= 64 KB, nombre acorde a `^[a-zA-Z0-9][a-zA-Z0-9._-]{0,60}\.lua$`) e incluye `-- [CUSTOM]` al principio.
3. Como administrador (**OP Nivel 2+**), ejecuta:
   ```text
   /vg upload mi_hud_tactico.lua
   ```
   El servidor valida permisos, nombre de archivo, tamaño y sintaxis en el sandbox Lua, lo guarda en su carpeta `config/vision_goggles/modules/`, recarga y propaga el paquete comprimido con GZIP (`SyncLuaScriptsPacket`) a todos los jugadores conectados.
4. Verifica con `/vg list` que el ID de tu módulo aparece registrado en el servidor.
5. Graba un **Script de Instalación** con ese ID en un **Módulo Programable** usando la **Estación de Modificación** e instálalo en unas Gafas Modulares o Pro Modulares.

### Instalación en las Gafas
Un módulo Lua solo se ejecuta cuando:
1. El jugador lleva equipadas unas **Gafas de Visión Modulares** (o **Modulares Pro**) y el visor está **encendido** (con batería > 0).
2. El **Chip Programable** correspondiente al `id` del script está instalado físicamente en las gafas mediante la **Estación de Modificación**.
3. Si `required_module` apunta a un modo de visión de hardware (ej. `"nvg"`, `"thermal"`, `"bio"`, `"hydro"`), ese módulo de hardware también debe estar instalado **y** seleccionado actualmente como modo de visión activo.

---

## 2. Estructura del Módulo y Metadatos

Todo archivo `.lua` debe definir una tabla global llamada `module`:

```lua
module = {
    id = "vision_goggles:mi_hud",       -- ResourceLocation (por defecto: "vision_goggles:custom_<archivo>")
    name = "Mi HUD Táctico",            -- Nombre visible (por defecto: nombre del archivo)
    type = "HUD",                       -- "HUD", "UTILITY" o "VISION_MODE" (por defecto: "UTILITY")
    shader = nil,                       -- Shader PostChain opcional: "nvg", "shaders/post/nvg.json" o "modid:nombre"
    battery_drain = 0.0,                -- Consumo extra de batería opcional (float, por defecto: 0.0)
    required_module = nil,              -- Módulo de hardware requerido opcional (ej. "nvg", "thermal", "bio", "hydro")

    -- Sobrescritura global opcional de ranuras (se aplica al cargar)
    -- modular_slots = 2,
    -- pro_slots = 4,

    onEnable = function(player) end,
    onDisable = function(player) end,
    onTick = function(player, batteryPct) end,
    onRenderHud = function(hud) end,
    onUpdateUniforms = function(player, uniforms) end,
    onThermalColor = function(entityType, isHostile) return nil end,
}
```

### Callbacks del Ciclo de Vida
| Callback | Firma | Cuándo se Ejecuta |
| :--- | :--- | :--- |
| `onEnable` | `function(player)` | Una vez cuando el visor se enciende o el módulo pasa de inactivo a activo. |
| `onDisable` | `function(player)` | Una vez cuando el visor se apaga, se quitan las gafas o se recargan los módulos. |
| `onTick` | `function(player, batteryPct)` | Cada tick del cliente (20 Hz) mientras está activo. `batteryPct` es un número en `[0.0, 1.0]`. |
| `onRenderHud` | `function(hud)` | Cada frame renderizado mientras está activo. Usa las funciones `hud.*` aquí para encolar dibujos. |
| `onUpdateUniforms` | `function(player, uniforms)` | Cada frame cuando un shader de tipo `VISION_MODE` está activo, para enviar uniforms GLSL. |
| `onThermalColor` | `function(entityType, isHostile)` | Durante el renderizado térmico de entidades. Devuelve un color hex (`"#RRGGBB"` / `"#AARRGGBB"`), un entero ARGB o `nil` para mantener la paleta por defecto. |

---

## 3. Límites de Cuota y Sandbox

Para mantener Minecraft seguro y fluido, `LuaScriptEngine` aplica restricciones estrictas:

- **Cuota de Instrucciones:** Cada carga de script y cada ejecución de callback tiene un límite de **`100,000` instrucciones de la VM Lua** (`SandboxedDebugLib.MAX_INSTRUCTIONS`). Superarlo lanza `ScriptQuotaExceededError` para evitar bucles infinitos o congelamientos.
- **Límite de Comandos HUD:** Máximo **`1,000` comandos de dibujo por frame** (`LuaHudCanvas.MAX_FRAME_COMMANDS`) entre todos los scripts activos.
- **Globales y Funciones Deshabilitados:** `luajava`, `package`, `require`, `io`, `loadfile`, `dofile`, `load`, `loadstring`, `debug`, `coroutine`, `collectgarbage` y `string.dump` se anulan (`nil`).
- **Tabla `os` Segura:** Solo se exponen `os.clock`, `os.time`, `os.difftime` y `os.date`.
- **Límites de Patrones y Cadenas (anti-ReDoS / anti-OOM):**
  - `string.find` / `match` / `gmatch` / `gsub`: sujeto máximo **`128` caracteres** (`MAX_PATTERN_SUBJECT = 128`), patrón máximo **`32` caracteres** (`MAX_PATTERN_LENGTH = 32`), y máximo **`2` cuantificadores** por patrón (`MAX_PATTERN_QUANTIFIERS = 2`; por ejemplo, patrones complejos con múltiples cuantificadores como `(%d+)-(%d+)` son rechazados).
  - `string.rep`: salida máxima de **`64 KB`**.
- **`string.format` Parcheado y Acotado:** El `string.format` original de LuaJ 3.0.1 ignora la precisión decimal (ej. `%.0f`). Vision Goggles lo reemplaza con un formateador `Locale.ROOT` para que `%.0f`, `%.1f`, `%02d`, etc. funcionen con precisión exacta, con ancho y precisión acotados a **`<= 99`**.
- **Consentimiento en Multijugador (`acceptServerLuaScripts`):** Los clientes pueden desactivar la ejecución de scripts enviados por servidores remotos poniendo `acceptServerLuaScripts = false` en la configuración cliente.
- **Limitación de Logs de Error:** Los errores en tiempo de ejecución dentro de callbacks se registran en `latest.log` como máximo una vez cada 5 segundos por módulo.

---

## 4. Referencia Completa de la API Lua

### Funciones Globales
| Función | Retorno | Descripción |
| :--- | :--- | :--- |
| `getTime()` | `number` | Tiempo actual del mundo cliente en **segundos** (`(gameTime + partialTick) / 20.0`), o segundos epoch en servidor. |
| `printLog(msg)` | `nil` | Imprime `[Vision Goggles Lua] <msg>` en el log de Minecraft. |

---

### `hud` — Lienzo de Dibujo HUD
Todos los colores aceptan cadenas hexadecimales `#RRGGBB` (opaco) o `#AARRGGBB` (con transparencia alfa).

| Función | Parámetros | Descripción |
| :--- | :--- | :--- |
| `hud.getWidth()` | — | Ancho actual de la pantalla escalada por GUI en píxeles. |
| `hud.getHeight()` | — | Alto actual de la pantalla escalada por GUI en píxeles. |
| `hud.getTextWidth(text [, scale])` | `string, number` | Ancho en píxeles de `text` con escala opcional `scale` (por defecto `1.0`). |
| `hud.drawText(x, y, text [, color, scale])` | `int, int, string, string, number` | Dibuja texto sin sombra. Por defecto: `color="#00FF00"`, `scale=1.0`. |
| `hud.drawRect(x, y, w, h [, color])` | `int, int, int, int, string` | Dibuja un rectángulo relleno. Por defecto: `color="#FFFFFF"`. |
| `hud.drawProgressBar(x, y, w, h, progress [, color])` | `int, int, int, int, number, string` | Dibuja una barra con fondo oscuro translúcido y relleno (`progress` acotado a `0.0..1.0`). Por defecto: `color="#00FF88"`. |
| `hud.drawLine(x1, y1, x2, y2 [, color])` | `int, int, int, int, string` | Dibuja una línea de 1px entre dos puntos de pantalla. Por defecto: `color="#FFFFFF"`. |
| `hud.drawCircle(cx, cy, radius [, color])` | `int, int, int, string` | Dibuja un contorno circular de 32 segmentos (`radius` acotado a `1..512`). Por defecto: `color="#FFFFFF"`. |
| `hud.drawDisc(cx, cy, radius [, color])` | `int, int, int, string` | Dibuja un círculo relleno de 32 segmentos (`radius` acotado a `1..512`). Por defecto: `color="#FFFFFF"`. |
| `hud.showAlert(text [, color, durationSec])` | `string, string, number` | Muestra un banner de alerta táctica parpadeante en la parte superior central. Por defecto: `color="#FF3333"`, `durationSec=2.5`. |

---

### `world` — Escáner de Mundo y Entidades
| Función | Retorno | Descripción |
| :--- | :--- | :--- |
| `world.getTargetEntity([range, throughWalls])` | `table \| nil` | Lanza un raycast buscando una `LivingEntity` bajo la mira. `range` acotado a `1..64` (por defecto `30`), `throughWalls` por defecto `false`. |
| `world.getEntitiesInRadius([radius])` | `table[]` | Devuelve un arreglo indexado desde 1 con todas las `LivingEntity` en `radius` bloques (acotado a `1..64`, por defecto `16`), excluyendo al jugador local. |
| `world.worldToScreen(x, y, z)` | `table \| nil` | Proyecta coordenadas 3D del mundo a coordenadas 2D de pantalla GUI. Devuelve `{ x, y, visible, behind, distance }`. |
| `world.raycastBlock([range])` | `table \| nil` | Raycast hacia un bloque (acotado a `1..64`, por defecto `10`). Devuelve `{ id, name, x, y, z, light_level, can_see_sky, distance }`. |
| `world.getBlock(x, y, z)` | `string` | Devuelve el ID de registro del bloque (ej. `"minecraft:stone"`) en `(x, y, z)`, o `"minecraft:air"` si no está cargado. |
| `world.getLightAt(x, y, z)` | `int` | Devuelve el nivel de luz (`0..15`) en `(x, y, z)`. |
| `world.getLightAtPlayer()` | `int` | Devuelve el nivel de luz (`0..15`) en la posición del jugador. |
| `world.scanBlocks(radius, blockIds [, maxResults])` | `table[]` | Escanea una esfera de `radius` (`1..16`, por defecto `12`) buscando IDs de bloques (`{"minecraft:diamond_ore", ...}` o `{["minecraft:diamond_ore"]=true}`), devolviendo hasta `maxResults` (`1..32`, por defecto `12`) resultados ordenados por distancia: `{ id, x, y, z, distance }`. |
| `world.getProjectilesInRadius([radius])` | `table[]` | Escanea proyectiles en el aire no propios dentro de `radius` (`1..48`, por defecto `24`). Devuelve `{ type, x, y, z, vx, vy, vz, distance, approaching }`. |
| `world.isRaining()` | `boolean` | `true` si está lloviendo. |
| `world.isThundering()` | `boolean` | `true` si hay tormenta eléctrica. |
| `world.getTimeOfDay()` | `number` | Hora actual del día en ticks (`0..23999`). |

#### Campos de Entidad (`getTargetEntity` / `getEntitiesInRadius`)
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `name` | `string` | Nombre visible localizado de la entidad. |
| `type` | `string` | ID de registro (ej. `"minecraft:zombie"`). |
| `health`, `max_health` | `number` | Vida actual y máxima (redondeadas a 0.1). |
| `armor` | `int` | Valor de armadura de la entidad. |
| `x`, `y`, `z` | `number` | Posición 3D interpolada por frame (pies). |
| `eye_y`, `height` | `number` | Coordenada Y interpolada de los ojos y altura de la hitbox. |
| `pitch`, `yaw` | `number` | Ángulos de rotación de la entidad. |
| `distance` | `number` | Distancia al jugador en bloques (redondeada a 0.1). |
| `is_hostile` | `boolean` | `true` para monstruos / entidades `Enemy`. |
| `is_player` | `boolean` | `true` si la entidad es un jugador. |
| `is_undead` | `boolean` | `true` si pertenece a `MobType.UNDEAD`. |
| `emits_heat` | `boolean` | `true` si la entidad emite firma térmica (excluye entidades frías o invisibles). |
| `thermal_visible` | `boolean` | `true` si `emits_heat` es verdadero **y** la entidad tiene línea de visión térmica despejada desde la cámara (`heat > 0.11`). |

---

### `player` — Estado del Jugador y las Gafas
| Categoría | Funciones |
| :--- | :--- |
| **Posición y Movimiento** | `getX()`, `getY()`, `getZ()`, `getYaw()`, `getPitch()`, `getSpeed()` (bloques/seg horizontal), `onGround()`, `isSprinting()`, `isCrouching()`, `isFlying()`, `isInWater()` |
| **Vitales y Efectos** | `getHealth()`, `getMaxHealth()`, `getAbsorption()`, `getArmor()`, `getArmorDurabilityPct()` (`0.0..1.0` o `-1` si no lleva), `getFoodLevel()`, `getSaturation()`, `getOxygen()` (`0..100`), `getEffects()` (lista de `{ id, name, amplifier, duration, is_beneficial }`) |
| **Entorno** | `getBiome()` (ID de registro), `getDimension()` (`"overworld"`, `"the_nether"`, `"the_end"`), `getLightLevel()`, `isDay()` |
| **Hardware de Gafas** | `hasGoggles()`, `isGogglesActive()`, `getBattery()` (`0.0..1.0`), `getGogglesType()`, `isProGoggles()`, `getMaxModules()`, `hasModule(id)`, `getInstalledModules()` (lista de strings), `getSonarMode()` (`int`) |

---

### `sound`, `goggles` y `uniforms`
- **`sound.play(soundId [, pitch, volume])`** — Reproduce cualquier `SoundEvent` registrado (ej. `"minecraft:block.note_block.hat"`).
- **`sound.playBeep([pitch])`** — Reproduce el pitido táctico de Vision Goggles.
- **`sound.playAlert()`** — Reproduce una alerta sonora aguda.
- **`sound.playClick()`** — Reproduce un clic de interfaz.
- **`goggles.getMaxModules(type)` / `goggles.setMaxModules(type, count)`** — Consulta o modifica las ranuras máximas (`type` = `"modular"` o `"pro"`). `setMaxModules` aplica el cambio **solo en memoria** fuera de modo autoritativo (no invoca `ModConfig.save()`).
- **`uniforms` (en `onUpdateUniforms(player, uniforms)`)**:
  - `uniforms.setFloat(name, val)`
  - `uniforms.setVec2(name, x, y)`
  - `uniforms.setVec3(name, r, g, b)`
  - `uniforms.setVec4(name, r, g, b, a)`

---

## 5. Ejemplos Listos para Copiar y Pegar

### Ejemplo 1: HUD Táctico Mínimo (Brújula, Batería y Alerta de Batería Baja)
```lua
-- [CUSTOM]
local avisoBateriaBaja = false

module = {
    id = "vision_goggles:compass_battery_hud",
    name = "HUD Brújula y Batería",
    type = "HUD",

    onTick = function(player, batteryPct)
        if batteryPct < 0.15 and not avisoBateriaBaja then
            avisoBateriaBaja = true
            sound.playAlert()
            hud.showAlert("BATERÍA BAJA (< 15%)", "#FF3333", 2.5)
        elseif batteryPct >= 0.20 then
            avisoBateriaBaja = false
        end
    end,

    onRenderHud = function(hud)
        local w = hud.getWidth()
        local yaw = (player.getYaw() % 360 + 360) % 360
        local dirs = { "S", "SO", "O", "NO", "N", "NE", "E", "SE" }
        local idx = math.floor(((yaw + 22.5) % 360) / 45) + 1
        local heading = string.format("%s %03.0f°", dirs[idx], yaw)

        local tw = hud.getTextWidth(heading, 1.0)
        hud.drawRect((w - tw) / 2 - 6, 8, tw + 12, 14, "#88000000")
        hud.drawText((w - tw) / 2, 11, heading, "#00FF88", 1.0)

        -- Barra de batería en la esquina superior derecha
        local bat = player.getBattery()
        local barColor = bat > 0.25 and "#00FF88" or "#FF3333"
        local bx = w - 90
        hud.drawText(bx, 8, string.format("BAT %.0f%%", bat * 100), barColor, 0.85)
        hud.drawProgressBar(bx, 18, 80, 5, bat, barColor)
    end
}
```

### Ejemplo 2: Marcador AR de Entidades con `worldToScreen`
```lua
-- [CUSTOM]
module = {
    id = "vision_goggles:ar_entity_markers",
    name = "Marcadores AR de Entidades",
    type = "HUD",

    onRenderHud = function(hud)
        local entities = world.getEntitiesInRadius(32)
        if not entities then return end

        for i = 1, #entities do
            local e = entities[i]
            local pos = world.worldToScreen(e.x, e.eye_y + 0.35, e.z)
            if pos and pos.visible and not pos.behind then
                local color = e.is_hostile and "#FF4444" or "#44CCFF"
                local label = string.format("%s [%.0fm]", e.name, e.distance)
                local tw = hud.getTextWidth(label, 0.75)

                hud.drawCircle(pos.x, pos.y + 8, 5, color)
                hud.drawText(pos.x - tw / 2, pos.y - 6, label, color, 0.75)
            end
        end
    end
}
```

### Ejemplo 3: Visor Térmico Personalizado (`emits_heat` y `thermal_visible`)
```lua
-- [CUSTOM]
module = {
    id = "vision_goggles:custom_flir_hud",
    name = "Suite Térmica FLIR Personalizada",
    type = "HUD",
    required_module = "thermal", -- Solo corre cuando el hardware Térmico está instalado y activo

    -- Sobrescribe colores térmicos (evita #1144FF porque se mapea a frío/negro)
    onThermalColor = function(entityType, isHostile)
        if isHostile then
            return "#FF8800" -- Naranja cálido para hostiles
        end
        return "#00FFFF"     -- Cian cálido para mobs neutrales/pasivos
    end,

    onRenderHud = function(hud)
        local entities = world.getEntitiesInRadius(40)
        if not entities then return end

        for i = 1, #entities do
            local e = entities[i]
            if e.emits_heat and e.thermal_visible then
                local pos = world.worldToScreen(e.x, e.eye_y + 0.4, e.z)
                if pos and pos.visible and not pos.behind then
                    local tag = e.is_hostile and "[HOT]" or "[BIO]"
                    local col = e.is_hostile and "#FFAA00" or "#00FFFF"
                    hud.drawText(pos.x - 14, pos.y - 8, tag .. string.format(" %.0fm", e.distance), col, 0.75)
                end
            end
        end
    end
}
```

### Ejemplo 4: Consumir Tablas Expuestas por Addons Java (`VisionGogglesAPI.registerLuaGlobalTable`)
Los mods satélites en Java pueden exponer datos a Lua sin depender de las clases relocadas `org.luaj.vm2.*`:

**Java (Inicialización del Addon):**
```java
Map<String, Object> ballistics = new HashMap<>();
ballistics.put("getWindSpeed", (Supplier<Double>) () -> 4.2);
ballistics.put("computeDrop", (Function<Object, Object>) dist -> {
    double d = dist instanceof Number n ? n.doubleValue() : 0.0;
    return 0.0045 * d * d;
});
VisionGogglesAPI.registerLuaGlobalTable("ballistics", ballistics);
```

**Lua (`config/vision_goggles/modules/ballistics_hud.lua`):**
```lua
-- [CUSTOM]
module = {
    id = "vision_goggles:ballistics_hud",
    name = "Computador Balístico HUD",
    type = "HUD",

    onRenderHud = function(hud)
        if not ballistics then return end -- Guardia segura si el addon no está instalado

        local wind = ballistics.getWindSpeed()
        local target = world.getTargetEntity(64, false)
        hud.drawText(10, 10, string.format("VIENTO: %.1f m/s", wind), "#00FFAA", 0.9)

        if target then
            local drop = ballistics.computeDrop(target.distance)
            hud.drawText(10, 22, string.format("DIST: %.1fm | CAÍDA: %.2fm", target.distance, drop), "#FFDD44", 0.9)
        end
    end
}
```
