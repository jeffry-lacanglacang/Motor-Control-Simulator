# Motor Control Simulator

**IEC 60617 CAD & Live Physics Engine**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge)](https://jeffry-lacanglacang.github.io/Motor-Control-Simulator/)
[![Standard](https://img.shields.io/badge/Standard-IEC%2060617-green?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](#license)

An interactive, browser-based electrical CAD schematic editor and real-time circuit physics simulator designed for industrial motor control systems. Built around **IEC 60617** graphical standards, this tool allows students, electricians, and engineers to design, wire, test, and troubleshoot motor starter circuits directly in the browser.

---

## ✨ Key Features

### 📐 IEC 60617 CAD Workspace
* **Interactive Grid Canvas:** Place, move, rotate ($0^\circ, 90^\circ, 180^\circ, 270^\circ$), and duplicate electrical symbols with snap-to-grid precision.
* **Multi-Select & Box Drag:** Easily select and manipulate groups of components and wiring.
* **Standardized Color-Coded Wiring:** Draw wires with real-world industrial potential designations:
  * **L1** — Phase 1 (Brown)
  * **L2** — Phase 2 (Black)
  * **L3** — Phase 3 (Grey)
  * **N** — Neutral (Blue)
  * **PE** — Protective Earth (Green/Yellow)
  * **C1** — Control AC (Red)
  * **DC+** — Positive DC (Red/Rose)
  * **DC-** — Negative DC (Cyan/Blue)

### ⚡ Live Physics & Fault Simulation Engine
* **Real-Time Actuation:** Operate pushbuttons, switches, and relays interactively during live simulation. Contacts and power poles with matching **Device Tags** actuate dynamically alongside their corresponding coils.
* **Live Voltage Probe:** Hover over any wire or terminal during simulation to inspect real-time voltage levels and circuit potential (e.g., Live, Neutral, or Open/Floating).
* **Thermal Overload & Fault Detection:** Configure thermal overload relays to monitor 3-phase motors with customizable trip delays—automatically detecting and halting simulation on single-phasing or winding faults.
* **Configurable Power Supplies & Timers:** Customize industrial supply presets (Line-to-Line and Phase-Neutral voltages from `12 V` to `480 V`, AC/DC modes), step-down transformers, and timer/pulse delay intervals.

### 📋 Built-in Starter Circuit Templates
Jump straight into testing and learning with pre-built industrial starter templates:
1. **Direct-On-Line (DOL) Starter (`3~`)**
2. **Forward / Reverse Starter** (with mechanical/electrical interlocking)
3. **Star-Delta ($Y\text{-}\Delta$) Automatic Starter** (`KT1` timer-controlled)
4. **2-Speed Motor Control** (`LOW / HIGH`)

### 💾 Project Management & Export
* **Auto-Save Recovery:** Automatically saves your workspace progress locally so you can restore your last session anytime.
* **JSON Import / Export:** Save your schematics as `.json` project files or drag-and-drop existing `.json` files directly onto the canvas to load them.
* **PNG Schematic Export:** Export clean, high-resolution `.png` images of your circuit diagrams for documentation and reports.

---

## 🚀 Getting Started

### Using the Live Web App
No installation is required. Launch the simulator directly in your browser:
👉 **[Launch Motor Control Simulator](https://jeffry-lacanglacang.github.io/Motor-Control-Simulator/)**

### Running Locally
If you wish to run or modify the project locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/jeffry-lacanglacang/Motor-Control-Simulator.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd Motor-Control-Simulator
   ```
3. **Open in browser:**
   Open `index.html` directly in your preferred modern web browser, or serve it using a local development server (e.g., VS Code Live Server, `npx serve`, or `python -m http.server`).

---

## 🛠️ Quick Workflow Guide

1. **Build or Load a Circuit:**
   * Click **Launch Workspace** to start from a blank canvas, or select **Launch with DOL Starter Template** (or choose another circuit under **File → Starter Circuit Templates**).
2. **Place & Wire Components:**
   * Tap a symbol from the palette to place it on the grid.
   * Switch to **Draw Wire** ( &#x26A1;&#xFE0E; )
, select your conductor potential (`L1`, `L2`, `L3`, `N`, `C1`, etc.), and connect component terminals.
3. **Configure Properties:**
   * Click any component to open the **Properties Inspector**. Assign matching **Device Tags** (e.g., `KM1`, `KT1`, `F1`) to link coils with their auxiliary contacts and power poles, set voltage ratings, or adjust timer delays. Click **Apply Changes**.
4. **Simulate & Probe:**
   * Toggle **Simulate** mode. Click pushbuttons/switches to energize coils and start motors, and hover your cursor over wires to read live voltage measurements.

---

## 👤 Author

**Jeffry Lacanglacang**  
* GitHub: [@jeffry-lacanglacang](https://github.com/jeffry-lacanglacang)
* Live App: [Motor Control Simulator](https://jeffry-lacanglacang.github.io/Motor-Control-Simulator/)

---

## 📄 [License](./LICENSE)

Copyright © 2026 Jeffry Lacanglacang. All rights reserved.
