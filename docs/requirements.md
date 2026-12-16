# Exigences et traçabilité

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [Guide de lecture](#guide-de-lecture)
- [État à J0](#état-à-j0)
- [Changements](#changements)
- [Matrice AFG](#matrice-afg)
- [Fonctions de communication F-31 à F-38 (§18.10)](#fonctions-de-communication-f-31-à-f-38-1810)
- [État initial](#état-initial)

Référence : [AFGX-CDCF-002 v2.1](requirements-v2.1.pdf), §18 et annexe B. Matrice initiale de réalisation, non gelée à J0. Le libellé normatif reste celui du PDF ; les preuves attendues ci-dessous sont des critères de travail synthétiques, non des résultats obtenus. Les composants sont des affectations fonctionnelles provisoires, à confirmer à J1.

**Responsable de chaque ligne et de la tenue de la matrice :** Horacia (projet individuel). Une éventuelle revue tierce ou intervention matérielle sera attribuée à une personne réelle si disponible.

## Guide de lecture

| Champ | Signification |
| --- | --- |
| Priorités | M (obligatoire H0), E (obligatoire H0-E), C (H1 conditionnel), C-PN (PROFINET matériel conditionnel), S (souhaitable), O (option) |
| Méthodes | I (inspection), A (analyse), T (essai virtuel), P (essai physique) |
| Statuts | À FAIRE, EN COURS, PASS, FAIL, BLOCKED, NA (motif obligatoire) |

**Applicabilité J0 :** H0-E cible, H1/H1-PN non activés (pas de laboratoire), H2/H3 non retenus. Les neuf exigences C/C-PN et AFG-100 portent NA pour ce périmètre, réversibles après décision d'activation et revue matérielle. AFG-094 souhaitable reste À FAIRE. Les 129 M/E restent applicables. Un écart obligatoire applicable ne disparaît pas par changement de statut.

## État à J0

| Priorité | Total | À FAIRE | EN COURS | PASS | FAIL | BLOCKED | NA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M | 93 | 91 | 2 | 0 | 0 | 0 | 0 |
| E | 36 | 36 | 0 | 0 | 0 | 0 | 0 |
| C-PN | 5 | 0 | 0 | 0 | 0 | 0 | 5 |
| C | 4 | 0 | 0 | 0 | 0 | 0 | 4 |
| S | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| O | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| **Total** | 140 | 128 | 2 | 0 | 0 | 0 | 10 |

Photographie historique au jalon J0. État courant Mission 2 : 127 À FAIRE, 3 EN COURS, 10 NA, aucun PASS. AFG-003 est EN COURS après rédaction du dictionnaire candidat ; aucun TC-02 exécuté. Le contrôle initial est conservé en fin de document.

## Changements

### CR-001

**Date :** 2026-12-11

**Motif et changement :** S7-1500 1511-1 PN pour le banc virtuel, fiabilité et parcours de simulation ; [ADR-001](adr-001-plc-selection.md)

**Exigences, interfaces et essais affectés :** §3.5, 14.9, 14.12, 17.2 ; AFG-001/103/122 ; configuration CPU, licences, accès HMI et réseau ; TC-01, COM-T33, qualification COM à J1 ; R-09/21

**Version d'application :** ADR-001, configuration du banc Mission 0

**Décision :** Accepté ; services externes encore à qualifier

### CR-002

**Date :** 2026-12-11

**Motif et changement :** Arborescence progressive, sans répertoires vides ; [ADR-002](adr-002-repository-structure.md)

**Exigences, interfaces et essais affectés :** §28.2, LIV-01 à LIV-15 répartis selon leur responsabilité ; AFG-090/093/139 ; chemins de restauration et preuves TC-48/50, COM-T35

**Version d'application :** ADR-002, Mission 0

**Décision :** Accepté

### CR-003

**Date :** 2026-12-13

**Motif et changement :** Demande de deux places par tampon ; absorption temporaire des écarts de cadence

**Exigences, interfaces et essais affectés :** §3.1/3.4, 5, 7, 18, 19 ; AFG-002/006/034/035/036/041/043 au minimum ; E/S, topologie, ICD-001, tracker, réservation, émulateur, supervision, TC-15 à TC-22, TC-26/30/38/41/42 ; INV-02/03/08/12 ; R-01 à R-04. Analyse à compléter.

**Version d'application :** Cible de cadrage J0 ; gel technique J1

**Décision :** Capacité 2 demandée explicitement par Horacia ; deux positions série FIFO retenues comme hypothèse de conception

### CR-004

**Date :** 2026-12-13 (choix 2026-12-15)

**Motif et changement :** Module de fixation et d'organisation de câbles industriels ; A standard, B avec insert de repérage amovible ; faciliter l'identification et les interventions de maintenance

**Exigences, interfaces et essais affectés :** §3.2, 6.4, 8.3 à 8.6 ; AFG-017 à 032, 078/081/083 ; recette, alimentation insert, capteurs S2/S3, conditionnement, émulateur, TC-09 à TC-14, TC-25/39/41 ; conception mécanique et faisabilité virtuelle à vérifier

**Version d'application :** Concept retenu pour la préparation J0 ; spécification de réalisation à confirmer à J1

**Décision :** Choix produit validé par Horacia ; application technique à instruire

### Application de CR-003

Capacité de deux pièces par tampon retenue pour le cadrage ; hypothèse de conception à confirmer à J1 : deux positions unitaires successives par tampon, FIFO, réservation et confirmation par position. 5 + 4 × 2 = 13 pièces ; 8 interfaces entre modules, 12 frontières entre positions pour cette topologie. Aucun nouveau débit garanti. Les lignes AFG-002 et AFG-006 ci-dessous restent la transcription de la v2.1 ; pour le projet modifié, les critères candidats sont cinq stations, quatre tampons de deux places, 13 positions et 12 frontières dans la topologie série ; TC-15 couvre les 12 frontières et TC-20 la saturation à 13, le refus d'admission supplémentaire et le retour de capacité. À confirmer à J1 et reporter dans la matrice de réalisation avant les essais.

### Impacts techniques de CR-003 à instruire à J1

| Élément | Référence C0 | Cible candidate |
| --- | --- | --- |
| AFG-002/006 | 9 positions, 8 frontières | 13 positions, 12 frontières |
| TC-15 | 8 frontières | F01 à F12 |
| TC-20, SC-05 | Saturation à 9 | Saturation à 13, refus du 14e puis retour de capacité |
| SC-09 | 9 positions occupées | 13 positions occupées |
| FB_Transfer | 8 instances | 12 instances |
| INV-02/03/08 | Par emplacement | Par position unitaire |
| E/S | 26 DI / 20 DQ | 30 DI / 24 DQ à vérifier |
| HMI | 9 emplacements | 13 positions |
| R-01 à R-04 | Topologie C0 | Réévaluation au gel |

Voir [conception préliminaire](design.md). Aucun verdict ni libellé normatif modifié.

### Application de CR-004

Cible de produit retenue, module de fixation de câbles pour armoires et installations industrielles. Corps commun avec logement pour insert ; variante A sans insert, variante B avec porte-repère amovible préassemblé. S1 attribue la référence logique, S2 emboîte l'insert pour B, S3 contrôle indépendamment la présence selon recette, S4 conditionne, S5 trie A/B/rejet. L'impression des repères, le câblage de l'armoire et l'identification électrique des câbles sont hors procédé. Références commerciales existantes : [Phoenix Contact, repérage de conducteurs et câbles](https://www.phoenixcontact.com/en-fr/products/marking-material/conductor-and-cable-marking). Intérêt d'usage identifié ; originalité commerciale et réduction des temps de maintenance non démontrées. Dimensions, matériau, fixation, contrôle de bonne assise et abstraction Factory I/O à définir à J1. 

Le PDF v2.1 reste la référence historique ; aucun verdict modifié.

## Matrice AFG

Hors décision d'applicabilité NA (référence de décision, non preuve d'essai), les champs preuve obtenue et version/date d'essai restent vides (\- = non disponible) sans preuve. Les résultats locaux TC-01 ne valident ni le procédé ni les communications externes. AFG-001 et AFG-079 restent EN COURS : audit partiel, licences et isolation à compléter. AFG-003 est EN COURS : dictionnaire candidat disponible, correspondance à tester. Date du relevé local : 10-11 décembre 2026. Le document d'audit est versionné ; la configuration de réception n'est pas encore figée.

**Accès aux familles :**

- [Périmètre et flux (§18.2)](#périmètre-et-flux-182)
- [Opérations des stations (§18.3)](#opérations-des-stations-183)
- [Transferts et ressources (§18.4)](#transferts-et-ressources-184)
- [Conduite et reprise (§18.5)](#conduite-et-reprise-185)
- [Programme et supervision (§18.6)](#programme-et-supervision-186)
- [Vérification et qualité de livraison (§18.7)](#vérification-et-qualité-de-livraison-187)
- [Passage au matériel (§18.8)](#passage-au-matériel-188)
- [Communications (§18.11)](#communications-1811)

### Périmètre et flux (§18.2)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-001 | M | Configuration | I | TC-01 | Manifeste CPU, firmware, outils et licences vérifiés | [Audit local](tooling-audit.md#1-configuration-du-poste) ; licences à compléter | Banc Mission 0 / 10-11 déc. 2026 | EN COURS |
| AFG-002 | M | Topologie | I/T | TC-20 | Plan de cinq stations, quatre tampons unitaires et huit frontières ; inventaire concordant | - | - | À FAIRE |
| AFG-003 | M | E/S | I/T | TC-02 | Dictionnaire avec polarités, adresses, propriétaires ; correspondance testée | [Dictionnaire candidat](io-list.md) ; mappage et TC-02 à vérifier | Mission 2 / 16 déc. 2026 (document) | EN COURS |
| AFG-004 | M | Acquisition | T | TC-03 | Chronogrammes de rebonds, impulsions et filtrage déclaré | - | - | À FAIRE |
| AFG-005 | M | Sorties | T | TC-04 | Trace des demandes antagonistes et des sorties appliquées sans opposition | - | - | À FAIRE |
| AFG-006 | M | Tracker et tampons | T | TC-20 | Saturation à neuf pièces sans dépassement dans C0 | - | - | À FAIRE |
| AFG-007 | M | S1 et tracker | T | TC-08 | Identité et variante établies avant le premier transfert | - | - | À FAIRE |
| AFG-008 | M | Recettes et tracker | T | TC-25 | Version de recette de la pièce inchangée pendant son parcours | - | - | À FAIRE |
| AFG-009 | M | Tracker et qualité | T | TC-24 | États PENDING, OK, NOK, UNKNOWN et intégrité distincts | - | - | À FAIRE |
| AFG-010 | M | Tracker | I/T | TC-23 | Inspection des écrivains et traces d'unicité des mutations | - | - | À FAIRE |
| AFG-011 | M | Tracker et KPI | T | TC-38 | Bilan des créations, encours, sorties et retraits fermé | - | - | À FAIRE |
| AFG-012 | M | Stations | T | TC-41 | Chronologie de traitements simultanés indépendants | - | - | À FAIRE |
| AFG-013 | M | Topologie et reprise | I/T | TC-43 | Plan sans dérivation non validée et scénario S3 bloquée | - | - | À FAIRE |
| AFG-014 | M | Tracker | T | TC-23 | Traces de reset, ancienne session et limite compteur sans réutilisation | - | - | À FAIRE |

### Opérations des stations (§18.3)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-015 | M | S1 | T | TC-08 | Admission unique avec garde identité, journal et place | - | - | À FAIRE |
| AFG-016 | M | StartupInventory et S1 | T | TC-30 | Pièce orpheline bloquée avant rapprochement | - | - | À FAIRE |
| AFG-017 | M | FB_S2 | T | TC-09 | A traverse sans commande d'insertion | - | - | À FAIRE |
| AFG-018 | M | FB_S2 | T | TC-10 | Chronologie extension, maintien, retour et contrôle B | - | - | À FAIRE |
| AFG-019 | M | FB_S2 | T | TC-11 | Home et Extended simultanés détectés comme défaut | - | - | À FAIRE |
| AFG-020 | M | FB_S2 | T | TC-11 | Temps mesuré de détection de fin absente comparé à la borne du CDC | - | - | À FAIRE |
| AFG-021 | M | FB_S2 | T | TC-10 | Commande et durée seules ne valident pas insertion B | - | - | À FAIRE |
| AFG-022 | M | FB_S2 et reprise | T | TC-44 | Interruption d'insertion sans répétition aveugle | - | - | À FAIRE |
| AFG-023 | M | FB_S3 | T | TC-12 | Inspection B indépendante du succès S2 | - | - | À FAIRE |
| AFG-024 | M | FB_S3 | T | TC-12 | Insert absent avec mesure valide donne NOK | - | - | À FAIRE |
| AFG-025 | M | FB_S3 et tracker | T | TC-24 | Inspection invalide : UNKNOWN et retenue | - | - | À FAIRE |
| AFG-026 | M | FB_S4 | T | TC-13 | Conditionnement seulement si OK, TRUSTED et gamme complète | - | - | À FAIRE |
| AFG-027 | M | FB_S4 | T | TC-13 | NOK connu traverse sans action avec SKIP_NOK | - | - | À FAIRE |
| AFG-028 | M | FB_S5 | T | TC-14 | Tri A/B réservé aux conformes de variante correcte | - | - | À FAIRE |
| AFG-029 | M | FB_S5 | T | TC-14 | Position et disponibilité vérifiées avant éjection | - | - | À FAIRE |
| AFG-030 | M | FB_S5 et tracker | T | TC-14 | Comptage après confirmation de destination et libération S5 | - | - | À FAIRE |
| AFG-031 | M | FB_S5 | T | TC-20 | Bac rejet plein : blocage sans substitution | - | - | À FAIRE |
| AFG-032 | M | Tracker | T | TC-38 | ID conservé jusqu'à sortie confirmée ou retrait documenté | - | - | À FAIRE |

### Transferts et ressources (§18.4)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-033 | M | Transfert | T | TC-15 | ProductID et TransferID présents sur chaque échange | - | - | À FAIRE |
| AFG-034 | M | Ressources | T | TC-16 | Admission refusée vers place occupée ou réservée | - | - | À FAIRE |
| AFG-035 | M | Transfert et ressources | T | TC-15 | Réservations source, destination et ressource avant mouvement | - | - | À FAIRE |
| AFG-036 | M | Tracker et transfert | T | TC-15 | Propriétaire unique à chaque phase jusqu'au commit confirmé | - | - | À FAIRE |
| AFG-037 | M | Tracker | T | TC-18 | Demande dupliquée : mutation unique | - | - | À FAIRE |
| AFG-038 | M | Tracker et transfert | T | TC-18 | Refus des acquittements de mauvais ID | - | - | À FAIRE |
| AFG-039 | M | Transfert | T | TC-19 | Départ sans arrivée, arrivée non plausible et timeout détectés | - | - | À FAIRE |
| AFG-040 | M | Transfert et ressources | T | TC-19 | Réservation en transit conservée sur timeout | - | - | À FAIRE |
| AFG-041 | M | Transfert | T | TC-20 | Traces distinctes attente aval, réservation et mouvement | - | - | À FAIRE |
| AFG-042 | M | Arbitrage | T | TC-17 | Décision sur image commune malgré demandes simultanées | - | - | À FAIRE |
| AFG-043 | M | Ressources | T | TC-16 | Exclusion des transferts partageant nœud ou actionneur | - | - | À FAIRE |
| AFG-044 | M | Arbitrage | A/T | TC-21 | Politique documentée et délais observés sans famine dans le domaine | - | - | À FAIRE |
| AFG-045 | M | Ressources | T | TC-22 | Scénarios de blocage et libération après retour de capacité | - | - | À FAIRE |
| AFG-046 | M | Tracker et ressources | T | TC-17 | Réutilisation seulement après mise à jour confirmée | - | - | À FAIRE |
| AFG-047 | M | Tracker et S5 | T | TC-24 | Aucune sortie conforme UNKNOWN ou UNCERTAIN | - | - | À FAIRE |
| AFG-048 | M | Transfert | T | TC-19 | Contexte complet conservé après interruption | - | - | À FAIRE |

### Conduite et reprise (§18.5)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-049 | M | LineSupervisor | T | TC-05 | Matrice AUTO, MANUAL_CONTROLLED, SETUP, MAINTENANCE et accès | - | - | À FAIRE |
| AFG-050 | M | LineSupervisor | T | TC-05 | Changement de mode en EXECUTE refusé ou différé | - | - | À FAIRE |
| AFG-051 | M | LineSupervisor | I/T | TC-06 | Profil des 17 états documenté et transitions observées | - | - | À FAIRE |
| AFG-052 | M | LineSupervisor | T | TC-07 | Priorités des commandes concurrentes vérifiées | - | - | À FAIRE |
| AFG-053 | M | LineSupervisor | T | TC-26 | Inventaire et ordre avant/après HOLD préservés | - | - | À FAIRE |
| AFG-054 | M | LineSupervisor et stations | T | TC-27 | STOP vérifié pour chaque station et phase | - | - | À FAIRE |
| AFG-055 | M | LineSupervisor et sorties | I/T | TC-28 | ABORT et perte de permissif testés, distinction protection réelle | - | - | À FAIRE |
| AFG-056 | M | LineSupervisor | T | TC-29 | RESET sans mouvement ; nouveau START nécessaire | - | - | À FAIRE |
| AFG-057 | M | LineSupervisor | T | TC-29 | CLEAR, RESET, UNHOLD refusés si gardes absentes | - | - | À FAIRE |
| AFG-058 | M | StartupInventory et sorties | T | TC-30 | Sorties inhibées avant validation d'inventaire | - | - | À FAIRE |
| AFG-059 | M | StartupInventory | T | TC-30 | Comparaison données conservées et présences après coupure | - | - | À FAIRE |
| AFG-060 | M | StartupInventory | T | TC-31 | Images absentes, altérées et mauvais schéma détectés | - | - | À FAIRE |
| AFG-061 | M | Tracker et journal | T | TC-38 | Retrait manuel journalisé et distingué des sorties | - | - | À FAIRE |
| AFG-062 | M | LineSupervisor | T | TC-43 | Confinement S3 sans capacité ni dérivation fictive | - | - | À FAIRE |

### Programme et supervision (§18.6)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-063 | M | Architecture API | I | TC-50 | Inspection séparation acquisition, séquences, tracker, ressources et sorties | - | - | À FAIRE |
| AFG-064 | M | Séquences | I/T | TC-06 | Correspondance GRAFCET, code et événements observés | - | - | À FAIRE |
| AFG-065 | M | API et mode manuel | T | TC-32 | Gardes manuelles appliquées côté API | - | - | À FAIRE |
| AFG-066 | M | API et HMI | T | TC-35 | Commande entretenue perdue, maintien limité | - | - | À FAIRE |
| AFG-067 | M | HMI et commandes API | T | TC-33 | Numéros, résultats et raisons des demandes | - | - | À FAIRE |
| AFG-068 | M | HMI et commandes API | T | TC-33 | Refus des demandes dupliquées, anciennes ou incompatibles | - | - | À FAIRE |
| AFG-069 | M | HMI et gardes API | I/T | TC-34 | Trois profils testés et limites de confiance documentées | - | - | À FAIRE |
| AFG-070 | M | WinCC | I/T | TC-33 | Vues ligne, stations, produits, recettes, alarmes, reprise et métriques | - | - | À FAIRE |
| AFG-071 | M | WinCC et diagnostic | T | TC-36 | Motifs de refus et blocage visibles | - | - | À FAIRE |
| AFG-072 | M | Alarmes | T | TC-36 | États active, acquittée et cause disparue distingués | - | - | À FAIRE |
| AFG-073 | M | Alarmes | T | TC-36 | Première cause et conséquences conservées | - | - | À FAIRE |
| AFG-074 | M | EventJournal | T | TC-37 | Événements produit, transfert, défaut, commande et disposition | - | - | À FAIRE |
| AFG-075 | M | EventJournal | T | TC-37 | Seuils, réserves et traces de saturation sans écrasement critique | - | - | À FAIRE |
| AFG-076 | M | EventJournal | T | TC-37 | Ordre monotone et horodatage contextualisé | - | - | À FAIRE |
| AFG-077 | M | API et WinCC | T | TC-35 | Politique perte/retour HMI observée | - | - | À FAIRE |
| AFG-078 | M | Recettes | T | TC-25 | Proposition validée avant application, refus hors bornes | - | - | À FAIRE |
| AFG-079 | M | Réseau d'essai | I | TC-01 | Isolement vérifié et services utilisés documentés | [Plan réseau et Softbus](tooling-audit.md#3-réseau) ; isolation non démontrée | Banc Mission 0 / 10-11 déc. 2026 | EN COURS |
| AFG-080 | E | OPC UA | I/T | COM-T33 | États autorisés exposés en lecture seule sur parcours qualifié | - | - | À FAIRE |

### Vérification et qualité de livraison (§18.7)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-081 | M | Émulateur | T | TC-39 | Réponses aux sorties, retards et pannes sans succès fictif | - | - | À FAIRE |
| AFG-082 | M | Banc d'injection | T | TC-40 | Pannes injectées sans modification des séquences métier | - | - | À FAIRE |
| AFG-083 | M | Banc nominal | T | TC-41 | 22 produits comparés à la vérité de référence | - | - | À FAIRE |
| AFG-084 | M | Banc endurance | T | TC-42 | Au moins 500 admissions sans perte ou doublon non expliqué | - | - | À FAIRE |
| AFG-085 | M | Politique de reprise | T | TC-43 à TC-45 | Comparatif apparié confinement/purge R1-R3 et invariants | - | - | À FAIRE |
| AFG-086 | M | KPI | I/T | TC-38 | Définitions fenêtres, unités, dénominateurs et invalidité vérifiées | - | - | À FAIRE |
| AFG-087 | M | KPI | T | TC-38 | Calculs comparés au journal synthétique connu | - | - | À FAIRE |
| AFG-088 | M | Banc de tests | T | TC-46 | Relances identiques et ordre d'événements cohérent | - | - | À FAIRE |
| AFG-089 | M | API et communications | A/T | TC-47 | Cycle, mémoire et charge sous échanges actifs | - | - | À FAIRE |
| AFG-090 | M | Manifeste FAT | I | TC-48 | Versions API, HMI, émulateur, recettes et scénario archivées | - | - | À FAIRE |
| AFG-091 | M | FAT | I/T | TC-48 | Résultats critiques réussis avant réception sans réserve | - | - | À FAIRE |
| AFG-092 | M | Matrice | I | TC-50, COM-T35 | Couverture 100 % des exigences applicables par verdict et preuve versionnée | - | - | À FAIRE |
| AFG-093 | M | Livraison | I/T | TC-50 | Restauration, documentation et limites vérifiées | - | - | À FAIRE |
| AFG-094 | S | Diagnostic | T | TC-50 | Panne non annoncée diagnostiquée par tiers réel | - | - | À FAIRE |

### Passage au matériel (§18.8)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-095 | M | Revue J7 | I | TC-49 | Activation physique interdite avant revue et levée des risques critiques | - | - | À FAIRE |
| AFG-096 | C | Banc H1 | I/P | TC-49 | Schéma, nomenclature, repérage et compatibilité charges | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-097 | C | Banc H1 | P | TC-49 | Alimentation, protections et commandes vérifiées hors tension puis essai limité | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-098 | C | Banc H1 | P | TC-49 | Mesures physiques filtrage, mouvements et répétabilité | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-099 | C | SAT | I/P | TC-49 | PV local avec limites et réserves | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-100 | O | Extension matérielle | I/P | TC-49 | Dossier révisé et essais de l'extension si retenue | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |

### Communications (§18.11)

| ID | P | Composant | Méthode | Test | Preuve attendue | Preuve obtenue | Version / date | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AFG-101 | E | Architecture réseau | I | COM-T35 | Rôles API, SCADA, équipement, client/serveur, Edge et broker décrits | - | - | À FAIRE |
| AFG-102 | E | Réseau N0 | I/T | COM-T36 | Plan IP, services, sens et filtrage vérifiés | - | - | À FAIRE |
| AFG-103 | E | Configuration communications | I/T | COM-T33 | Référence, firmware, licence et communication externe du parcours vérifiés | - | - | À FAIRE |
| AFG-104 | E | Réseau N0 | I/T | COM-T36 | Isolation, absence d'exposition Internet ou pont libre | - | - | À FAIRE |
| AFG-105 | E | API et communications | T | COM-T32 | Traces séquence non bloquée par attente réseau | - | - | À FAIRE |
| AFG-106 | E | Dictionnaire échanges | I | COM-T35 | Types, unités, adresses, droits, cadences, propriétaires | - | - | À FAIRE |
| AFG-107 | E | DB_Telemetry | T | COM-T33 | Instantanés cohérents selon génération ou équivalent | - | - | À FAIRE |
| AFG-108 | E | DB_Telemetry et Edge | T | COM-T35 | Provenance, session, séquence, qualité et horodatage corrects | - | - | À FAIRE |
| AFG-109 | E | Supervision communications | T | COM-T37 | Heartbeat détecte source figée malgré valeurs constantes | - | - | À FAIRE |
| AFG-110 | E | API et réseau | T | COM-T35 | Mesures de charge et latences avant/après activation | - | - | À FAIRE |
| AFG-111 | C-PN | PROFINET IO | I/P | COM-T31 | Configuration IO Device, nom, modules et contrôleur | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-112 | C-PN | PROFINET IO | P | COM-T31 | Échanges cycliques E/S observés sur matériel | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-113 | C-PN | PROFINET IO | P | COM-T31 | Déconnexion, diagnostic, qualité et état de remplacement | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-114 | C-PN | PROFINET IO et API | P | COM-T31, COM-T38 | Reconnexion sans relance exigeant autorisation | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-115 | C-PN | PROFINET IO | I/P | COM-T31 | Preuve matérielle distincte d'un simple échange Ethernet | [ADR-004 : périmètre](architecture-decisions.md) ; aucun essai physique | J0 / 16 déc. 2026 | NA |
| AFG-116 | E | Modbus TCP | T | COM-T32 | Client et serveur exécutés sur parcours identifié | - | - | À FAIRE |
| AFG-117 | E | Modbus TCP | T | COM-T32 | Motifs connus pour offsets, longueurs, types et ordre des mots | - | - | À FAIRE |
| AFG-118 | E | Modbus TCP | T | COM-T32 | Lectures 03, écritures 06 et 16 dans zone autorisée | - | - | À FAIRE |
| AFG-119 | E | Modbus TCP | T | COM-T32, COM-T37 | BUSY, résultats, erreurs, timeout, répétition sans double effet | - | - | À FAIRE |
| AFG-120 | E | Modbus TCP et sorties | I/T | COM-T36, COM-T38 | Isolement MB_SERVER ou restrictions réelles démontrées | - | - | À FAIRE |
| AFG-121 | E | OPC UA | T | COM-T33 | Modèle structuré, types, unités, namespace URI et droits | - | - | À FAIRE |
| AFG-122 | E | OPC UA | I/T | COM-T33 | Serveur natif/externe identifié et flux réel de la ligne | - | - | À FAIRE |
| AFG-123 | E | OPC UA | T | COM-T33 | Navigation, lectures, abonnements et périodes accordées | - | - | À FAIRE |
| AFG-124 | E | OPC UA | T | COM-T36 | Connexion protégée, certificats et refus non autorisés | - | - | À FAIRE |
| AFG-125 | E | OPC UA | T | COM-T33, COM-T37 | Données périmées marquées et session reconstruite | - | - | À FAIRE |
| AFG-126 | E | Broker MQTT | I/T | COM-T34 | Configuration locale, listener, comptes et ACL vérifiés | - | - | À FAIRE |
| AFG-127 | E | Edge et MQTT | T | COM-T34 | Contrat topics/messages, identité, qualité, séquence | - | - | À FAIRE |
| AFG-128 | E | Edge et MQTT | T | COM-T34 | QoS 0/1/2, jeu numéroté et déduplication métier | - | - | À FAIRE |
| AFG-129 | E | Broker MQTT | T | COM-T34 | Rétention, Last Will et options de session effectivement testés | - | - | À FAIRE |
| AFG-130 | E | Edge | T | COM-T34, COM-T37 | File bornée, reconnexion, resynchronisation et trous signalés | - | - | À FAIRE |
| AFG-131 | E | WinCC | T | COM-T35 | Santé, dernière réception, qualité et erreur de chaque flux | - | - | À FAIRE |
| AFG-132 | E | WinCC et alarmes | T | COM-T35 | Historique perte/rétablissement sans avalanche répétitive | - | - | À FAIRE |
| AFG-133 | E | Archives SCADA | T | COM-T35 | Intervalles sans données valides conservés | - | - | À FAIRE |
| AFG-134 | E | KPI et SCADA | T | COM-T35 | Fenêtres valides et perte réseau distinguée du défaut procédé | - | - | À FAIRE |
| AFG-135 | E | API et IIoT | T | COM-T38 | Perte/retour sans commande moteur, START ou RESET | - | - | À FAIRE |
| AFG-136 | E | Droits communications | T | COM-T36 | Écritures UA, topics et services hors droits refusés | - | - | À FAIRE |
| AFG-137 | E | Communications | T | COM-T37 | Pertes séparées et combinées, contexte repris | - | - | À FAIRE |
| AFG-138 | E | Matrice COM | I | COM-T35 | Liens F-31 à F-38, AFG, composants, sous-essais et preuves | - | - | À FAIRE |
| AFG-139 | E | Livrables COM | I | COM-T35 | LIV-12 à LIV-15 versionnés avec journaux et limites | - | - | À FAIRE |
| AFG-140 | E | Réception H0-E | I | COM-T38 | Décision après satisfaction M/E applicables, réserves explicites | - | - | À FAIRE |

## Fonctions de communication F-31 à F-38 (§18.10)

Ces huit fonctions de synthèse ne s'ajoutent pas au total de 140 AFG. Les liaisons ci-dessous sont initiales, avec exigences transverses à confirmer à J1. Responsable : Horacia ; preuve obtenue et version/date non disponibles ; statut À FAIRE pour toutes les fonctions.

| Fonction | P | Composant | AFG liés (principaux) | Famille | Preuve attendue |
| --- | --- | --- | --- | --- | --- |
| F-31 | C-PN | PROFINET IO | 111–115 | COM-T31 | Échanges cycliques et diagnostic matériel |
| F-32 | E | Modbus TCP | 105, 116–120 | COM-T32 | Échanges client/serveur et motifs connus |
| F-33 | E | OPC UA | 080, 103, 107, 121–125 | COM-T33 | Lectures, abonnements et instantanés cohérents |
| F-34 | E | Edge, MQTT | 126–130 | COM-T34 | Publication, QoS, files et déduplication |
| F-35 | E | WinCC, communications | 101, 106, 108, 110, 131–134, 138–139 | COM-T35 | Diagnostic, archives et traçabilité |
| F-36 | E | Réseau et droits | 102, 104, 120, 124, 126, 136 | COM-T36 | Accès autorisés, refus et isolation |
| F-37 | E | Communications | 109, 119, 125, 130, 137 | COM-T37 | Pertes, détection et resynchronisation |
| F-38 | E | API et IIoT | 114, 120, 135, 140 | COM-T38 | Absence de relance ou commande non autorisée |

## État initial

Historique avant application des décisions d'applicabilité de J0.

| Priorité | Total | À FAIRE | EN COURS | PASS | FAIL | BLOCKED | NA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M | 93 | 91 | 2 | 0 | 0 | 0 | 0 |
| E | 36 | 36 | 0 | 0 | 0 | 0 | 0 |
| C-PN | 5 | 5 | 0 | 0 | 0 | 0 | 0 |
| C | 4 | 4 | 0 | 0 | 0 | 0 | 0 |
| S | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| O | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| Total | 140 | 138 | 2 | 0 | 0 | 0 | 0 |

Contrôle initial : 140 identifiants consécutifs sans doublon ; 58 familles distinctes référencées (sur les 50 TC et 8 COM du CDC). La couverture de liaison à un essai ne signifie pas que cet essai a été réalisé. Aucun PASS prérempli.
