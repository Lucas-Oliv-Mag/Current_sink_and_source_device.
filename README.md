<div align="center">

# 🔌 Isolated 4-20mA Signal Generator/Transmitter

### Sink & Source · 24V Powered · RS-485 Modbus RTU

[![Status](https://img.shields.io/badge/status-in%20development-yellow?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](#-license)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](#-how-to-contribute)
[![Hardware](https://img.shields.io/badge/type-hardware%20%2B%20firmware-orange?style=for-the-badge)](#)

<sub>An open source industrial instrumentation project: galvanic isolation, analog precision, and digital communication, all on a single board.</sub>

</div>

---

## 📖 About the project

This project aims to develop a **galvanically isolated 4 to 20 mA current signal generator/transmitter**, capable of operating in both **sink mode** and **source mode**, configurable via software. The device is powered by **24V DC** (industrial standard) and features an **RS-485 interface using the Modbus RTU protocol**, allowing the generated (or read) current value to be controlled and monitored remotely by a PLC, SCADA system, or any Modbus master.

The goal is to create both a bench/calibration tool and a module capable of being embedded in real processes — useful for simulating 4-20mA sensors/transmitters, testing PLC analog inputs, calibrating instrumentation loops, and serving as an isolated analog output controlled digitally.

> 💡 **Why does this matter?** 4-20mA current loops remain the de facto standard in industrial automation due to their noise immunity and fault detection capability (current = 0 → broken loop). Having an open source, isolated tool configurable via Modbus makes testing, teaching, and maintaining industrial instrumentation much easier.

---

## ✨ Features

- ✅ **4-20mA current generation** with precision control via DAC
- ✅ **Sink mode** — the device draws current from an external source in the loop
- ✅ **Source mode** — the device supplies current to the loop
- ✅ **Galvanic isolation** between the current loop, power supply, and digital communication
- ✅ **24V DC power supply**, industrial standard
- ✅ **RS-485 / Modbus RTU communication** for reading and writing the current value
- 🚧 **Modbus register map** — not yet defined (see [Roadmap](#-roadmap))
- 🚧 Software-based calibration
- 🚧 Visual status indication (LEDs) and loop fault diagnostics

*(Simplified diagram — subject to change as the project evolves.)*

---

## 🛠️ Technical specifications (planned)

| Parameter                  | Value / Description                        |
|-----------------------------|---------------------------------------------|
| Power supply                | 24V DC (industrial standard)                |
| Current output               | 4 to 20 mA                                  |
| Operating modes               | Sink and Source (selectable)               |
| Isolation                   | Galvanic (loop ⇄ control ⇄ power supply)   |
| Communication                | RS-485, Modbus RTU protocol                |
| Register map                 | 🚧 Being defined                           |
| DAC precision/resolution       | 🚧 To be defined                          |

> Final electrical specifications (accuracy, resolution, update rate, loop compliance voltage range, etc.) are still being defined and will be detailed as the hardware progresses.

---

## 📌 Project status

This project is **under active development** 🚧 and does not yet have a stable/released version. Some design decisions — such as the **Modbus register map** — are still open and are great starting points for anyone who wants to contribute ideas.

### Roadmap

- [ ] Define the isolation circuit topology
- [ ] Choose DAC and current driver topology (sink/source)
- [ ] Design the schematic (KiCad)
- [ ] PCB layout
- [ ] Define the Modbus RTU register map
- [ ] Base firmware (Modbus read/write + DAC control)
- [ ] Calibration routine
- [ ] Bench testing and isolation/accuracy validation
- [ ] Usage and installation documentation
- [ ] First hardware revision (Rev A)

---

## 🤝 How to contribute

This project **welcomes and encourages collaboration**! Whether you have experience in analog electronics, galvanic isolation, industrial communication protocols, embedded firmware, or even documentation — all help is welcome.

Ways to contribute:

1. 🍴 Fork the repository
2. 🌿 Create a branch for your contribution (`git checkout -b feature/my-contribution`)
3. 💬 Open an *issue* to discuss your idea before major changes (especially for the Modbus register map, which is still being defined)
4. ✅ Commit your changes (`git commit -m 'Add X'`)
5. 🚀 Submit a *Pull Request* explaining the motivation behind the change

**Areas where collaboration is especially welcome right now:**
- Defining the Modbus RTU register map
- Reviewing the electrical schematic (isolation, transient protection)
- Component suggestions (DAC, digital isolators, RS-485 transceiver)
- Firmware (Modbus RTU stack implementation)
- Bench testing and validation

If you have questions, open an *issue* with the `question` or `discussion` tag.

---

## 📂 Repository structure *(initial suggestion)*

```
.
├── hardware/        # Schematics and PCB layout (KiCad)
├── firmware/        # Firmware source code (MCU)
├── docs/             # Documentation, reference datasheets, design notes
└── README.md
```

*(Structure subject to change as the project evolves.)*

---

## 📜 License

This project is licensed under the terms of the **MIT License** — feel free to use, modify, and distribute it, respecting attribution. See the `LICENSE` file for more details.

---

<div align="center">

### ⭐ If you find this project useful or interesting, consider giving it a star!

Made with 🔧 and lots of coffee for the open source automation and electronics community.

</div>