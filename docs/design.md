# Conception préliminaire du procédé

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**État :** conception préliminaire revue et validée en séance 2.2 ; gel technique à J1.

Références : [CDC v2.1](requirements-v2.1.pdf) §3, 6–12, 18–19 ; [CR-003 et CR-004](requirements.md#changements) ; [paramètres T0](design-parameters.md).

**Dans ce document**

- [Topologie](#1-topologie)
- [Séquence S1](#2-séquence-s1)
- [Séquence S2](#3-séquence-s2)
- [Transfert générique](#4-transfert-générique)
- [Performances](#5-performances)
- [Essais préparés](#6-essais-préparés)

## 1. Topologie

CableTrack : corps commun ; A sans insert ; B avec porte-repère fourni séparément, emboîté en S2. Contrôle indépendant en S3. Le modèle d'alimentation et la mesure de l'insert restent à confirmer.

```mermaid
flowchart LR
  S1["S1"] --> B12a["B12a"] --> B12b["B12b"] --> S2["S2"] --> B23a["B23a"] --> B23b["B23b"] --> S3["S3"] --> B34a["B34a"] --> B34b["B34b"] --> S4["S4"] --> B45a["B45a"] --> B45b["B45b"] --> S5["S5"]
```

| Frontière | Source | Destination |
| --- | --- | --- |
| F01 | S1 | B12a |
| F02 | B12a | B12b |
| F03 | B12b | S2 |
| F04 | S2 | B23a |
| F05 | B23a | B23b |
| F06 | B23b | S3 |
| F07 | S3 | B34a |
| F08 | B34a | B34b |
| F09 | B34b | S4 |
| F10 | S4 | B45a |
| F11 | B45a | B45b |
| F12 | B45b | S5 |

Cinq stations et quatre tampons FIFO de deux positions unitaires : 5 + 4 × 2 = 13 positions ; 13 − 1 = 12 frontières internes. L'admission S1 et l'éjection S5 sont distinctes des 12 frontières. Gain de capacité sur C0 : (13 − 9)/9 = 44,4 %. Une réservation n'est pas un produit ; un produit en déplacement reste compté une seule fois.

## 2. Séquence S1

Les tables sont la spécification étapes-transitions ; les diagrammes Mermaid sont des représentations fonctionnelles de lecture, non des dessins normatifs IEC 60848. Identifiants stables jusqu'à revue. Priorités du CDC §9.3 applicables à toutes les étapes.

```mermaid
flowchart TD
  X0["S1_X0 · Attente"] -->|"T0_10 : admission autorisée"| X10["S1_X10 · Alimenter une pièce"]
  X10 -->|"T10_20 : présence stable et ordre valide"| X20["S1_X20 · Créer identité"]
  X20 -->|"T20_30 : identité confirmée"| X30["S1_X30 · Offrir à B12a"]
  X30 -->|"T30_40 : offre acceptée"| X40["S1_X40 · Attendre commit"]
  X40 -->|"T40_0 : transfert confirmé et ressources libérées"| X0
```

| Étape | Action / état | Réceptivité nominale |
| --- | --- | --- |
| S1_X0 (initiale) | Attendre ; Feed à 0 | Marche autorisée, présence absente valide, place libre, ordre et recette valides, capacité tracker/journal/liste d'ordres réservée |
| S1_X10 | Demander une seule alimentation ; inhiber toute alimentation supplémentaire | Présence S1 stable, cohérente avec l'admission ; arrêter Feed |
| S1_X20 | Demander au tracker la création unique du ProductID, variante et version de recette | Acquittement correspondant et unicité confirmée |
| S1_X30 | ProcessDone ; offre stable à F01 | Acceptation de l'offre et transaction correspondante |
| S1_X40 | Attendre sans alimenter | Commit correspondant, propriété quittant S1, présence libérée valide, fin de transaction |
| S1_X90 | Retenir le contexte de défaut | Disposition autorisée après diagnostic et réconciliation ; état de reprise cohérent |

Une présence sans admission valide est un inventaire à rapprocher, jamais une création ordinaire. Absence de confirmation d'alimentation, perte de cohérence, identité refusée ou capacités indisponibles après engagement : défaut avec contexte conservé. Le délai d'alimentation et celui des échanges internes seront définis à J1. Attente d'aval plein : pas de mouvement, pas de timeout de mouvement.

## 3. Séquence S2

```mermaid
flowchart TD
  X0["S2_X0 · Attente"] -->|"T0_10 : réception confirmée"| X10["S2_X10 · Vérifier"]
  X10 -->|"T10_50 : A valide"| X50["S2_X50 · Enregistrer résultat"]
  X10 -->|"T10_20 : B valide"| X20["S2_X20 · Extension"]
  X20 -->|"T20_30 : extension confirmée"| X30["S2_X30 · Maintien"]
  X30 -->|"T30_40 : maintien terminé, mesures valides"| X40["S2_X40 · Rétraction"]
  X40 -->|"T40_50 : retour confirmé, contrôle insert valide"| X50
  X50 -->|"T50_60 : résultat acquitté, libération autorisée"| X60["S2_X60 · Offrir à B23a"]
  X60 -->|"T60_0 : transfert et libération confirmés"| X0
  X10 -->|"Défaut"| X90["S2_X90 · Conserver contexte"]
  X20 -->|"Défaut ou timeout"| X90
  X30 -->|"Défaut ou mesure invalide"| X90
  X40 -->|"Défaut ou timeout"| X90
  X50 -->|"Résultat non fiable / refus"| X90
  X60 -->|"Transfert en défaut"| X90
```

| Étape | Action / état | Réceptivité nominale |
| --- | --- | --- |
| S2_X0 (initiale) | Réception autorisée seulement si vide, Home valide, mode et ressources compatibles | Commit F03 correspondant, présence S2 stable, identité attendue |
| S2_X10 | Vérifier identité fiable, recette, présence et Home exclusif | A valide vers X50 ; B valide vers X20 après préconditions d'insertion ; aucun autre cas nominal |
| S2_X20 | Demander Extend, interdire Retract ; surveillance de course | Extended AND NOT Home, mesures valides avant échéance |
| S2_X30 | Maintien selon recette (T0 0,3 s), surveillance de présence et position | Durée écoulée ET mesures valides |
| S2_X40 | Demander Retract, interdire Extend ; surveillance de course et contrôle d'insert après retour | Home AND NOT Extended, mesure d'insert exploitable |
| S2_X50 | Demander enregistrement unique du passage A, de l'insertion B ou du NOK connu | Acquittement correspondant et intégrité suffisante pour libérer |
| S2_X60 | ProcessDone ; offre F04 stable | Commit correspondant, présence libérée valide, fin de transaction |
| S2_X90 | Bloquer nouvelles actions normales ; conserver phase, identité, observations et motif | Décision de reprise autorisée après réconciliation |

Pour A : aucune insertion ; pour B : confirmation du mouvement par fins de course, puis contrôle d'insert. Une absence mesurée valide et identité fiable peut donner NOK connu selon C0. Mesure invalide ou incohérence : retenir, ne pas attribuer de succès. S3 ne recopie pas le résultat S2 ; son inspection indépendante établit le verdict qualité. ProcessDone n'est ni TransferDone ni verdict qualité.

Défauts prioritaires : perte de permissif, identité ou mesure incohérente, fins de course simultanément actives, disparition inexpliquée de pièce, dépassement du délai de course (T0 2 s), perte de confirmation et incident transfert. Convention candidate : si échéance et confirmation sont observées ensemble sans preuve temporelle fiable d'une confirmation antérieure, retenir en défaut ; préciser et tester le budget d'acquisition à J1. Aucun RESET ne recrée une situation vide ; si pièce présente, retenir ou reprendre uniquement selon disposition réconciliée, sans répéter une insertion indéterminée. START distinct requis après arrêt contrôlé. La couche finale arbitre les demandes de sorties.

## 4. Transfert générique

Un même modèle `FB_Transfer` est prévu pour F01 à F12, avec paramètres source, destination, ressource, identifiants et délais. Le tracker est seul auteur de la propriété ; le gestionnaire de ressources est seul auteur des réservations.

```mermaid
flowchart LR
  I["IDLE"] --> R["RESERVE"] --> V["READY"] --> M["MOVING"] --> C["VERIFY"] --> K["COMMIT"] --> L["RELEASE"] --> I
  M --> F["FAULT"]
  C --> F
  K --> F
```

| Phase | Action | Condition de sortie |
| --- | --- | --- |
| TR_IDLE | Attendre une offre et une destination admissible | Offre valide et destination disponible |
| TR_RESERVE | Demander exclusivité source, destination et mécanisme | Grant avec ProductID et TransferID attendus |
| TR_READY | Vérifier source présente, destination vide, identité et organes dégagés | Préconditions toujours valides ; lancement autorisé |
| TR_MOVING | Demander mouvement ; démarrer timeout de transfert (T0 3 s) | Source libérée, destination présente dans une chronologie plausible |
| TR_VERIFY | Arrêter demande ; vérifier mesures stables (T0 30 ms) | Confirmation stable et cohérente dans le délai de transfert |
| TR_COMMIT | Proposer mutation au tracker | CommitAck correspondant à la mutation unique |
| TR_RELEASE | Journaliser, libérer ressources, mémoriser Done | Fin confirmée et accusé consommé |
| TR_FAULT | Bloquer zone, conserver transaction et observations | Réconciliation ou abandon contrôlé autorisé |

Avant mouvement, une annulation n'est possible qu'après confirmation de la pièce en source, absence de mouvement ambigu et libération confirmée de toute réservation par son gestionnaire. Pendant/après mouvement incertain, conserver la réservation et l'identité jusqu'à décision réconciliée. Si CommitAck perdu, réinterroger le même TransferID et ProductID ; le tracker restitue le résultat déjà mémorisé sans mutation supplémentaire. Les temporisations de réservation et d'acquittement seront définies à J1, distinctes du déplacement. Une brève coexistence des présences peut être acceptable selon géométrie ; fenêtre à mesurer et tester.

### Ressources et FIFO

- Une place unitaire : au plus un propriétaire ; destination vide et non réservée au début du cycle.
- Les transferts qui partagent une position ou un mécanisme sont exclus mutuellement. Une transaction engagée garde sa réservation.
- Proposition d'arbitrage : tour de rôle entre demandes admissibles concurrentes, à formaliser et vérifier à J1. Une place libérée par commit ne redevient admissible qu'au cycle suivant.
- Attente aval pleine : blocage normal, alerte T0 10 s, sans déclenchement du watchdog de mouvement. Retour de capacité : réévaluer les conditions d'engagement.
- FIFO par circulation série : aucune permutation volontaire. Un capteur de présence ne prouve pas l'identité d'une pièce après une intervention.

## 5. Performances

| Grandeur | Calcul T0 | Résultat |
| --- | --- | --- |
| Capacité maximale | 5 + 4 × 2 | 13 pièces |
| Durée nominale S2 B | 0,6 + 0,3 + 0,6 | 1,5 s |
| Somme des opérations B | 0,2 + 1,5 + 0,3 + 1,0 + (0,4 à 0,8) | 3,4 à 3,8 s |
| Somme des déplacements internes | 12 × (0,4 à 0,8) | 4,8 à 9,6 s |
| Traversée B partielle sans attente | Somme opérations et déplacements | 8,2 à 13,4 s |

Ces sommes ne comprennent pas tous les délais d'alimentation, d'éjection, de confirmation, de cycle et de réservation. Ce ne sont pas des bornes garanties. Quatre déplacements supplémentaires : 1,6 à 3,2 s nominaux. Le débit dépend du parallélisme et des ressources, pas du seul temps de traversée. Loi de Little : L = λW, encours moyen = débit moyen × temps de traversée moyen, sur un même périmètre en régime stable.

## 6. Essais préparés

| Test | Stimulus | Attendu |
| --- | --- | --- |
| TC-08 | Ordre A/B, admission, capacité pleine, pièce orpheline | Admission unique ou refus motivé ; pas d'identité ordinaire pour une pièce orpheline |
| TC-09 | Série A, commandes surveillées | Aucune insertion |
| TC-10 | B nominal puis insert absent | Insertion confirmée ou NOK justifié |
| TC-11 | Positions contradictoires, absence de fin de course | Défaut précis ; aucune progression abusive |
| TC-15 | Cycle nominal sur F01 à F12 | Réservation, mouvement confirmé, commit unique |
| TC-16/17 | Demandes concurrentes partageant une ressource, place libérée dans le cycle | Une seule autorisée, aucune réutilisation anticipée |
| TC-18 | Demande répétée, ACK perdu ou mauvais identifiants | Même résultat sans double mutation, ou refus motivé |
| TC-19 | Départ sans arrivée, arrêt en transit | Réservation, identité et contexte conservés |
| TC-20 | Saturation à 13 puis demande supplémentaire et retour de capacité | Refus puis reprise admissible ; aucun dépassement |
| TC-21/22 | Conflits répétés et libération de ressource | Arbitrage documenté, retour de flux |
| TC-44 | Insertion interrompue, RESET avec pièce présente | Pas de répétition aveugle |

Critères candidats CR-003 à confirmer au gel J1. Aucun essai exécuté. Reste à détailler : alimentation de l'insert, représentation du procédé, [polarités et E/S candidates](io-list.md), temporisations internes, contrats et matrice complète de reprise.
