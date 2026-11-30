# Coreward Odyssey: A FreeOrion Fork

**Coreward Odyssey** is an independently maintained fork and total conversion of the open-source 4X space strategy game [FreeOrion](https://github.com).

## Premise

Humankind has reached a crossroads in the middle of the 21st century. Earth has seen devastating changes: climate change happened more quickly and far more severely than expected, resources are scarce, and civilization is in decline. Yet the Chinese maintain space exploration, and one of their research vessels has discovered a major artifact orbiting Uranus. It contains clues about an ancient past and a destination deep in the Galaxy.

Embark on an epic journey, learn what the state of the Galaxy is, gather clues to your ancestors' origin, and try against all odds to safeguard your species.

## Key Features & Changes from Upstream

* **Narrative-Driven 4X Progression:** Play through humanity's desperate outward and coreward expedition, uncovering clues and ancient mysteries along the way.
* **Custom Content & Mechanics:** Multiple map layers (galaxy and local sectors), exploration mechanics, different tech trees & ship designs, modifications how colonies and bases work
* **Independent Save & Config Paths:** Uses separate user directories (`coreward-odyssey`) so your saves and settings will not conflict with an existing FreeOrion installation.

## Building & Running

> **Development Status:** *Coreward Odyssey* is currently undergoing active refactoring and is **not recommended for play yet**. Mechanics, content, and save formats are in flux, and the rebranding from FreeOrion has not yet been propagated to all parts of the UI, binaries, and codebase.

*Coreward Odyssey* uses the same CMake build system and dependencies as upstream FreeOrion.

1. Clone the repository:
   ```bash
   git clone https://github.com/Quant0mas/coreward-odyssey.git
   cd coreward-odyssey
   ```
2. Follow the platform-specific build instructions in the `BUILDING.md` / `CMakeLists.txt` files to compile the client and server binaries.

## Requirements

Coreward Odyssey requires an *OpenGL 2.1* capable graphic card and a display with a suggested minimum resolution of at least *1280x800*. *Windows 8.1* or later, *macOS 10.12* or later or any reasonably recent Linux distribution on x86 compatible processors, such as *Ubuntu 20.04 or 22.10*. 

## Credits & Upstream Attribution

**Coreward Odyssey** is derived from **[FreeOrion](https://freeorion.org)** (originally created and maintained by the FreeOrion Project contributors). All upstream code, artwork, audio, and scripting contributions remain credited to their respective original authors.

* **Upstream Repository:** https://github.com/freeorion/freeorion
* **Modifications:** Rebranded and modified by the *Coreward Odyssey* maintainers to introduce a new narrative setting, gameplay changes, and extensions.

## License

In accordance with the upstream project's licensing:

* **Engine & Source Code:** Licensed under the **GNU General Public License v2.0 (GPL-2.0)**. See `COPYING` or `LICENSE` for details.
* **Game Content, Artwork, Audio & Text:** Licensed under the **Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)** license (with game scripts also under GPL-2.0).

All derivative work in this repository is distributed under these same terms.

