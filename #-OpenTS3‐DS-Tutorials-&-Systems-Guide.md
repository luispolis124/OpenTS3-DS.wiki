Welcome to the **OpenTS3-DS** tutorials and system expansion directory! This page indexes guides, code modifications, bug fixes, and feature expansions for both original NDS hardware targets and the native PC port.

---

## Contents

1. **Core Architecture & Engine Fixes**
2. **How to Add a New… (Custom Content & Systems)**
3. **How to Edit Existing Mechanics**
4. **Upgrades & Hardware Optimization**
5. **PC-Exclusive Features & Modern Systems**
6. **Debugging & Testing Tools**

---

## 1. Core Architecture & Engine Fixes

* **Fixing Memory Leaks in ARM9 Overlays:** Proper unloading routines for overlay segments (`ov9_NNN.bin`) to prevent crashes during heavy zone transitions.
* **Optimizing the Simulation Loop:** Reducing CPU overhead on the 67 MHz ARM9 processor during high-density agent pathfinding.
* **Correcting DTCM/ITCM Allocations:** Adjusting memory pointers for the TWL-SDK base layout.
* **Save-State Deserialization Fixes:** Resolving data corruption bugs when serializing Sim state data to the NDS filesystem.

---

## 2. How to Add a New…

* **Custom Sim Interaction:** Implementing new action nodes in the entity behavioral tree (`entity.h`).
* **Dynamic Weather Condition (Rain/Snow):** Bypassing VRAM sprite limits to render particle weather systems (PC Port / DSi enhanced mode).
* **New Career or Hobby:** Injecting custom career tracks and skill progression tables into the game data structures.
* **Custom Furniture / Object:** Adding interactive objects with custom 3D models and placement grid logic.
* **Localization String:** Expanding `text_db_dynamic.arc` to support new item names or custom dialogue lines.
* **Custom Radio Station / Audio Track:** Converting and mapping audio files to the NDS sound engine or modern PC audio stream.
* **New Neighborhood / Lot:** Expanding map grids beyond the original memory constraints.

---

## 3. How to Edit Existing Mechanics

* **Modifying Sim Needs Decay:** Tweak hunger, energy, bladder, and social degradation rates.
* **Changing Time Speed:** Adjusting the simulation clock multiplier for faster or slower day-night cycles.
* **Editing NPC Spawn Rules:** Controlling which non-playable characters appear on community lots based on time of day.
* **Altering Economy & Simoleons:** Modifying starting funds, job payouts, and object purchase costs.
* **Tweaking Pathfinding Grid:** Adjusting node weights to improve Sim navigation around tight spaces.

---

## 4. Upgrades & Hardware Optimization

* **Asset Compression Overhaul:** Implementing improved compression algorithms for textures to fit tight NDS cartridge storage limits.
* **UI Layout Adjustments:** Reorganizing touch-screen HUD elements for better readability on emulators or smaller screens.
* **Reducing Battery Drain / Cycle Cycles:** Streamlining polling functions in the ARM7 background loops.

---

## 5. PC-Exclusive Features & Modern Systems

* **Loose Asset Loading Pipeline:** Configuring the native PC build to read textures, scripts, and localization files directly from disk for instant hot-reloading.
* **PBR Texture Support:** Injecting normal maps, roughness, and advanced shaders into the PC rendering pipeline.
* **High-Fidelity Audio Integration:** Bypassing low-bitrate NDS sound limits to support uncompressed multi-channel audio tracks.
* **Seamless Open-World Streaming:** Removing hard loading screens between building zones through modern background memory chunking.
* **Modern Scripting Hooks (Lua/JS):** Embedding high-level scripting support to easily code new mods without editing raw C or assembly.

---

## 6. Debugging & Testing Tools

* **Headless Ghidra Automation:** Using `tools/ghidra_export_functions.py` for rapid batch symbol analysis.
* **Serial Interactive Shell:** Using custom low-level debugging via the serial output in `Yunara OS`-style test environments.
* **Assembly Diffing:** Comparing compiled C modules against original ROM binaries using objdiff to ensure 100% matching status.
