# Case Study 002 — NVMe Performance Degradation

- **Technician:** Daniel A. Fregoso
- **Date:** December 24, 2026
- **Category:** Storage troubleshooting
- **Environment:** AI-assisted simulated IT support exercise
- **Status:** Resolved in simulation; monitoring recommended

## Reported issue

The workstation intermittently froze during downloads and installations, and occasionally during light desktop use. Disk active time reached 100% despite very low throughput.

## System information

| Component | Specification |
| --- | --- |
| CPU | Intel Core i5-12400 |
| RAM | 16 GB DDR4-3200 |
| Motherboard | Intel B660 |
| Storage | Kingston NV2 1 TB, DRAM-less NVMe with HMB |
| OS | Windows 11 Pro |

## Diagnostic findings

- Task Manager showed 100% disk activity, 2,847 ms response time, 0.4 MB/s reads and 1.2 MB/s writes during a stall.
- SMART reported 98% health, no critical warnings or media/data integrity errors, and approximately 400 GB free space.
- SSD temperature reached 49°C under load, providing no evidence of overheating in this exercise.
- `chkdsk /scan`, `sfc /scannow`, `DISM /Online /Cleanup-Image /ScanHealth` and `Get-PhysicalDisk` returned no reported problems.
- Event Viewer recorded stornvme Event ID 129 (device reset) and disk Event ID 153 (I/O retry).
- The simulated manufacturer utility reported 86 error log entries and an available firmware update addressing sustained-write stability.

## Suspected cause

Storage controller or firmware instability was suspected. Event IDs and healthy SMART readings alone did not establish the exact cause or exclude hardware failure.

## Resolution procedure

1. Verify an independent backup and confirm update compatibility and authorization.
2. Ensure stable power and follow the manufacturer-approved firmware update procedure.
3. Apply the simulated firmware update.
4. Repeat the original workload and monitor disk response time, throughput and system events.

## Validation results

| Test | Simulated result |
| --- | --- |
| Sustained download | 60 minutes without freezing |
| Write throughput | Approximately 84 MB/s |
| Disk response time | Approximately 1.8 ms |
| New Event IDs 129/153 | None observed |
| Employee confirmation | Normal operation restored |

## Follow-up recommendations

Monitor future storage workloads and event logs. If the issue returns, investigate driver, PCIe, power and hardware causes, and consider testing a known-good drive.

## Lessons learned

High active time does not necessarily indicate high throughput. SMART health alone cannot rule out storage faults. Drivers and device firmware are distinct, and controlled changes with repeatable validation help isolate problems.

## Training disclosure

All system readings, firmware release notes, repair actions and validation results were simulated for an AI-assisted learning exercise. No physical SSD was updated. This report does not establish a real Kingston NV2 firmware defect or recommend a specific firmware version.
