# Registre des décisions techniques

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [ADR-003 : Méthode de réalisation](#adr-003--méthode-de-réalisation)
- [ADR-004 : Périmètre de réalisation et banc d'essai (J0)](#adr-004--périmètre-de-réalisation-et-banc-dessai-j0)

Registre des décisions à partir d'ADR-003. Historique : [ADR-001](adr-001-plc-selection.md) et [ADR-002](adr-002-repository-structure.md).

## ADR-003 : Méthode de réalisation

| Date | Statut | Réexamen | Responsable |
| --- | --- | --- | --- |
| 2026-12-11 | Accepté | J1 | HoraEmbedded |

### Contexte

La ligne exige une traçabilité entre exigences et essais, ainsi que la maîtrise des interfaces et des défauts, dans un projet individuel.

### Comparaison

Notes de 1 à 5, pondérées selon les priorités du projet (jugements d'ingénierie).

| Critère | Poids | Cascade | V incrémental | Scrum |
|---|---:|---:|---:|---:|
| Traçabilité | 5 | 4 | 5 | 2 |
| Interfaces et défauts | 5 | 4 | 5 | 3 |
| Gestion individuelle | 3 | 3 | 3 | 2 |
| Adaptation | 3 | 1 | 3 | 5 |
| Détection précoce | 4 | 1 | 4 | 5 |
| **Score pondéré / 100** | | **56** | **84** | **66** |

### Décision

Cycle en V incrémental, complété par des itérations de 1 à 2 semaines, un tableau Kanban et une revue hebdomadaire.

### Traçabilité

AFG-001, AFG-090, AFG-093 ; TC-01 et campagnes de vérification des incréments, puis FAT/FAT-COM.

### Conséquences

Préparer les tests dès la conception, vérifier chaque incrément avant extension et réviser le planning aux jalons en conservant son historique. En cas de retard, réduire le périmètre O, puis C, puis S ; conserver les essais M et E (cahier des charges v2.1, §24.1).

## ADR-004 : Périmètre de réalisation et banc d'essai (J0)

| Date | Statut | Réexamen | Responsable |
| --- | --- | --- | --- |
| 2026-12-15 | Accepté le 2026-12-16 | J1 | HoraEmbedded |

### Choix

Cible H0-E, H0 intermédiaire ; H1 (poste physique S2 de préférence) et H1-PN conditionnels aux moyens et à J7. Au 16 décembre 2026, aucun accès à un laboratoire d'automatisme n'est disponible. H1 et H1-PN ne sont pas activés dans le périmètre actuel ; réexaminer uniquement si des moyens réels deviennent accessibles et après revue J7. Pas de réalisation physique engagée. Environnement virtuel ADR-001 maintenu.

### Banc

Préférer Factory I/O pour les interactions physiques qu'il représente correctement ; prévoir un émulateur de procédé séparé et testable si les pièces, les défauts ou les répétitions ne sont pas correctement représentés. Ne pas déduire les entrées du succès attendu des séquences. Vérifier à J1 l'interface du modèle, l'indépendance des observations et les parcours Modbus TCP/OPC UA ; MQTT via Edge et broker local. Le TC-01 local ne qualifie pas les services externes.

### Impacts

CR-003 (deux places par tampon) et CR-004 (module de fixation de câbles) : cible fonctionnelle retenue ; topologie série à 13 positions et 12 frontières, FIFO, hypothèse à confirmer à J1. AFG-002/006/081/082/103/122 ; TC-15/20/39/40/41 et COM-T32/33/34. Charge à réévaluer à J0/J1 ; aucun gain ni performance présumé. Voir [exigences](requirements.md) et [référentiel](design-parameters.md).
