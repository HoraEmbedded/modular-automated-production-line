# Référentiel technique

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [1. Architecture du procédé](#1-architecture-du-procédé)
- [2. Environnement de développement](#2-environnement-de-développement)
- [3. Automate du banc de test](#3-automate-du-banc-de-test)
- [4. Adressage réseau](#4-adressage-réseau)
- [5. Intégrité des documents](#5-intégrité-des-documents)
- [6. Protection de la CPU](#6-protection-de-la-cpu)
- [7. Préparation du banc virtuel](#7-préparation-du-banc-virtuel)
- [8. Essai de liaison HMI](#8-essai-de-liaison-hmi)
- [9. Essai d'entrées-sorties simulées](#9-essai-dentrées-sorties-simulées)
- [10. Dimensionnement candidat des E/S](#10-dimensionnement-candidat-des-es)

Paramètres de conception, caractéristiques utiles et calculs de dimensionnement. Les valeurs proposées sont révisées à partir des essais.

Référence : [cahier des charges v2.1](requirements-v2.1.pdf). Les versions installées et les résultats de vérification sont regroupés dans l'[audit d'outillage](tooling-audit.md).

## 1. Architecture du procédé

La configuration C0 de la v2.1 est conservée ci-dessous comme référence historique. La cible modifiée de cadrage est définie après le tableau ; le gel technique intervient à J1.

| Paramètre | Valeur | Origine et justification |
| --- | --- | --- |
| Stations | 5 | Cahier des charges, §3.1 : identification, assemblage, contrôle qualité, conditionnement et tri. Séparation des fonctions pour faciliter la coordination et les essais par station. |
| Tampons intermédiaires | 4, capacité unitaire | Cahier des charges, §3.1 : une place entre chaque paire de stations successives. Permet de découpler les opérations sans introduire une gestion de file multipièce dès la configuration C0. |
| Variantes | A et B | Cahier des charges, §3.2 : parcours commun ; insertion à S2 uniquement pour B. Le suivi de la recette doit distinguer les deux gammes. |

### Capacité de la ligne C0

- Nombre d'emplacements : 5 + 4 = **9**.
- Nombre de frontières de transfert : 9 - 1 = **8**, pour un parcours linéaire.
- Encours maximal : 9 pièces, à raison d'une pièce par emplacement. Une réservation ne crée pas de pièce supplémentaire ; une pièce en transfert reste attribuée à sa source jusqu'à confirmation.

### Cible modifiée (CR-003 et CR-004)

- Produit : module de fixation de câbles industriels ; A sans insert, B avec porte-repère amovible préassemblé. S2 installe l'insert de B, S3 vérifie indépendamment la conformité, S4 conditionne et S5 trie. Le module est passif ; pas d'impression ni de lecture de repère dans le procédé.
- Quatre tampons de deux places chacun, demandés par Horacia. Hypothèse de conception : deux positions unitaires successives par tampon, ordre FIFO, présence et réservation par position.
- Encours maximal cible : 5 × 1 + 4 × 2 = **13 pièces**. Huit interfaces entre modules et quatre frontières internes supplémentaires, soit **12 frontières** entre positions pour cette topologie.
- Gain de capacité : (13 − 9)/9 × 100 = 44,44 %. Aucun gain de débit déduit.
- À J1 : confirmer topologie, instrumentation, ressources, mode de pose de l'insert et représentation du procédé ; adapter les exigences, les essais et la charge. Le [registre CR](requirements.md#changements) conserve les écarts à la v2.1.

## 2. Environnement de développement

| Élément | Choix | Justification |
| --- | --- | --- |
| TIA Portal et STEP 7 Professional | V18 | Environnement Siemens prévu au cahier des charges et disponible sur le poste. Configuration et programmation du S7-1500. |
| S7-PLCSIM Advanced | V5.0 Update 2 | Disponible sur le poste ; exécution d'un S7-1500 virtuel et possibilité de communication réseau selon les fonctions prises en charge. Les échanges externes seront vérifiés séparément. |
| WinCC Runtime Professional | V18 | Supervision, commandes opérateur, alarmes et suivi des données de production sur PC. |
| Factory I/O | V2.5.10 | Émulation visuelle des capteurs et actionneurs, en complément du banc de test logique. Utilisation à confirmer selon les besoins de la maquette. |

Le S7-1500 avec PLCSIM Advanced est retenu pour le parcours virtuel H0-E. Voir [ADR-001](adr-001-plc-selection.md).

## 3. Automate du banc de test

**Configuration sélectionnée :** SIMATIC S7-1500, CPU 1511-1 PN, 6ES7511-1AL03-0AB0, firmware V3.0.

| Caractéristique | Valeur | Utilité dans le projet |
| --- | --- | --- |
| Mémoire de travail programme | 300 Ko | Exécution des blocs de commande des stations, des transferts et de la gestion des défauts. |
| Mémoire de travail données | 1,5 Mo | Stockage des états, recettes, variables et données de suivi. |
| Temps d'opération binaire | 25 ns (catalogue TIA V18) | Indication de performance élémentaire ; ne représente pas le temps de cycle du programme. |
| Interface PROFINET | 1 interface RT/IRT, 2 ports | Communication industrielle ; deux ports appartenant à la même interface. |

Ces capacités sont des caractéristiques constructeur, et non des objectifs de dimensionnement. La CPU 1511-1 PN est retenue pour le développement virtuel ; une CPU 1513 ou 1515 ne sera envisagée que si les ressources ou fonctionnalités requises le justifient. L'occupation mémoire et le temps de cycle seront mesurés sur le programme développé.

Le firmware V3.0 correspond à la configuration disponible dans TIA V18 et à la génération prise en charge par PLCSIM Advanced V5.0. Un firmware ultérieur n'est pas retenu pour cet essai sans vérification de compatibilité.

**Conversion :** 25 ns = 25 × 10⁻⁹ s = 0,025 µs. Cette valeur est celle affichée dans le catalogue installé ; les fiches Siemens plus récentes indiquent 6 ns pour la même référence. Les performances du simulateur ne sont pas déduites de cette valeur constructeur.

**Sources :** [fiche technique Siemens de la CPU](https://sieportal.siemens.com/en-ww/products-services/10204209), [manuel S7-PLCSIM Advanced V5.0](https://cache.industry.siemens.com/dl/files/110/109813110/att_1119149/v1/s7-plcsim_advanced_function_manual_en-US_en-US.pdf).

## 4. Adressage réseau

Plan N0 proposé au §3.6 du cahier des charges.

| Domaine | Équipement | Adresse IPv4 |
| --- | --- | --- |
| Contrôle | Automate central | 172.22.10.10 |
| Contrôle | E/S PROFINET IO | 172.22.10.20 |
| Contrôle | Interface contrôle Edge | 172.22.10.30 |
| Contrôle | Partenaire Modbus | 172.22.10.40 |
| Contrôle | WinCC et poste d'ingénierie | 172.22.10.50 |
| Données | Interface données Edge | 172.22.20.30 |
| Données | Broker MQTT | 172.22.20.40 |
| Données | Abonné de validation | 172.22.20.50 |

- Réseaux de contrôle et de données : 172.22.10.0/24 et 172.22.20.0/24.
- Masque : 255.255.255.0. Le préfixe /24 simplifie le découpage et laisse une marge d'adressage suffisante.
- Plage privée IPv4 : 172.16.0.0/12. Les adresses exactes sont une convention de conception, adaptable en cas de conflit.
- Pas de passerelle par défaut prévue pour le premier banc isolé.
- Mode PLCSIM (Softbus) pour le test local TIA ; TCP/IP à configurer pour les essais réseau correspondants.

### Calcul de la capacité IPv4

Pour un sous-réseau IPv4 ordinaire de préfixe p :

```text
Nombre d'adresses hôtes = 2^(32 - p) - 2
Pour p = 24 : 2^8 - 2 = 254
```

- `32` : nombre de bits d'une adresse IPv4.
- `p` : nombre de bits du préfixe réseau.
- `2` : adresses réseau et diffusion réservées.

Un /28 offrirait 14 adresses hôtes ; il serait plus compact, mais le /24 du plan N0 facilite les extensions et reste cohérent avec les deux domaines prévus.

La séparation logique contrôle/données permet de maîtriser les accès au procédé et les flux de télémétrie. Elle sera vérifiée lors de la configuration du banc.

## 5. Intégrité des documents

SHA-256 : empreinte de 256 bits, soit 256 / 4 = 64 caractères hexadécimaux. Permet de comparer le contenu exact du cahier des charges entre les environnements. L'empreinte de référence figure dans le rapport d'audit.

## 6. Protection de la CPU

Configuration retenue dans l'assistant de sécurité TIA Portal, avant le premier chargement.

| Paramètre | Configuration | Justification |
| --- | --- | --- |
| Données confidentielles de configuration | Protection activée | Protection des données sensibles, notamment les clés privées de certificats. |
| Communication PG/PC et HMI | Secure only | TIA Portal V18, firmware V3.0 et WinCC V18 permettent la communication sécurisée ; aucun besoin actuel de communication ancienne génération. |
| Niveau d'accès sans mot de passe | No access | Limiter les accès non autorisés lors du premier essai. |
| Accès complet | Mot de passe | Réserver les modifications et interventions d'ingénierie aux accès autorisés. |

Un mot de passe dédié au niveau HMI access est configuré dans le projet et associé à la liaison WinCC. Le niveau No access sans mot de passe est conservé. Cette séparation limite WinCC aux droits de supervision sans lui attribuer les droits d'ingénierie. PUT/GET reste désactivé pour le premier essai. Les réglages spécifiques à OPC UA, Modbus TCP et MQTT seront traités avec les essais correspondants.

Premier chargement sécurisé, mise en ligne et échange bidirectionnel WinCC validés.

**Sources :** [niveaux d'accès S7-1500](https://docs.tia.siemens.cloud/r/en-us/v20/functional-description-of-s7-1500-cpus-s7-1500/setting-the-operating-behavior-s7-1500/protection-security-s7-1500/settings-for-access-levels-s7-1500/what-you-should-know-about-the-access-levels-s7-1500).

## 7. Préparation du banc virtuel

| Paramètre | Choix | Justification |
| --- | --- | --- |
| Support simulation during block compilation | Activé pour le projet de test | Préparation des blocs pour PLCSIM Advanced V5.0. |
| Compilation matérielle | Rebuild all | Vérification complète de la configuration initiale plutôt que des seules modifications. |
| Accès en ligne | PLCSIM (Softbus) | Premier essai local sans reconfiguration du réseau Windows. Les champs IP du panneau de contrôle sont réservés au mode TCP/IP ; la configuration IP du projet reste inchangée. |

[Manuel S7-PLCSIM Advanced V5.0](https://cache.industry.siemens.com/dl/files/110/109813110/att_1119149/v1/s7-plcsim_advanced_function_manual_en-US_en-US.pdf), §6.1.2.3.

## 8. Essai de liaison HMI

| Paramètre | Choix | Justification |
| --- | --- | --- |
| Variable automate | CommunicationTest.TestValue, Int | Entier signé de 16 bits (2 octets), suffisant pour l'essai sans nombre décimal. |
| Plage Int | -32768 à 32767 | De -2^15 à 2^15 - 1. |
| Valeur initiale / rémanence | 0 / désactivée | Point de départ connu, sans conservation nécessaire après redémarrage. |
| Adressage | Symbolique, DB optimisé | Liaison intégrée Siemens, sans adresse absolue ni PUT/GET. |
| Écran | Champ I/O bidirectionnel | Un seul objet pour vérifier lecture et écriture. |
| Valeurs d'essai | 42 et 17 | Entiers arbitraires distincts, sans unité ; détection d'un affichage figé et distinction des deux sens. |

Fréquence nominale d'actualisation : f = 1/T, avec T en secondes et f en Hz. Un cycle de 1 s correspond à 1 Hz ; le cycle effectif de l'écran de test n'a pas été relevé. Aucun objectif de latence pour cet essai manuel.

Résultats dans l'[audit d'outillage](tooling-audit.md).

## 9. Essai d'entrées-sorties simulées

| Paramètre | Valeur vérifiée | Justification |
| --- | --- | --- |
| Module DI | DI 16x24VDC BA, slot 2 | 16 voies numériques, deux octets |
| Module DQ | DQ 16x24VDC/0.5A BA, slot 3 | 16 voies numériques, deux octets |
| Plages | %I0.0 à %I1.7 ; %Q0.0 à %Q1.7 | Adresses automatiques relevées dans TIA |
| Mémoire image | Automatic update | Échanges cycliques avec OB1 |
| TestSensor | Bool, %I0.0 | Première voie, bouton momentané |
| TestActuator | Bool, %Q0.0 | Première voie, voyant |
| Règle de test | Q = I | Contact normalement ouvert et bobine standard ; pas de mémorisation |

### Calcul de l'adresse d'une voie

Pour une voie `k` (0 à 15), de départ `A` en octets :

```text
octet = A + floor(k/8)
bit = k mod 8
```

Pour `k = 0` et `A = 0`, adresse `0.0`. Les zones I et Q sont indépendantes. Les caractéristiques 24 VDC et 0,5 A sont nominales pour les modules physiques, non mesurées en simulation. Ces modules sont des éléments du banc temporaire, pas un choix de dimensionnement définitif.

Pilote Factory I/O : Siemens S7-PLCSIM, modèle S7-1500 (Advanced), instance ProductionLineTest. [Documentation du pilote](https://docs.factoryio.com/manual/drivers/s7-plcsim/). Résultat de la séquence 0 → 1 → 0 dans l'[audit](tooling-audit.md).

## 10. Dimensionnement candidat des E/S

| Paramètre | Entrées | Sorties |
| --- | ---: | ---: |
| Besoin C0 | 26 | 20 |
| CR-003 (positions/frontières supplémentaires) | +4 | +4 |
| Besoin candidat | 30 | 24 |
| Modules de 16 voies (proposition) | 3 | 2 |
| Voies installées | 48 | 32 |
| Voies libres | 18 | 8 |
| Marge sur besoin | 60 % | 33,3 % |
| Part libre des voies installées | 37,5 % | 25 % |

Dimensionnement : ceil(besoin × 1,25 / 16), avec 25 % de marge sur besoin proposée et arrondi supérieur au module complet. Ce choix est à confirmer à J1 selon l'instrumentation de CR-004, le catalogue TIA et la compatibilité du modèle. Le [dictionnaire E/S](io-list.md) contient le mappage, les polarités et les propriétaires candidats. Les modules de TC-01 restent la configuration temporaire historique.
