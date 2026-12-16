# ADR-002 : Organisation du dépôt

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [Contexte](#contexte)
- [Décision](#décision)
- [Alternatives et justification](#alternatives-et-justification)
- [Règles de versionnement](#règles-de-versionnement)
- [Registre des décisions](#registre-des-décisions)

| Statut | Date |
| --- | --- |
| Accepté | 11 décembre 2026 |

## Contexte

Le projet associe spécifications, programmation automate, supervision, émulation du procédé, communications industrielles et validation. Les livrables doivent rester accessibles et traçables.

## Décision

Organiser le dépôt progressivement par responsabilité :

| Chemin | Contenu |
| --- | --- |
| `docs/` | Exigences, conception, décisions et rapports |
| `plc/` | Exports de blocs et types de données automate ; archives de jalons utiles |
| `hmi/` | Configuration et exports de supervision |
| `simulation/` | Émulateur de procédé, scènes et paramètres associés |
| `communications/` | Configurations et scripts des services industriels |
| `tests/` | Protocoles, scénarios et résultats structurés |

Les dossiers sont créés à l'apparition de leurs premiers livrables. Le README présente le projet et donne accès aux documents principaux.

## Alternatives et justification

Une organisation entièrement à la racine ne sépare pas les responsabilités ; une arborescence exhaustive créée à l'avance introduit des dossiers sans contenu. La structure progressive répond aux besoins actuels et permet les extensions sans réorganisation prématurée.

## Règles de versionnement

- Documentation principalement en français, résumé anglais dans le README ; noms de fichiers et variables explicites en anglais.
- Commits cohérents et conventionnels en anglais ; jalons identifiés par des tags.
- Exports lisibles pour la revue des modifications, archives TIA de jalons pour la restauration lorsque nécessaire. Projets de travail et fichiers temporaires hors dépôt.
- Preuves d'essais sous forme textuelle ou données structurées : stimulus, attendu, observé, verdict. Captures de travail non publiées.
- Vérification des secrets, licences et données sensibles avant diffusion des configurations et archives.
- Lien entre exigences, conception, réalisation et essais. Le banc temporaire de TC-01 est documenté dans l'[audit](tooling-audit.md).

## Registre des décisions

Les ADR-001 et ADR-002 restent dans leurs fichiers historiques. À partir d'ADR-003, regrouper les nouvelles décisions dans `docs/architecture-decisions.md` : identifiant, date, contexte, choix, justification et conséquences, en quelques lignes par décision. Créer ce registre lors de la première nouvelle décision.

Les règles de traitement Git sont définies dans [.gitignore](../.gitignore) et [.gitattributes](../.gitattributes).
