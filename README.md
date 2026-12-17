| Nom de l'établissement | BTS Cybersécurité, Informatique et réseaux, ELectronique. | |
| :--- | :--- | :--- |
| **Lycée Pierre Méchain**<br>*Académie d'Amiens* | **Epreuve E-6**<br>☑ Option A (IR) : **Valorisation de la donnée et cybersécurité**<br>☐ Option B (ER) : **Réalisation et maintenance de produits électroniques.** | **Session 2027** |

# Dossier technique

**Nom du Projet :**
Opti-Solar

**Spécialité et statut des candidats constituant l'équipe de projet :**

| Spécialité | Scolaire | Apprenti | Total |
| :--- | :---: | :---: | :---: |
| Informatique et réseaux | 4 | 0 | 4 |
| Electronique et réseaux | 0 | 0 | 0 |
| **Nombre de candidats total :** | **4** | **0** | **4** |

**Professeurs chargés du suivi :**

| STI | SPC |
| :--- | :--- |
| Lacomblez Olivier | Leleu Yves |
| Dumange Olivier | |

**Le projet est développé au/en :**
☑ Lycée/CFA ☐ Entreprise ☐ Les deux

**Type de client ou donneur d'ordre :**
- Nom :
- Adresse :
- Contact :

**Origine du projet :**
- Idée : ☑ Lycée/CFA ☐ Entreprise
- Cahier des charges : ☑ Lycée/CFA ☐ Entreprise
- Suivi du projet : ☑ Lycée/CFA ☐ Entreprise

**Si le projet est développé en partenariat avec une entreprise :**
- Nom de l'entreprise :
- Adresse de l'entreprise :
- Contact dans l'entreprise :

*Page 1/11 — Session 2027*

---

## Table d'affectation des candidats sur le projet :

| Candidat | Spécialité candidat | Nom / Prénom |
| :--- | :--- | :--- |
| Candidat n°1 | ☑ Option A (IR) ☐ Option B (ER) | |
| Candidat n°2 | ☑ Option A (IR) ☐ Option B (ER) | |
| Candidat n°3 | ☑ Option A (IR) ☐ Option B (ER) | |
| Candidat n°4 | ☑ Option A (IR) ☐ Option B (ER) | |
| | ☐ Option A (IR) ☐ Option B (ER) | |

## Constitution du dossier :

Dossier descriptif du support technologique du projet constitué des éléments suivants :
- La situation du projet dans son contexte ;
- Le cahier des charges comportant une formulation suffisante et précise des besoins du demandeur ;
- Les contraintes techniques et économiques,
- Les ressources mises à disposition,
- Les délais.

## 1. Situation du projet dans son contexte :

### 1.1 Contexte général

La production photovoltaïque dépend directement de l'ensoleillement et de l'orientation du panneau. Une installation fixe ne conserve pas en permanence un angle optimal par rapport au soleil. Le projet Opti-Solar 2026 consiste à réaliser un démonstrateur de panneau photovoltaïque monté sur un support motorisé à deux axes : l'azimut (rotation horizontale du poteau ou de la tête orientable) et l'élévation (inclinaison du panneau).

Le système doit orienter automatiquement le panneau au cours de la journée afin d'améliorer la captation du rayonnement solaire. Il doit également mesurer son propre fonctionnement, connaître sa position géographique, transmettre ses données à distance et permettre à un opérateur de superviser plusieurs installations depuis un poste informatique.

Au-delà du suivi solaire, le projet s'inscrit dans une démarche d'Internet des objets (IoT). Chaque poteau devient un équipement connecté et identifiable. Les données recueillies sont historisées afin de suivre les performances, de faciliter le diagnostic en cas de panne et, à terme, de mettre en œuvre des traitements d'intelligence artificielle pour détecter des comportements anormaux et proposer des opérations de maintenance préventive.

### 1.2 Situation proposée

Une collectivité, un exploitant ou un gestionnaire technique souhaite déployer plusieurs supports photovoltaïques autonomes sur différents sites. Il doit pouvoir connaître, sans se déplacer, l'état de chaque installation : position GPS, orientation, état des moteurs, tension et production électrique, niveau de batterie, qualité de communication et éventuelles alertes.

Le demandeur souhaite disposer d'une interface centralisée présentant une vue globale du parc et une fiche détaillée par poteau. Les informations doivent être conservées dans une base de données pour permettre la consultation de l'historique, la comparaison des installations et l'analyse des incidents.

Le projet sera réalisé sous la forme d'un prototype fonctionnel. Les choix de puissance, de

*Page 2/11 — Session 2027*

---

motorisation, de structure et de communication seront adaptés aux ressources du laboratoire. Les performances énergétiques et mécaniques devront être mesurées et documentées.

### 1.3 Problématique

Comment concevoir un dispositif photovoltaïque orientable, autonome et communicant, capable de transmettre et d'historiser ses données afin de superviser un parc de plusieurs poteaux et d'anticiper les opérations de maintenance ?

> *[Schéma d'architecture du système]*
> - Suivi de la course du soleil : Moteur Élévation (axe vertical), Moteur Azimut (rotation), Position GPS du poteau (lat, lon, altitude)
> - ESP32 Élévation (pilotage moteur) & ESP32 Azimut (pilotage moteur) → Raspberry Pi (Collecte & Transmission)
> - LoRaWAN → TTN (The Things Network - Serveur LoRaWAN) → MQTT (Appli / Broker) → Poste Portable (DashBoard Multi-Poteaux : Suivi Photovoltaïque - Poteau #1, En ligne, Position GPS, Orientation, Production 275 W, État Système OK, Dernière mesure 17:12:35, Batterie 87 %)
> - Gestion de plusieurs poteaux (Suivi temps réel, Vue d'ensemble, Comparatif des performances) → Stockage des données (Historique, Logs, Alertes) → Maintenance Préventive & IA (Analyse des données, Détection d'anomalies, Prévision des maintenances, Alertes automatiques) → Maintenance ciblée / Alertes (email / SMS)

### 1.4 Synthèse

Opti-Solar a pour finalité la réalisation d'un système photovoltaïque orientable et connecté, capable de suivre la course du soleil, de mesurer ses paramètres de fonctionnement et de transmettre ses informations par LoRaWAN vers une infrastructure de supervision. Une application centralisée permettra de gérer plusieurs poteaux, de visualiser leur position GPS, leur orientation, leur état énergétique et leurs défauts. L'historisation des données constituera la base d'une démarche de diagnostic et de maintenance préventive assistée par des traitements d'analyse et, lorsque les données le permettront, par l'intelligence artificielle.

## 2. Cahier des charges (Diagrammes UML / Sysml)

### 2.1 Objectif général

Concevoir, réaliser, programmer et tester un système photovoltaïque intelligent associant suivi solaire sur deux axes, gestion de l'énergie, communication LoRaWAN, supervision MQTT et exploitation des données pour le suivi technique et la maintenance prédictive.

*Page 3/11 — Session 2027*

---

### 2.2 Objectifs fonctionnels

| N° | Fonctionnalité | Description Détaillée |
| :--- | :--- | :--- |
| F1 | Suivi Solaire | Orienter automatiquement le panneau solaire suivant deux axes : azimut et élévation. |
| F2 | Pilotage Moteur | Piloter les deux motorisations à l'aide de contrôleurs ESP32 dédiés ou d'une architecture ESP32 équivalente. |
| F3 | Mesures Électriques | Mesurer les grandeurs électriques utiles : tension du panneau, courant si le matériel le permet, puissance estimée, ainsi que la tension et l'état de la batterie. |
| F4 | Gestion de Charge | Assurer la charge et la protection de la batterie au moyen d'un régulateur adapté à la technologie retenue. |
| F5 | Géolocalisation & ID | Identifier chaque poteau par un identifiant unique et relever sa position GPS (latitude, longitude et, si disponible, altitude). |
| F6 | Transmission de Données | Transmettre périodiquement les données par LoRaWAN vers The Things Network (TTN), puis les rendre disponibles via MQTT. |
| F7 | Affichage & Dashboard | Afficher les états et mesures sur un tableau de bord accessible depuis un ordinateur portable. |
| F8 | Supervision Multipoteaux | Gérer plusieurs poteaux depuis une interface unique, offrant une vue d'ensemble et une consultation individuelle. |
| F9 | Historisation & Traçabilité | Enregistrer les mesures, événements, défauts et interventions dans une base de données. |
| F10 | Maintenance Prédictive (IA) | Exploiter l'historique pour détecter des anomalies et expérimenter des indicateurs de maintenance préventive assistée par IA. |

*Page 4/11 — Session 2027*

---

### Diagramme des cas d'utilisation :

> *[Diagramme UML des cas d'utilisation — Système : Opti-Solar]*
> - Acteurs : Technicien, Panneau Solaire, Motorisation, Passerelle LoRa
> - Cas d'utilisation :
>   - `Gerer l'optimisation de production` (lié à Technicien)
>   - `Mesurer` (liée à Panneau Solaire, `«extend»` depuis `Gerer l'optimisation de production`)
>   - `Gerer la motorisation` (liée à Motorisation, `«extend»` depuis `Gerer l'optimisation de production`)
>   - `Gestionnaire de communication` (liée à Passerelle LoRa, `«extend»` depuis `Gerer l'optimisation de production`)

### Diagramme de déploiement :

> *[Diagramme UML de déploiement]*
> - `«device» Systeme de Tracking` contenant le composant `Gestionnaire Solaire`
>   - `«use»` → `«device» Batterie`
>   - `«use»` → `«device» Passerelle LoRa`
>   - `«use»` → `«device» Moteur`
>   - `«use»` → `«device» Panneau solaire`

*Page 5/11 — Session 2027*

---

## 3. Description de l'architecture envisagée.

L'architecture est organisée en quatre niveaux : le poteau photovoltaïque, la collecte locale, l'infrastructure de communication et la supervision centralisée.

| Niveau | Éléments | Rôle et échanges |
| :--- | :--- | :--- |
| 1 - Poteau connecté | Panneau solaire, batterie, régulateur, moteurs azimut/élévation, capteurs, GPS, ESP32 | Acquisition des mesures, commande des moteurs, gestion des sécurités et constitution des données du poteau. |
| 2 - Collecte / passerelle | Raspberry Pi et interface LoRaWAN adaptée (concentrateur/gateway selon l'architecture retenue) | Réception des trames LoRaWAN et/ou services locaux, diagnostic, configuration et éventuelle mise en tampon des données. |
| 3 - Réseau et messagerie | LoRaWAN, TTN, intégration MQTT | Acheminement des données vers le serveur et publication sur des topics MQTT structurés. |
| 4 - Exploitation | Service applicatif, base de données, tableau de bord sur PC, module d'analyse | Visualisation multi-poteaux, historisation, alertes, statistiques et aide à la maintenance. |

### 3.1 Fonctionnement d'un poteau

1. Le panneau photovoltaïque est fixé sur une structure portée par un poteau. La structure permet une rotation en azimut et une inclinaison en élévation.
2. Un moteur et son dispositif de puissance assurent chaque mouvement. Des capteurs de position, codeurs ou fins de course permettent de connaître ou de borner les déplacements.
3. Un ESP32 assure le pilotage des actionneurs, la lecture des capteurs et l'application des consignes de sécurité. La séparation des commandes azimut et élévation peut être réalisée avec deux ESP32 ou avec un contrôleur unique disposant de fonctions logicielles distinctes.
4. Les mesures électriques et l'état de la batterie sont acquis par des capteurs et convertisseurs adaptés. Le GPS fournit la position géographique du poteau.
5. Les données sont regroupées dans une trame identifiée, puis transmises par un module LoRaWAN.

### 3.2 Rôle du Raspberry Pi et de la chaîne LoRaWAN

Le Raspberry Pi assure les fonctions locales de collecte, de configuration ou de traitement qui lui sont confiées. Le raccordement à TTN doit être défini sans ambiguïté : si le Raspberry Pi joue le rôle de passerelle LoRaWAN, il doit recevoir un concentrateur radio compatible (gateway/concentrator) et être relié à Internet. Si le site dispose déjà d'une passerelle LoRaWAN, le Raspberry Pi peut être utilisé comme serveur local ou collecteur applicatif. Un simple module LoRaWAN de type nœud ne remplace pas un concentrateur de passerelle.

TTN reçoit les messages des équipements LoRaWAN. L'intégration MQTT permet ensuite à l'application de supervision de s'abonner aux données. Les commandes de pilotage à distance, si elles sont retenues, devront être limitées, authentifiées et utilisées avec prudence ; les fonctions de sécurité mécanique doivent rester locales au poteau.

### 3.3 Supervision multi-poteaux

- Vue générale : liste ou carte des poteaux, identifiant, localisation, disponibilité et état synthétique.
- Fiche d'un poteau : coordonnées GPS, orientation azimut/élévation, mesures électriques, batterie, état des moteurs, dernière communication et alarmes.
- Historique : courbes de tension, courant, puissance, niveau de batterie, positions et événements.
- Comparaison : comparaison des performances et de la disponibilité entre plusieurs installations.
- Maintenance : journal des défauts, interventions réalisées, alertes en attente et indicateurs de dérive.

*Page 6/11 — Session 2027*

---

### 3.4 Stockage et exploitation par IA

Les données reçues doivent être horodatées et associées à l'identifiant du poteau. La base de données conservera les mesures périodiques, les changements d'état, les alarmes et les opérations de maintenance. Une première version pourra utiliser des règles simples (seuils, absence de message, dérive de consommation, incohérence de position).

Dans un second temps, un traitement d'analyse ou un modèle d'IA pourra exploiter l'historique pour repérer des comportements inhabituels, estimer une dégradation ou suggérer une vérification. L'IA constitue une aide à la décision : elle ne doit pas commander seule une intervention mécanique ni neutraliser les protections. La pertinence des prédictions dépendra de la quantité et de la qualité des données collectées.

## 4. Cahier des charges fonctionnel

| Réf. | Fonction | Exigence attendue | Critère de validation |
| :--- | :--- | :--- | :--- |
| F1 | Suivi solaire | Orienter le panneau sur deux axes, azimut et élévation, selon une stratégie définie. | Mouvements observables, positions cohérentes et répétables. |
| F2 | Commande des moteurs | Les ESP32 pilotent les moteurs via des drivers adaptés. | Commandes exécutées sans dépassement des limites mécaniques. |
| F3 | Sécurité mécanique | Gérer fins de course, limites d'angle, arrêt et comportement en cas de défaut. | Un défaut de capteur ou une limite atteinte provoque un état sûr. |
| F4 | Mesures électriques | Acquérir tension panneau, batterie et autres grandeurs disponibles. | Valeurs comparées à un appareil de référence et enregistrées. |
| F5 | Gestion énergétique | Charger et protéger la batterie ; surveiller son état. | Absence de surcharge/décharge profonde dans les conditions testées. |
| F6 | Géolocalisation | Associer latitude/longitude et identifiant à chaque poteau. | Coordonnées visibles sur la fiche et/ou la carte. |
| F7 | LoRaWAN/TTN | Transmettre les données à intervalles paramétrables vers TTN. | Messages reçus et décodés dans TTN. |
| F8 | MQTT | Publier les données décodées sur des topics structurés. | Client abonné recevant les messages attendus. |
| F9 | Tableau de bord | Afficher les états, mesures, positions et alertes. | Affichage compréhensible et actualisé. |
| F10 | Multi-poteaux | Gérer plusieurs identifiants et isoler les données de chaque poteau. | Au moins deux équipements simulés ou réels différenciés. |
| F11 | Historisation | Stocker mesures, événements et alarmes avec horodatage. | Consultation d'un historique et export possible. |
| F12 | Maintenance assistée | Détecter des anomalies et produire des alertes ou indicateurs préventifs. | Scénarios de défaut injectés détectés et tracés. |

## 5. Contraintes techniques, économiques et de sécurité

### 5.1 Contraintes mécaniques et environnementales

- Le mât, son ancrage et la tête orientable doivent supporter le poids du panneau et les efforts liés au vent.
- Les axes doivent être dimensionnés pour les couples nécessaires, avec marges de sécurité et butées adaptées.
- Les boîtiers, connecteurs et câbles doivent être protégés contre l'humidité, la poussière, les UV et les variations de température.
- Une position de sécurité en cas de vent fort ou de perte d'alimentation devra être étudiée, selon les moyens disponibles.

### 5.2 Contraintes électriques et énergétiques

- Le choix de la batterie (par exemple LiFePO4 ou plomb) détermine le régulateur, les seuils de protection et les modalités de charge.
- Le régulateur solaire doit être compatible avec la tension, le courant et la technologie de batterie retenus.

*Page 7/11 — Session 2027*

---

- Les circuits de mesure doivent adapter les tensions aux plages admissibles des convertisseurs analogique-numérique.
- La consommation des moteurs, du Raspberry Pi, des ESP32 et des communications doit être estimée afin de vérifier le bilan énergétique.
- La puissance disponible et l'autonomie réelle devront être mesurées ; les valeurs du prototype ne préjugent pas du dimensionnement d'une installation industrielle.

### 5.3 Contraintes informatiques et réseaux

- Les cartes ESP32 fonctionnent en logique 3,3 V : les interfaces électriques doivent être compatibles.
- La Raspberry Pi ne possède pas d'entrée analogique native ; un convertisseur ADC externe est nécessaire si les mesures analogiques lui sont directement raccordées.
- La portée LoRaWAN dépend de l'environnement radio, de l'antenne, de la couverture et de la réglementation. La fréquence européenne 868 MHz devra être utilisée conformément aux règles en vigueur.
- Les messages LoRaWAN doivent rester compacts et respecter les limites de taille et de fréquence d'émission.
- Les échanges MQTT doivent être structurés, authentifiés et chiffrés lorsque l'infrastructure le permet.

### 5.4 Sécurité et cybersécurité

- Protéger les identifiants et clés LoRaWAN ; privilégier l'activation OTAA lorsque compatible.
- Ne pas intégrer de secrets dans les dépôts de code ou dans les captures d'écran de documentation.
- Limiter les droits des comptes et des clients MQTT au strict nécessaire.
- Séparer les fonctions de supervision des sécurités locales de commande des moteurs.
- Journaliser les connexions, pertes de communication, commandes sensibles et changements de configuration.
- Prévoir une procédure de mise à jour et de sauvegarde des configurations et de la base de données.

## 6. Ressources matérielles et logicielles envisagées

| Composant | Rôle | Précisions / points à valider |
| :--- | :--- | :--- |
| Panneau photovoltaïque | Production électrique | Puissance adaptée au démonstrateur ; caractéristiques Voc, Vmp, Isc et Imp documentées. |
| Batterie et régulateur | Stockage et gestion de charge | Technologie et capacité à choisir ; protections adaptées. |
| Mât et support orientable | Structure mécanique | Deux axes, paliers, transmissions, butées et fixation au sol ou au banc. |
| Moteurs + drivers | Azimut et élévation | Pas-à-pas ou moteurs DC avec codeurs ; couple et courant à dimensionner. |
| ESP32 | Pilotage embarqué | Acquisition capteurs, commande moteurs, sécurités et préparation des trames. |
| Capteurs de position | Retour d'angle / limites | Codeurs, capteurs angulaires et/ou fins de course. |
| GPS | Géolocalisation | Coordonnées du poteau ; fréquence d'acquisition à définir. |
| Capteurs électriques + ADC | Mesure panneau/batterie | Pont diviseur, conditionnement et ADC externe selon architecture. |
| Raspberry Pi | Collecte et services locaux | Modèle selon disponibilité ; rôle de passerelle ou de serveur local à arrêter. |
| Passerelle LoRaWAN | Réception radio | Concentrateur compatible avec TTN ; antenne et liaison Internet. |
| TTN et MQTT | Transport des données | Application TTN, décodeur de payload, intégration MQTT et gestion des accès. |
| Base de données | Historique | Stockage des mesures horodatées, alarmes et interventions. |
| Dashboard | Supervision | Par exemple Node-RED et Grafana ou application web équivalente. |
| Analyse / IA | Détection et prévision | Règles de seuil dans un premier temps ; expérimentation IA si données suffisantes. |

*Page 8/11 — Session 2027*

---

## 7. Organisation du travail et répartition des tâches

La répartition ci-dessous constitue une proposition pour une équipe de quatre étudiants. Les tâches peuvent être ajustées en fonction des compétences, des matériels disponibles et des contrats individuels.

| Pôle / candidat | Compétences mobilisées | Travaux à réaliser | Livrables / preuves |
| :--- | :--- | :--- | :--- |
| 1 - Systèmes embarqués et pilotage | Programmation C/C++, ESP32, acquisition, automatismes | Développer le programme ESP32 ; piloter azimut et élévation ; lire les capteurs ; gérer les fins de course, défauts et états ; définir le format des données. | Code commenté, schéma de câblage, essais de mouvements, tableau des états et erreurs. |
| 2 - Réseaux et LoRaWAN | Réseaux IP, LoRaWAN, TTN, MQTT, cybersécurité | Configurer les équipements TTN ; définir les identifiants ; mettre au point les trames ; configurer le décodage et l'intégration MQTT ; tester la réception et la sécurité des échanges. | Dossier de configuration, diagramme de flux, exemples de trames, tests de communication. |
| 3 - Serveur et base de données | Linux, Raspberry Pi, services, bases de données, scripts | Installer et configurer les services locaux ; recevoir les messages MQTT ; structurer et historiser les données ; gérer les identifiants de plusieurs poteaux ; sauvegarder les données. | Architecture serveur, modèle de données, scripts/services, requêtes et tests d'historisation. |
| 4 - Supervision et analyse | Développement web, visualisation, traitement de données | Créer le dashboard multi-poteaux ; afficher GPS, orientation, énergie et alertes ; produire les historiques ; mettre en œuvre des règles d'anomalie puis une expérimentation IA. | Dashboard opérationnel, vues et courbes, scénarios d'alerte, bilan de l'analyse. |

## 8. Données à transmettre et modèle de messages

Chaque message doit comporter au minimum un identifiant de poteau et les mesures utiles au suivi. Le format définitif sera adapté à la taille maximale des payloads autorisée par le réseau et au rythme d'émission retenu.

| Champ proposé | Description | Exemple / unité |
| :--- | :--- | :--- |
| pole_id | Identifiant unique du poteau | OPT-001 |
| timestamp | Date/heure de mesure ou horodatage côté serveur | UTC |
| latitude/longitude | Position GPS | degrés décimaux |
| azimuth / elevation | Orientation des axes | degrés |
| panel_voltage | Tension du panneau | V |
| panel_current/power | Courant et puissance si mesurés | A / W |
| battery_voltage/level | Tension et estimation d'état de batterie | V / % |
| motor_state | État des motorisations | repos / mouvement / défaut |
| system_state | État global | OK / alerte / défaut |
| rssi/snr | Indicateurs radio lorsqu'ils sont disponibles | dBm / dB |
| error code | Code d'événement ou de défaut | entier ou code court |

Les données détaillées peuvent être réparties sur plusieurs messages si nécessaire. Les informations peu variables (identité, coordonnées GPS) ne doivent pas nécessairement être retransmises à chaque mesure. Le décodeur TTN devra convertir les payloads en données exploitables par l'application.

*Page 9/11 — Session 2027*

---

## 9. Délais et jalons prévisionnels

| Phase | Travaux | Jalon / livrable |
| :--- | :--- | :--- |
| 1 - Analyse | Étude du besoin, architecture, choix des composants, risques et répartition des tâches. | Cahier des charges validé et diagrammes. |
| 2 - Prototype mécanique et énergie | Montage du support, choix des moteurs, alimentation, batterie et mesures. | Sous-ensemble mécanique/énergétique testé. |
| 3 - Embarqué | Développement ESP32, capteurs, commandes, sécurités et format de données. | Poteau pilotable localement. |
| 4 - Communication | Configuration LoRaWAN, TTN, passerelle et MQTT. | Trames reçues et décodées. |
| 5 - Serveur et supervision | Base de données, collecte, dashboard et gestion multi-poteaux. | Supervision opérationnelle. |
| 6 - Analyse et validation | Historique, alertes, scénarios de défaut, analyse prédictive exploratoire et tests complets. | Dossier de validation et démonstration finale. |

Les dates précises, les durées et les responsables devront être complétés dans le planning de l'équipe en fonction du calendrier.

## 10. Livrables attendus

- Dossier d'analyse du besoin et cahier des charges fonctionnel.
- Schéma d'architecture général et diagrammes de déploiement / flux de données.
- Schémas électriques, plans de câblage et nomenclature du matériel.
- Programmes sources ESP32 et scripts ou services Raspberry Pi.
- Configuration documentée de TTN, du décodeur de payload et des échanges MQTT, sans divulgation des clés secrètes.
- Modèle de base de données et procédure de sauvegarde.
- Tableau de bord de supervision multi-poteaux.
- Scénarios de tests, résultats mesurés, anomalies rencontrées et corrections.
- Documentation d'installation, d'exploitation et de maintenance.
- Bilan individuel précisant les tâches réalisées et les compétences mobilisées.

## 11. Contrats de tâches de chaque étudiant (Fichier Excel)

## 12. Limites, points à arbitrer et perspectives

Le projet est ambitieux. Pour garantir un résultat démontrable dans le temps imparti, il est recommandé de distinguer un socle obligatoire et des extensions.

| Socle indispensable | Extensions possibles |
| :--- | :--- |
| Un poteau prototype ; deux axes pilotés ; mesures électriques essentielles ; identification ; transmission TTN/MQTT ; dashboard ; historique ; alertes simples. | Deuxième poteau réel ou simulé ; carte GPS ; comparaison de rendement ; commande distante sécurisée ; analyse IA sur historique ; prévision de maintenance ; notifications e-mail/SMS. |

Les points suivants devront être arrêtés au lancement : stratégie de suivi solaire (calcul astronomique ou capteurs de luminosité), nombre exact d'ESP32, type de moteurs et couple, dimensionnement mécanique au vent, choix de la batterie, architecture exacte de la passerelle LoRaWAN, fréquence des transmissions, technologie de base de données et périmètre réaliste de l'IA.

La maintenance prédictive ne pourra être évaluée sérieusement qu'avec des données suffisantes. À défaut d'un historique réel, les étudiants pourront réaliser une démonstration de détection d'anomalies à partir de scénarios simulés, en précisant clairement cette limite.

*Page 10/11 — Session 2027*

---

## Avis de la commission

- Le contexte du projet est bien défini.
  ☐ OUI ☐ A reprendre
- Le cahier des charges est suffisant :
  ☐ OUI ☐ À reprendre
- Les besoins du demandeur sont clairement exprimés :
  ☐ OUI ☐ À reprendre
- Les contraintes techniques et économiques sont précisées :
  ☐ OUI ☐ NON :
- Les ressources sont précisées :
  ☐ OUI ☐ NON :
- L'énoncé des tâches à réaliser par chaque candidat est suffisamment complet et précis, les délais sont précisés et cohérents :
  ☐ OUI ☐ À reprendre
- Le contrat de tâches de chaque candidat est cohérent, toutes les compétences sont évaluables :
  ☐ OUI ☐ À reprendre

**Le dossier technique présenté est :**
- ☐ Validé
- ☐ NON Validé
- ☐ Validé avec remarques :

**Date :**

**Les membres de la commission :**

| Nom | Prénom | Etablissement | Signature |
| :--- | :--- | :--- | :--- |
| | | | |
| | | | |
| | | | |

**Le président de la commission**

*Page 11/11 — Session 2027*
