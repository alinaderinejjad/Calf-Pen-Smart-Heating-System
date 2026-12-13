# Circuit review

[Overview](../README.md) · [Schematic](Schematic.pdf) · [PCB layout](PCB-Layout.pdf) · [Design rules](Design-Rules.md) · [Firmware plans](../Firmware/Planned-Features.md)

This review follows the nets in [Sheet1.SchDoc](../Hardware/Sheet1.SchDoc) and [CalfPenHeating.PcbDoc](../Hardware/CalfPenHeating.PcbDoc). It distinguishes the intended heating functions from the connections actually saved in the design. Component values below are design annotations, not verified purchasing or operating specifications.

## Open hardware issues

**Resolve the electrical issues before applying power.** A qualified engineer should review the mains circuitry, independent thermal protection, enclosure and wiring for use around animals, moisture and combustible bedding. Firmware alone cannot interrupt current through a failed-short TRIAC.

| Priority area | Evidence in the supplied design | What needs confirmation |
| --- | --- | --- |
| Both gate drivers | OPT2 and OPT3 use the MOC3021M symbol. Pin 2 is labelled Cathode and has no assigned net. Pin 3 is labelled N/C and is grounded. Both PCB footprints agree. | As drawn, neither input LED has its expected return. Check the exact device, symbol and physical pin numbering before relying on either output. |
| Mains insulation | The sheet records sparking at 1206 resistors and flags polygon spacing. The saved general clearance is 0.200 mm. | Review voltage and pulse ratings, creepage, clearance, isolation boundaries, overcurrent protection and environmental conditions. There is no dedicated mains clearance rule in the [saved rule set](Design-Rules.md). |
| Controller supply | VR1 feedback resistor R4 has a `Value` of `1K`, a `Comment` of `26.1k` and a PCB value of `26.1k`. R5 is marked 10 kΩ. | Resolve the feedback ratio against the exact FR9886 variant. The net name `3.3 volt` cannot confirm the actual rail voltage. |
| Line timing | The entire `zero cross` net comprises OPT1 pin 3 and R14 pin 2. There is no IC1 connection. | Firmware cannot read this signal on the saved PCB. Mains presence detection and synchronized firing require a verified timing input. |
| AC current sensing | The CT secondaries return to GND. D5 and D6 have anodes at GND and cathodes on the measurement nodes. The sheet itself questions AC conditioning. | Establish the actual positive and negative excursions, ADC limits, transfer curve and clipping behaviour before interpreting samples as current. |
| Load identification | J1 and J2 both say `pass through CT1`. J2 belongs electrically to the lamp circuit, while CT2 feeds the lamp ADC. | Confirm which conductor passes through each transformer on the physical assembly. Magnetic coupling cannot be inferred from pad nets. |
| Auxiliary connector | C21 spans `220V AC` and `NetC19_2`, the two main terminals of Tri2. | Treat it as a mains potential. Confirm its purpose, guarding and ratings. It is separate from the switched lamp connector K4. |
| Component data | C17–C20 use a library reference named `cap 220uf` but carry 100 nF comments. The sheet also flags polarity and footprint concerns. r12 and r13 each contain two resistance values in an edit note. | Reconcile values, voltage classes, package ratings and pin mapping before generating a BOM. |
| Mechanical fit | The board shape is 101 × 136 mm. A separate Mechanical 1 rectangle is about 101 × 105.3 mm. Sheet notes mention display orientation, screw alignment, connector fit and overlapping parts. | Check the intended outline, insulating distances, heat sinks, display window, mounting holes and cable clearances against the enclosure. |

## 1. Heating power paths

See [schematic page 1](Schematic.pdf#page=1). The board has separate connectors for the controller supply and the AC loads. The source calls the AC input `K2-ac input` and the two mains nets `220V AC` and `NULL`. **`NULL` is the shared AC return, distinct from logic GND.** The fused side supplies both TRIACs. RV1 spans the AC rails. The fuse comment on `F *1` says 4 A, which does not establish a safe system rating.

| Function | Floor element | Overhead IR lamp |
| --- | --- | --- |
| IC1 command | PB8, pad 45, `element command` | PA3, pad 13, `lamp command` |
| Input series resistor | R25, 180 Ω | R28, 180 Ω |
| Optotriac → power TRIAC | OPT2 → Tri1 | OPT3 → Tri2 |
| Switch devices | MOC3021M and BTA16 | MOC3021M and BTA16 |
| Switched node → jumper → connector | `NetC17_2` → J1 → `K3-element` | `NetC19_2` → J2 → `K4-lamp` |
| Series RC branch across TRIAC | R33 and C18 | R34 and C20 |
| Current transformer | CT1 | CT2 |

Both channels have separate gate circuits. The presence of two command lines supports the design goal of independent power control. It does not show that either channel can presently conduct on command. The zero-cross circuit is a separate detector from both optotriacs.

## 2. Current and temperature feedback

See [schematic page 2](Schematic.pdf#page=2) for the MCU filters and [page 3](Schematic.pdf#page=3) for the sensor connector. The four final ADC paths each include a 1 kΩ series resistor and a 1 µF shunt capacitor.

| Measurement | Source node | Conditioning before IC1 | IC1 pin and pad |
| --- | --- | --- | --- |
| Floor load current | CT1, `element current adc` | R35, C22 and D5, then R40 and C25 | PA0 · 10 |
| Lamp current | CT2, `lamp current adc` | R36, C23 and D6, then R41 and C26 | PA1 · 11 |
| Floor probe | `C16-sensros` pin 1, `FLOOR ADC` | R23 to GND, then R37 and C16 | PA6 · 16 |
| Ambient probe | `C16-sensros` pin 4, `ENV ADC` | R24 to GND, then R39 and C24 | PA7 · 17 |

**Load current.** Both PCB footprints are labelled `ZMCT103C 1000:1`. R35 and R36 are marked 866 Ω. C22 and C23 are marked 100 nF. Each diode can limit negative excursions, but the circuit does not show a precision full-wave rectifier or a deliberately centred ADC bias. Verify the actual CT ratio, conductor passes, loading and sampled waveform. A raw ADC count cannot be assumed to equal RMS current or delivered heat.

**Temperature.** Pins 2 and 3 of the connector named `C16-sensros` share excitation through FB3. R23 and R24 are 10 kΩ pull-downs. The connector designation differs from capacitor C16. Confirm the probe type, resistance curve, cable effects and fault limits before converting counts to degrees. An ambient reading alone cannot establish the radiant temperature at the calf.

**Fault interpretation.** A missing current response could indicate a failed lamp, an open element, an open series thermostat, absent mains, a driver fault or a failed sensing path. The board has no separately identified thermostat-status input. Use the channel and the observed symptom in the error message until there is independent evidence for a specific cause.

## 3. Controller supply and line monitor

The controller input is labelled `K1-dc input`. Its circuit includes F1, bridge DB1, the `Power Switch` connector, TVS1 and the input capacitors. VR1 is an FR9886 buck converter with L1 and FB1 on the path to the 3.3 V rail. The source does not specify a validated controller input range. A bridge rectifier does not provide galvanic isolation.

A separate filtered net is named `Ultra Clean 3.3 for ADC ref`. FB2 connects it to IC1 VDDA, and FB3 feeds the probe excitation circuit. The name describes the intended use. Noise and conversion accuracy still need measurement.

The line monitor uses r12 and r13 on the AC side of OPT1 (LTV814S). The collector is on the 3.3 V rail and R14 provides a 10 kΩ pull-down on the emitter. The output ends at this node. Its timing, polarity and availability at the processor must be established before specifying a power-control algorithm.

## 4. Local controls and service interfaces

See [schematic page 4](Schematic.pdf#page=4) for the display and panel. The names below follow the supplied IC1 symbol. Check the exact MCU package and alternate functions before assigning peripherals.

| Function | IC1 signals | Circuit notes |
| --- | --- | --- |
| Three keys | PB3, PB4, PB5 | C8 pins 3, 2, 1 respectively. Pin 4 is GND. R8/R6/R7 pull up the inputs and C11/C9/C10 filter them. |
| Red fault and green OK | PB10, PB2 | D1 and D2 respectively, with R1 and R2. |
| Buzzer | PB1 | R10, C13 and T1 drive B1. D4 spans the buzzer. |
| Digit selection D1–D4 | PB11, PB12, PB13, PB14 | T3, T5, T7 and T10 switch the common cathodes of `disp1`. |
| Segments A, B, C, D | PA9, PA10, PF7, PB15 | PNP segment drivers feed the display through R15–R18. |
| Segments E, F, G, decimal point | PF6, PA8, PA11, PA12 | R19–R22 complete the segment bank. |
| Serial header P4 | PB7, PB6 | Pins 1 and 2 respectively. Pin 3 is GND. The sheet labels this header STM USART 1. |
| Debug | NRST, PA13, PA14 | `h_stmSW1` pins 1, 2 and 6 respectively. Pins 3 and 4 are GND. Pins 7 and 8 share a node through P2 to the logic supply. |
| Boot and reset | BOOT0, NRST | P1 and r9 select the boot level. P3 and r11 connect to reset. Confirm header orientation and power direction before using a programmer. |

## 5. What the drawings verify

- The schematic and PCB contain 137 matching component identifiers. This includes mounting and heat-sink entries. Of 368 pin/pad pairs, 345 belong to 107 named or automatically named nets. The other 23 have no assigned PCB net.
- A comparison of pin endpoints, wires, junctions, labels and power ports to PCB pad membership found matching groups. A shared design error can appear in both files.
- The [schematic PDF](Schematic.pdf) groups the original symbols, pins and wires into four functional sheets. Selected labels have moved for clarity. The original notes, directives, hidden fields and full part properties remain in the native schematic.
- The [PCB guide](PCB-Layout.pdf) shows the bare board and both routing layers. The route drawings use native track, pad and via coordinates. The bare-board renders use KiCad 9.0.2 as an intermediate viewer, with component models omitted. The importer reported layer-mapping warnings. Check mechanical layers, copper fills and silkscreen in Altium.
- No assembly photos, verified component libraries, compiled firmware, manufacturing files or test results are included. The board requires an Altium review, including polygon repour and fresh checks, before any fabrication decision.
