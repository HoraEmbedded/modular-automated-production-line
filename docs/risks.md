# Registre des risques

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [Synthèse de la revue J0](#synthèse-de-la-revue-j0)
- [Méthode](#méthode)
- [Registre](#registre)
- [Priorités initiales](#priorités-initiales)

Revue initiale J0, 2026-12-16. Responsable : Horacia. Source : [cahier des charges v2.1](requirements-v2.1.pdf), §27.1 et §27.4, R-01 à R-25. R-26/27 sont deux ajouts propres au projet (CR-004 et restauration). Les risques de disponibilité personnelle et de chevauchement Docker/WSL2 proposés au programme initial sont intégrés respectivement à R-13 et R-14. [CR-003/004](requirements.md#changements) pris en compte ; topologie série à confirmer à J1.

## Synthèse de la revue J0

| Niveau | Nombre |
| --- | ---: |
| Élevé | 12 |
| Moyen | 13 |
| Faible | 0 |
| Non activé | 2 |
| **Total** | **27** |

**Priorité immédiate :** R-21, qualification des moyens et services à J1.

## Méthode

| Note | Probabilité P | Gravité G |
| ---: | --- | --- |
| 1 | Rare | Négligeable |
| 2 | Peu probable | Mineure |
| 3 | Possible | Modérée |
| 4 | Probable | Majeure |
| 5 | Très probable | Critique : invariant, blocage de la réception ou danger |

**Criticité :** `C = P × G`, sans unité.

| Score | Niveau |
| --- | --- |
| 1–5 | Faible |
| 6–12 | Moyen |
| 15–25 | Élevé |

Les scores 13 et 14 sont impossibles avec des entiers de 1 à 5. Cotation qualitative par jugement de conception, non fréquence mesurée. Les exigences obligatoires et les risques de sécurité ne sont jamais écartés sur la seule base d'un score.

P et G initiales représentent l'exposition actuelle estimée ; Pr, Gr et Cr sont des **cibles résiduelles conditionnées à la réussite des mesures**, pas des scores acquis. Réévaluer après preuve, modification majeure ou revue de jalon. Statuts : Ouvert, Partiellement traité, Maîtrisé (preuve et risque résiduel accepté), Non activé. R-12 et R-24 non activés faute de matériel ; pas de score nul ni de risque déclaré maîtrisé. Réexaminer avant H1/H1-PN et revue J7.

## Registre

Les triplets sont présentés dans l'ordre **probabilité / gravité / criticité**, pour l'exposition initiale et la cible résiduelle.

### Procédé et reprise

| ID | Risque | Cause / manifestation | Initial P / G / C | Action de maîtrise | Vérification / revue | Cible Pr / Gr / Cr | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | Perte d'identité | Mutation concurrente, doublon ou pièce sans propriétaire | 4 / 5 / 20 | Tracker unique ; commit atomique ; inventaire et assertions | TC-18/23/30/42 · J2/J5 | 1 / 5 / 5 | Ouvert |
| R-02 | Faux transfert | ACK ancien ou présence déjà active interprétée comme arrivée | 4 / 5 / 20 | TransferID, ordre des observations, idempotence | TC-18/19/42 · J2/J5 | 1 / 5 / 5 | Ouvert |
| R-03 | Surcapacité | Admission simultanée ou dépassement d'une position ; CR-003 | 3 / 5 / 15 | Réservation par position, exclusion des ressources, saturation à 13 si J1 confirme | TC-16/20/42 · J1/J2/J5 | 1 / 5 / 5 | Ouvert |
| R-04 | Blocage logique | Ressources réservées sans issue, FIFO bloqué | 3 / 4 / 12 | Arbitrage, analyse des phases et libération conditionnelle | TC-16/20/21/22/43 · J2/J5 | 2 / 4 / 8 | Ouvert |
| R-05 | Répétition d'opération | Insertion B interrompue puis répétée à l'aveugle | 3 / 4 / 12 | Conserver contexte, mesurer état réel, disposition autorisée | TC-44 · J3/J5 | 1 / 4 / 4 | Ouvert |
| R-06 | Faux verdict qualité | S3 recopie S2, B sans porte-repère accepté | 4 / 5 / 20 | Inspection indépendante ; absence valide NOK, mesure invalide UNKNOWN | TC-12/24/39/41 · J3/J5 | 1 / 5 / 5 | Ouvert |
| R-07 | Reprise intempestive | RESET, retour HMI ou ordre ancien entraîne un départ | 3 / 5 / 15 | START frais distinct, gardes et inventaire, aucune commande via MQTT | TC-29/33/35, COM-T38 · J4/J5 | 1 / 5 / 5 | Ouvert |
| R-08 | Perte de journal | File pleine, écrasement ou export non confirmé | 3 / 4 / 12 | Seuils, réserve d'événements critiques, export acquitté | TC-37/38 · J5 | 2 / 4 / 8 | Ouvert |

### Moyens, charge et protection

| ID | Risque | Cause / manifestation | Initial P / G / C | Action de maîtrise | Vérification / revue | Cible Pr / Gr / Cr | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-09 | Outillage incompatible | Licence, pilote, capacité HMI ou simulateur insuffisants | 3 / 4 / 12 | TC-01 local déjà réussi ; compléter licences et audit de capacité | AFG-001, TC-01 (compléments) · J1 | 2 / 4 / 8 | Partiellement traité |
| R-10 | Simulation trop idéale | Le modèle confirme toujours la commande ; panne non observable | 4 / 4 / 16 | Modèle séparé, retards non nuls, défauts injectés et oracle indépendant | TC-39/40/41 · J1/J5 | 2 / 4 / 8 | Ouvert |
| R-11 | Rémanence mal comprise | Données conservées prises pour inventaire fiable | 3 / 5 / 15 | Rapprocher observations et mémoire, bloquer si incohérent | TC-30/31 · J4/J5 | 1 / 5 / 5 | Ouvert |
| R-12 | Pincement ou électrique | Actionneur réel non maîtrisé | – / – / NA | H1 non activé ; analyse de risques et protections par personne compétente avant essais | J7 si H1 activé | – / – / NA | Non activé |
| R-13 | Charge sous-estimée | Ajouts CR, communications ou obligations d'études dépassent budget ou disponibilité | 4 / 4 / 16 | Suivi charge réelle et disponibilités hebdomadaires (examens inclus), réserve, PERT révisé ; incréments et priorités | Revue hebdo et J0/J1 | 2 / 4 / 8 | Ouvert |
| R-14 | Communication mal protégée | Accès réseau non prévu ou écriture hors droits | 3 / 5 / 15 | N0 isolé, filtrage, services et comptes limités ; vérifier isolation et chevauchements Docker/WSL2 avant essais | AFG-079/104, COM-T36 · J1/J6 | 1 / 5 / 5 | Ouvert |
| R-15 | Communication trompeuse | SAT ou mise en service revendiqués sans matériel | 2 / 3 / 6 | Niveau réalisé explicite et preuves associées à la livraison | TC-50, AFG-140 · J6/J9 | 1 / 3 / 3 | Ouvert |

### Communications industrielles

| ID | Risque | Cause / manifestation | Initial P / G / C | Action de maîtrise | Vérification / revue | Cible Pr / Gr / Cr | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-16 | Serveur Modbus trop exposé | Écriture de sorties ou mémoire hors zone autorisée | 3 / 5 / 15 | Zone dédiée ou partenaire séparé ; tester refus et invariants | COM-T36/38 · J1/J6 | 1 / 5 / 5 | Ouvert |
| R-17 | Valeur figée considérée courante | HMI affiche ancienne valeur comme valide | 3 / 4 / 12 | Heartbeat, âge et qualité ; signaler donnée périmée | COM-T33/37 · J6 | 1 / 4 / 4 | Ouvert |
| R-18 | Doublon ou trou MQTT | Comptage faux, événement perdu ou répété | 3 / 4 / 12 | event_id, déduplication, file bornée et comparaison au journal source | COM-T34 · J6 | 2 / 4 / 8 | Ouvert |
| R-19 | Certificat non vérifié | Connexion indue ou reconnexion impossible | 3 / 4 / 12 | Chaîne de confiance, dates, essais de refus | COM-T36 · J1/J6 | 1 / 4 / 4 | Ouvert |
| R-20 | Broker ou Edge indisponible | Télémétrie perdue, diagnostic distant absent | 3 / 3 / 9 | Surveillance de santé, politique de file et reprise ; commande indépendante | COM-T37 · J6 | 2 / 3 / 6 | Ouvert |
| R-21 | Moyens de simulation incompatibles | Service OPC UA ou Modbus inaccessible en virtuel | 4 / 5 / 20 | Qualification par service et licence à J1 ; parcours natif ou passerelle démontré | AFG-103, COM-T32/33/34 · J1 | 2 / 5 / 10 | Ouvert |
| R-22 | Charge de communication excessive | Temps de cycle API dégradé, file saturée | 3 / 4 / 12 | Cadences bornées, mesures avant/après et séparation attente réseau | COM-T35 · J6 | 2 / 4 / 8 | Ouvert |
| R-23 | Reconnexion avec données anciennes | Ordre rejoué ou état obsolète | 3 / 5 / 15 | Session, séquence, expiration et absence de commande MQTT | COM-T38 · J6 | 1 / 5 / 5 | Ouvert |
| R-24 | Perte d'E/S PROFINET | Retour matériel invalide ou action non maîtrisée | – / – / NA | H1-PN non activé ; qualité, états de remplacement et reprise à vérifier si activé | COM-T31/38 · J7/J8 conditionnels | – / – / NA | Non activé |
| R-25 | Fausse assurance de chiffrement | Protocole non protégé supposé sûr | 3 / 4 / 12 | Vérifier capacités réelles et segmenter ; documenter limites | COM-T36 · J1/J6 | 1 / 4 / 4 | Ouvert |

### Produit et livraison

| ID | Risque | Cause / manifestation | Initial P / G / C | Action de maîtrise | Vérification / revue | Cible Pr / Gr / Cr | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-26 | Représentation du produit inadéquate (CR-004) | Pose ou contrôle du porte-repère non représentable dans la scène | 3 / 4 / 12 | Définir abstraction fonctionnelle, capteurs indépendants, modèle alternatif si nécessaire | Revue J1, TC-12/39/40 | 2 / 4 / 8 | Ouvert |
| R-27 | Archives non reproductibles | Projet, version ou configuration manquants lors de restauration | 3 / 4 / 12 | Manifeste, versions, empreintes et restauration vérifiée | TC-48/50 · J5/J9 | 1 / 4 / 4 | Ouvert |

## Priorités initiales

27 risques : 12 élevés, 13 moyens, 0 faibles, 2 non activés. Traiter les risques élevés en priorité, en particulier R-21 dès J1 et R-01/02/03 dans la conception du tracker et des transferts. R-09 partiellement traité (liaisons locales du banc, [audit](tooling-audit.md)) ; ne pas confondre avec la qualification des services externes R-21. Aucun risque actif déclaré maîtrisé à cette date. Les actions sont intégrées aux lots existants ; révision de charge au jalon.

Prochaine revue : J1, puis aux changements significatifs et jalons concernés. Tout écart d'invariant critique interdit la réception sans correction, indépendamment du score.
