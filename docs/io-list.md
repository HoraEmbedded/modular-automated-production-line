# Dictionnaire des entrées et sorties

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation) · [Conception préliminaire](design.md)

**État :** plan logique candidat, Mission 2. Revue documentaire validée en séance 2.3 ; configuration et mappage effectif à confirmer à J1.

Référence : [CDC v2.1](requirements-v2.1.pdf) §5, CR-003/004 ; [référentiel technique](design-parameters.md). CPU retenue : 1511-1 PN, firmware V3.0. Les 26 DI / 20 DQ de C0 deviennent 30 DI / 24 DQ sous hypothèse de quatre présences et quatre commandes de transfert supplémentaires indépendantes.

**Dans ce document**

- [Convention et chaîne de signaux](#1-convention-et-chaîne-de-signaux)
- [Entrées](#2-entrées-tor)
- [Sorties](#3-sorties-tor)
- [Dimensionnement](#4-dimensionnement)
- [Règles et essais](#5-règles-et-essais)

## 1. Convention et chaîne de signaux

TOR = tout ou rien ; chaque voie représente un bit. Les adresses %I (entrées) et %Q (sorties) sont des espaces distincts. Adresse d'une voie d'indice k (base 0) depuis l'octet A : octet = A + floor(k/8), bit = k mod 8. Les adresses ci-dessous supposent des modules contigus démarrant à l'octet 0 dans chaque espace ; à relever dans TIA après configuration.

```mermaid
flowchart LR
  A["RawInputs"] --> B["ValidatedInputs + validité"]
  B --> C["Séquences / tracker / gestionnaire de transfert"]
  C --> D["RequestedOutputs"]
  D --> E["Arbitrage et permissifs"]
  E --> F["AppliedOutputs"]
```

La couche E/S est seule responsable de l'acquisition et du conditionnement ; les consommateurs lisent les informations validées. Chaque sortie a un producteur de demande identifié et un seul auteur de la sortie appliquée : la couche finale E/S. Les variables métier ne lisent ni n'écrivent directement les adresses physiques.

### Classes d'entrée et polarité candidate

| Classe | Signification du brut | Valeur logique et validité | Conditionnement |
| --- | --- | --- | --- |
| P | 1 = pièce détectée (actif haut) | Présence = brut conditionné ; invalidité distincte de l'absence | Stabilisation T0 30 ms |
| M | 1 = position ou insert détecté | Mesure = brut conditionné ; validité indépendante | Stabilisation à définir ; vérifier durée des impulsions et cohérence |
| E | 1 = passage détecté | Événement de sortie contextualisé ; pas de comptage par simple niveau | Acquisition adaptée à la durée de passage, front et mémorisation si nécessaire |
| B | 1 = bac disponible (contact/chaîne au repos fermé si réalisable) | Full = NOT Available ; brut 0 = indisponible (plein ou perte de signal). Qualité séparée si diagnostic disponible | Indisponibilité prioritaire ; disponibilité après stabilisation |
| H | 1 = autorisation/alimentation présente | 0 ou information invalide = non autorisé | Perte prise en compte sans attente de filtre de confort ; retour selon permissifs et procédure de reprise |

NO/NC décrit un contact au repos, pas une garantie de polarité de tous les capteurs électroniques. Pour P/M/E, actif haut est la convention logique candidate (NO si contact approprié). Pour B/H, une chaîne fermée dans l'état disponible/autorisé est recherchée ; le câblage, le comportement sur rupture et les diagnostics sont à vérifier. Un bit TOR seul ne prouve pas qu'un capteur est sain ; absence fiable et mesure inconnue sont distinctes. SafetyPermissive est une information applicative, non une fonction de sécurité. Le banc doit modéliser séparément la validité/injection de défaut lorsqu'elle n'est pas observable sur le bit seul.

## 2. Entrées TOR

| Signal | Adresse candidate | Fonction | Classe | Consommateur principal |
| --- | --- | --- | --- | --- |
| `S1_Present` | `%I0.0` | Présence en S1 | P | S1 |
| `S2_Present` | `%I0.1` | Présence en S2 | P | S2 |
| `S3_Present` | `%I0.2` | Présence en S3 | P | S3 |
| `S4_Present` | `%I0.3` | Présence en S4 | P | S4 |
| `S5_Present` | `%I0.4` | Présence en S5 | P | S5 |
| `B12a_Present` | `%I0.5` | Présence en B12a | P | Transferts / tracker |
| `B12b_Present` | `%I0.6` | Présence en B12b | P | Transferts / tracker |
| `B23a_Present` | `%I0.7` | Présence en B23a | P | Transferts / tracker |
| `B23b_Present` | `%I1.0` | Présence en B23b | P | Transferts / tracker |
| `B34a_Present` | `%I1.1` | Présence en B34a | P | Transferts / tracker |
| `B34b_Present` | `%I1.2` | Présence en B34b | P | Transferts / tracker |
| `B45a_Present` | `%I1.3` | Présence en B45a | P | Transferts / tracker |
| `B45b_Present` | `%I1.4` | Présence en B45b | P | Transferts / tracker |
| `S2_InsertPresent` | `%I1.5` | Porte-repère détecté après insertion | M | S2 |
| `S3_InsertPresent` | `%I1.6` | Mesure indépendante de présence du porte-repère | M | S3 |
| `S2_Home` | `%I1.7` | Position rentrée de l'actionneur | M | S2 |
| `S2_Extended` | `%I2.0` | Position sortie de l'actionneur | M | S2 |
| `S4_Home` | `%I2.1` | Position rentrée du pousseur | M | S4 |
| `S4_Extended` | `%I2.2` | Position sortie du pousseur | M | S4 |
| `S5_PosA` | `%I2.3` | Position de tri A | M | S5 |
| `S5_PosB` | `%I2.4` | Position de tri B | M | S5 |
| `S5_PosReject` | `%I2.5` | Position de rejet | M | S5 |
| `S5_ExitA` | `%I2.6` | Confirmation de passage vers A | E | S5 |
| `S5_ExitB` | `%I2.7` | Confirmation de passage vers B | E | S5 |
| `S5_ExitReject` | `%I3.0` | Confirmation de passage vers rejet | E | S5 |
| `BinA_Full` | `%I3.1` | Bac A indisponible | B | S5 |
| `BinB_Full` | `%I3.2` | Bac B indisponible | B | S5 |
| `BinReject_Full` | `%I3.3` | Bac rejet indisponible | B | S5 |
| `SafetyPermissive` | `%I3.4` | Information d'autorisation issue de moyens indépendants | H | Autorisation globale |
| `Supply24V_OK` | `%I3.5` | Information alimentation de commande disponible | H | Autorisation globale |

13 présences de position, 2 détections d'insert, 4 fins de course S2/S4, 3 positions S5, 3 sorties de pièce, 3 bacs, 2 autorisations/informations alimentation = **30 DI**.

Réserve physique candidate : %I3.6 à %I5.7 (18 voies). %I3.6 est une place proposée pour S2_InsertAvail si un capteur de stock d'insert est retenu ; non comptée dans les 30. Le contrôle de bonne assise, les diagnostics et l'alimentation d'insert peuvent ajouter des signaux à J1.

## 3. Sorties TOR

| Signal | Adresse candidate | Fonction | Producteur de demande | Repos logique |
| --- | --- | --- | --- | --- |
| `Transfer01` | `%Q0.0` | S1 → B12a | FB_Transfer F01 | 0 |
| `Transfer02` | `%Q0.1` | B12a → B12b | FB_Transfer F02 | 0 |
| `Transfer03` | `%Q0.2` | B12b → S2 | FB_Transfer F03 | 0 |
| `Transfer04` | `%Q0.3` | S2 → B23a | FB_Transfer F04 | 0 |
| `Transfer05` | `%Q0.4` | B23a → B23b | FB_Transfer F05 | 0 |
| `Transfer06` | `%Q0.5` | B23b → S3 | FB_Transfer F06 | 0 |
| `Transfer07` | `%Q0.6` | S3 → B34a | FB_Transfer F07 | 0 |
| `Transfer08` | `%Q0.7` | B34a → B34b | FB_Transfer F08 | 0 |
| `Transfer09` | `%Q1.0` | B34b → S4 | FB_Transfer F09 | 0 |
| `Transfer10` | `%Q1.1` | S4 → B45a | FB_Transfer F10 | 0 |
| `Transfer11` | `%Q1.2` | B45a → B45b | FB_Transfer F11 | 0 |
| `Transfer12` | `%Q1.3` | B45b → S5 | FB_Transfer F12 | 0 |
| `S1_Feed` | `%Q1.4` | Introduire une pièce | S1 | 0 |
| `S2_Extend` | `%Q1.5` | Extension insertion | S2 | 0 |
| `S2_Retract` | `%Q1.6` | Rétraction insertion | S2 | 0 |
| `S4_Extend` | `%Q1.7` | Extension conditionnement | S4 | 0 |
| `S4_Retract` | `%Q2.0` | Rétraction conditionnement | S4 | 0 |
| `S5_MoveLeft` | `%Q2.1` | Déplacer le trieur dans un sens | S5 | 0 |
| `S5_MoveRight` | `%Q2.2` | Déplacer le trieur dans l'autre sens | S5 | 0 |
| `S5_Eject` | `%Q2.3` | Éjecter vers destination validée | S5 | 0 |
| `BeaconGreen` | `%Q2.4` | Marche autorisée / production selon légende | Signalisation | 0 |
| `BeaconAmber` | `%Q2.5` | Attente / attention | Signalisation | 0 |
| `BeaconRed` | `%Q2.6` | Défaut bloquant selon code | Signalisation | 0 |
| `Buzzer` | `%Q2.7` | Signal sonore acquittable | Signalisation | 0 |

12 commandes de transfert, 1 alimentation, 2 commandes S2, 2 commandes S4, 3 commandes S5, 4 signalisations = **24 DQ**. Réserve candidate : %Q3.0 à %Q3.7 (8 voies). Le repos logique 0 signifie aucune demande ; le comportement mécanique réel à l'arrêt ou en perte d'énergie dépend de la technologie. L'arrêt sûr et les interfaces de puissance relèvent de la conception matérielle dédiée.

## 4. Dimensionnement

Proposition pour le banc virtuel : modules 16 voies, réserve visée de 25 % par rapport au besoin nominal (hypothèse de conception, pas une exigence CDC démontrée).

```text
Nombre de modules = ceil(Besoin × (1 + r) / 16)
Voies installées = Nombre de modules × 16
Voies libres = Voies installées − Besoin
Marge sur besoin = Voies libres / Besoin × 100
Part libre installée = Voies libres / Voies installées × 100
```

| Type | Besoin | Avec marge 25 % | Modules 16 voies | Voies | Libres | Marge sur besoin | Part libre |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DI | 30 | 37,5 | 3 | 48 | 18 | 60 % | 37,5 % |
| DQ | 24 | 30 | 2 | 32 | 8 | 33,3 % | 25 % |

Deux DI de 16 voies donneraient 32 voies, seulement 2 libres (6,7 % du besoin, 6,25 % des voies installées). Trois DI offrent une extension utile pour CR-004. Deux DQ suffisent pour 24 commandes et la réserve visée. Ce choix est une proposition de capacité, non une nomenclature validée ; comparer des modules compatibles de 16/32 voies, relever références et adresses dans TIA V18, vérifier prise en charge PLCSIM, alimentation/charge et faisabilité Factory I/O à J1.

## 5. Règles et essais

- S2/S4 : Home et Extended ne sont pas vrais ensemble ; deux commandes antagonistes ne sont jamais appliquées ensemble.
- S5 : positions exclusives après stabilisation ; commandes gauche et droite exclusives ; éjection uniquement vers une destination confirmée disponible.
- Une présence déjà active au lancement n'est pas une arrivée nouvelle ; l'identité de transaction et la chronologie restent nécessaires.
- Une mesure invalide ne devient pas un OK ou une présence absente réputée fiable. Les défauts et motifs sont visibles.
- Les tests de perte de permissif ne remplacent pas une étude de sécurité.

| Test | Stimulus / inspection | Attendu |
| --- | --- | --- |
| TC-02 | 30 DI et 24 DQ candidates, mappage unitaire par signal, polarité et propriétaire | Correspondance exacte, pas de doublon ni de signal inversé |
| TC-03 | Rebond, impulsion courte, présence déjà active, mesure invalide et contradiction | Filtrage déclaré, chronologie correcte, état invalide distinct |
| TC-04 | Demandes antagonistes, permissif absent, rétablissement | Sorties appliquées compatibles, motif visible, pas de reprise intempestive |

Contrôle documentaire : 30 noms/adresses d'entrée uniques, 24 noms/adresses de sortie uniques ; pas de recouvrement dans chaque espace. Les essais de correspondance, de filtrage et de sorties restent à exécuter sur le banc de production.
