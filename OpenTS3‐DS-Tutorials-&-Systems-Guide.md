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
8. **PC Native Port Exclusive Features**
9. **Required Software & Development Tools**
10. **Critical Bug Fixes & Corruption Removal**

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
* **Full Pet & Animal Companion System (Future Expansions & Modding):** Implementing fully interactive household pets (dogs and cats) featuring distinct need meters (hunger, social, exercise), loyalty tracking, specialized animal behaviors, hunting/digging skills, and custom movement pathfinding optimized for lightweight NDS memory constraints or scaled up for advanced PC expansion.
* **Map View & Global Soundscape Transition System:** Implementing a seamless World Map View triggered by zooming out (via hardware buttons or UI inputs), featuring dynamic low-poly rendering of neighborhood lots and playing iconic PC soundtrack themes (such as map exploration and ambient themes like *Let's Assimilate*).
* **Cloud Gazing & Ambient Music Trigger System:** Programming contextual outdoor interactions where a Sim can look up at the clouds or stars by pressing a specific action button, triggering dynamic camera panning and playing iconic atmospheric background themes adapted directly from the PC version.
* **University & Higher Education System:** Implementing an academic tracking framework for young adult Sims, including lecture attendance, final exams, dorm life mechanics, and degree milestones.
* **Online Dating & Matchmaking Computer System:** Programming computer and smartphone interfaces that allow Sims to search for romantic partners, schedule blind dates, or manage online relationships (inspired by *The Sims Generations*).
* **Divorce & Legal Separation Mechanics:** Adding dedicated interaction paths for legal separation, asset division, moving out, and updating family dynamics after a marriage breakdown.
* **Play & Interactive Hobby Objects:** Expanding social play loops, including interactive board games, video game consoles, tag games, and playful interactions between Sims of all age groups.
* **Custom Content (CC) & Community Assets Integration:** Importing existing community-made custom content, fan-made clothing packages, and custom furniture objects into the game’s compressed archives (`.arc` files) safely.
* **Dynamic TV Static & Video Channel System:** Programming a dual-architecture media system—using procedural static noise textures and low-overhead frame loops for the original NDS hardware constraints, while unlocking full MP4/video streaming channels for the native PC port.
* **Story Progression System (Global World Simulation):** Programming an automated background task manager that simulates life events (marriages, career promotions, moves, and neighborhood aging) for unplayed NPC households in real-time.
* **Vacation & Travel Destination System:** Implementing a travel menu and temporary sub-world loading architecture allowing Sims to take trips to vacation destinations, rent lodging, and complete localized travel adventures.
* **Generational Tree & Dynasty Progression (Multi-Generation System):** Leveraging extra cartridge storage to track deep family trees, multi-generational descendant tracking, inherited genetic traits, and dynamic household inheritance across generations without file corruption.
* **Seasons & Calendar System (Spring/Summer/Fall/Winter):** Programming a persistent calendar cycle that alters ambient lighting, world palette shifts, temperature meters, and environmental triggers across neighborhood maps.
* **School & Education System:** Implementing active school hours, report cards, grade performance tracking, and bus/carpool drop-off routines for child and teen Sims.
* **Grim Reaper & Death Arrival System:** Programming a custom NPC event sequence where the Grim Reaper spawns upon a Sim's fatal state, executes a custom animation script, and handles tombstone placement while staying optimized for NDS limits.
* **Social Worker / Child Protective Services:** Programming an automated service NPC routine that checks household child needs and household funds, triggering a removal event if basic survival criteria fail.
* **Family & Offspring System (Pregnancy & Children):** Integrating a lightweight family lifecycle framework, tracking genetic traits, parent-child linkages, and age progression stages while keeping data structures lean for NDS memory limits.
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
* **Altering Fire & Hazard Spread Rates:** Changing how quickly environmental emergencies propagate across building materials.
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
* **Assembly Diffing (CLI Alternatives):** Using terminal-based comparison utilities (`cmp`, custom Python hash checkers) to track compilation progress against original binaries without relying on heavy graphical interfaces.
* **Serial Interactive Shell:** Using custom low-level debugging via serial output for environment testing.

---

## 8. PC Native Port Exclusive Features

* **Complete Code Recompilation (Native C++):** Total conversion of the ARM9/ARM7 executable flow into a high-performance native PC binary (without heavy emulation overhead).
* **Native Ultrawide & 4K Resolution Support:** Complete redesign of the vector UI layout to scale seamlessly on modern widescreen and high-definition monitors.
* **Full Free-Roam Camera Mode:** Removing the Nintendo DS isometric camera locks to enable full 360-degree rotation and unconstrained zoom, matching the PC version of *The Sims 3*.
* **Advanced Modding Toolkit (Native Modding):** Native support for external editors, runtime script injection, and direct loading from loose folder directories (`/Mods/Packages/`).
* **Create a Style (CAS / CaSt) Editor:** Adaptation of the real-time texture and color customization tool for furniture and clothing, which was previously infeasible under original NDS RAM limits.
* **Multiprocessamento & Separate Threads:** Utilizing modern multi-core CPUs to handle Sim artificial intelligence, pathfinding, and world progression concurrently without stuttering or frame drops.

---

## 9. Required Software & Development Tools

* **Tinke:** Primary tool for exploring, extracting, and repacking proprietary NDS archive formats (`.arc`), textures, localization strings, and files inside the ROM.
* **Ghidra:** Advanced reverse engineering framework used for static analysis and disassembling binary executables (`arm9.bin` and overlay segments).
* **CMake & Native C++ Compilers:** Required toolchain (GCC/Clang or Visual Studio) to build and compile the native PC port binaries.
* **Node.js & Git:** Essential command-line utilities for running automation scripts, managing repository versions, and handling build tools within development environments like Termux or desktop terminals.

---

## 10. Critical Bug Fixes & Corruption Removal

* **Erradicating Save-File Corruption:** Rewriting the save serialization routine to eliminate random data overwrites and memory pointer overflows that corrupted save files in the original NDS release.
* **Fixing Infinite Loading Screens & Softlocks:** Patching broken state checks during lot-to-lot transitions and community building travel events that frequently locked up the original game.
* **Clearing Phantom Pathfinding Obstacles:** Removing erratic grid-blocking bugs where invisible objects permanently obstructed Sim movement routes inside small homes.
* **Resolving Audio Glitches & Memory Crashes:** Fixing sound buffer overflows caused by rapid menu switching and overlapping audio triggers in the original sound driver.
