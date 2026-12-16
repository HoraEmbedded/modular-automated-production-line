# ADR-001 : Choix de la famille d'automate

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [Contexte](#contexte)
- [Alternatives](#alternatives)
- [Décision](#décision)
- [Conséquences](#conséquences)
- [Références](#références)

| Statut | Date |
| --- | --- |
| Accepté | 11 décembre 2026 |

## Contexte

Le [cahier des charges v2.1](requirements-v2.1.pdf) privilégie le S7-1200 selon les moyens disponibles (§17.2). La cible H0-E nécessite un banc virtuel et des échanges Modbus TCP, OPC UA, MQTT et SCADA. Le changement de famille est autorisé sous justification (§17.5).

## Alternatives

| Critère | S7-1200 CPU 1214C + PLCSIM V18 | S7-1500 CPU 1511-1 PN + PLCSIM Advanced V5.0 |
| --- | --- | --- |
| TIA Portal V18 | Compatible | Compatible |
| Mémoire de travail | 150 Ko partagés (FW V4.6) | 300 Ko programme, 1,5 Mo données |
| HMI et émulation | Parcours possible, non testé | Essais locaux TC-01 réussis |
| TCP/IP externe du simulateur | Non pris en charge | Pris en charge |
| Serveur OPC UA simulé | Non pris en charge | Pris en charge via TCP/IP |
| Modbus TCP côté API simulé | Parcours externe nécessaire | Instructions MB_CLIENT / MB_SERVER documentées ; essais à réaliser |

**Références comparées :** `6ES7214-1AG40-0XB0` (FW V4.6) et `6ES7511-1AL03-0AB0` (FW V3.0). Un S7-1200 physique compatible constitue une autre option, conditionnée par le matériel et les licences. Le parcours S7-1200 avec passerelle externe alimentée par la ligne reste possible selon §17.5.

## Décision

Retenir le **SIMATIC S7-1500 CPU 1511-1 PN** (6ES7511-1AL03-0AB0), firmware V3.0, TIA Portal V18, S7-PLCSIM Advanced V5.0 Update 2 et WinCC Professional V18 pour le parcours virtuel de référence.

Les échanges locaux avec WinCC (lecture et écriture) et Factory I/O (0 → 1 → 0 sans forçage) sont validés dans l'[audit d'outillage](tooling-audit.md). Les fonctions réseau d'Advanced permettent de viser OPC UA et Modbus côté automate simulé, avec MQTT côté Edge. Ce parcours limite les adaptations du banc et conserve la commande du procédé dans l'API.

## Conséquences

- Vérifier à J1 la configuration TCP/IP isolée, les versions des instructions Modbus, le serveur OPC UA, les licences et les accès protégés.
- Mesurer l'occupation des mémoires et le temps de cycle sous charge représentative ; le dimensionnement physique reste distinct.
- Revoir la décision si un service indispensable n'est pas réalisable ; le parcours avec passerelle externe est une alternative à valider.
- PROFINET IO physique reste conditionnel à la disponibilité du matériel.

## Références

- [Manuel S7-PLCSIM Advanced V5.0, 11/2022](https://cache.industry.siemens.com/dl/files/110/109813110/att_1119149/v1/s7-plcsim_advanced_function_manual_en-US_en-US.pdf), tableaux 3-1 et 6-2/6-3.
- [CPU 1214C](https://sieportal.siemens.com/en-se/products-services/detail/6ES72141AG400XB0) ; [évolutions matérielles TIA V18](https://docs.tia.siemens.cloud/r/en-us/v21.1/what-s-new-in-tia-portal/changes-in-previous-versions-of-tia-portal/changes-in-tia-portal-v18/hardware-configuration).
- [CPU 1511-1 PN](https://sieportal.siemens.com/en-ww/products-services/10204209).
