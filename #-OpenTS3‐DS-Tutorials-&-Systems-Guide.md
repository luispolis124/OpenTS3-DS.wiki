Welcome to the **OpenTS3-DS** tutorials and system expansion directory! This page indexes guides, code modifications, bug fixes, and feature expansions for both original NDS hardware targets and the native PC port.

---

## Contents

1. **Core Architecture & Engine Fixes**
2. **How to Add a New… (Custom Content & Systems)**
3. **How to Edit Existing Mechanics**
4. **Upgrades & Hardware Optimization**
5. **Cartridge Budgeting & NDS Limits (Preventing Corruption)**
6. **PC-Exclusive Features & Modern Systems**
7. **Debugging & Testing Tools**

---

## 1. Core Architecture & Engine Fixes

* **Fixing Memory Leaks in ARM9 Overlays:** Proper unloading routines for overlay segments (`ov9_NNN.bin`) to prevent crashes during heavy zone transitions.
* **Managing Shared Overlay Addresses:** Safely handling memory mapping for overlapping regions (such as Overlays 1 and 2 sharing `0x0225EE20`) without breaking execution flow.
* **Optimizing the Simulation Loop:** Reducing CPU overhead on the 67 MHz ARM9 processor during high-density agent pathfinding.
* **Correcting DTCM/ITCM Allocations:** Adjusting memory pointers for the TWL-SDK base layout (`0x02FE0000`).
* **Save-State Deserialization Fixes:** Resolving data corruption bugs when serializing Sim state data to the NDS filesystem.

---

## 2. How to Add a New… (Custom Content & Systems)

* **Custom Sim Interaction:** Implementing new action nodes in the entity behavioral tree (`entity.h`).
* **Grim Reaper & Death Arrival System:** Programming a custom NPC event sequence where the Grim Reaper spawns upon a Sim's fatal state, executes a custom animation script, and handles tombstone placement while staying optimized for NDS limits.
* **Social Worker / Child Protective Services:** Programming an automated service NPC routine that checks household child needs and household funds, triggering a removal event if basic survival criteria fail.
* **Family & Offspring System (Pregnancy & Children):** Integrating a lightweight family lifecycle framework, tracking genetic traits, parent-child linkages, and age progression stages while keeping data structures lean for NDS memory limits.
* **Pet & Animal Companion System (Lite Framework):** Integrating lightweight pet entities (dogs/cats) with basic interaction nodes, loyalty tracking, and movement pathfinding adapted for NDS engine constraints.
* **Dynamic Weather Condition (Rain/Snow):** Bypassing VRAM sprite limits to render particle weather systems (PC Port / DSi enhanced mode).
* **New Career or Hobby:** Injecting custom career tracks and skill progression tables into the game data structures.
* **Custom Furniture / Object:** Adding interactive objects with custom 3D models and placement grid logic.
* **Localization String:** Expanding `text_db_dynamic.arc` to support new item names or custom dialogue lines.
* **Custom Radio Station / Audio Track:** Converting and mapping audio files to the NDS sound engine or modern PC audio stream.
* **New Neighborhood / Lot:** Expanding map grids within the safe structural bounds of the filesystem.
* **Custom Personality Trait:** Adding behavioral modifiers that affect social interaction success and mood decay.
* **Custom Plant or Gardening Crop:** Implementing harvestable objects with growth stages and seasonal requirements.
* **New Recipe / Cooking Dish:** Defining ingredient requirements, cooking skill unlocks, and hunger satisfaction values.
* **Custom Clothing / Outfit Variant:** Expanding the wardrobe database for CAS (Create-a-Sim) customization.
* **Custom Skill Category:** Creating fully tracked abilities (e.g., Logic, Charisma, Painting) with milestone rewards.
* **Custom Moodlet:** Adding temporary status effects that alter Sim walking animations, expressions, and skill gains.
* **Custom Death Type:** Programming unique ghost transformations and ghostly behaviors upon specific Sim failures.
* **Custom NPC Role:** Spawning specialized service characters like mail carriers, firefighters, or gardeners on demand.
* **Custom Cheat Code:** Implementing debugging keywords into the game's developer console parser.

---

## 3. How to Edit Existing Mechanics

* **Modifying Sim Needs Decay:** Tweak hunger, energy, bladder, and social degradation rates.
* **Changing Time Speed:** Adjusting the simulation clock multiplier for faster or slower day-night cycles.
* **Editing NPC Spawn Rules:** Controlling which non-playable characters appear on community lots based on time of day.
* **Altering Economy & Simoleons:** Modifying starting funds, job payouts, and object purchase costs.
* **Tweaking Pathfinding Grid:** Adjusting node weights to improve Sim navigation around tight spaces.
* **Balancing Skill Gain Rates:** Adjusting how fast Sims progress through individual hobby and career metrics.
* **Modifying Job Performance Thresholds:** Changing the criteria required for promotions or demotions at work.
* **Adjusting Relationship Drift:** Controlling how fast friendship and romance decay over time without interaction.
* **Editing Interaction Success Formulas:** Altering the probability weights of social outcomes based on current mood.
* **Resizing Build/Buy Grid Snapshots:** Changing object alignment boundaries and collision boxes during construction mode.
* **Altering Camera Zoom & Pan Limits:** Expanding or restricting perspective bounds in isometric and free-roam modes.
* **Modifying UI Touch Sensitivity:** Adjusting hitboxes for touch-screen buttons and inventory drag-and-drop operations.
* **Adjusting Fire & Hazard Spread Rates:** Changing how quickly environmental emergencies propagate across building materials.
* **Tweaking Plant Growth Intervals:** Modifying how fast crops mature, wither, or require watering.
* **Altering Grocery / Store Inventory Pools:** Updating what items appear for purchase in community shop terminals.
* **Modifying Sleep Recovery Rates:** Adjusting how quickly energy restores when utilizing different bed qualities.
* **Rescaling Object Maintenance Costs:** Changing utility bills and routine repair frequencies for household appliances.
* **Editing Aspiration Penalty Multipliers:** Controlling how severely negative mood impacts a Sim's overall life score.
* **Tweaking Neighborhood Traffic Density:** Controlling the frequency of background pedestrians and vehicles on roads.
* **Modifying Audio Volume Balancing:** Re-adjusting the mix between master effects, UI feedback, and background music loops.

---

## 4. Upgrades & Hardware Optimization

* **Asset Compression Overhaul:** Implementing improved compression algorithms for textures to fit tight NDS cartridge storage limits.
* **UI Layout Adjustments:** Reorganizing touch-screen HUD elements for better readability on emulators or smaller screens.
* **Reducing Battery Drain / Cycle Cycles:** Streamlining polling functions in the ARM7 background loops.

---

## 5. Cartridge Budgeting & NDS Limits (Preventing Corruption)

* **Maximizing the 382 MB Free Headroom:** Leveraging the space between the original ROM baseline (~130 MB) and the absolute cart limit safely.
* **Strict 512 MB Hard Ceiling:** Ensuring that expanded archives (`.arc`) and added assets never exceed the maximum absolute addressable limit of standard NDS cartridges.
* **File Allocation Table (FAT) Limits:** Maintaining correct sector alignments inside the ROM filesystem table when injecting new scripts or textures.
* **VRAM Budget Allocation:** Monitoring active texture bindings to strictly respect the 656 KB video memory limit during runtime on original hardware.
* **RAM Footprint Auditing:** Preventing memory fragmentation by keeping total dynamic allocations safely below the 4 MB main RAM threshold.

---

## 6. PC-Exclusive Features & Modern Systems

* **Loose Asset Loading Pipeline:** Configuring the native PC build to read textures, scripts, and localization files directly from disk for instant hot-reloading.
* **PBR Texture Support:** Injecting normal maps, roughness, and advanced shaders into the PC rendering pipeline.
* **High-Fidelity Audio Integration:** Bypassing low-bitrate NDS sound limits to support uncompressed multi-channel audio tracks.
* **Seamless Open-World Streaming:** Removing hard loading screens between building zones through modern background memory chunking.
* **Modern Scripting Hooks (Lua/JS):** Embedding high-level scripting support to easily code new mods without editing raw C or assembly.

---

## 7. Debugging & Testing Tools

* **Headless Ghidra Automation:** Using `tools/ghidra_export_functions.py` for rapid batch symbol analysis.
* **Assembly Diffing (objdiff):** Comparing compiled C modules against original ROM binaries to track matching decompilation progress byte-by-byte.
* **Serial Interactive Shell:** Using custom low-level debugging via serial output for environment testing.
