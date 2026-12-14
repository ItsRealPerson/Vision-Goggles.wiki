🌐 [Español](Addons-Oficiales) | **English**

# Official Addons Ecosystem (`vision_core:2.0.0`)

Both official satellite mods target **Minecraft 1.20.1** (Forge & Fabric via Architectury) and depend on **`vision_core:2.0.0`** + **`vision_goggles:2.0.0`** (from branch `refactor/vision-core-split`).

---

## 1. Vision Tactical: IR & Ballistics (`main`)

Repository: [Vision-Tactical-IR-Ballistics](https://github.com/ItsRealPerson/Vision-Tactical-IR-Ballistics)

Counter-optics, tactical throwables, thermal stealth, and TaCZ weapon optics powered by `vision_core`'s 3D smoke and dynamic lighting engines.

| Feature | Details |
| :--- | :--- |
| **3D Volumetric IR Smoke Grenade** | Delegated to `vision_core:2.0.0` (`CoreSmokeSimulator`). CS2-scale ~11–12 block curtain with 100% opaque core, world-anchored trail, landing fuse + 5s air fallback, real Minecraft lightmap (*True Darkness* compatible), `AFTER_WEATHER` rendering, and thermal/LOS occlusion. |
| **Anti-NVG Flashbang** | 30m glass-piercing blast with grenade glass break, directional FOV glare/blindness check, and NVG overload. |
| **EMP Grenade** | Triggers progressive short-circuit interference on goggles (`setExternalShortCircuitIntensity`) without forcing shutoff. |
| **Sticky IR Chem-Lights** | 60s NVG-only IR light source; sticks to surfaces at impact height and emits real-time IR illumination. |
| **Anti-FLIR Thermal Cloak** | Masks heat signature in Thermal Vision (Chestplate or Curios/Accessories Back slot). |
| **TaCZ Optics & Weapon Light** | Bundled `vision_tactical_ir_pack` (**AN/PVS-30 NVG Scope**, **AN/PAS-13G FLIR Scope**, **SOCOM556-RC2 Anti-Glare Suppressor**) + **`Shift + H`** weapon-light mode cycle. |
| **In-Game Config (Cloth Config)** | Tune smoke duration (`smokeDurationSeconds`, `3–120s`, default `16s`) and cloud scale (`smokeCloudScale`, `0.75–1.50`, default `1.0`) in-game or in `config/vision_tactical_ir_ballistics.json`. |

### Step-by-Step Playbook: IR Smoke + Flashbang + Thermal Combo
1. **Break Thermal & Visual LOS:** Throw an **IR Smoke Grenade** into a chokepoint. After landing (or after the `5s` mid-air fallback), it expands into a dense ~11–12 block CS2-style curtain that blocks **both** normal sight and **Thermal Vision** (`isOccludedBySmoke`).
2. **Disorient NVG Defenders:** Toss an **Anti-NVG Flashbang** through windows (`30m` glass-breaking blast). Anyone looking toward the blast with NVG active suffers severe directional glare and blindness.
3. **Disrupt Electronics or Flank Invisible:** Throw an **EMP Grenade** to trigger progressive electronic short-circuit interference (`setExternalShortCircuitIntensity`) without turning off enemy goggles, or equip the **Anti-FLIR Thermal Cloak** (Chestplate or Curios/Accessories Back slot) to hide your heat signature while flanking.
4. **TaCZ Night Ops:** Mount the bundled **AN/PVS-30** (NVG) or **AN/PAS-13G** (FLIR) scope + **SOCOM556-RC2** anti-glare suppressor, cycle weapon light modes with **`Shift + H`**, and mark cleared rooms with **Sticky IR Chem-Lights** (`60s` NVG-only light).

---

## 2. Vision Tactical: EagleEye & Drones (`master`)

Repository: [Vision-Tactical-EagleEye-Drones](https://github.com/ItsRealPerson/Vision-Tactical-EagleEye-Drones)

Tactical ISR surveillance, remote CCTV networks, Lattice OS AR data-link, and FPV micro-drones/UGVs powered by `vision_core`'s remote CCTV engine.

| Feature | Details |
| :--- | :--- |
| **Remote CCTV Engine** | Delegated to `vision_core:2.0.0` (`CoreFeedManager`, `RemoteSceneRenderer`, `RemoteSceneCodec`). Supports up to **16 simultaneous remote camera feeds** with deterministic cycling, Embeddium/Sodium & Iris/Oculus compatibility, and `CameraAccessor` native eye-height zeroing. |
| **Destructible Cameras & Repair** | Tactical cameras can be damaged by projectiles and TaCZ gunfire, display a live `DAMAGED CAMERA` state (trusting live client `BlockState`), and can be repaired in-situ. Wall-mounted lenses align outward to prevent self-occlusion. |
| **Base Monitor & Multiblock Screens** | Multiblock CCTV screens require a nearby **Base Monitor** station to operate. Base Monitor provides direct RF viewing (`VIEW` / `VER`) for UAVs and UGVs up to **256m** (extendable via **RF Repeater Masts**). |
| **Autonomous FPV Drones & UGV** | Zero-FPS-loss FPV link (`V`), auto-hover (`H`), thermal optical override, and mechanical thermal exclusion (drones/UGVs emit no biological heat). Payloads: **Recon**, **EMP**, **HE**, **Drop**, and **Net Capture**. |
| **Tactical Infrastructure** | **Drone Dock Pad** (RTH & recharge), **RF Jammer**, **RF Repeater Mast**, **Drone Case**, and **EagleEye Lattice Lua Bridge**. |

### Step-by-Step Playbook 1: Building a Multiblock CCTV Security Wall
1. **Place the Base Monitor:** Set down a **Base Tactical Monitor** console in your control room. It holds your 4-digit RF frequency and powers nearby screens.
2. **Build the Screen Wall:** Place **Tactical Screens** side-by-side on a wall near the Base Monitor—adjacent unlocked screens automatically merge into a single large multiblock screen and auto-configure to the monitor's frequency.
   - *Tip:* **Shift + Place** creates an isolated `1×1` screen; **Shift + Right-Click** locks/unlocks merging; **Right-Click** cycles the pinned camera feed (up to **16 simultaneous feeds**).
3. **Pair Tactical Cameras:** Start a **20-second pairing session** from the Base Monitor, then **Right-Click** each placed **Tactical Camera** (wall, floor, or ceiling mount) to bind it to that 4-digit RF frequency (or link a single camera directly with a **Lattice Controller**).
4. **Repair a Damaged Camera In-Situ:** If an enemy shoots a camera with projectiles or TaCZ gunfire, the monitor displays **`DAMAGED CAMERA`**. Walk up to the damaged camera and **Right-Click** it with an **Iron Ingot**, **Copper Ingot**, or **Redstone** to repair it immediately without breaking or re-pairing it.

### Step-by-Step Playbook 2: Long-Range UAV / UGV Ops (`VIEW` / `VER` up to 256m)
1. **Deploy & Link:** Deploy a **Tactical Drone (UAV)** or **UGV** (direct handheld link range is **`128m`**).
2. **Extend to 256m via Base Monitor:** Open your **Base Monitor** and click **`VIEW`** (**`VER`** in Spanish) on any active UAV/UGV to establish a direct RF link up to **`256m`** away.
3. **Bypass Hills with RF Repeaters:** Place **RF Repeater Masts** on high ground (`128m` relay hops) so terrain occlusion does not drop your link.
4. **Fly & Recharge:** Enter zero-FPS-loss FPV with **`V`**, toggle altitude lock with Auto-Hover (**`H`**), switch thermal view as needed, and return to a **Drone Dock Pad** for automatic RTH recharging.

---

## Dependencies Summary

- **Required:** `vision_core` (`>= 2.0.0`), `vision_goggles` (`>= 2.0.0`), Architectury API (`>= 9.2.14`), GeckoLib 4 (`>= 4.4`), Cloth Config, and Curios (Forge) / Fabric API + Accessories (Fabric).
- **Optional:** TaCZ (for IR scopes/suppressor & gunfire camera damage), Embeddium/Sodium, Iris/Oculus.

> [!WARNING]
> **Oculus / Iris Shaders:** Active shaderpacks cause issues not only with the **dynamic flashlight/lighting**, but also with **3D volumetric grenade smoke** (`IR & Ballistics` / `vision_core`) and **UAV drone / UGV visor shaders** (`EagleEye & Drones`).
