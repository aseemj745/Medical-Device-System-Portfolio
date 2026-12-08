# Hardware designs

[← Back to overview](../README.md)

Fifteen boards I designed in Altium Designer (some started in OrCAD and migrated). The first group runs the test systems in this portfolio; the second group is pacemaker and implant electronics. Dates come from each board's silkscreen or project files.

> No schematics, Gerbers or BOMs are published, only renders and photos.

**Test & production hardware**
[Tester board rev 1.0](#tester-board-rev-10-single-chamber) ·
[Tester board rev 2.1](#tester-board-rev-21-dual-chamber) ·
[Burn‑in L‑board](#burn-in-l-board) ·
[Burn‑in external board](#burn-in-external-board) ·
[Burn‑in control board v1 / v1.1](#burn-in-control-board-v1-replaced) ·
[Battery test board](#battery-test-board)

**Pacemaker & implant electronics**
[Programming wand 2.0](#programming-wand-20) ·
[BLE pacemaker (6‑layer)](#ble-pacemaker-6-layer) ·
[BM71 BLE pacer tester](#bm71-ble-pacer-tester) ·
[IS1871 BLE test board](#is1871-ble-test-board) ·
[BLE pacemaker test board](#ble-pacemaker-test-board) ·
[Dual‑chamber ASIC test jig](#dual-chamber-asic-test-jig) ·
[Rigid‑flex dual‑chamber](#rigid-flex-dual-chamber-design-study) ·
[DBS IPG test board](#dbs-ipg-test-board) ·
[External temporary pacemaker](#external-temporary-pacemaker)

---

# Test & production hardware

## Tester board rev 1.0 (single chamber)

<img src="../images/boards/tester-rev1-top.jpg" width="48%" alt="Tester board rev 1.0 top"> <img src="../images/boards/tester-rev1-bottom.jpg" width="48%" alt="Tester board rev 1.0 bottom">

- **When:** July 2025 · **Status:** fabricated, used in the first tester versions
- Shield‑style board for an Arduino with 7 relays driven by transistors: power from battery or supply, lead polarity, test loads (350 Ω, 500 Ω, 1 kΩ), and routing to BNC connectors for the oscilloscope and function generator
- Jig connector (supply, magnet coil, ground, case, ring, tip), meter jack, and a motor‑driver / limit‑switch header for the magnet jig
- Used by: [Pacemaker Tester](../systems/pacemaker-tester/) and [Circuit Tester](../systems/circuit-tester/), first versions

## Tester board rev 2.1 (dual chamber)

<img src="../images/boards/tester-rev2-1-top.jpg" width="48%" alt="Tester board rev 2.1 top"> <img src="../images/boards/tester-rev2-1-bottom.jpg" width="48%" alt="Tester board rev 2.1 bottom">

- **When:** January 2026 · **Status:** fabricated, in daily use on both test benches
- Arduino Mega carrier with **separate atrial and ventricular load banks** (350 Ω, 1 kΩ, 500 Ω, spare position, open, short), each relay with its own driver and flyback diode
- Connectors for single‑ and dual‑chamber pacemakers and circuits; battery, supply and meter switching
- Signal routing for two function‑generator and two oscilloscope channels, including a combined path and atrial‑tip routing for AV‑delay tests
- Motor driver header with home and end switches for the magnet / shaker jig
- Runs the [shared firmware](../systems/pacemaker-tester/#tester-board-command-interface) for both testers

## Burn-in L-board

<img src="../images/burn-in/l-board-top.jpg" width="48%" alt="Burn-in L-board top"> <img src="../images/burn-in/l-board-bottom.jpg" width="48%" alt="Burn-in L-board bottom">

- **When:** December 2025 · **Status:** fabricated, four boards inside the burn‑in oven
- 32 relay channels with transistor drivers and screw terminals, one DB37 connector
- L‑shape sized to sit along two edges of an oven shelf, leaving the middle free for the pacemakers
- Replaced the relay‑less version 1 boards: a relay per channel means pacemakers no longer share a reference ([why](../systems/burn-in-system/#how-it-evolved))
- Part of the [Burn‑In System](../systems/burn-in-system/)

<img src="../images/burn-in/burn-in-v2-development.jpg" width="97%" alt="First relay L-board on the development bench">

*The first relay L‑board on the development bench, with pacemakers connected.*

## Burn-in external board

<img src="../images/burn-in/external-board-top.jpg" width="48%" alt="Burn-in external board top"> <img src="../images/burn-in/external-board-bottom.jpg" width="48%" alt="Burn-in external board bottom">

- **When:** December 2025 · **Status:** fabricated, in use · co‑designed with a colleague (RS)
- Arduino Nano driving **8 × 16‑channel multiplexers** (two per port) for 128 relay channels through four DB37 ports
- BNC connectors to the oscilloscope and function generator; only one channel is ever connected at a time
- Part of the [Burn‑In System](../systems/burn-in-system/)

## Burn-in control board v1 (replaced)

<img src="../images/burn-in/burn-in-v1-control-board.jpg" width="48%" alt="Burn-in control board v1"> <img src="../images/burn-in/burn-in-v1-on-bench.jpg" width="48%" alt="Burn-in control board v1 on the bench">

- **When:** October 2025 (silkscreen 27/10/2025) · **Status:** fabricated and tested, then replaced by the relay L‑board + external board
- Arduino Nano and multiplexers selecting one of 24 channels from a plain 24‑terminal L‑board over a DB25 cable; BNC outputs to the oscilloscope and function generator
- One design for every board: the Nano is fitted on the first board, and P_IN / P_OUT side connectors daisy‑chain up to 4 boards
- **Lesson learned:** one common reference shared by all pacemakers on a board gave wrong rate and pulse‑width readings and made it impossible to mix single‑ and dual‑chamber devices. The fix was a relay per channel in version 2 ([full story](../systems/burn-in-system/#how-it-evolved))

<img src="../images/burn-in/burn-in-v1-control-board-top.jpg" width="48%" alt="Burn-in control board v1, top render"> <img src="../images/burn-in/burn-in-v1-control-board-bottom.jpg" width="48%" alt="Burn-in control board v1, bottom render">

*Version 1 in Altium, top and bottom: DB25 input, 24 channels, the Arduino Nano socket, BNC outputs and the P_IN / P_OUT chain connectors.*

<img src="../images/burn-in/burn-in-v1.1-control-board-top.jpg" width="48%" alt="Burn-in control board v1.1, top render">

- **Version 1.1** (November 2025, silkscreen 21/11/2025) · **Status:** designed, not fabricated
- Same board with an **indicator LED on every channel** (D1–D24, each with its own resistor)
- Version 2 followed a month later and replaced this board

## Battery test board

<img src="../images/boards/battery-test-board.jpg" width="60%" alt="Battery test board">

- **When:** April 2026 · **Status:** fabricated, in use
- 16 battery channels with individual load resistors, Arduino Nano, two 16‑channel multiplexers (positive and ground) sharing select lines
- Part of the [Battery Tester](../systems/battery-tester/)

---

# Pacemaker & implant electronics

## Programming wand 2.0

<img src="../images/boards/wand-2-layout.jpg" height="420" alt="Programming wand 2.0 layout"> <img src="../images/boards/wand-2-assembled.jpg" height="420" alt="Programming wand 2.0 assembled in its enclosure">

- **When:** April 2025 · **Status:** **released to production on the first iteration**
- Redesign of the handheld telemetry wand used to program and read pacemakers
- Migrated the design from OrCAD to Altium, made schematic updates, and replaced single SOT‑23‑3 transistors with combined SOT‑23‑6 packages to save space
- Fits the existing enclosure; signal‑strength LED bar on top

## BLE pacemaker (6-layer)

<img src="../images/boards/ble-pacer-6-layer-3d.jpg" width="48%" alt="BLE pacemaker 6-layer 3D render"> <img src="../images/boards/ble-pacer-6-layer-pcb.jpg" width="48%" alt="BLE pacemaker bare PCB">

- **When:** fabricated March 2025 · **Status:** fabricated
- Compact 6‑layer pacemaker board with a Bluetooth Low Energy module, shaped to fit an implant case
- Follows the earlier BM71 tester and the IS1871 test boards below

## BM71 BLE pacer tester

<img src="../images/boards/bm71-pacer-tester.jpg" width="60%" alt="BM71 based pacer tester">

- **Status:** fabricated and tested
- Earlier Bluetooth pacer test board built around the BM71 BLE module, before the 6‑layer design

## IS1871 BLE test board

<img src="../images/boards/is1871-ble-test-board.jpg" width="50%" alt="IS1871 BLE test board">

- **When:** February 2025 · **Status:** fabricated and tested; Bluetooth link worked
- Small evaluation board for the IS1871 BLE chip: antenna, crystals, matching network, header to a host controller

## BLE pacemaker test board

<img src="../images/boards/ble-pacemaker-test-board.jpg" width="60%" alt="BLE pacemaker test board">

- **Status:** fabricated
- A full pacemaker test board split into functional blocks: BLE, sense amplifier, pace output, electrogram (second microcontroller) and the main microcontroller
- Built after the IS1871 board proved the Bluetooth link

## Dual-chamber ASIC test jig

<img src="../images/boards/asic-test-jig-64-pin.jpg" width="45%" alt="Dual-chamber ASIC test jig">

- **Status:** designed
- Test jig for a dual‑chamber pacemaker ASIC: the chip with its support parts, every pin brought out to two 32‑pin headers (64 pins) for probing

## Rigid-flex dual-chamber (design study)

<img src="../images/boards/rigid-flex-3d.jpg" width="60%" alt="Rigid-flex board folded, 3D">

<img src="../images/boards/rigid-flex-top.jpg" width="48%" alt="Rigid-flex board unfolded, top"> <img src="../images/boards/rigid-flex-bottom.jpg" width="48%" alt="Rigid-flex board unfolded, bottom">

- **Status:** design only, not fabricated
- 6‑layer rigid‑flex dual‑chamber pacemaker board: two half‑round rigid sections joined by a flex section that folds them into a stack; the two middle signal layers continue through the flex

## DBS IPG test board

<img src="../images/boards/dbs-ipg-test-board.jpg" width="70%" alt="DBS IPG test board">

- **When:** August 2025 – January 2026 · **Status:** fabricated
- Imported a complete deep brain stimulation implantable pulse generator project from OrCAD into Altium, rebuilt its libraries, and laid out a test board
- Blocks: two stimulus generators, main microcontroller, LF transponder, wireless battery charging, power management, with test points for bring‑up

## External temporary pacemaker

<img src="../images/boards/temporary-pacer-indusr.jpg" width="60%" alt="External temporary pacemaker board">

- **When:** board January 2025, firmware September 2025 – January 2026 · **Status:** board designed; firmware tested on the oscilloscope
- External (not implanted) pacemaker with one rotary switch for rate and one for amplitude
- **Firmware (PIC18LF4520, MPLAB X / XC8):** the rate switch is read through the ADC and mapped to a 12‑step table (30 – 200 pulses per minute); one timer sets the beat interval, a second times the 1.5 ms pulse; the microcontroller sleeps between beats to save battery
