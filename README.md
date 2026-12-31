# Simple Three-Transistor AM Broadcast Band Receiver

This repository contains the design files, construction notes, and SPICE simulations for a simple-to-construct **AM broadcast band (Medium Wave) radio receiver** built around just three transistors. Audio output is strong enough to be heard directly using any typical wired earphones or headphones (as well as a crystal earpiece), using only a short telescopic antenna alongside the ferrite rod coil.

All components are standard, easy-to-source through-hole parts. Although the original receiver was built on a prototyping board with a ground plane, a complete **KiCad schematic and PCB design** is included, along with ready-to-manufacture Gerber files that can be sent directly to any low-cost PCB fabrication service.

![Prototype three-transistor AM receiver built on prototyping board](assets/am-radio-pic.jpg)

## Quick Links

- **Printable Schematic (PDF):** [simple-am-rx.pdf](simple-am-rx.pdf) *(convenient for printing and bench reference)*
- **PCB Gerber Files (Direct ZIP Download):** [export-simple-am-rx-gerbers-rev1.zip](https://github.com/shabaz123/simple-am-rx/raw/main/export-simple-am-rx-gerbers-rev1.zip) *(also available unzipped in [`gerbers/`](gerbers/))*
- **KiCad Hardware Project:** [`simple-am-rx.kicad_pro`](simple-am-rx.kicad_pro) | [`simple-am-rx.kicad_sch`](simple-am-rx.kicad_sch) | [`simple-am-rx.kicad_pcb`](simple-am-rx.kicad_pcb)
- **Simulation Files (`sim_version/`):**
  - KiCad Simulation Project & Workbook: [`sim_version.kicad_sch`](sim_version/sim_version.kicad_sch) | [`sim_version.wbk`](sim_version/sim_version.wbk)
  - LTspice Schematic: [`AM_Receiver_LTspice.asc`](sim_version/AM_Receiver_LTspice.asc)
  - Generic SPICE Netlist: [`AM_Receiver.cir`](sim_version/AM_Receiver.cir)

---

## Circuit Overview & Schematic

The circuit is powered from a standard 9V PP3 battery and consists of four main sections:

1. **Tuned Circuit:** A tapped ferrite rod coil (`L1`) resonated by a variable tuning capacitor (`C6`), coupled to a short telescopic antenna via `C7`.
2. **RF Amplifier:** A high-input-impedance cascode stage formed by an N-channel JFET (`Q1`, BF256B) and an NPN transistor (`Q2`, BC547B) with an inductive collector load (`L2`, `L3`, damped by `R3`).
3. **AM Detector:** A low-forward-voltage Schottky diode (`D1`, 1N5711) envelope detector that demodulates the amplified RF carrier.
4. **Audio Buffer:** A source-follower JFET stage (`Q3`, BF256B) that buffers the high-impedance detector output so it can drive standard earphones or headphones connected to the 3.5 mm stereo jack (`J1`).

For a high-resolution, print-friendly version of the full schematic (including the power switch and LED indicator), open **[simple-am-rx.pdf](simple-am-rx.pdf)**.

![Simple AM Receiver Schematic](assets/simple-am-rx-schematic-rev1.png)

---

## PCB Design & Variable Capacitor Support

While the circuit works great on a copper ground-plane prototyping board, the repository includes a full two-layer KiCad PCB design ready for fabrication. You can [download `export-simple-am-rx-gerbers-rev1.zip` directly](https://github.com/shabaz123/simple-am-rx/raw/main/export-simple-am-rx-gerbers-rev1.zip) and upload it as-is to any low-cost PCB manufacturer.

![3D Render of the Simple AM Receiver PCB](assets/am-pcb-render.png)

![Top-down View of the PCB Layout](assets/am-pcb-render-top.png)

### Flexible Variable Capacitor Footprint

Polyvaricon miniature variable tuning capacitors vary by supplier, so the PCB footprint for `C6` is designed to accept **at least two different variable capacitor models** (such as the **CBM-444HF** and **BF443**) in case one model becomes unavailable. Multiple capacitor sections can be paralleled on the board to achieve the desired tuning capacitance range.

The diagram below shows the pinout, approximate section capacitances, and shaft dimensions for the **CBM-444HF**:

![CBM-444HF Variable Capacitor Pinout and Dimensions](assets/cbm-444hf-variable-capacitor-pinout.png)

---

## Ferrite Rod Coil Winding & Mounting

The ferrite rod inductor (`L1`) uses a **10 mm diameter × 100 mm ferrite rod** wound with **0.3 mm enameled copper wire (ECW)** in **five connected segments** (from bottom/ground end to top: **10T, 40T, 30T, 30T, and 20T**).

To make experimentation and impedance matching easy without cutting separate windings:

1. **Wind in connected segments with twisted loops:** At the end of each winding segment, bring out a short loop of wire, twist it tightly together, and continue winding the next segment directly on the rod.
2. **Trim and tin into tap stubs:** Once all segments are wound and secured, cut the tips of the twisted loops and tin them with solder (scraping or burning off the enamel insulation) to leave neat, short wire stubs. This provides a selection of intermediate coil taps to try when adjusting tuning range, selectivity, and antenna/amplifier coupling.
3. **Mount via a long pin header:** Solder the tinned wire stubs directly onto pins along a long 2.54 mm pitch pin header strip. The combined **ferrite rod, tapped coil, and pin-header assembly** is then soldered straight into matching holes along the top edge of the PCB.

![Winding technique showing a twisted wire loop tap on the ferrite rod](assets/winding-technique.jpg)

---

## Circuit Simulation

Most of the receiver's electronic functionality (RF amplification, frequency response, envelope detection, and audio buffering) can be simulated in SPICE. All simulation files are located in the [`sim_version/`](sim_version/) folder:

- **KiCad Simulation Project & Workbook:** [`sim_version/sim_version.kicad_pro`](sim_version/sim_version.kicad_pro), [`sim_version/sim_version.kicad_sch`](sim_version/sim_version.kicad_sch), and [`sim_version/sim_version.wbk`](sim_version/sim_version.wbk) (using models in [`sim_version/spice_lib/`](sim_version/spice_lib/)).
- **LTspice Version:** [`sim_version/AM_Receiver_LTspice.asc`](sim_version/AM_Receiver_LTspice.asc)
- **Generic SPICE Netlist:** [`sim_version/AM_Receiver.cir`](sim_version/AM_Receiver.cir) *(self-contained netlist with embedded semiconductor models)*

### 1. Simulating the RF Amplifier Only (`TRAN` and `AC`)

By default, the KiCad simulation schematic is configured to test just the cascode RF amplifier portion, as shown below:

![KiCad schematic configured to simulate only the RF amplifier](assets/sim-rf-only.png)

Notice how the **`RF_SIGNAL`** net label is attached to the **`VSIN` (`V1`)** voltage source signal wire, while the amplifier output (`RF_AMPLIFIED`) is disconnected from the detector diode. This setup is useful for running:
- **`TRAN` (Transient) simulation:** Inspecting the time-domain RF waveform and amplifier gain at a fixed carrier frequency (e.g., 1 MHz).
- **`AC` (Small-Signal Frequency Response) simulation:** Plotting the gain and phase response of the RF amplifier across frequency, as shown below:

![Simulated AC frequency response of the RF amplifier stage](assets/sim-freq-resp.png)

### 2. Simulating Full AM Modulation, Demodulation & Buffering

To simulate an amplitude-modulated RF signal all the way through detection and audio buffering in KiCad:

1. Move the **`RF_SIGNAL`** net label from the `VSIN` (`V1`) source over to the **`BSOURCE` (`B1`)** behavioral source wire, which is configured to generate a 1 MHz RF carrier modulated by a 1 kHz audio tone (80% modulation depth).
2. Connect the **`RF_AMPLIFIED`** output of the RF amplifier to the **anode of the `1N5711` (`D1`)** Schottky diode (either with a wire or by placing a matching `RF_AMPLIFIED` label on the diode anode).
3. Run a **`TRAN`** simulation (for example, over `4 ms`) to view the modulated input, the amplified RF envelope (`V(/RF_AMPLIFIED)`), the detected audio envelope at the diode cathode, and the buffered output (`V(/AUDIO_OUT)`):

![KiCad transient simulation showing AM amplification, demodulation, and audio output](assets/sim_demod_trace.png)

### LTspice & Generic SPICE Simulation

If you prefer **LTspice** or another SPICE simulator, open [`sim_version/AM_Receiver_LTspice.asc`](sim_version/AM_Receiver_LTspice.asc) or run [`sim_version/AM_Receiver.cir`](sim_version/AM_Receiver.cir). Both are pre-wired with the modulated AM source connected through the RF amplifier, 1N5711 detector, and BF256B audio buffer:

![LTspice schematic and transient demodulation simulation](assets/LTspice_sim_screenshot.png)

---

## Parts List

| Reference   | Qty | Value               | Description                                                  |
| ----------- | --- | ------------------- | ------------------------------------------------------------ |
| ANT1        | 1   | Antenna             | Telescopic Antenna and screw                                 |
| BATT1       | 1   | 9V PP3              | PP3 battery clip and battery                                 |
| C1,C2,C4,C9 | 4   | 100n                | Ceramic capacitor (Disc or MLCC), 5mm pitch                  |
| C3          | 1   | 10n                 | Ceramic capacitor (Disc or MLCC), 5mm pitch                  |
| C5,C10      | 2   | 10u                 | Electrolytic Capacitor, 5mm dia, 10V minimum                 |
| C6          | 1   | CBM-444HF           | Variable Tuning Cap, CBM-444HF or BF443                      |
| C7          | 1   | 22p                 | Ceramic capacitor (Disc or MLCC), 2.5mm pitch                |
| C8          | 1   | 47p                 | Ceramic capacitor (Disc or MLCC), 2.5mm pitch                |
| C11         | 1   | 2.2u                | Electrolytic Capacitor, 5mm dia, 10V minimum                 |
| D1          | 1   | 1N5711              | Schottky Diode DO-35, Alternative might be BAT-42 (untested) |
| D2          | 1   | RED                 | 3mm LED, high efficiency                                     |
| M2.5        | 3   | Screws/Nuts/Spacers | Screws M2.5mm, for securing the PCB in any custom enclosure  |
| J1          | 1   | 3.5mm Socket Stereo | Stereo 3.5mm Audio Socket, CUI SJ1-3525N or AliExpress ver   |
| L1          | 1   | Ferrite_Rod         | RVFM A2-AR-10X100 or any intended for AM receivers           |
| L2,L3       | 2   | 1mH                 | 4mm dia 9.5mm long inductors (available from AliExpress)     |
| Q1,Q3       | 2   | BF256B              | N-ch Depletion JFET, alternative may be PN4416               |
| Q2          | 1   | BC547B              | NPN Transistor, alternative may be BC549B                    |
| R1,R2       | 2   | 10k                 | 1/4W or 1/8W resistor                                        |
| R3          | 1   | 22k                 | 1/4W or 1/8W resistor                                        |
| R4          | 1   | 1k                  | 1/4W or 1/8W resistor                                        |
| R5          | 1   | 0R                  | 1/4W or 1/8W resistor or wire link                           |
| R6,R11      | 2   | 100k                | 1/4W or 1/8W resistor                                        |
| R7          | 1   | 470k                | 1/4W or 1/8W resistor                                        |
| R8          | 1   | 100R                | 1/4W or 1/8W resistor                                        |
| R9          | 1   | 2.2M                | 1/4W or 1/8W resistor                                        |
| R10         | 1   | 2.2k                | 1/4W or 1/8W resistor                                        |
| R12         | 1   | 4.7k                | 1/4W or 1/8W resistor                                        |
| SW1         | 1   | PN12S               | C&K/Littelfuse PN12S latching switch                         |
| n/a         | 1   | Earphones           | Crystal earpiece or normal earphones/headphones              |
| n/a         | 1   | Button Cap          | Plastic cap for switch, 2.8x2.8 hole (avail from AliExpress) |
| n/a         | 1   | Tuning Wheel        | Plastic tuning wheel and screw (or DIY, possibly difficult)  |
