# Contributing to Coreward Odyssey

Thank you for your interest in **Coreward Odyssey: A FreeOrion Fork**!

> **Project Status:** This repository is currently undergoing active refactoring to establish its new setting, mechanics, and codebase structure. Before starting major work, please open an issue to discuss your ideas so they align with the current refactoring direction.

## How to Contribute

* **Bug Reports & Feature Ideas:** Open an issue on the [Coreward Odyssey Issue Tracker](https://github.com). Please verify whether an issue is specific to *Coreward Odyssey* rather than upstream FreeOrion.
* **Pull Requests:** Fork `Quant0mas/coreward-odyssey`, create a feature branch from the default branch, and submit a pull request with a clear description of what you changed and why.

## Coding & Content Guidelines

*Coreward Odyssey* inherits its engine architecture and scripting structure from upstream FreeOrion. Please follow these conventions when submitting changes:

* **C++ Engine Code:** Follow the existing codebase formatting and style (modern C++ standards used in `CMakeLists.txt`, 4-space indentation, clear naming matching surrounding modules).
* **Content & FOCS Scripts:** Keep scripted content in `default/scripting/` clean, modular, and well-commented.
* **String Tables:** Add user-facing text to `default/stringtables/en.txt` rather than hardcoding strings in C++ or scripts.
* **Commit Messages:** Write clear, concise commit summaries describing the purpose of each change.

## Licensing Agreement

By contributing to *Coreward Odyssey*, you agree that your contributions will be licensed under the project's existing open-source licenses:

* **Source Code & Scripts:** GNU General Public License v2.0 (**GPL-2.0**)
* **Artwork, Audio, Text & Media Assets:** Creative Commons Attribution-ShareAlike 3.0 Unported (**CC BY-SA 3.0**)

All submitted assets must be your original work or compatible with CC BY-SA 3.0 / GPL-2.0.

