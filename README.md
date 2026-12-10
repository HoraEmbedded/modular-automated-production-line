# Modular Automated Production Line

Design and control of a five-station industrial production line with product traceability and controlled recovery after faults.

## Project overview

This individual engineering project covers the design, programming, supervision and validation of a modular production line. Two product variants share a common transport system; variant B requires an additional assembly operation.

The main engineering challenge is to maintain product identity and process history during faults and controlled restarts, while preventing the release of unvalidated products.

```mermaid
flowchart LR
    S1["1. Identification"] --> S2["2. Assembly"]
    S2 --> S3["3. Quality inspection"]
    S3 --> S4["4. Packaging"]
    S4 --> S5["5. Sorting and buffer"]
```

## Technical environment

| Area | Planned technology |
| --- | --- |
| Engineering | Siemens TIA Portal V18 |
| Programmable logic controller (PLC) | Siemens S7-1500, candidate CPU 1511-1 PN |
| Virtual controller | S7-PLCSIM Advanced V5.0 |
| Human-machine interface (HMI) | Siemens WinCC |
| PLC programming | Ladder Diagram and Structured Control Language (SCL) |
| Sequential specification | GRAFCET |

The controller choice and software compatibility will be confirmed during the tooling audit.

## Engineering approach

Requirements analysis, functional design, incremental implementation and verification follow an incremental V-model. Requirements are linked to tests and evidence. Fault handling and product tracking are treated as core design functions.

## Project status

| Work | Status |
| --- | --- |
| Repository setup | Complete |
| Requirements review and reference document | In progress |
| Tooling validation and controller selection | Planned |
| Functional design and PLC implementation | Planned |
| Operator interface and system integration | Planned |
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

The original requirements document, revision 1.0 (AFGX-CDCF-001), is pending addition. Its original internal reference is retained for traceability.

## Résumé en français

Projet individuel de conception et de commande d'une ligne de production industrielle modulaire à cinq stations : identification, assemblage, contrôle qualité, conditionnement, tri et stockage tampon.

Le projet porte notamment sur la traçabilité des pièces et la reprise contrôlée après défaut. La programmation de l'automate Siemens, la supervision WinCC et les essais seront développés progressivement à partir des exigences. Le choix définitif de la configuration technique reste soumis à l'audit d'outillage.

## Scope and safety

This is an engineering learning project. Software operating states are not safety functions. Any physical implementation requires a separate risk assessment and appropriate independent protective measures. No certification is claimed.

## Author and license

[HoraEmbedded](https://github.com/HoraEmbedded) | [MIT License](LICENSE) for original project contributions.
