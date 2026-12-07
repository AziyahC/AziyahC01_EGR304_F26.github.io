### Hardware V2.0 — Proposed Design Improvements

#### Overview
Based on hardware bring-up, bench testing, and subsystem verification of the PCB, several electrical and layout improvements have been identified for a potential Hardware Version 2.0. While the Revision 1.0 board successfully regulated the +12V barrel jack input (`J1`) to +5V via `U1` (`L7805ABV-DG`) and 
established UART1 communication over the 8-pin ribbon header (`J2`), integrating the acoustic sensing stage revealed opportunities to improve reliability, signal routing, and power protection.

#### 1. Direct PCB Integration of the Analog Front-End (`MCP6004`)
In Revision 1.0, the PCB schematic (`U5`) was originally laid out for a digital I²C `DHT20` sensor with 4.7 kΩ pull-up resistors (`R5`, `R6`) tied to `+5V`.
When transitioning to the microphone and `MCP6004` inverting amplifier circuit, the analog conditioning stage had to be built on an external dev breadboard and bridged into the main PCB.

* **V2.0 Improvement:** Replace the `U5` `DHT20` header and `R5`/`R6` pull-ups with an onboard `MCP6004` op-amp stage, microphone header, 2.5V reference divider, and `10 kΩ` potentiometer directly on the PCB.
* **Reasoning:** The main reason for the external Dev Breadboard is to satisfy the op-amp requirement for the course project which required me to connect the dev board to my version 1 PCB through the spare pins `J3` .

#### 2. Routing Analog Output to a Native ADC Pin (`RA0 / ANA0`)
In the Revision 1.0 schematic, `U5` Pin 2 (`SDA`) was routed to `RB2` (and broken out to `J3` Pin 3 as `SPARE_RB2`), while `RA0` (`ANA0`) was assigned exclusively to `DEBUG_LED` (`D1`) through `R4`. On the PIC18F57Q43 Curiosity Nano pin layout, 
`RA0` is a primary dedicated analog input (`ANA0`), whereas `RB2` is primarily mapped for I²C1 (`SDA`).

* **V2.0 Improvement:** Route the conditioned op-amp output (`V_out`) directly to `RA0` (`ANA0`) and move `DEBUG_LED` (`D1`) to a spare digital-only I/O pin such as `RD0`.
* **Rationale:** Using a dedicated `ANA` pin aligns with standard MCC ADC configurations and keeps `RB1`/`RB2` free for any future changes.

#### 3. Power Rail Isolation & Protection Around `U1` and Sensor Headers
During hardware verification, connecting external sensor wiring to the `U5` header caused excessive current draw that tripped the `500 mA` fuse (`F1`)

* **V2.0 Improvement:** For the version 2.0 I had to solder a fuse holder to my fuse pins in order to swap out any fuses that stopped working.
* **Rationale:** This made any future fuse swaps way easier and taught me that a fuse holder is better than a through-hole fuse.

#### 4. Dedicated Ground & Analog Test Points
In Revision 1.0, `TP1` (`+5V`), `TP2` (`GND`), `TP3`, `TP4`, `TP5` (`UART_TX`), and `TP6` (`UART_RX`) were included.

* **V2.0 Improvement:** Added external jumping wires and headers on the `V_Out` pin for the op amp and the positive and negative rails for trouble shooting
* **Rationale:** This allows oscilloscope probes to clip directly onto both stages during hardware verification.
