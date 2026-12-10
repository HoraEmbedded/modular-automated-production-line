# Modular Automated Production Line

Design and control of a five-station industrial production line with product traceability, controlled fault recovery and industrial communication.

## Project overview

This individual engineering project covers the design, programming, supervision, integration and validation of a modular production line. Two product variants share five stations and four intermediate single-product buffers. Variant A passes through the assembly station without insertion; variant B requires an insert operation.

The main engineering challenge is to maintain unique product ownership and process history through confirmed transfers, faults and controlled restarts, while preventing the release of unvalidated products. The coordinated recovery strategy will be evaluated against a stop-and-purge reference strategy under equivalent protective conditions.

```mermaid
flowchart LR
    S1["Identification"] --> B12["Buffer"]
    B12 --> S2["Assembly"]
    S2 --> B23["Buffer"]
    B23 --> S3["Quality inspection"]
    S3 --> B34["Buffer"]
    B34 --> S4["Packaging"]
    S4 --> B45["Buffer"]
    B45 --> S5["Sorting"]
```

## Technical environment

| Area | Planned technology |
| --- | --- |
| Engineering | Siemens TIA Portal V18 |
| Programmable logic controller (PLC) | Siemens S7-1500, candidate CPU 1511-1 PN |
| Virtual controller | S7-PLCSIM Advanced V5.0 |
| Supervision and operator interface | Siemens WinCC Runtime Professional |
| PLC programming | Ladder Diagram and Structured Control Language (SCL) |
| Sequential specification | GRAFCET |
| Industrial communication | Modbus TCP, OPC UA, MQTT; PROFINET IO on compatible physical equipment, subject to availability |

The controller choice, software compatibility and communication capabilities will be confirmed during the tooling audit and subsequent tests. The PLC retains control authority; data services do not command machine sequences or replace protective functions.

## Engineering approach

Requirements analysis, functional design, incremental implementation and verification follow an incremental V-model. Requirements are linked to tests and evidence. Product ownership, confirmed transfers, fault recovery and communication diagnostics are treated as core design functions.

The project uses the developed functional and technical specification, version 2.1 (24 November 2026, original document reference AFGX-CDCF-002). The [reference PDF](docs/requirements-v2.1.pdf) is available in the repository. Requirements and initial numerical targets remain subject to the requirements review. SHA-256: `b4a3d58c91988d491050158fcea36fb1fdd6e4aaf10954701668bd7b5a24bb2e`.

## Acceptance objectives

| Level | Scope | Status |
| --- | --- | --- |
| H0 | Fully virtual production line | Planned |
| H0-E | Virtual line with industrial communication and supervisory diagnostics | Primary acceptance target |
| H1 | One physical 24 V station | Conditional on equipment |
| H1-PN | Physical PROFINET IO validation | Conditional on equipment |

The virtual controller startup test is only part of the tooling acceptance test (TC-01). External communication capabilities require individual verification.

## Project status

| Work | Status |
| --- | --- |
| Repository setup | Complete |
| Requirements review and reference document | In progress |
| Tooling validation and controller selection | Planned |
| Functional design and PLC implementation | Planned |
| Supervision and industrial communication | Planned |
| Verification and acceptance tests | Planned |

## Repository organization

Directories are introduced when their first deliverable is available:

| Directory | Contents |
| --- | --- |
| `docs/` | Requirements, engineering decisions and technical documentation |
| `captures/` | Relevant test evidence |
| `plc/` | PLC source exports and selected TIA Portal archives |
| `hmi/` | Operator interface deliverables |
| `tests/` | Test procedures and results |

## Résumé en français

Projet individuel de conception et de commande d'une ligne de production industrielle modulaire à cinq stations et quatre tampons intermédiaires. Deux variantes de produit partagent le même procédé.

Le projet porte sur la traçabilité des pièces, la confirmation des transferts et la reprise contrôlée après défaut. La version 2.1 du cahier des charges étend le périmètre à la supervision et aux communications industrielles : Modbus TCP, OPC UA, MQTT et, sous réserve de matériel compatible, PROFINET IO. La cible de réception H0-E associe la ligne virtuelle et les communications industrielles. Les essais sur matériel réel restent conditionnels. Les choix techniques et les résultats seront confirmés par les essais.

## Scope and safety

This is an engineering learning project. Software operating states are not safety functions. Physical implementation requires a separate risk assessment and appropriate independent protective measures. Virtual and physical results are distinguished; no certification is claimed.

## Author and license

[HoraEmbedded](https://github.com/HoraEmbedded) | [MIT License](LICENSE) for original project contributions.
