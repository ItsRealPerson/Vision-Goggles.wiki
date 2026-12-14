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
| **In-Game Config (Cloth Config)** | Tune smoke duration, cloud scale, and tactical grenade parameters in-game. |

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

---

## Dependencies Summary

- **Required:** `vision_core` (`>= 2.0.0`), `vision_goggles` (`>= 2.0.0`), Architectury API (`>= 9.2.14`), GeckoLib 4 (`>= 4.4`), Cloth Config, and Curios (Forge) / Fabric API + Accessories (Fabric).
- **Optional:** TaCZ (for IR scopes/suppressor & gunfire camera damage), Embeddium/Sodium, Iris/Oculus.
