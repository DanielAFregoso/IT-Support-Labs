# Case Study 001 — GPU No Display

## Incident Information

- **Technician:** Daniel A. Fregoso
- **Date:** December 24, 2026
- **Category:** Hardware Diagnostics
- **Environment:** Simulated IT Support Exercise
- **Status:** Diagnostic assessment completed

## Reported Issue

A desktop computer powers on and its fans operate, but the monitor reports no signal.

## System Specifications

| Component | Specification |
| --- | --- |
| CPU | Intel Core i5-12500 |
| Integrated Graphics | Intel UHD Graphics 770 |
| GPU | NVIDIA GeForce RTX 3060 |
| Motherboard | Intel B660 |
| Memory | 16 GB DDR4 |
| Power Supply | 650W |
| Operating System | Windows 11 Pro |

## Initial Hypotheses

- Faulty monitor or display cable
- Improperly seated graphics card
- Graphics card power connection issue
- Graphics card hardware failure
- System POST failure

## Diagnostic Procedure

1. Investigate monitor and display connections.
2. Test with a known-good monitor and display cable.
3. Inspect motherboard diagnostic indicators.
4. Identify the persistent VGA diagnostic LED.
5. Confirm integrated graphics support.
6. Safely power down and remove the dedicated graphics card.
7. Connect the monitor to the motherboard display output.
8. Confirm successful display output using integrated graphics.

## Diagnostic Findings

The system successfully produced display output using integrated graphics after removal of the dedicated GPU. This narrowed the suspected fault to the dedicated graphics subsystem, including the graphics card, PCIe connection, or GPU power delivery.

## Recommended Resolution

- Inspect and reseat the original graphics card.
- Verify GPU power connections.
- Test with a compatible, known-good graphics card.
- Test the original graphics card in a known-good system if available.
- Replace the confirmed faulty component only after isolation.

## Business Continuity

Integrated graphics may provide a temporary workaround if the employee's applications do not require dedicated GPU acceleration.

## Lessons Learned

- Operating fans do not confirm successful POST.
- Diagnostic LEDs provide useful hardware isolation clues.
- Integrated graphics can assist in isolating display faults.
- Component isolation does not automatically confirm a specific component failure.
- Safe handling and minimizing employee downtime are important parts of professional IT support.

## Training Disclosure

This case study documents an AI-assisted simulated troubleshooting exercise. System specifications and diagnostic results were provided within the simulation. No physical hardware repair was performed.
