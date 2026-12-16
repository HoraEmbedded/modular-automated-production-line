# Journal d'apprentissage

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [Mission 1 : cadrage et exigences](#mission-1--cadrage-et-exigences)
- [Réalisations vérifiées et suite](#réalisations-vérifiées-et-suite)
- [Mission 2 : conception préliminaire](#mission-2--conception-préliminaire)

## Mission 1 : cadrage et exigences

Notions étudiées et éléments vérifiés. Les exercices de conception ne constituent pas des essais du programme de production.

### Notions et acquis

| Notion | Synthèse | État |
| --- | --- | --- |
| Propriété et réservation | La source conserve la propriété de la pièce jusqu'au transfert confirmé ; la réservation empêche une admission concurrente. | Étudié |
| Transfert | Réserver, vérifier la disponibilité, déplacer, observer l'arrivée, confirmer la mutation, libérer les ressources. Un défaut conserve le contexte. | Étudié |
| Idempotence | Une même demande de transfert ne doit pas provoquer deux mutations ni deux comptages. | Étudié |
| Qualité et intégrité | Le verdict d'inspection et la fiabilité de l'identité sont distincts. Une pièce incertaine ne sort pas comme conforme. | Étudié |
| Invariants | Propriétaire unique, capacité respectée, absence de sortie conforme incertaine et bilan fermé, y compris en reprise. | Étudié |
| Réconciliation | Après une coupure, rapprocher les présences et l'inventaire mémorisé ; bloquer les mouvements si l'identité n'est pas établie. | Étudié |
| Traçabilité | Relier chaque exigence à un composant, un essai, une preuve versionnée et un verdict. La couverture documentaire n'est pas la conformité. | Matrice établie |
| Risques | Criticité qualitative P × G ; mesures associées aux essais, risque résiduel réévalué après preuve. | Registre établi |
| PERT | (6 + 4 × 10 + 14)/6 = 10 h pour la Mission 1, incluses dans WP0 ; charge réelle déclarée de 6 h, écart −4 h (−40 %). | Calcul vérifié |

## Réalisations vérifiées et suite

- Banc local : compilation et chargement CPU, échange WinCC 42/17, séquence d'E/S Factory I/O 0 → 1 → 0 sans forçage. [Audit](tooling-audit.md).
- [Matrice des exigences](requirements.md), [décisions](architecture-decisions.md) et [registre des risques](risks.md) établis.

### Suite

GRAFCET, interfaces, tracker, transferts et essais de défaut ; qualification des services externes et du modèle à J1.

Le suivi pédagogique et les corrections détaillées sont conservés dans le carnet de cours. Les résultats d'exécution seront documentés au fur et à mesure des essais.

## Mission 2 : conception préliminaire

| Notion | Synthèse | État |
| --- | --- | --- |
| GRAFCET | Étapes, réceptivités, cinq règles d'évolution, alternatives et parallélisme. | Étudié |
| Actions et temporisations | Commande continue, événement identifié, confirmation par capteur, surveillance des délais et filtrage. | Étudié |
| Priorités et reprise | Arbitrage explicite des événements, conservation du contexte et réconciliation avant reprise. | Étudié |
| Actionneur linéaire | Extension et rétraction du vérin S2 ; distinction entre demandes et retours de position. | Étudié |
| Conception séquentielle | Topologie série, FIFO, séquences S1/S2, transfert générique et garde des ressources. | Étudié / conception revue |
| Performances | Capacité, débit, traversée nominale et loi de Little sur les moyennes. | Étudié |

| E/S et dimensionnement | Adressage TOR, polarités, validité, demandes et sorties appliquées, réserve de voies. | Étudié / dictionnaire revu |

Séances 2.1 à 2.3 validées. [Conception](design.md) et [dictionnaire E/S](io-list.md) revus ; gel J1 et essais à venir.
