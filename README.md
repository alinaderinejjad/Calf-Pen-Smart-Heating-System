# Calf Pen Smart Heating System

A custom **STM32F030C8T6** board for two heat sources in a calf pen. A floor element warms the resting surface from below. An overhead infrared lamp provides radiant heat from above. Separate TRIAC stages are intended to let the controller adjust the power of each load independently.

**Hardware design under review** · Altium Designer · Two copper layers · Firmware planned

[View the schematic](Documentation/Schematic.pdf) · [Explore the PCB](Documentation/PCB-Layout.pdf) · [Read the circuit analysis](Documentation/Circuit-Review.md) · [Inspect the rules](Documentation/Design-Rules.md) · [Firmware plans](Firmware/Planned-Features.md)

> [!WARNING]
> **Do not energize this revision or deploy it in a pen.** The design includes mains circuits. Both optotriac LED returns, the zero-cross signal path and regulator feedback need review. The original sheet also records sparking and clearance concerns. See the [open hardware issues](Documentation/Circuit-Review.md#open-hardware-issues) before considering fabrication.

## How the two channels work

![Floor and ambient probes feed the MCU. Independent command paths lead to the floor and lamp stages. CT1 and CT2 return load-current signals.](Images/Control-Paths.svg)

The two temperature inputs describe conditions in the pen. Two current transformers give the controller a different kind of evidence. They can help determine whether a load draws current when commanded. A cold floor and a floor element drawing no current are different observations, and the firmware will need both to diagnose a heating problem.

| Channel | Intended control path | Current feedback | Temperature input |
| --- | --- | --- | --- |
| Floor element | PB8 → OPT2 → Tri1 → K3 | CT1 → PA0 | Floor probe → PA6 |
| Overhead IR lamp | PA3 → OPT3 → Tri2 → K4 | CT2 → PA1 | Ambient probe → PA7 |

The diagram shows intended signal flow. The control law, sensor calibration and power modulation method remain open. No firmware is included.

## Board views

| Top · display side | Bottom · viewed from underneath |
| :---: | :---: |
| [![Top of the bare board, with the display footprint above the controller and both TRIAC footprints below it](Images/PCB-Front.png)](Images/PCB-Front.png) | [![Mirrored underside of the bare board showing the display drivers and current sensing networks](Images/PCB-Back.png)](Images/PCB-Back.png) |

These bare-board renders come from the supplied PCB layout. The [layout guide](Documentation/PCB-Layout.pdf) includes enlarged routing views, pad coordinates and an outline discrepancy to check against the enclosure.

## Open the hardware

1. Open [CalfPenHeating.PrjPcb](Hardware/CalfPenHeating.PrjPcb) in Altium Designer with the three files in `Hardware/` together.
2. Open [Sheet1.SchDoc](Hardware/Sheet1.SchDoc) to inspect the circuit and original engineering annotations. The sheet keeps its original name because PCB components record `Sheet1` as their source hierarchy.
3. Open [CalfPenHeating.PcbDoc](Hardware/CalfPenHeating.PcbDoc) and select **Design → Rules**. The board contains all 53 saved rules, including three disabled rules. The [rule index](Documentation/Design-Rules.md) lists their scopes and priorities.
4. Before updating footprints or symbols, add the matching custom libraries. They are deferred to a later revision. Review any proposed engineering changes before applying them.

The schematic and board binaries are unchanged. The project file uses local paths and omits references to absent libraries and generated reports. The PDFs are reading aids. The Altium documents remain the design sources.

## Review status

The schematic and board agree on **137 component records, 368 pins and pads, and 107 assigned nets**. This comparison checks recorded connectivity. It cannot establish trace continuity, correct part selection, electrical safety or operation. No native Altium compile, bench test or thermal validation has been performed for this package.

- [Circuit review](Documentation/Circuit-Review.md) covers the power paths, I/O map, sensing limits and unresolved hardware questions.
- [Planned firmware](Firmware/Planned-Features.md) covers adjustable heating, sensor checks, current-based diagnostics and proposed display codes.
