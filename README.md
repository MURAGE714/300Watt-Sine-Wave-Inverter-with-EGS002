# 300W Sine Wave Inverter Using EGS002

![Project Status](https://img.shields.io/badge/Project-Development-orange)
![Power](https://img.shields.io/badge/Output-300W-blue)
![Controller](https://img.shields.io/badge/Controller-EGS002-green)
![Design Software](https://img.shields.io/badge/Designed%20With-KiCad%209-red)

## ⚡ Project Overview

This project focuses on the design and development of a **300W Pure Sine Wave Inverter** using the EGS002 SPWM driver board.

The inverter is designed to convert low-voltage DC power from a battery into AC power with a sinusoidal output waveform.

The EGS002 module provides SPWM generation and inverter control functions, making it suitable for pure sine wave inverter applications.

## 🎯 Project Objectives

- Design a 300W pure sine wave inverter.
- Implement the EGS002 SPWM control module.
- Develop an efficient MOSFET-based power conversion stage.
- Design a reliable PCB using KiCad.
- Incorporate appropriate protection and safety features.
- Study DC-to-AC power conversion and inverter operation.

## 🔧 Main Components

| Component | Description |
|---|---|
| EGS002 | SPWM inverter driver module |
| MOSFETs | High-power switching devices |
| Gate Driver Circuit | MOSFET gate control |
| Transformer | Voltage step-up stage, depending on topology |
| DC Battery | Input power source |
| Capacitors | Filtering and DC bus stabilization |
| Resistors | Voltage sensing and gate circuitry |
| Cooling System | Heat dissipation |
| Fuse | Input overcurrent protection |

*Final component ratings and quantities will depend on the selected inverter topology and electrical specifications.*

## ⚙️ Project Specifications

| Parameter | Target |
|---|---|
| Rated Output Power | 300W |
| Output Waveform | Pure sine wave |
| Controller | EGS002 |
| Conversion | DC to AC |
| Switching Method | SPWM |
| Power Stage | MOSFET-based |
| PCB Design Software | KiCad 9 |
| Battery Voltage | To be specified |
| AC Output Voltage | To be specified |
| Output Frequency | To be specified |

## 🖥️ Design Software and Tools

- KiCad 9 – Schematic and PCB design.
- Oscilloscope – Waveform analysis.
- Digital Multimeter – Voltage and continuity measurements.
- Electronic Load – Output load testing.
- Soldering Station – PCB assembly.

## 📁 Repository Structure

```text
300W-Sine-Wave-Inverter-with-EGS002/
│
├── README.md
│
├── Schematic/
│   ├── Inverter-Schematic.pdf
│   └── Schematic.png
│
├── PCB/
│   ├── Inverter.kicad_pcb
│   ├── Inverter.kicad_pro
│   └── Inverter.kicad_sch
│
├── Manufacturing/
│   ├── Gerber/
│   └── Drill/
│
├── Components/
│   └── BOM.csv
│
├── Images/
│   ├── PCB-Layout.png
│   ├── PCB-3D-View.png
│   └── Circuit-Diagram.png
│
└── Documentation/
    └── Testing-Results.md
```

## 🔬 Working Principle

1. DC power is supplied by a battery.
2. The EGS002 generates SPWM control signals.
3. The MOSFET power stage switches the DC supply.
4. The inverter power stage produces an AC waveform.
5. The output filtering and/or transformer stage provides the required AC output, depending on the selected topology.

## 🛡️ Protection and Safety Features

The design should incorporate:

- Battery undervoltage protection.
- Input overcurrent protection.
- Output short-circuit protection.
- MOSFET overtemperature protection.
- Appropriate gate-driver protection.
- DC bus filtering.
- Adequate electrical insulation and PCB clearances.

## 📊 Testing and Validation

The following tests will be documented during development:

- DC input voltage verification.
- SPWM signal verification.
- MOSFET gate waveform analysis.
- Output voltage measurement.
- Output frequency measurement.
- Output waveform analysis.
- Load testing up to the rated power.
- Thermal performance testing.

## 🚧 Development Status

**Current Status:** Project development and PCB design.

Future milestones:

- [ ] Complete inverter schematic.
- [ ] Verify component ratings.
- [ ] Complete PCB layout.
- [ ] Perform electrical design review.
- [ ] Generate Gerber files.
- [ ] Manufacture PCB.
- [ ] Assemble components.
- [ ] Perform controlled testing.
- [ ] Validate 300W output performance.

## ⚠️ Safety Disclaimer

This project involves high-current DC circuits and potentially lethal AC voltages.

Construction, testing and operation should only be performed with appropriate electrical safety knowledge, suitable isolation, correctly rated protective equipment and proper test instruments.

Never connect an unverified inverter directly to household wiring or the utility grid.

## 👨‍💻 Author

**Powerhub Electronics**

Electrical and Electronics Engineering Projects

Nakuru, Kenya

## 📜 License

To be specified by the project author. Check component and EGS002 documentation licensing before redistribution.

---

*Designed for learning, experimentation and practical power electronics development.*
