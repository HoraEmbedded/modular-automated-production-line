# Registre des décisions techniques

Les ADR-001 et ADR-002 restent dans leurs fichiers historiques.

## ADR-003 : Méthode de réalisation

**Date :** 2026-12-11 | **Statut :** Accepté | **Réexamen :** J1 | **Responsable :** HoraEmbedded

**Contexte.** La ligne exige une traçabilité entre exigences et essais, ainsi que la maîtrise des interfaces et des défauts, dans un projet individuel.

**Comparaison.** Notes de 1 à 5, pondérées selon les priorités du projet (jugements d'ingénierie).

| Critère | Poids | Cascade | V incrémental | Scrum |
|---|---:|---:|---:|---:|
| Traçabilité | 5 | 4 | 5 | 2 |
| Interfaces et défauts | 5 | 4 | 5 | 3 |
| Gestion individuelle | 3 | 3 | 3 | 2 |
| Adaptation | 3 | 1 | 3 | 5 |
| Détection précoce | 4 | 1 | 4 | 5 |
| **Score pondéré / 100** | | **56** | **84** | **66** |

**Décision.** Cycle en V incrémental, complété par des itérations de 1 à 2 semaines, un tableau Kanban et une revue hebdomadaire.

**Traçabilité.** AFG-001, AFG-080 ; TC-01 et campagnes de vérification des incréments, puis FAT/FAT-COM.

**Conséquences.** Préparer les tests dès la conception, vérifier chaque incrément avant extension et réviser le planning aux jalons en conservant son historique. En cas de retard, réduire le périmètre O, puis C, puis S ; conserver les essais M et E (cahier des charges v2.1, §24.1).
