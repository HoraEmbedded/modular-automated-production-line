# Plan de réalisation

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [Charge prévisionnelle](#charge-prévisionnelle)
- [Ordonnancement](#ordonnancement)
- [Jalons](#jalons)
- [Suivi](#suivi)
- [Auto-revue J0 (16 décembre 2026)](#auto-revue-j0-16-décembre-2026)
- [Mission 2 : conception préliminaire (préparation J1)](#mission-2--conception-préliminaire-préparation-j1)

Référence : AFGX-CDCF-002 v2.1, §23–24. Cible H0-E. Méthode : [ADR-003](architecture-decisions.md).

## Charge prévisionnelle

| Lot | Travaux | Charge (h) | Jalon associé |
|---|---|---:|---|
| WP0 | Cadrage et outillage | 20 | J0 |
| WP1 | Architecture, GRAFCET, données et E/S | 45 | J1 |
| WP2 | Blocs, suivi des pièces et transferts | 50 | J2 |
| WP3 | S1, S2 et recettes | 50 | J2 |
| WP4 | S3 et qualité | 40 | J3 |
| WP5 | S4, S5 et tampons | 50 | J4 |
| WP6 | Modes, défauts et reprise | 45 | J4 |
| WP7 | Supervision WinCC | 50 | J5 |
| WP8 | Banc d'essais et mesures | 35 | J5 |
| WP-COM | Communication industrielle | 140 | J6 |
| WP9 | Réception, documentation et livraison | 75 | J6, J9 |
| **Total** | | **600** | |

### Enveloppe et capacité

| Indicateur | Valeur |
| --- | ---: |
| Socle H0 | 460 h |
| Communication | 140 h |
| Réserve (25 %) | 150 h |
| **Enveloppe totale** | **750 h** |
| Capacité indicative | 20 h/semaine |
| Charge avant déduction des travaux réalisés | 30 semaines (37,5 avec réserve) |

H1 et H1-PN restent conditionnels.

## Ordonnancement

```mermaid
flowchart TD
  A[WP0 Cadrage] --> B[WP1 Architecture]
  B --> C[WP2 Blocs et transferts]
  C --> D[WP3 S1 et S2]
  D --> E[WP4 S3]
  E --> F[WP5 S4 et S5]
  F --> G[WP6 Défauts et reprise]
  D --> H[WP7 Supervision]
  G --> I[WP8 Essais]
  H --> I
  A --> J[WP-COM étude et compatibilité]
  J --> B
  D --> L[WP-COM intégration progressive]
  F --> L
  L --> I
  I --> M[WP-COM FAT-COM]
  M --> K[WP9 Réception et livraison]
```

La compatibilité des services et le parcours réseau sont étudiés dès J0/J1 (COM-A). La supervision et l'intégration des protocoles progressent à partir des premières liaisons API/WinCC ; J4 confirme les données exposées. Les procédures COM sont prêtes à J5, le FAT-COM est exécuté avant la décision H0-E à J6. Les trois parties de WP-COM représentent ensemble 140 h, sans charge supplémentaire. Le schéma montre les dépendances de préparation et de validation, non des dates contractuelles ni un calcul de chemin critique.

## Jalons

| Jalon | Critère de passage |
|---|---|
| J0 | Besoins, périmètre et risques cadrés |
| J1 | Architecture et interfaces définies |
| J2 | S1 et S2 vérifiées |
| J3 | S3 vérifiée |
| J4 | Ligne intégrée |
| J5 | Campagne d'essais préparée |
| J6 | Réception virtuelle évaluée |
| J7 / J8 | Revue matérielle et réception physique, conditionnelles |
| J9 | Dossier de livraison complet |

## Suivi

Au terme de la Mission 0 bis (11 décembre 2026), environ 5 h ont été consommées sur les 20 h de WP0 (25 %). Le budget disponible est de 15 h ; l'estimation PERT de la Mission 1 est de 10 h, comprise dans WP0. À J0, la Mission 1 a consommé 6 h (estimation communiquée). Le reste à faire est réévalué ci-dessous, sans assimiler les heures consommées au travail acquis.

- Avant réalisation : besoin, E/S, conditions de fonctionnement, défauts et critères d'essai définis.
- À la fin : code versionné, essais exécutés, preuves référencées et anomalies traitées.
- Revue hebdomadaire : charge prévue et réelle, travaux terminés, blocages et prochaines actions.
- Révision aux jalons si la dérive cumulée dépasse 15 % ; alerte si plus de 50 % de la réserve est consommée avant J4.
- En cas de retard, réduire le périmètre O, C puis S ; conserver les essais M et E.

### Calculs de suivi

```text
Écart de charge = heures réelles − heures prévues
Estimation PERT = (O + 4M + P)/6
```

Les estimations sont révisées selon les résultats et la disponibilité réelle.

## Auto-revue J0 (16 décembre 2026)

Auto-revue de projet individuel, sans relecteur indépendant. Source : CDC v2.1 §23.2 et §27.2.

| Point | Constat |
| --- | --- |
| Besoin et variantes | Module de fixation de câbles, A standard et B avec porte-repère ; CR-004 validé au cadrage |
| Périmètre | H0-E cible ; H1/H1-PN non activés, pas de laboratoire ; ADR-004 acceptée |
| Exigences | 140 AFG, 58 familles reliées ; 129 M/E applicables, 1 S à réaliser, 10 NA motivées (H1/H1-PN et extension). Aucun PASS attribué |
| Moyens | Essais locaux Mission 0 vérifiés ; licences, capacité WinCC, N0 et services externes à qualifier J1 |
| Changements | CR-003 capacité 2 retenue ; hypothèse série 13 positions / 12 frontières ; CR-004 produit retenu. Gel de la topologie, interfaces et critères modifiés à J1 |
| Risques | 27 entrées : 12 élevés, 13 moyens, 2 non activés. Actions et tests prévus ; pas de risque actif déclaré maîtrisé |
| Charge réelle | Mission 1 : 6 h sur 10 h prévues, écart −4 h (−40 %) ; WP0 : 11 h sur 20 h, écart −9 h (−45 %) |
| Verdict | GO pour engager J1 : périmètre, moyens, exigences, risques et décisions de cadrage explicites. Gel détaillé et qualification des moyens à J1 ; aucune réception déclarée. |

### Actions de passage à J1

**Responsable :** Horacia.

- Qualifier les moyens et parcours COM ; contrôler N0 et licences.
- Confirmer le modèle de procédé et la topologie.
- Réviser les critères de la matrice selon CR-003/004.
- Réestimer WP1/WP2/WP5/WP8 et WP-COM selon les résultats.

 Les travaux dépendant d'un moyen non qualifié restent en attente de preuve ou de solution. Voir [registre des risques](risks.md).

### Bilan de charge à J0

| Indicateur | Valeur |
| --- | ---: |
| WP0 prévu / réalisé | 20 h / 11 h |
| Marge non consommée WP0 | 9 h |
| Budget principal restant | 589 h |
| Charge prévisionnelle des lots suivants (inchangée provisoirement) | 580 h |
| Prévision totale à terminaison hors réserve | 591 h |
| Réserve globale maintenue | 150 h |

Le budget de référence reste 600 h + 150 h de réserve. La prévision de 591 h résulte de 11 h réalisées et 580 h initialement estimées pour les lots suivants ; elle ne préjuge pas des impacts de CR-003/004. La marge de 9 h reste disponible. Réexaminer les estimations au gel J1 ; pas de compression arbitraire des lots ni de modification du budget de référence.


## Mission 2 : conception préliminaire (préparation J1)

[Suivi de mission #13](https://github.com/HoraEmbedded/modular-automated-production-line/issues/13). Programme consolidé et validé le 16 décembre 2026, avant exécution. Cible : CR-003/004, hypothèse de deux positions série FIFO par tampon, 13 positions et 12 frontières à confirmer à J1.

### Estimation par étape

| Étape | Travail et résultat attendu | O (h) | M (h) | P (h) | PERT (h) |
| --- | --- | ---: | ---: | ---: | ---: |
| 2.1 | GRAFCET, règles, priorités et temporisations | 2 | 3 | 4 | 3 |
| 2.2 | S1, S2, transfert générique, FIFO, temps de traversée et tests préparés | 3 | 4 | 6 | 4,2 |
| 2.3 | Dictionnaire E/S, polarités, validation des signaux et dimensionnement | 2 | 3 | 5 | 3,2 |
| 2.4 | Qualification des moyens et services, N0, dépannage et non-régression | 4 | 6 | 12 | 6,7 |
| 2.5 | Décision de parcours, revue et suivi | 1 | 2 | 3 | 2 |
| **Total** | | **12** | **18** | **30** | **19** |

Total calculé avant arrondis.

### Répartition de la charge

| Lot | Budget initial | Part Mission 2 |
| --- | ---: | ---: |
| WP1 | 45 h | 11,5 h |
| COM-A (dans WP-COM : 140 h) | 12 h | 7,5 h |

Répartition de 2.5 (O/M/P) : 1/1/2 h WP1, 0/1/1 h COM-A. Pas de double comptage ni de changement de l'enveloppe 600 + 150 h. À 20 h/semaine, environ une semaine de charge, sans échéance imposée.

### Livrables

| Fichier | Résultat attendu |
| --- | --- |
| `design.md` | S1/S2 et transfert, gardes et tests |
| `io-list.md` | Bilan et mappage |
| [Audit d'outillage](tooling-audit.md) | §3/5 complétés |
| [Décisions](architecture-decisions.md) | ADR-005 |
| [Exigences](requirements.md) et [risques](risks.md) | Traçabilité CR et risques actualisés |

### Hypothèses et moyens à qualifier

Bilan initial à vérifier : 26+4=30 entrées, 20+4=24 sorties pour 4 positions et 4 mouvements supplémentaires indépendants ; réserve et modules à confirmer après choix du modèle. Les 16 voies DI/DQ de TC-01 étaient temporaires. N0, licences, flux, parcours de secours et compatibilité à qualifier avant décision. Le porte-repère est fourni séparément et emboîté en S2 (hypothèse à confirmer à J1). Les performances calculées restent des estimations ; réserve E/S à justifier. Après modification du réseau, contrôler les liaisons locales affectées sans répéter l'ensemble de TC-01. Les exigences et tests C0 restent traçables ; critères modifiés explicites à J1.

### Critères de validation

- Revues des documents et essais minimaux documentés avec résultats réels.
- Choix de parcours justifié ou blocage explicite.
- Charge réelle et risques réévalués.
- Validation des cinq étapes.

Aucun PASS de réception sur la seule préparation.

### Suite vers J1

Mission 3 complète WP1 et COM-A si nécessaire, les contrats, données, architecture, critères CR-003/004 et la revue J1. WP1 reste ouvert après la Mission 2.
