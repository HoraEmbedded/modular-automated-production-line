# Tooling audit

**Status:** In progress | **Date:** 2026-12-10

**Reference:** [Requirements specification v2.1](requirements-v2.1.pdf), AFGX-CDCF-002  
**SHA-256:** `b4a3d58c91988d491050158fcea36fb1fdd6e4aaf10954701668bd7b5a24bb2e`

Scope: environment inventory and initial verification of the engineering chain (requirement AFG-001, test TC-01, risks R-09 and R-21).

## Workstation

| Item | Observed configuration |
| --- | --- |
| Operating system | Windows 11 Pro, version 10.0.26300, build 26300, 64-bit |
| Physical memory reported | 31.4 GiB |
| Hypervisor | Present |
| Virtualization-based security (VBS) | Running; no individual security service reported by the queried fields |
| WSL | Ubuntu and docker-desktop, both WSL 2 and stopped at the time of inspection |
| Git | 2.53.0.windows.1 |
| Visual Studio Code | 1.149.0, x64 |

Source: local PowerShell output. Full Hyper-V role status was not confirmed because the optional-feature query required elevation. Windows build support by the selected Siemens versions has not yet been established.

## Installed software

| Component | Observed version |
| --- | --- |
| TIA Portal engineering suite (STEP 7 Professional, STEP 7 Safety, WinCC Professional) | V18.0; release V18.00.01.00_42.01.00.01 |
| WinCC Runtime Professional | V18.0 |
| WinCC Runtime Professional Simulation | V18.0 |
| S7-PLCSIM (standard) | V18 SP2 |
| S7-PLCSIM Advanced | V5.0 Update 2 |
| Factory I/O | 2.5.10 |
| Automation License Manager | V6.2 SP5 |

The installed-products inventory also lists the V17 engineering suite and WinCC Runtime Advanced Simulation V17.0 Update 5. These are not the selected project environment.

Source: installed-products dialog, PLCSIM Advanced control panel and Factory I/O version screen, inspected during the audit. The screenshots are not versioned; the relevant values are transcribed here.

PLCSIM Advanced control panel opened successfully, with online access set to PLCSIM mode and no active PLC instance. Factory I/O opened successfully. This establishes application availability, not successful PLC execution or communication.

## Licensing

Siemens license availability was confirmed by the project author. Individual license types, expiration dates and WinCC PowerTag capacity were not supplied for this report. No license screenshots, keys or serial numbers are published. Runtime entitlement and capacity will be checked when required by the tests.

## Network inventory

The proposed control subnet (172.22.10.0/24) and data subnet (172.22.20.0/24) do not overlap any of the local IPv4 interface prefixes or non-default routes reported during the inspection. The WSL subnet is distinct from both proposed subnets.

The N0 address plan is retained provisionally (PLC: 172.22.10.10/24). The Siemens PLCSIM Virtual Ethernet Adapter was identified and reported Up. Its existing subnet differs from the proposed N0 control subnet. Initial local PLC testing will use PLCSIM (Softbus) without changing host adapter settings. TCP/IP adapter configuration, isolation and connectivity will be verified separately when required. Docker network ranges should be rechecked when its services are started. No host network settings were changed.

## Initial functional test

Candidate: S7-1500 CPU 1511-1 PN; firmware and final architecture decision pending.

| Check | Expected result | Status |
| --- | --- | --- |
| Lab network address plan | No conflicting subnet or address; isolation confirmed | Preliminary check: no overlap observed; Siemens adapter identified; isolation pending |
| Hardware compilation | Zero errors | Not tested |
| Virtual PLC startup | Instance available | Not tested |
| Download from TIA Portal | Successful transfer | Not tested |
| Online CPU state | RUN | Not tested |
| WinCC communication | Successful tag exchange | Not tested |
| I/O emulator connection | Confirmed data exchange | Not tested |

TC-01 has not been completed. A virtual CPU startup alone will not establish full test acceptance.

## Communication compatibility

| Service | Minimal verification | Status |
| --- | --- | --- |
| TIA Portal to virtual PLC | Download and online monitoring | Not tested |
| WinCC to PLC | Read/write a test tag as appropriate | Not tested |
| Modbus TCP | Read a known register | Not tested |
| OPC UA | Browse and read a known node | Not tested |
| MQTT | Publish and receive a test message | Not tested |
| Physical PROFINET IO | Cyclic I/O exchange with compatible hardware | Conditional; availability unconfirmed |

## Current assessment

The selected engineering applications are installed and the simulation control panel is accessible. CPU firmware compatibility, network configuration, license capacity and end-to-end functionality remain to be verified. The primary acceptance objective is H0-E; physical validation depends on available equipment.

Evidence policy: record measured configurations and test outcomes in text. Screenshots are kept out of the public repository at the author's request. Record exact error messages and test conditions if failures occur. No change to Windows virtualization or PLC access protection has been made during this inventory.
