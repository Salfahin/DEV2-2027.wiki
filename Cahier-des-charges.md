---
creation-date: 2026-10-27
---
# Template — Cahier des charges

*Dans ce template, seuls les titres sont à conserver : supprimez les explications et les exemples avant d'y ajouter le contenu propre à votre projet*

*Bien que divers exemples dans différents domaines sont présentés dans ce document, l'exemple principal utilisé concerne un système de prise de rendez-vous dans un cabinet médical.*  

*Ce template a été rédigé le 27/09/2026 par V. Van den Schrieck dans sa version initiale, et corrigé/amélioré par interaction avec l'outil IA Claude Opus 5.5. (Moyen) le même jour (détection des incohérences et typos + diverses suggestions dont l'usage d'une convention d'identification)

# Informations sur le document

- Titre
- Auteurs
- Historique : dates des différentes versions, et modifications apportées à chaque version
- Date de validation par le client
- ...

## Conventions d'identification

Chaque élément du cahier des charges reçoit un identifiant unique. Ces identifiants permettent d'y faire référence partout : dans le document lui-même, dans les diagrammes UML, les tests, les issues GitHub et lors de la recette.

| Élément | Format | Exemple |
| --- | --- | --- |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |

# 1. Contexte

Objectif de cette section : avoir rapidement en tête les éléments et enjeux principaux permettant de comprendre le reste du document.

## 1.1. Présentation du client / de l'entreprise

- Présentation du client
- Présentation de son contexte métier et de ses enjeux

## 1.2. Présentation du projet

- Problématique à solutionner : quelle est la situation actuelle, et quels problèmes pose-t-elle ?
- Présentation des parties prenantes (client, prestataires, ...)
- Présentation des grandes lignes du projet

## 1.3. Objectifs du projet

- Ce que le projet permet concrètement de résoudre. Chaque objectif doit être mesurable.
- Plus-value de la réalisation : qu'est-ce que le client va gagner avec ce projet ? Idéalement quantifiable.
- Risques en cas de non-réalisation, alternatives possibles.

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

Indiquez ici les éléments qui sont imposés dans le projet : des contraintes internes ou externes qui limitent ou imposent des choix techniques (ex : choix d'un langage de programmation, intégration à une base de données existante), ou qui auront un impact sur le déroulement du projet (ex : délai, contraintes de confidentialité, ...). Les contraintes peuvent également être réglementaires ou législatives (ex : RGPD, documentation aux normes ISO en vigueur, ...).

Attention : une technologie ne figure ici que si elle est **réellement imposée** par le client ou par l'environnement. Sinon, c'est un choix de conception, qui n'a pas sa place dans le cahier des charges.

# 5. Budget

Quel est le budget (éventuellement en heures de travail) prévu pour ce projet ?

# 6. Livrables et planning

## 6.1. Livrables

Ce qui sera remis au client : application, code source, documentation utilisateur, package installable, ...

## 6.2. Échéances

Les différentes échéances intermédiaires et finales du projet, sous forme d'un calendrier ou d'un diagramme de type Gantt.

## 6.3. Retours vers le client

Les moments prévus pour les démos et les échanges avec le client afin d'obtenir son feedback.

# 7. Validation du projet

Sur quelles bases le client acceptera-t-il la livraison ?

- Qui effectue la validation (recette), et à quel(s) moment(s) (MVP, versions intermédiaires, version finale) ?
- Sur quelle base : (ex : les critères d'acceptation de la section 3, ou une version plus complète définie dans un autre document annexe, ou ...) 
- Comment les anomalies sont-elles signalées et suivies ? Elles doivent citer l'identifiant de l'exigence concernée (ex : EF-01.3).

# 8. Maintenance *(optionnel)*

Qui corrige les anomalies après la livraison, et pendant combien de temps ? Comment le client demande-t-il des évolutions ? Comment cela est-il facturé? 

# 9. Questions ouvertes

Les points qui ne sont pas encore tranchés et qui doivent être clarifiés avec le client. Pour chaque question : à qui la poser, et quelles parties du document seront impactées par la réponse.

Mieux vaut une question ouverte clairement identifiée qu'une supposition présentée comme une exigence.

# 10. Glossaire

Les termes métier et les abréviations utilisés dans le document, avec leur définition.

# Annexes

Maquettes détaillées, exemples de données, schémas, comptes rendus ou transcripts des échanges avec le client, ...