# Christopher Hoover

**Chief Bottle Washer, [Murgatroid Heavy Industries, Ltd.](https://www.murgatroid.com/)**\
(Chief Engineer, [Impulse Labs](https://www.impulselabs.com/))\
Mountain View, California | Amateur radio **AI6KG**

I build tools for precision timing, radio, and electrical engineering,
mostly in Rust, with Python, C, and C++ where they fit.  I also
reverse-engineer old hardware and firmware so it keeps working.

---

### Time and frequency

| Project | What it is |
|---|---|
| [smartclock](https://github.com/charlieh0tel/smartclock) | HP / Agilent / Symmetricom SmartClock GPS receivers: monitoring tools, the firmware read and rewritten as C, and the boards mapped |
| [smartclock-oncore-emulator](https://github.com/charlieh0tel/smartclock-oncore-emulator) | Drop-in replacement for the Motorola VP Oncore GPS engine in HP and Symmetricom SmartClocks: a u-blox LEA-M8T and an STM32 that speak the Oncore protocol |
| [oncore-vp](https://github.com/charlieh0tel/oncore-vp) | The Motorola VP Oncore GPS engine in the HP 58503A, Z3801A, and Z3805A: memory map, clocking, and board notes |
| [chronymon](https://github.com/charlieh0tel/chronymon) | Monitoring for chrony |
| [centerclick-chrony](https://github.com/charlieh0tel/centerclick-chrony) | Mainline Linux, Debian, and chrony for the CenterClick NTP250 GPS time server, in place of the stock firmware |

### Motorola CPU32

| Project | What it is |
|---|---|
| [mc683xx](https://github.com/charlieh0tel/mc683xx) | Motorola MC68331 emulator: the CPU32 core, SIM, QSM, and GPT, board files, a GDB stub, and Python bindings |
| [mc683xx-bdm](https://github.com/charlieh0tel/mc683xx-bdm) | USB background debug mode (BDM) pod for CPU32 microcontrollers: a Raspberry Pi Pico carrier board, Rust firmware and host tools, gdb, and Python scripting |

### Radio

| Project | What it is |
|---|---|
| [rotaryclub](https://github.com/charlieh0tel/rotaryclub) | Pseudo-Doppler radio direction-finding system |
| [asl-dmr-bridge](https://github.com/charlieh0tel/asl-dmr-bridge) | AllStarLink to DMR bridge |
| [tamago](https://github.com/charlieh0tel/tamago) | Eggbeater antenna dimension generator with nec2c in the tuning loop |
| [endfed](https://github.com/charlieh0tel/endfed) | End-fed random-wire length calculator, and the NEC work behind it |
| [nec2-js](https://github.com/charlieh0tel/nec2-js) | NEC-2 antenna modeling for JavaScript: nec2c and nec2++ compiled to WebAssembly, plus a deck builder |
| [sinad_meter](https://github.com/charlieh0tel/sinad_meter) | Software SINAD meter for receiver sensitivity testing, from a sound card or Analog Discovery 3 |
| [weather-rs](https://github.com/charlieh0tel/weather-rs) | METARs, NWS forecasts, and alerts: printed, spoken, saved as audio, or played on an AllStar node |

### Electrical engineering and lab tools

| Project | What it is |
|---|---|
| [ee-instruments](https://github.com/charlieh0tel/ee-instruments) | Instrument drivers for lab equipment |
| [agilent-82357](https://github.com/charlieh0tel/agilent-82357) | Agilent/Keysight 82357A and 82357B USB/GPIB adapters in user space, as a pyvisa backend |
| [ee-dev-process](https://github.com/charlieh0tel/ee-dev-process) | PCB design and assembly checklists: schematic, layout, and library review, release package, and MCO |
| [ee_tooling](https://github.com/charlieh0tel/ee_tooling) | KiCad board tooling: fab release packages with per-fab profiles, DRC/ERC rule sets, style checks, placement scoring, via stitching, and design review |
| [ut325f-rs](https://github.com/charlieh0tel/ut325f-rs) | Rust tools for the UNI-T UT325F thermometer |
| [temper](https://github.com/charlieh0tel/temper) | PCsensor TEMPerGold/TEMPerHUM: Rust library, CLI, and Linux IIO daemon |
| [labtracer](https://github.com/charlieh0tel/labtracer) | Python driver for Jeio Tech lab ovens (LabTracer RS-232 protocol) |
| [usbrelay-rs](https://github.com/charlieh0tel/usbrelay-rs) | Rust crate to talk to USB relays |

### Infrastructure

| Project | What it is |
|---|---|
| [deb-workflows](https://github.com/charlieh0tel/deb-workflows) | Reusable GitHub Actions workflows: CI for Rust, Python, and Go, dependency auditing, and binary and `.deb` releases |
| [ci-dashboard](https://github.com/charlieh0tel/ci-dashboard) | CI status and open pull requests across my repositories |
| [apt-repo](https://github.com/charlieh0tel/apt-repo) | APT repository hosted on GitHub Pages |
| [jackerymon](https://github.com/charlieh0tel/jackerymon) | Monitor for Jackery power stations |
| [renogymon](https://github.com/charlieh0tel/renogymon) | Monitor for Renogy power gear |
| [wg-netns](https://github.com/charlieh0tel/wg-netns) | WireGuard with Linux network namespaces |
| [tsproxy](https://github.com/charlieh0tel/tsproxy) | Tailscale TCP proxy |
| [agent-tools](https://github.com/charlieh0tel/agent-tools) | Small CLI tools for working with coding agents (Claude Code, Codex) |

### Old iron

| Project | What it is |
|---|---|
| [pdp11_stuff](https://github.com/charlieh0tel/pdp11_stuff) | PDP-11 work: a scripted 2.11BSD disk image build for SIMH, and ROM dumps from MRV11-C cards |
| [gcc-pdp11](https://github.com/charlieh0tel/gcc-pdp11) | pdp11-aout cross toolchain (binutils 2.47, GCC 16.2.0) for 2.11BSD |
| [vax_stuff](https://github.com/charlieh0tel/vax_stuff) | Scripted SIMH installs of NetBSD and 4.3BSD-Quasijarus on an emulated MicroVAX 3900 |

---

<sub>Web: [murgatroid.com](https://www.murgatroid.com/) | X: [@charlieh0tel](https://x.com/charlieh0tel)</sub>
