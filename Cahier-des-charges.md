---
creation-date: 2026-10-27
---
# Cahier des charges — Gestion du tournoi de tennis de table du TTC Les Raquettes du Bois

  

  

# Informations sur le document

  

- Titre : Cahier des charges — Gestion du tournoi de tennis de table du TTC Les Raquettes du Bois

- Auteurs : Groupe 2TL2-5

- Date de validation par le client : *En attente de validation par M. Delvaux*

| **Version** | **Date** | **Modification** |
| --- | --- | --- |
| 1.0 | 29/10/2026 | Première version suite à l'entretien avec le client |


  

## Conventions d'identification

  

Chaque élément du cahier des charges reçoit un identifiant unique. Ces identifiants permettent d'y faire référence partout : dans le document lui-même, dans les diagrammes UML, les tests, les issues GitHub et lors de la recette.

  

| Élément | Format | Exemple |
| --- | --- | --- |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |
| Question ouverte | Q-xx | Q-05 |


# 1. Contexte

  

## 1.1. Présentation du client / de l'entreprise

  

L'Open de la Saint-Nicolas est un tournoi de tennis de table organisé par le TTC Les Raquettes du Bois situé à Ottignies. La gestion entière du tournoi est orchestrée par le directeur M. Delvaux accompagné de deux membres du comité. La compétition accueille, au début du mois de décembre, une centaine de joueurs venus de toute la province. Elle démarre avec des poules le matin et se termine par une phase à élimination directe l'après-midi.

  
  

## 1.2. Présentation du projet

  

**Situation actuelle.** L'organisation et la coordination du tournoi sont assurées par M. Delvaux (gestion des inscriptions, tirage des poules et préparation des feuilles de match) aidé de deux membres du comité le jour J pour la table de marque. Cette organisation repose sur des fichiers Excel conçus en interne et fait face à plusieurs contraintes :

- La fiabilité et le risque d'erreur : Le fichier Excel actuel manque de stabilité et génère parfois des erreurs dans le calcul des classements de poules. Avec une centaine de joueurs répartis en poules le matin suivi du tableau à élimination directe l'après-midi, la moindre erreur fausse l'ensemble du tournoi et entraîne des contestations.

- La gestion du temps et la capacité d'accueil : Le tournoi est soumis à une contrainte horaire stricte avec une mise à disposition de la salle limitée de 9 h à 20 h. L'infrastructure disponible est fixée par convention à 12 tables, et le règlement du tournoi impose exclusivement des matchs en simple (soit une capacité maximale de 24 joueurs en simultané, avec un arbitre par table). Cette limite d'équipements impose une rotation continue et sans temps mort des rencontres pour faire passer l'ensemble des matchs dans la journée.

  

**Parties prenantes.**

| **Partie prenante** | **Rôle** |
|---|---|
| **M. Delvaux (Coordonnateur & Client principal)** | Responsable de la préparation globale, des inscriptions, de la constitution des poules et de l'édition des feuilles de match. Il est le commanditaire direct de la solution informatique.|
| **Les membres du comité (Bénévoles à la table de marque)** | Deux personnes chargées d'encoder les scores en direct le jour J et de gérer les appels des joueurs sur place. |
| **L'équipe informatique** | Prestataires. Réalise l'application |
| **Les participants** | Environ 100 joueurs qui s'affrontent lors de la compétition et qui consultent l'affichage des résultats et des classements de poules/tableaux. |
| **La Fédération provinciale** | Récupère les résultats officiels des matchs (numéros de licence des deux joueurs et score) pour la mise à jour des classements fédéraux individuels. |

  

**Grandes lignes du projet.** Une application web qui gère entièrement le tournoi, de l'inscription aux résultats.

  

## 1.3. Objectifs du projet

  

1. Automatiser la gestion intégrale de la compétition: de la gestion des inscriptions à la constitution des poules.

2. Assurer la fiabilité du calcul des classements, en particulier pour la gestion complexe des cas de départage où le système actuel sous Excel fait défaut.

3. Simplifier l'édition opérationnelle: impression des feuilles de match, encodage des scores et génération propre du tableau final à élimination directe.

  

**Plus-value attendue.** Élimination des erreurs de classement et des contestations le jour du tournoi ; gain de temps pour l'organisateur en évitant les vérifications nocturnes précédant la compétition ; suppression du travail de recopie manuelle des résultats destinés à la fédération provinciale (plusieurs heures économisées après l'événement).

  

**Risques en cas de non-réalisation, alternatives.** Persistance des dysfonctionnements du fichier Excel actuel et risque permanent d'erreurs de classement le jour J ; maintien de la vérification manuelle éprouvante la nuit précédant la compétition. L'alternative consisterait à poursuivre avec l'outil Excel et ses problèmes de stabilité, au détriment de la fiabilité de l'événement.

  
# 2. Description générale


## 2.1. Vue d'ensemble du produit et de son environnement

- Environnement cible : L'application est utilisée le jour du tournoi par M. Delvaux et ses deux collègues (la table de marque) depuis un ordinateur ou une tablette.
- Fonctionnement hors-ligne : L'application fonctionne entièrement en réseau local sur l'ordinateur de la table de marque. Aucune connexion Internet n'est requise le jour du tournoi pour garantir la fiabilité et s'affranchir des aléas de réseau dans le gymnase.
- Systèmes existants / Interfaces :	
   1. Importation des données : Capacité d'importer la liste des inscrits depuis un fichier bureautique (Excel ou CSV) fourni en amont.
   2. Affichage public : Mise à disposition d'une page d'affichage local destinée à être projetée sur un moniteur, un écran de télévision ou un vidéoprojecteur dans la salle pour que les participants suivent les poules et les résultats en temps réel.



## 2.2. Profils utilisateurs (acteurs)

- Juge-arbitre / Table de marque (M. Delvaux et ses collègues) :

 1. Qui ils sont : Les organisateurs bénévoles de la compétition. Ce sont les seuls utilisateurs habilités à manipuler l'application.

 2. Attentes : Rapidité d'exécution, calcul automatique sans erreur des classements, gestion fluide des scores et des tableaux sous forte pression temporelle.

 3. Niveau informatique : Familiarité bureautique classique.

 4. Contraintes : Forte intensité le jour J, besoin d'une interface claire et tolérante aux erreurs.

 5. (Note : Les joueurs et les spectateurs consultent les résultats sur les affichages physiques ou l'écran de la salle, mais n'ont aucun accès direct à l'application).



## 2.3. Périmètre

| **Inclu** | **Exclu** |
|---|---|
| La gestion des inscriptions et l'émargement des joueurs intégrant le contrôle du paiement sur place (tarif de 8 € par tableau) : le système permet d'identifier clairement les joueurs en situation d'impayé bloquant leur participation et d'isoler cette liste. | L'accès direct à l'application par les joueurs ou les spectateurs (usage strictement interne à la table de marque). |
| La génération et la gestion des poules (3 à 4 joueurs). | La gestion de la buvette et de la logistique matérielle (nombre physique de barrières ou de tables). |
| La saisie des scores de poules et le calcul automatique des classements (règles de départage). | L'historisation multi-années des tournois au sein d'une même base de données active. |
| La génération automatique du tableau final à élimination directe. |
| L'attribution et le suivi des tables de match. |
| L'affichage public des poules et des matchs via un écran local (sans dépendance Internet). |

•	Inclus :

o	La gestion des inscriptions et l'émargement des joueurs intégrant le contrôle du paiement sur place (tarif de 8 € par tableau) : le système permet d'identifier clairement les joueurs en situation d'impayé bloquant leur participation et d'isoler cette liste.

o	La génération et la gestion des poules (3 à 4 joueurs).

o	La saisie des scores de poules et le calcul automatique des classements (règles de départage).

o	La génération automatique du tableau final à élimination directe.

o	L'attribution et le suivi des tables de match.

o	L'affichage public des poules et des matchs via un écran local (sans dépendance Internet).

•	Exclus (Validé avec le client) :

o	L'accès direct à l'application par les joueurs ou les spectateurs (usage strictement interne à la table de marque).

o	La gestion de la buvette et de la logistique matérielle (nombre physique de barrières ou de tables).

o	L'historisation multi-années des tournois au sein d'une même base de données active.



## 2.4. Règles métier

•	RM-01 (Format et constitution des poules) : Les joueurs sont répartis par poules de 3 ou 4 joueurs. La constitution des poules n'est pas aléatoire : elle s'effectue via une méthode en serpentin basée sur les classements officiels des joueurs. Le système doit également veiller, dans la mesure du possible, à éviter de placer deux joueurs issus du même club dans une même poule.

•	RM-02 (Format des matchs) : Un match se dispute au meilleur des 5 sets (3 sets gagnants de 11 points).

•	RM-03 (Attribution des classements en poule) : Le classement dans une poule s'établit en comparant le nombre de victoires de chaque joueur (les points terrain ne sont pas pris en compte).

•	RM-04 (Règles de départage en poule) : En cas d'égalité de victoires entre plusieurs joueurs d'une même poule, le départage s'effectue selon le cas de figure :

1.	En cas d'égalité entre deux joueurs : La confrontation directe tranche immédiatement (le vainqueur du match opposant les deux joueurs est classé devant).

2.	En cas d'égalité entre trois joueurs ou plus : On isole uniquement les matchs joués entre les joueurs concernés par l'égalité, et l'on applique l'ordre suivant :

a.	Le rapport des sets (Sets gagnés / Sets perdus) dans les rencontres directes entre les joueurs à égalité.

b.	Le rapport des points (Points gagnés / Points perdus) dans les rencontres directes entre les joueurs à égalité.

c.	En cas d'égalité persistante, un tirage au sort est effectué par le juge-arbitre.


•	RM-05 (Qualification en tableau final) : Seuls les deux premiers de chaque poule sont qualifiés pour accéder au tableau à élimination directe.

•	RM-06 (Protection et placement dans le tableau final) : Les premiers de poule bénéficient du statut de têtes de série. De plus, le premier et le deuxième d'une même poule sont placés dans des moitiés opposées de l'arbre du tableau afin de ne pouvoir se retrouver qu'en finale.


## 2.5. Données




Cette section est le référentiel des informations gérées par le système. Chaque donnée est décrite **une seule fois** ici ; les fonctionnalités y font ensuite référence.

On décrit les informations telles que le client les voit, pas leur stockage technique : pas de tables, de types SQL ni de choix de base de données (cela relève de la conception).

Pour chaque donnée, préciser :

- son contenu (les informations qui la composent) et les règles qui s'y appliquent (unicité, champs facultatifs, formats) ;
- les volumes attendus ;
- son origine : saisie dans le système, ou reprise de données existantes (ex : un fichier Excel du client à importer) ;
- sa durée de conservation et son niveau de confidentialité ;
- les opérations permises : quel acteur, par quelle fonctionnalité. Nommez les opérations en termes métier : on *annule* une réservation, on *désactive* un compte, on *anonymise* des données personnelles... plutôt que de les « supprimer ».

*Exemple :*

> ***D-02 Rendez-vous*** *Contenu : date, heure, type de rendez-vous (voir RM-05),patient  concerné (D-01).* *Volume : environ 30 rendez-vous par jour.* *Conservation : 5 ans (obligation légale du cabinet médical).*
> 
> | *Opération* | *Acteur* | *Fonctionnalité* |
> | --- | --- | --- |
> | *Créer* | *Patient, secrétariat* | *F-01, F-04* |
> | *Consulter* | *Patient (ses rendez-vous), médecin, secrétariat* | *F-02, F-03* |
> | *Annuler* | *Patient (jusqu'à 24h avant), secrétariat* | *F-02, F-04* |
> | *Modifier* | *— (on annule puis on reprend un rendez-vous)* | *—* |

# 3. Exigences

Une exigence est une condition **précise et vérifiable** que le système doit satisfaire. Elle répond soit à un besoin fonctionnel (ce que le système fait), soit à un autre impératif (la manière dont il fonctionne : performances, fiabilité, ...).


## 3.1. Exigences fonctionnelles

Une fonctionnalité est un service offert à un acteur. Elle est découpée en exigences, chacune précise et testable. Les fonctionnalités et exigences font référence aux règles métier et aux données par leurs identifiants.

### Vue d'ensemble

Ce tableau reprend la liste de toutes les fonctionnalités, avec les intervenants concernés par chacune d'elle

| ID     | Fonctionnalité            | Acteur(s) | Priorité        |
| ------ | ------------------------- | --------- | --------------- |
| *F-01* | *Réserver un rendez-vous* | *Patient* | *Indispensable* |
| *F-02* | *...*                     | *...*     | *...*           |

Priorités : **indispensable**, **souhaitable**, **optionnelle** (si le temps le permet).


### Minimum Viable Product

Le Minimum Viable Product est la première itération du projet : elle doit contenir le minimum de fonctionnalités possibles permettant d'offrir une plus-value au client.  
Ce MVP doit permettre une première démo rapide au client et/ou aux utilisateurs afin de tester si le projet part dans la bonne direction.  Il s'agit en quelque sorte d'un prototype.  

Pour définir le MVP : Listez la ou les fonctionnalités (ID et descriptif court) qui vous paraissent les plus prioritaires en terme de "business value", tout en constituant un produit cohérent bien que minimal.  Justifiez ce choix.  

### F-01 — Nom de la fonctionnalité

**Acteur(s) :** *...* 

**Priorité :** *indispensable / souhaitable / optionnelle*

#### Description

*Exemple : le patient doit pouvoir réserver un rendez-vous, en indiquant le jour et l'heure sélectionnés et en indiquant la raison de ce rendez-vous parmi une liste (première consultation, suivi post-opératoire, consultation de contrôle : voir RM-05). Il doit également indiquer son nom et son adresse e-mail.*

#### Exigences

- *EF-01.1 Le système affiche au patient les créneaux disponibles.*
- *EF-01.2 Le système ne permet pas la réservation moins de deux heures avant le rendez-vous (RM-06).*
- *EF-01.3 Un patient ne peut avoir qu'un seul rendez-vous à venir (RM-07).*
- *EF-01.4 Le patient doit sélectionner un type de rendez-vous pour pouvoir valider la réservation.*
- *EF-01.5 Le patient doit indiquer son nom et son adresse e-mail.*
- *...*

#### Critères d'acceptation

Les critères d'acceptation décrivent comment on vérifiera que les exigences sont satisfaites. Ils serviront lors de la vérification du projet par le client (phase de recette). Chaque critère décrit une situation concrète et le résultat attendu.

**Au minimum un critère par exigence des fonctionnalités indispensables.** Pensez aux cas limites : que se passe-t-il exactement à la frontière d'une règle ?

- *EF-01.2 : L'utilisateur souhaite prendre rendez-vous en urgence, pour le jour même. Il est 10h00. Deux créneaux sont libres : un à 11h00 et un à 17h00. Seul le créneau de 17h00 est réservable par l'utilisateur.*
- *EF-01.3 : Un patient qui a déjà un rendez-vous à venir tente d'en réserver un second : la réservation est refusée, avec un message qui lui indique son rendez-vous existant.*
- *...*

#### Données impliquées

Indique les données du référentiel (section 2.5) utilisées par la fonctionnalité, et l'opération effectuée.

*Exemple : la fonctionnalité F-01 *
- *consulte l'agenda du médecin (D-03) : rendez-vous déjà encodés et indisponibilités ;*
- *crée un rendez-vous (D-02) ;*
- *crée ou met à jour la fiche patient (D-01) : nom et adresse e-mail.*

#### Maquettes

Éventuellement, maquettes des écrans d'encodage ou d'affichage. Elles illustrent le besoin ; elles n'imposent pas le design final, sauf accord explicite du client.

### F-02 — Nom de la fonctionnalité

**Acteur(s) :** **Priorité :**

#### Description

#### Exigences

#### Critères d'acceptation

#### Données impliquées

#### Maquettes

## 3.2. Exigences non fonctionnelles

Les exigences non fonctionnelles précisent la manière dont le système doit fonctionner, en termes de critères de qualité et de performances, indépendamment des fonctionnalités métier. Aspects couverts : sécurité, performance, disponibilité, maintenabilité, ergonomie, accessibilité, compatibilité...

Les exigences non fonctionnelles doivent être précises et vérifiables. Leur formulation doit être non ambiguë et mesurable.

*Exemples d'exigences non fonctionnelles claires :*

- *ENF-xx Le système doit avoir un SLA de 99 % (être disponible 99 % du temps).*
- *ENF-xx Toutes les fonctionnalités du MVP doivent être utilisables avec un lecteur d'écran (utilisateurs non-voyants).*
- *ENF-xx La page d'accueil doit être chargée en moins d'une seconde pour 99 % des requêtes.*
- *ENF-xx Le système doit tourner sur une machine disposant de 2 Go de mémoire vive.*

*Exemples d'exigences non fonctionnelles floues :*

- *ENF-xx Le système doit être rapide et fiable.*
- *ENF-xxLe système doit tourner sur les navigateurs modernes.*

Les exigences non fonctionnelles doivent également pouvoir être vérifiées. Pour chacune, indiquez comment.  Par exemple : 

| ID | Exigence | Vérification |
| --- | --- | --- |
| *ENF-03* | *Page d'accueil chargée en moins d'une seconde* | *Mesure du temps de chargement sur 100 requêtes, avec la connexion du client* |

# 4. Contraintes
 
- **Règlement du tournoi.** Le règlement du club (douze pages, dont les articles 5 et 7 cités lors de l'entretien) fait foi : l'outil applique le règlement tel qu'il est écrit et n'invente aucune règle. Le client ne transmet pas le règlement complet : les points sont clarifiés par questions précises, et chaque clarification est consignée en annexe et rattachée à la règle métier concernée.
- **Format de la fédération provinciale.** Les résultats transmis à la fédération doivent comporter, pour chaque match, les numéros de licence des deux joueurs et le score final set par set. Le modèle exact du formulaire sera fourni par le client.
- **Protection des données personnelles (RGPD).** Le système traite des données personnelles (nom, prénom, numéro de licence, club, classement). Leur accès est limité au comité (3 personnes) ; l'écran d'affichage destiné aux joueurs ne montre que les informations nécessaires (noms, tables). La durée de conservation reste à définir.
- **Utilisateurs non informaticiens.** Les deux bénévoles (Jacques et René) ne sont pas informaticiens : l'outil doit être utilisable sans formation technique, avec des étapes claires et une interface sobre, sans couleurs ni éléments superflus.
- **Répartition des droits au sein du comité.** Seul le président (Marc Delvaux) peut changer un joueur de poule ou modifier le tableau final ; les deux bénévoles encodent et corrigent les scores et vérifient les paiements. Toute modification est tracée avec son auteur et l'heure.
- **Exploitation en direct, sur une seule journée.** L'Open se déroule en une journée (installation à 8h30, fin vers 19h-20h) : l'outil doit rester disponible pendant toute la journée et ne perdre aucune donnée encodée. Aucune maintenance n'est possible pendant le tournoi.
- **Échéance fixe.** L'outil doit être livré, testé et validé avant l'Open de la Saint-Nicolas (date exacte à confirmer) : cette date ne peut pas être déplacée.
- **Disponibilité du client.** Le client souhaite tester chaque version « sur des cas réels » et vérifier chaque détail avant de valider : sa disponibilité pour les démos et la recette conditionne le planning.
- **Technologies.** Aucune technologie (langage, base de données, hébergement) n'a été imposée par le client lors de l'entretien : ces choix relèvent de la conception. L'exercice nécessité néanmoins l'usage de Python comme langage de programmation
 
# 5. Budget
 
Le budget n'a pas été abordé lors de l'entretien avec le client.
Il sera approximé par rapport aux heures convenues par l'équipe de développement.
 
| Lot | Contenu | Heures prévues |
| --- | --- | --- |
| Analyse et conception | Cahier des charges, modélisation, maquettes | [à compléter] |
| MVP | Inscriptions, paiements, poules, scores, classements, journal | [à compléter] |
| Version intermédiaire | Pilotage des matchs, abandons, tableau final, vue d'ensemble | [à compléter] |
| Version finale | Écran d'affichage, document fédération, documentation utilisateur | [à compléter] |
| Tests et recette | Tests sur cas réels, correction des anomalies, tournoi test | [à compléter] |
| Gestion de projet | Réunions, démos, suivi | — | [à compléter] |
 
Les fonctionnalités de priorité « souhaitable » sont les premières à être sacrifiées en cas de dépassement du budget.
 
# 6. Livrables et planning
 
## 6.1. Livrables
 
- L'application de gestion de tournoi, installée et prête à l'emploi.
- Le code source, avec les instructions d'installation et de configuration.
- La documentation utilisateur : guide pas à pas, rédigé pour des non-informaticiens (Jacques et René), couvrant les tâches du jour du tournoi (encoder un joueur, suivre les paiements, encoder et corriger un score, déclarer un abandon, générer le document pour la fédération).
- Le document type destiné à la fédération, généré par l'application.
- Le jeu de données de test et le cahier de recette, utilisés pour la validation.
 
## 6.2. Échéances
 
Les dates sont à fixer en remontant depuis la date du tournoi de la Saint-Nicolas.
 
| Jalon | Contenu | Date |
| --- | --- | --- |
| J0 — Validation du cahier des charges | Validation écrite par le client, questions ouvertes critiques tranchées | [à définir] |
| J1 — MVP | démo au client | [à définir] |
| J2 — Version intermédiaire | démo et test sur cas réels | [à définir] |
| J3 — Version finale | documentation utilisateur | [à définir] |
| J4 — Recette finale | Validation par le client | [à définir] |
| J5 — Tournoi test | Simulation d'une journée avec le comité, avant l'Open | [à définir] |
| J6 — Open de la Saint-Nicolas | Mise en service le jour du tournoi | [date à confirmer] |
 
## 6.3. Retours vers le client
 
- **Après la rédaction du cahier des charges (J0)** : relecture et validation par Marc Delvaux, avec les questions ouvertes de la section 9.
- **Démo du MVP (J1)** : le client teste la phase de poules sur des cas réels (classements, départages à trois joueurs ou plus) et confirme la direction du projet.
- **Démo de la version intermédiaire (J2)** : test des abandons, du tableau final et de la vue d'ensemble sur des cas réels fournis par le client.
- **Test d'utilisabilité avec Jacques et René** : chaque bénévole réalise seul les tâches courantes, sans aide, pour valider la simplicité de l'interface.
- **Recette finale (J4) et tournoi test (J5)** : validation.
- **Clarifications du règlement** : au fil de l'eau, par questions précises adressées à Marc Delvaux ; les réponses sont consignées en annexe et rattachées aux règles métier concernées.
 
# 7. Validation du projet
 
- **Qui valide et quand.** La validation est prononcée par Marc Delvaux, président du club et seul décideur. Jacques et René participent aux tests d'utilisabilité. La recette est réalisée en trois étapes : MVP (J1, fonctionnalités du MVP), version intermédiaire (J2) et version finale (J4, toutes les fonctionnalités indispensables puis souhaitables).
- **Sur quelle base.** La validation s'appuie sur :
  - les critères d'acceptation, au minimum un par exigence des fonctionnalités indispensables ;
  - la vérification des exigences non fonctionnelles, selon les modalités indiquées dans le tableau ;
  - des cas réels fournis par le client (par exemple les résultats d'un tournoi précédent) : les classements, abandons et tableaux calculés par l'outil sont comparés au règlement, en particulier le départage à trois joueurs ou plus , les abandons et la construction du tableau final.
- **Conditions d'acceptation.** La version finale est acceptée lorsque tous les critères d'acceptation des fonctionnalités indispensables sont satisfaits et qu'aucune anomalie bloquante ou majeure n'est ouverte. Les anomalies mineures restantes sont listées et planifiées.

# 8. Maintenance *(optionnel)*

L'équipe informatique s'occupe de corriger toutes les anomalies non conformes au cahier des charges signalées jusqu'à la défense du projet en janvier. 
  
# 9. Questions ouvertes

| **ID** | **Question** | **À qui** | **Éléments impactés** | **Statut** |
|---|---|---|---|---|

# 10. Glossaire

# Annexes
