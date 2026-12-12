# Christopher Hoover

**Chief Bottle Washer, [Murgatroid Heavy Industries, Ltd.](https://www.murgatroid.com/)**\
(Chief Engineer, [Impulse Labs](https://www.impulselabs.com/))\
Mountain View, California | Amateur radio **AI6KG**

I build tools for precision timing, radio, and electrical engineering,
mostly in Rust, with Python, C, and C++ where they fit.  I also
reverse-engineer old hardware and firmware so it keeps working.

---

| Project | What it is |
|---|---|
| **Time and frequency** | |
| [smartclock](https://github.com/charlieh0tel/smartclock) | HP / Agilent / Symmetricom SmartClock GPS receivers: monitoring tools, firmware rewritten as C, and board maps |
| [smartclock-oncore-emulator](https://github.com/charlieh0tel/smartclock-oncore-emulator) | Drop-in VP Oncore replacement for HP and Symmetricom SmartClocks: a u-blox LEA-M8T and an STM32 speaking the Oncore protocol |
| [oncore-vp](https://github.com/charlieh0tel/oncore-vp) | Motorola VP Oncore GPS engine (HP 58503A, Z3801A, Z3805A): memory map, clocking, and board notes |
| [chronymon](https://github.com/charlieh0tel/chronymon) | Monitoring for chrony |
| [centerclick-chrony](https://github.com/charlieh0tel/centerclick-chrony) | Mainline Linux, Debian, and chrony for the CenterClick NTP250 GPS time server |
| [hp-z3817a](https://github.com/charlieh0tel/hp-z3817a) | HP Z3817A GPS reference: partial reverse-engineered schematic of its power and interface board, and a breakout board (KiCad) |
| **Motorola CPU32** | |
| [mc683xx](https://github.com/charlieh0tel/mc683xx) | Motorola MC68331 emulator: CPU32 core, SIM, QSM, GPT, board files, GDB stub, and Python bindings |
| [mc683xx-bdm](https://github.com/charlieh0tel/mc683xx-bdm) | USB BDM pod for CPU32 microcontrollers: Raspberry Pi Pico carrier board, Rust firmware and host tools, gdb, and Python |
| **Radio** | |
| [rotaryclub](https://github.com/charlieh0tel/rotaryclub) | Pseudo-Doppler radio direction-finding system |
| [ddf_array](https://github.com/charlieh0tel/ddf_array) | Antenna switching boards for a 4-element pseudo-Doppler DF array, 2 m and 70 cm (KiCad) |
| [asl-dmr-bridge](https://github.com/charlieh0tel/asl-dmr-bridge) | AllStarLink to DMR bridge |
| [tamago](https://github.com/charlieh0tel/tamago) | Eggbeater antenna dimension generator, tuned with nec2c |
| [endfed](https://github.com/charlieh0tel/endfed) | End-fed random-wire length calculator and the NEC work behind it |
| [nec2-js](https://github.com/charlieh0tel/nec2-js) | NEC-2 for JavaScript: nec2c and nec2++ compiled to WebAssembly |
| [sinad_meter](https://github.com/charlieh0tel/sinad_meter) | Software SINAD meter for receiver sensitivity, from a sound card or Analog Discovery 3 |
| [weather-rs](https://github.com/charlieh0tel/weather-rs) | METARs, NWS forecasts, and alerts: printed, spoken, saved as audio, or played on AllStar |
| [tbox](https://github.com/charlieh0tel/tbox) | Ham transceiver companion box: two headsets with mixable mics, PTT, isolated line out, and rig-specific cables (KiCad) |
| [rpi_hats](https://github.com/charlieh0tel/rpi_hats) | Raspberry Pi HATs: SA818 radio module, NiceRF LoRa1262, and HAT and uHAT board templates (KiCad) |
| [emi_magloop](https://github.com/charlieh0tel/emi_magloop) | Magnetic loop preamp (500 Hz to 1.9 MHz, 41 to 52 dB gain) and loop coupler (KiCad) |
| **Electrical engineering and lab tools** | |
| [ee-instruments](https://github.com/charlieh0tel/ee-instruments) | Instrument drivers for lab equipment |
| [agilent-82357](https://github.com/charlieh0tel/agilent-82357) | User-space pyvisa backend for Agilent/Keysight 82357A and 82357B USB/GPIB adapters |
| [ee-dev-process](https://github.com/charlieh0tel/ee-dev-process) | PCB design and assembly checklists: schematic, layout, library review, release package, and MCO |
| [ee_tooling](https://github.com/charlieh0tel/ee_tooling) | KiCad tooling: fab release packages, DRC/ERC rules, style checks, placement scoring, via stitching, and design review |
| [kicad_libs](https://github.com/charlieh0tel/kicad_libs) | My KiCad 10 symbols, footprints, 3D models, and part datasheets |
| [ee-calcs](https://github.com/charlieh0tel/ee-calcs) | EE calculators (CAN bit timing, pi-pad attenuators, thermistors) and an Agilent scope serial decoder |
| [ee_stuff](https://github.com/charlieh0tel/ee_stuff) | Design derivations, published as [PDFs](https://charlieh0tel.github.io/ee_stuff/), and older boards |
| [ut325f-rs](https://github.com/charlieh0tel/ut325f-rs) | Rust tools for the UNI-T UT325F thermometer |
| [temper](https://github.com/charlieh0tel/temper) | PCsensor TEMPerGold/TEMPerHUM: Rust library, CLI, and Linux IIO daemon |
| [labtracer](https://github.com/charlieh0tel/labtracer) | Python driver for Jeio Tech LabTracer lab ovens (RS-232) |
| [usbrelay-rs](https://github.com/charlieh0tel/usbrelay-rs) | Rust crate for USB relays |
| **Infrastructure** | |
| [deb-workflows](https://github.com/charlieh0tel/deb-workflows) | Reusable GitHub Actions workflows: Rust, Python, and Go CI, dependency audits, and binary and `.deb` releases |
| [ci-dashboard](https://github.com/charlieh0tel/ci-dashboard) | CI status and open pull requests across my repos |
| [apt-repo](https://github.com/charlieh0tel/apt-repo) | APT repository hosted on GitHub Pages |
| [jackerymon](https://github.com/charlieh0tel/jackerymon) | Monitor for Jackery power stations |
| [renogymon](https://github.com/charlieh0tel/renogymon) | Monitor for Renogy power gear |
| [wg-netns](https://github.com/charlieh0tel/wg-netns) | WireGuard with Linux network namespaces |
| [tsproxy](https://github.com/charlieh0tel/tsproxy) | Tailscale TCP proxy |
| [agent-tools](https://github.com/charlieh0tel/agent-tools) | Small CLI tools for coding agents (Claude Code, Codex) |
| **Old iron** | |
| [pdp11_stuff](https://github.com/charlieh0tel/pdp11_stuff) | PDP-11: a scripted 2.11BSD disk image build for SIMH, MRV11-C ROM dumps, and a PDP-11/03 front panel board with Arduino emulator firmware |
| [gcc-pdp11](https://github.com/charlieh0tel/gcc-pdp11) | pdp11-aout cross toolchain (binutils 2.47, GCC 16.2.0) for 2.11BSD |
| [vax_stuff](https://github.com/charlieh0tel/vax_stuff) | Scripted SIMH installs of NetBSD and 4.3BSD-Quasijarus on a MicroVAX 3900 |

---

<sub>Web: [murgatroid.com](https://www.murgatroid.com/) | X: [@charlieh0tel](https://x.com/charlieh0tel)</sub>
