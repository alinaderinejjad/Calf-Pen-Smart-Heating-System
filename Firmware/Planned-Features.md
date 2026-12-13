# Planned firmware

[Project overview](../README.md) · [Circuit and pin map](../Documentation/Circuit-Review.md) · [Schematic](../Documentation/Schematic.pdf)

**Planning only.** There is no executable firmware in this revision. The original development notes call for displaying error codes, adjusting lamp illumination using PWM and detecting sensor faults. This document turns those notes into testable requirements for the two heating channels.

## Independent power control

- Keep separate requests for the underfloor element and overhead infrared lamp. A change to one request must not silently change the other.
- Read the floor probe on PA6 and the ambient probe on PA7. Confirm the probe calibration, operating limits and permitted heating behaviour with the hardware and animal-care teams before setting any thresholds.
- Treat “PWM” in the notes as the desired adjustment of average lamp output. A conducting AC TRIAC normally stays on until current falls below its holding current. Ordinary high-frequency GPIO PWM cannot directly set lamp power like a DC dimmer.
- Select a mains-synchronized control method only after the optotriac input paths and the missing MCU timing input are resolved. Check lamp inrush, flicker, heat output and interference. Leave firing parameters and thermal setpoints unspecified until validated.
- Inhibit heat requests during reset, startup checks, invalid sensing and loss of required timing. Establish an independent hardware overtemperature cutoff and means of disconnecting a stuck output. A software off command cannot open a shorted TRIAC.

## Fault indications

Use the four-digit display to show an error code. Reserve D1 (red) for fault indication, D2 (green) for validated normal operation and B1 for audible alerts. Confirm the physical display orientation and digit order before freezing the codes.

The following codes are **proposals**. They describe observations that a technician can investigate. No thresholds, timing windows or codes have been implemented.

| Display | Observed condition | Planned response |
| --- | --- | --- |
| `E101` | Floor probe on PA6 is outside its validated range or implausible | Inhibit heating and flag the floor sensor path. |
| `E102` | Ambient probe on PA7 is outside its validated range or implausible | Inhibit heating and flag the ambient sensor path. |
| `E201` | Floor heat requested but CT1 on PA0 shows no expected current | Inhibit the floor request and report missing floor current. |
| `E202` | Lamp heat requested but CT2 on PA1 shows no expected current | Inhibit the lamp request and report missing lamp current. |
| `E301` | CT1 reports persistent current with the floor request off | Inhibit both requests and latch a critical alarm. |
| `E302` | CT2 reports persistent current with the lamp request off | Inhibit both requests and latch a critical alarm. |
| `E401` | Required mains timing is absent or invalid | Inhibit both requests. This diagnosis requires a verified timing input. |

### Interpreting a missing current signal

A failed lamp and an open series thermostat can produce the same CT reading. Before assigning a device-specific error, confirm the availability of mains, the validity of the current measurement and the expected response for the requested power level. The saved PCB has no independent thermostat contact input. Report **missing current** when the cause cannot be distinguished.

An off-state current alarm has a different meaning. The load may still be energized even after the controller withdraws its command. Acknowledging the buzzer must not clear this alarm or restore heating.

## Validation plan

| Test with simulated inputs | Expected outcome |
| --- | --- |
| Reset with a previous demand stored | Both commands stay inhibited until all required checks pass. |
| Open, short or intermittently disconnect each simulated probe | The correct channel reports a sensor fault. A single noisy sample does not trigger repeated transitions. |
| Request each channel independently while simulating CT feedback | CT1 follows the floor channel, CT2 follows the lamp channel, and a missing response identifies the correct channel. |
| Simulate a valid low-power request or lamp startup transient | The diagnostic uses a calibrated observation window and distinguishes normal modulation from sustained loss of current. |
| Simulate persistent current after an off request | A critical alarm persists after acknowledgement. Neither output restarts automatically. |
| Remove the timing signal while demand is present | Both commands are inhibited. The display distinguishes timing loss from two simultaneous load failures. |
| Present multiple faults together | Critical conditions remain visible. Lower-priority messages cannot conceal unexpected heating. |

Before implementation, resolve the [open hardware issues](../Documentation/Circuit-Review.md#open-hardware-issues), characterize the actual ADC waveforms and agree on safe reset, alarm and recovery criteria. Field use requires independent electrical and thermal validation.
