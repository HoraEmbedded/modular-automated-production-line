# AutoForge X : ligne de production automatisée modulaire

Conception et automatisation d'une ligne de production à cinq stations avec suivi des pièces, reprise après défaut et communication industrielle.

**État du projet :** J0 validé · Mission 2 en préparation · Cible H0-E.

[Projet](#présentation-du-projet) · [Procédé](#architecture-du-procédé) · [Technologies](#environnement-technique) · [Avancement](#avancement) · [Documentation](#documentation)

## Présentation du projet

La ligne assemble et conditionne des modules de fixation et de repérage de câbles industriels (CableTrack).

| Variante | Produit |
| --- | --- |
| A | Support standard |
| B | Support avec porte-repère amovible |

Quatre tampons intermédiaires de deux places sont la cible de cadrage (13 pièces en cours au maximum). La topologie détaillée et les moyens de contrôle seront confirmés à J1. Le produit vise à faciliter le repérage et les interventions de maintenance.

L'un des objectifs principaux est de reprendre la production après un défaut tout en conservant l'identité et l'état des pièces. Deux stratégies seront comparées : la reprise coordonnée et l'arrêt avec purge.

## Architecture du procédé

```mermaid
flowchart LR
    S1["S1 · Identification"] --> B12["B12 · 2 places"]
    B12 --> S2["S2 · Assemblage"]
    S2 --> B23["B23 · 2 places"]
    B23 --> S3["S3 · Contrôle qualité"]
    S3 --> B34["B34 · 2 places"]
    B34 --> S4["S4 · Conditionnement"]
    S4 --> B45["B45 · 2 places"]
    B45 --> S5["S5 · Tri"]
```

## Environnement technique

| Domaine | Technologie |
| --- | --- |
| Ingénierie et programmation | Siemens TIA Portal V18, STEP 7 Professional |
| Automate retenu | SIMATIC S7-1500, CPU 1511-1 PN, firmware V3.0 |
| Langages et séquencement | Ladder, SCL, GRAFCET |
| Banc virtuel | S7-PLCSIM Advanced V5.0 Update 2 |
| Supervision | WinCC Runtime Professional V18 |
| Communication industrielle | Modbus TCP, OPC UA, MQTT, PROFINET IO selon le matériel disponible |

## Avancement

- [x] Préparation du dépôt et de l'environnement de développement
- [x] Organisation documentaire et sélection du cahier des charges
- [x] Audit de l'outillage et choix de l'automate
- [x] Cadrage des exigences et des risques (J0)
- [ ] Analyse fonctionnelle, architecture et GRAFCET ([Mission 2](https://github.com/HoraEmbedded/modular-automated-production-line/issues/13))
- [ ] Programmation des stations et suivi des produits
- [ ] Supervision et communication industrielle
- [ ] Intégration, essais et réception

La cible principale (H0-E) comprend la validation de la ligne virtuelle, des échanges Modbus TCP, OPC UA et MQTT ainsi que du diagnostic de supervision. Les essais sur une station physique 24 V (H1) et sur des équipements PROFINET IO (H1-PN) dépendent du matériel disponible.

## Démarche

Développement suivant un [cycle en V incrémental](docs/architecture-decisions.md) : les essais sont préparés dès la conception, puis les fonctions sont réalisées et vérifiées progressivement. Le [plan de réalisation](docs/planning.md) définit les charges, les dépendances et les critères de passage. Les travaux sont suivis dans les [Issues](https://github.com/HoraEmbedded/modular-automated-production-line/issues) et le [tableau de bord AutoForge X](https://github.com/users/HoraEmbedded/projects/7/views/1).

## Documentation

### Cadrage et conception

| Document | Contenu |
| --- | --- |
| [Cahier des charges v2.1](docs/requirements-v2.1.pdf) | Besoin, architecture, exigences et critères de réception |
| [Matrice des exigences et changements](docs/requirements.md) | Traçabilité initiale et décisions CR |
| [Conception préliminaire](docs/design.md) | Topologie, séquences S1/S2 et transfert générique |
| [Dictionnaire E/S](docs/io-list.md) | Signaux, adresses, polarités et dimensionnement candidats |
| [Référentiel technique](docs/design-parameters.md) | Paramètres de conception, caractéristiques, calculs et justification des choix |

### Architecture et moyens

| Document | Contenu |
| --- | --- |
| [ADR-001 : choix de l'automate](docs/adr-001-plc-selection.md) | Comparaison des parcours et décision d'architecture |
| [ADR-002 : organisation du dépôt](docs/adr-002-repository-structure.md) | Structure des livrables et règles de versionnement |
| [Registre des décisions techniques](docs/architecture-decisions.md) | ADR-003 et décisions suivantes |
| [Audit d'outillage](docs/tooling-audit.md) | Configuration du poste, versions logicielles et essais de la chaîne d'ingénierie |

### Pilotage et apprentissage

| Document | Contenu |
| --- | --- |
| [Plan de réalisation](docs/planning.md) | Lots, jalons et suivi des charges |
| [Registre des risques](docs/risks.md) | Cotation, mesures de maîtrise et vérifications prévues |
| [Journal d'apprentissage](docs/learning-log.md) | Notions étudiées et réalisations vérifiées |

Les livrables sont ajoutés progressivement dans `plc/`, `hmi/`, `simulation/`, `communications/` et `tests/`, selon leur réalisation. Les projets TIA de travail restent hors dépôt.

## English summary

Design and automation of a five-station assembly line for industrial cable management modules, with an optional removable identification insert. The project focuses on product tracking, confirmed transfers, fault recovery, WinCC supervision and industrial communication using Siemens TIA Portal V18.

Local PLC, HMI and emulator integration validated. Selected virtual platform: S7-1500 with PLCSIM Advanced. Requirements and risk review completed (J0). Next: preliminary design (J1).

[HoraEmbedded](https://github.com/HoraEmbedded) · [Licence MIT](LICENSE)
