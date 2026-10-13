Welcome to the OpenTS3-DS Wiki!
> OpenTS3-DS is an open-source reverse engineering, decompilation, and native PC port framework for The Sims 3 (Nintendo DS).
> 
Wiki Pages
1. Code Cleanup & Refactoring Guidelines
 * Description: Guidelines for contributors helping to refactor raw decompiled assembly into clean, readable C functions and modules. Includes code styling rules, naming conventions for functions, and variable renaming standards derived from SDK symbols.
2. Code Documentation & Architecture
 * Description: Detailed technical breakdown of the ARM9 and ARM7 architecture, memory map layouts (ITCM, DTCM, VRAM, and RAM regions), and how the SDK layers (OS, MI, FS, GX) operate within the NDS hardware limits.
3. Tutorials & Modding Guides
 * Description: Step-by-step how-to guides for creating custom content, patching binaries, adding new items/interactions, dealing with localization strings (.dat/.arc files), and overcoming the hardware constraints of the original NDS engine.
4. Native PC Port & Recompilation
 * Description: Documentation detailing the transition from the NDS ROM execution to a modern native PC build (x86/x64). Explains how the build system (Makefile, linkscript.ld), graphics pipeline (OpenGL/Vulkan), and loose asset loading bypass the original hardware limitations.
5. Hard-coded Logic & Game Engine Quirks
 * Description: Deep dive into internal mechanics that aren't abstracted into data tables—such as entity dispatch tables, simulation loops, save-state serialization, and overlay loading routines (y9 table parsing).
6. Assembly Programming & Toolchain
 * Description: Resources and guides for working with devkitARM, arm-none-eabi-gcc, custom assembly routines (crt0.s), and using reverse-engineering tools like Ghidra (tools/ghidra_export_functions.py) and radare2.
7. Branches & Experimental Builds
 * Description: A curated list of repository branches that can be used as a base for custom projects, feature backports, or experimental engine upgrades.
8. Links & External Resources
 * Description: Useful references for NDS hardware documentation (GBATek), decompilation theory, and related community tools.