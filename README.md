# Motor Control Simulator — IEC 60617 CAD & Live Physics Engine

A browser-based industrial electrical CAD and real-time circuit simulator designed for drafting, testing, and troubleshooting motor control schematics using IEC 60617 conventions.

**Live Demo:** [Motor Control Simulator by JeffryLacanglacang](https://jeffry-lacanglacang.github.io/Motor-Control-Simulator/)

---

## Overview

Motor Control Simulator combines an interactive schematic editor with a live electrical potential and fault-detection engine. Users can build circuits from scratch on a grid canvas or load standard industrial starter templates, configure component electrical ratings and device tags, and run live simulations with real-time voltage probing and protective trip behavior.

---

## Key Features

### Schematic Drafting & CAD Workspace
The workspace supports grid-based component placement, marquee multi-selection, rotation, duplication, undo/redo history, and pan/zoom canvas navigation. Color-coded wire potentials follow standard phase, neutral, protective earth, control, and DC conventions (`L1` Brown, `L2` Black, `L3` Grey, `N` Blue, `PE` Green/Yellow, `C1` Red Control, `DC+` Red/Rose, and `DC-` Cyan/Blue).

### Built-In Industrial Starter Templates
Four ready-to-run motor control circuits are accessible directly from the File menu and launch screen:
1. **Direct-On-Line (DOL) `3~`** — Basic three-phase motor starter circuit.
2. **Forward / Reverse Interlock** — Bidirectional three-phase motor control with interlocking protection.
3. **Star-Delta (Y-Δ) Auto `KT1`** — Reduced-voltage starting circuit with timed transition.
4. **2-Speed Motor Control `LOW/HIGH`** — Multi-speed motor switching arrangement.

### Live Electrical Simulation & Voltage Probing
Switching into **Simulate** mode energizes the schematic and lets users actuate switches and control devices interactively. Hovering over any wire or node displays live voltage and potential status (`Open / Floating` or energized potential) in the Live Probe readout. Contacts and power poles linked by matching **Device Tags** actuate together with their corresponding contactor or relay coil.

### Component Properties & Protection Modeling
Selecting any component or wire opens the **Properties Inspector**, where parameters can be edited and applied:
1. **Device Tag / Designation** — Links coils to auxiliary contacts and main power poles.
2. **Industrial Supply Standards & Ratings** — Supports Line-to-Line and Phase-Neutral voltage presets, `AC / DC (Universal)`, `AC Only (~)`, and `DC Only (=)` modes, and rated voltages from `12 V` up to `480 V` (`Auto / Any V`, `12 V`, `24 V`, `48 V`, `110 V`, `120 V`, `208 V`, `220 V`, `230 V`, `240 V`, `380 V`, `400 V`, `415 V`, `440 V`, `480 V`).
3. **Thermal Overload Protection** — Monitors assigned three-phase motors with configurable trip delay and automatic tripping on single-phasing or winding faults.
4. **Step-Down Transformers & Timers** — Configurable primary/secondary AC voltages for control transformers, delay intervals (in seconds) for timers/pulse relays, indicator lamp colors, terminal markings, orientation (`0°`, `90°`, `180°`, `270°`), and labels/comments.
5. **Fault Halting** — Automatically halts simulation and alerts the user when a short circuit or electrical fault condition occurs.

### Session Persistence & File Export
Projects can be saved and restored via browser auto-save, exported or imported as `.json` schematic files (including drag-and-drop onto the canvas), or exported as `.png` schematic images.

---

## Getting Started

1. Open [https://jeffry-lacanglacang.github.io/Motor-Control-Simulator/](https://jeffry-lacanglacang.github.io/Motor-Control-Simulator/) in a modern desktop or mobile browser.
2. Click **Launch Workspace** for a blank canvas or **Launch with DOL Starter Template** to start with a pre-wired three-phase circuit.
3. Place symbols onto the grid, connect terminals with the **Wire ( ```html
<button id="tool-wire" type="button" title="Draw Wire (W)" class="hdr-btn px-1 sm:px-2 rounded-md sm:rounded-lg text-[11px] sm:text-xs font-semibold flex items-center justify-center gap-1 text-slate-700 dark:text-slate-200 hover:text-slate-900 dark:hover:text-white">
    <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
    </svg>
    <span class="hidden lg:inline"><span class="hidden xl:inline">Draw </span>Wire</span>
</button>
```
 )** tool, and configure tags and voltage ratings in the **Properties Inspector** (click **Apply Changes** to commit edits).
4. Click **Simulate** to energize the circuit, operate push buttons or switches, and hover over conductors to inspect live voltage readings.

---

## Author

**Jeffry Lacanglacang** — © 2026
