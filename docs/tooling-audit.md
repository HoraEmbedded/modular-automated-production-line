# Audit d'outillage

[Accueil du projet](../README.md) · [Documentation](../README.md#documentation)

**Dans ce document**

- [Synthèse des essais](#synthèse-des-essais)
- [1. Configuration du poste](#1-configuration-du-poste)
- [2. Environnement Siemens et simulation](#2-environnement-siemens-et-simulation)
- [3. Réseau](#3-réseau)
- [4. Premier essai de l'automate](#4-premier-essai-de-lautomate)
- [5. Essais de communication](#5-essais-de-communication)
- [6. Conclusion TC-01](#6-conclusion-tc-01)
- [7. Décisions de cadrage J0](#7-décisions-de-cadrage-j0)

| Période | État |
| --- | --- |
| 10-11 décembre 2026 | TC-01 : essais fonctionnels locaux validés |

Référence : [cahier des charges v2.1](requirements-v2.1.pdf), AFGX-CDCF-002.

Empreinte SHA-256 : `b4a3d58c91988d491050158fcea36fb1fdd6e4aaf10954701668bd7b5a24bb2e`

**Objectif :** vérifier la chaîne d'ingénierie avant le développement de la ligne (AFG-001, TC-01).

## Synthèse des essais

| Liaison | État |
| --- | --- |
| TIA Portal / automate virtuel | OK, local |
| WinCC / automate | OK, local |
| Factory I/O / automate | OK, local |
| Modbus TCP, OPC UA, MQTT | À réaliser |
| PROFINET IO physique | Non activé |

## 1. Configuration du poste

| Élément | Configuration |
| --- | --- |
| Système | Windows 11 Pro, 64 bits |
| Version / build | 10.0.26300 / 26300 |
| Mémoire physique détectée | 31,4 Gio |
| Hyperviseur | Actif |
| Sécurité basée sur la virtualisation (VBS) | Active |
| WSL 2 | Ubuntu et docker-desktop, arrêtés lors du relevé |
| Git | 2.53.0.windows.1 |
| Visual Studio Code | 1.149.0, x64 |

## 2. Environnement Siemens et simulation

| Logiciel | Version |
| --- | --- |
| TIA Portal / STEP 7 Professional / STEP 7 Safety / WinCC Professional | V18.0 |
| Révision de la suite d'ingénierie | V18.00.01.00_42.01.00.01 |
| WinCC Runtime Professional | V18.0 |
| WinCC Runtime Professional Simulation | V18.0 |
| S7-PLCSIM | V18 SP2 |
| S7-PLCSIM Advanced | V5.0 Update 2 |
| Factory I/O | 2.5.10 |
| Automation License Manager | V6.2 SP5 |

Licences Siemens disponibles selon le relevé local. Capacité PowerTags et durée des licences non relevées ; à contrôler avant dimensionnement de la supervision. Services de simulation WinCC démarrés et arrêtés correctement lors de l'essai.

## 3. Réseau

| Élément | Résultat |
| --- | --- |
| Réseau de contrôle prévu | 172.22.10.0/24 |
| Réseau de données prévu | 172.22.20.0/24 |
| Adresse automate prévue | 172.22.10.10 |
| Masque | 255.255.255.0 |
| Chevauchement avec les réseaux existants | Aucun détecté lors du relevé |
| Adaptateur Siemens PLCSIM Virtual Ethernet Adapter | Présent, actif |
| Mode retenu pour le premier essai | PLCSIM (Softbus) |

Le plan d'adressage N0 est conservé pour la suite. Aucun réglage réseau Windows modifié. La configuration TCP/IP et l'isolement du banc seront vérifiés lors des essais de communication, avec un nouveau contrôle des plages Docker si nécessaire.

### Qualification N0 (Mission 2)

Préparation en cours : relever les interfaces IPv4 et routes Windows, vérifier les plages Docker/WSL2 actives ou configurées, sauvegarder localement la configuration de l'adaptateur Siemens. Utiliser TCP/IP local (`<Local>`), sans pont vers Wi-Fi/Ethernet physique, sans passerelle par défaut sur l'adaptateur de simulation, ni désactivation des protections. Adresse hôte candidate 172.22.10.50/24, CPU 172.22.10.10/24. Le réseau de données N0 n'est pas encore configuré. Le manuel PLCSIM Advanced V5.0 §5.1 distingue Softbus et TCP/IP local ; aucun autre adaptateur physique ne doit recouvrir le sous-réseau de simulation.

Relevé du 17 décembre 2026 : sauvegardes locales de configuration effectuées ; adaptateur Siemens identifié (Ethernet 2, initialement 192.168.0.10/24). Aucun chevauchement N0 dans les routes IPv4 observées, notamment WSL/Hyper-V. Docker et distributions WSL arrêtés ; plages Docker non vérifiées, à contrôler avant activation. Routes après configuration conformes : 172.22.10.0/24, hôte 172.22.10.50/32, diffusion 172.22.10.255/32 ; aucune route par défaut sur l'adaptateur Siemens. Passage TCP/IP local confirmé par l'utilisatrice (configuration non inspectée directement). Accessibilité IP/TCP 102 et découverte TIA confirmées par l'utilisatrice, sans relevés détaillés inspectés. Échange applicatif, WinCC, Factory I/O et isolement à vérifier. Windows 11 build 26300 : support officiel de la combinaison exacte V5.0 Update 2 non établi. Les essais locaux antérieurs ne suffisent pas à le démontrer.

## 4. Premier essai de l'automate

Configuration du test : SIMATIC S7-1500, CPU 1511-1 PN (6ES7511-1AL03-0AB0), firmware V3.0.

| Vérification | Résultat attendu | État |
| --- | --- | --- |
| Ouverture de PLCSIM Advanced | Panneau de contrôle accessible | OK |
| Ouverture de Factory I/O | Application accessible | OK |
| Compilation matérielle | 0 erreur | OK : 0 erreur, 1 avertissement |
| Démarrage de l'instance virtuelle | Instance disponible | OK : ProductionLineTest, S7-1500, STOP |
| Chargement depuis TIA Portal | Chargement réussi | OK : 0 erreur, 0 avertissement |
| Démarrage CPU | Démarrage après chargement | OK : démarrage confirmé par TIA Portal |
| Mise en ligne | CPU en RUN, adresse effective | OK : RUN, 172.22.10.10 |
| Lecture et écriture depuis TIA | Variable Int modifiée à 42 | OK (validation locale) |
| Connexion WinCC | Échange de variables | OK : lecture 42, écriture 17 |
| Connexion Factory I/O | Pilote connecté à l'instance virtuelle | OK |
| Échange avec l'émulateur d'E/S | Entrée et sortie vérifiées | OK : 0 → 1 → 0, sans forçage |

### Observations de mise en service locale

Compilation matérielle : avertissement relatif à l'absence de protection par mot de passe de l'écran CPU. Non bloquant pour le banc virtuel ; à traiter avant une éventuelle mise en service physique.

Instance ProductionLineTest créée en mode PLCSIM (Softbus). Adresse initiale affichée : 192.168.0.1. Après chargement : connexion en ligne à 172.22.10.10, CPU en RUN (voyant vert).

Premier chargement : confirmation du mot de passe des données confidentielles dans Load preview, puis chargement réussi sans désactivation des protections. Certificats, configuration matérielle, connexions, routage, bloc Main et table de variables chargés. Démarrage confirmé dans le journal TIA Portal.

Bilan du 10 décembre 2026 : premier essai de démarrage validé.

### Essai WinCC du 11 décembre 2026

Compilation et démarrage de WinCC Runtime Professional Simulation réussis. Liaison intégrée avec la CPU virtuelle en mode PLCSIM ; accès HMI dédié, communication sécurisée conservée.

| Sens de l'échange | Valeur envoyée | Valeur reçue | Résultat |
| --- | --- | --- | --- |
| PLC vers WinCC | 42 | 42 | OK |
| WinCC vers PLC | 17 | 17 | OK |

Aucune erreur de communication observée. Factory I/O 2.5.10 : connexion au simulateur validée avec le pilote Siemens S7-PLCSIM, modèle S7-1500 (Advanced).

### Essai fonctionnel de l'émulateur

| Élément | Configuration |
| --- | --- |
| Entrées | DI 16x24VDC BA (slot 2) |
| Sorties | DQ 16x24VDC/0.5A BA (slot 3) |
| Pilote | Siemens S7-PLCSIM, instance `ProductionLineTest` |
| Scène | Bouton-poussoir NO et voyant |
| Programme OB1 | Bobine standard : `TestSensor` (`%I0.0`) vers `TestActuator` (`%Q0.0`) |

Compilation et chargement matériel/logiciel réussis.

| Stimulus | Entrée observée | Sortie observée | Voyant | Verdict |
| --- | --- | --- | --- | --- |
| Bouton relâché | 0 | 0 | Éteint | OK |
| Bouton appuyé | 1 | 1 | Allumé | OK |
| Bouton relâché | 0 | 0 | Éteint | OK |

Séquence confirmée sur le banc local sans forçage ; état actif observé dans la surveillance OB1 et la scène. Aucun délai de réponse mesuré. Références de commande des modules non relevées.

## 5. Essais de communication

| Liaison | Vérification | État |
| --- | --- | --- |
| TIA Portal / automate virtuel | Chargement et mise en ligne | OK : chargement et mise en ligne |
| WinCC / automate | Lecture et écriture de variables | OK (simulation locale) |
| Factory I/O / automate | Entrée et sortie binaires | OK (simulation locale) |
| Modbus TCP | Lecture d'un registre | À réaliser |
| OPC UA | Exploration et lecture d'une variable | À réaliser |
| MQTT | Publication et réception d'un message | À réaliser |
| PROFINET IO | Échange cyclique d'E/S physiques | Non activé : aucun accès laboratoire |

### Matrice de qualification J1 (§17.5)

Base commune des essais CPU : 1511-1 PN 6ES7511-1AL03-0AB0, FW V3.0, TIA V18, PLCSIM Advanced V5.0 Update 2. Les endpoints et licences restent à confirmer lors de l'exécution.

| Service | Parcours candidat / essai minimal | État |
| --- | --- | --- |
| TCP/IP local | Adaptateur Siemens, accessibilité puis échange réel ; non-régression ciblée TIA/WinCC/Factory I/O | Configuration et contrôles confirmés par l'utilisatrice ; relevés applicatifs non inspectés |
| Modbus TCP | MB_CLIENT vers serveur de test local 172.22.10.50:502 ; FC03, registre protocolaire 0, valeur 1234 ; traitement d'erreur | Préparation : Python 3.12.3, pip 24.0, PyModbus 3.8.6 en venv et MB_CLIENT disponible (confirmés) ; écoute 172.22.10.50:502 observée, lecture FC03 de référence Python validée par l'utilisatrice (sortie non inspectée) ; qualification MB_CLIENT à réaliser |
| OPC UA | Serveur CPU si disponible, client local ; navigation et lecture d'une valeur variable, certificat/licence | À réaliser |
| MQTT | Broker local et client pub/sub ; protections et parcours Edge à qualifier ensuite | À réaliser |
| WinCC | Capacité PowerTags et durée de licence | À relever |
| Factory I/O | Couverture fonctionnelle CableTrack et indépendance des mesures | À évaluer |

Compléter au fil des essais : versions des clients/bibliothèques, interface, endpoint, licence, protections effectivement utilisées, résultat, preuve et portée. Aucun PASS de réception sur les essais de qualification isolés. Décision ADR-005 après vérification des parcours réalisables.

## 6. Conclusion TC-01

Compilation, chargement, démarrage et échanges élémentaires avec WinCC et Factory I/O validés. Les essais sont réalisés sur le banc virtuel local ; ils ne constituent pas une validation du procédé complet.

Limites à traiter lors de l'intégration : capacité PowerTags, compatibilité Windows officiellement prise en charge, configuration TCP/IP et isolement N0, puis essais des protocoles industriels prévus. Le rôle Hyper-V complet n'a pas été confirmé ; aucun conflit de simulation observé. Le choix de famille CPU est formalisé dans [ADR-001](adr-001-plc-selection.md).

Revue de fin de Mission 0 bis : R-09 (incompatibilité des outils) est partiellement réduit par TC-01. R-21 (compatibilité des moyens de simulation avec les protocoles industriels) reste ouvert ; les échanges locaux ne démontrent pas l'exécution de ces protocoles. Vérification du parcours à J1 (AFG-103), puis essais COM applicables.

## 7. Décisions de cadrage J0

Décisions validées le 16 décembre 2026 : voir [ADR-004](architecture-decisions.md).

| Décision | Condition de réexamen |
| --- | --- |
| H0-E cible ; S7-1500/PLCSIM Advanced, TIA et WinCC maintenus | J1 : qualification par service, licences, ressources et compatibilité |
| Factory I/O privilégié selon la couverture ; modèle indépendant testable en complément si nécessaire | J1 : représentation du produit, retards et défauts |
| Aucun accès laboratoire ; H1/H1-PN non activés | Accès à des moyens réels et revue J7 avant activation |
| Réseau N0 prévu, Softbus validé localement | J1 : TCP/IP, isolement, chevauchements Docker/WSL2 et parcours natif/passerelle |
