# Hi, I'm Arif Kahraman 👋

I work on electronics and PCB design, and I build software that takes the slow, error-prone parts of it off the engineer's desk.

## 🔧 Featured project: [Library Generator](https://github.com/arifkahramanhw/library-generator)

[![Latest release](https://img.shields.io/github/v/release/arifkahramanhw/library-generator?label=release)](https://github.com/arifkahramanhw/library-generator/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![Altium Designer](https://img.shields.io/badge/Altium%20Designer-25.4-A5915F)

A Windows desktop program that turns a **manufacturer part number** into an Altium Designer library: schematic symbol, IPC-7351B footprint and 3D model, checked against the maker's datasheet and added straight into the project's `.SchLib` / `.PcbLib`.

<a href="https://github.com/arifkahramanhw/library-generator"><img src="https://raw.githubusercontent.com/arifkahramanhw/library-generator/main/docs/screenshots/3_footprint.png" width="720" alt="Library Generator: footprint view"></a>

* **Data you can trust:** every pin, pad and model states its source (maker datasheet, distributor API, EasyEDA/LCSC, KiCad); a similar part number or package is never substituted.
* **Standards-based geometry:** IPC-7351B land patterns and JEDEC package bodies when no source has a footprint; pad numbering always comes from the maker.
* **Native Altium files:** its own writer and reader for Altium's binary library formats, with Altium Designer in the loop through DelphiScript jobs.
* **Architecture:** [how it is built](https://github.com/arifkahramanhw/library-generator/blob/main/docs/ARCHITECTURE.md): layers, design decisions, 3D checks and testing.
* **Engineered for reliability:** about 1,300 automated tests, a golden part set replayed before each release, and batch runs of 200+ real parts.

## 🧰 Tools and technologies

**Hardware:** Altium Designer · schematic and PCB library design · IPC-7351B · JEDEC packages · STEP 3D models

**Software:** ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Qt](https://img.shields.io/badge/Qt%20%2F%20PySide6-41CD52?logo=qt&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Open CASCADE](https://img.shields.io/badge/Open%20CASCADE-3D%20kernel-555) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
