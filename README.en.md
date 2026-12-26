# Physicshower

[简体中文](README.md) | **English**

[![GitHub Stars](https://img.shields.io/github/stars/WangZiCh/physicshower?style=social)](https://github.com/WangZiCh/physicshower/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/WangZiCh/physicshower?style=flat-square&logo=github&label=Forks)](https://github.com/WangZiCh/physicshower/forks)
[![GitHub Issues](https://img.shields.io/github/issues/WangZiCh/physicshower?style=flat-square&logo=github&label=Issues)](https://github.com/WangZiCh/physicshower/issues)
[![Last Commit](https://img.shields.io/github/last-commit/WangZiCh/physicshower?style=flat-square&logo=git&label=Last%20Commit)](https://github.com/WangZiCh/physicshower/commits)
[![License](https://img.shields.io/github/license/WangZiCh/physicshower?style=flat-square&label=License)](LICENSE)
[![Top Language](https://img.shields.io/github/languages/top/WangZiCh/physicshower?style=flat-square&label=Top%20Language)](https://github.com/WangZiCh/physicshower/search?l=python)

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/PySide6-Qt%206-41CD52?style=flat-square&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![numpy](https://img.shields.io/badge/numpy-2.x-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)

> A circuit drawing and simulation tool for middle school physics education

Place circuit components on the canvas and connect them with wires. The program automatically solves the circuit and displays the current and voltage readings of each component in real time, helping students understand series, parallel, and mixed circuits.

---

## Table of Contents

- [Features](#features)
- [Components](#components)
- [User Guide](#user-guide)
- [How Circuit Solving Works](#how-circuit-solving-works)
- [Requirements](#requirements)
- [Installation and Running](#installation-and-running)
- [Packaging as an Executable](#packaging-as-an-executable)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)
- [GitHub Stats](#github-stats)
- [License](#license)

---

## Features

- **Rich set of components**: 9 types of components — cell, battery pack, switch, bulb, resistor, rheostat, diode, ammeter, and voltmeter.
- **Free-form circuit drawing**: Click a button on the right panel to add a component; hold the left mouse button near a component port and drag to connect wires. Wires are strictly horizontal or vertical.
- **Automatic simulation**: After adding/removing components, moving components, toggling switches, adding/removing wires, or editing properties, the circuit is re-solved automatically — no manual refresh needed.
- **Real-time readings**: Ammeters and voltmeters display simulation readings directly; bulb brightness changes with actual power.
- **Short-circuit warning**: When the battery is short-circuited (or the load is too large), the battery turns orange as a warning, without any pop-up interrupting the operation.
- **Precise interaction**: Single-click a switch to toggle it; dragging only moves the component. Components move on a 10×10 pixel grid, and wires follow components automatically.
- **Property window**: Right-click a component to view or edit its electrical parameters, such as voltage, internal resistance, resistance, and rheostat position.

---

## Components

| Component | Default parameters | Editable in property window | Notes |
| --- | --- | --- | --- |
| Cell 🔋 | EMF 3V, internal resistance 0.5Ω | Voltage, internal resistance | Turns orange when short-circuited |
| Battery pack 🔋🔋 | EMF 6V, internal resistance 1.0Ω | Voltage, internal resistance | Two cells in series |
| Switch 🔘 | — | Not editable (read-only state) | Single-click toggles closed/open |
| Bulb 💡 | Resistance 10Ω | Resistance | Brightness determined by actual power; 2W is full brightness |
| Resistor ⚡ | Resistance 10Ω | Resistance | Resistance value shown on canvas |
| Rheostat 🎚 | Total resistance 10Ω, position 50% | Total resistance, position percentage | Effective resistance = total resistance × position% |
| Diode ▶\| | — | Read-only current, voltage | Anode on the left, cathode on the right |
| Ammeter Ⓐ | Internal resistance 1e-6Ω | Read-only current, voltage | Ideal ammeter |
| Voltmeter Ⓥ | Internal resistance 1e9Ω | Read-only current, voltage | Ideal voltmeter |

---

## User Guide

### Mouse Operations

| Operation | Effect |
| --- | --- |
| Click a component button on the right panel | Adds a component at the center of the canvas |
| Drag a component with the left mouse button | Moves the component on a 10×10 pixel grid; wires follow automatically |
| Hold the left mouse button near a component port (within 20px) and drag | Pulls out a preview wire; release on another port to connect |
| Single-click a switch | Toggles the switch between closed and open |
| Right-click a component | Opens a menu: Properties / Delete |
| Right-click a wire | Opens a menu: Delete wire |

### Steps

1. Click a component button on the right panel to add the component to the canvas.
2. Hold the left mouse button near a component port and drag to pull out a wire and connect it to another port.
3. Drag components to adjust their positions; wires follow automatically.
4. Single-click a switch to toggle its on/off state.
5. Right-click a component to open its property window and modify parameters; the simulation refreshes automatically after circuit changes — observe each component's readings.
6. Use **Refresh 🔄️** on the right to re-run the simulation manually, and **🗑 Clear Canvas** to remove all components and wires at once.

---

## How Circuit Solving Works

The solver uses **Modified Nodal Analysis (MNA)** and solves linear equation systems with numpy. It supports power sources with internal resistance, as well as series, parallel, and mixed circuits.

Solving steps:

1. **Node identification**: A union-find structure merges all component ports into circuit nodes based on wire connections.
2. **Reference node**: The negative terminal of a cell/battery pack is preferred as the ground node.
3. **Source modeling**: Each cell is split into an "ideal voltage source + series internal resistance" model, introducing an internal node.
4. **Matrix stamping**: Component admittances and voltage-source constraints are stamped into the MNA matrix, with a tiny conductance `GMIN = 1e-12` added to avoid singular matrices caused by floating nodes.
5. **Diode iteration**: An ideal diode has a forward resistance of 1e-6Ω and a reverse resistance of 1e9Ω. The solver first assumes forward conduction, then iteratively corrects the state based on the voltage across it (up to 10 iterations).
6. **Result write-back**: The voltage and current of each component are computed and written back to the component to update its readings and drawing.

Component models:

- Resistor, bulb: linear resistance
- Rheostat: effective resistance = total resistance × position percentage
- Switch: excluded from solving when open; a very large admittance simulates zero resistance when closed
- Ammeter / voltmeter: ideal models with extremely small / extremely large resistance
- Battery short-circuit detection: marked as a short-circuit warning when the current reaches `emf / internal_r`

---

## Requirements

- Python 3.11+
- PySide6
- numpy

---

## Installation and Running

```bash
pip install PySide6 numpy
python main.py
```

---

## Packaging as an Executable

```bash
pip install pyinstaller
pyinstaller physicshower.spec
```

The packaged executable is located at `dist/physicshower.exe`.

---

## Project Structure

```
physicshower/
├── main.py        # Entry point: main window layout and simulation scheduling
├── canvas.py      # Circuit canvas: component management, wire connection, property dialogs, simulation scheduling
├── components.py  # Component definitions: base class, drawing and interaction of each component
├── panel.py       # Right-side component selection panel
├── solver.py      # Circuit solver (MNA + numpy)
├── physicshower.spec  # PyInstaller packaging configuration
├── logo.ico / logo.svg
└── README.md
```

---

## Known Limitations

- Only DC steady-state circuits are supported; AC, capacitors, inductors, and transient processes are not covered.
- The diode uses an ideal piecewise-linear model and does not simulate real V-I characteristic curves.
- Saving/loading circuit files is not supported at present.

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=WangZiCh&repo=physicshower&show_icons=true&hide_border=true" alt="GitHub Stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=WangZiCh&repo=physicshower&layout=compact&hide_border=true" alt="Top Languages" height="165" />
</p>

<p align="center">
  <img src="https://api.star-history.com/svg?repos=WangZiCh/physicshower&type=Date" alt="Star History" width="600" />
</p>

If this project helps you, feel free to give it a ⭐ Star!

---

## License

This project is open source under the MIT License, Copyright (c) 2026 王子宸.

---

> Note: The code contains AI-generated parts.
