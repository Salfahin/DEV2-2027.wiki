---
creation-date: 2026-10-27
---

# Cahier des charges — Gestion du tournoi de tennis de table du TTC Les Raquettes du Bois
 
# Informations sur le document
 
- **Titre :** Cahier des charges — Gestion du tournoi de tennis de table du TTC Les Raquettes du Bois
- **Auteurs :** Groupe 2TL2-5
- **Date de validation par le client :** en attente de validation par Marc Delvaux
 
| **Version** | **Date** | **Modification** |
| --- | --- | --- |
| 1.0 | 29/10/2026 | Première version suite à l’entretien avec le client |
| 2.0 | [à compléter] | Refonte de la liste des fonctionnalités (F-01 à F-15) et des tableaux d’opérations sur les données |
| 3.0 | 07/12/2026 | Refonte complète : contexte, acteurs, règles métier (ajout de RM-07 à RM-10), données (ajout de D-04 à D-06), fonctionnalités (ajout de F-16 à F-19) avec exigences et critères d’acceptation, exigences non fonctionnelles, contraintes, budget, planning, validation, maintenance, questions ouvertes, glossaire. Les identifiants des versions précédentes (RM-01 à RM-06, D-01 à D-03, F-01 à F-15) sont conservés. |
 
## Déclaration d’usage de l’IA
 
- **Outil et modèle :** Claude Sonnet 5.5 (Anthropic), via claude.ai.
- **Étapes concernées :** relecture critique des versions précédentes du cahier des charges ; rédaction de la version 3.0 à partir de la version 2.0, de la transcription de l’entretien avec le client, du template du cours et des modalités du projet.
- **Ce que l’IA a produit :** restructuration du document, rédaction des données et fonctionnalités complémentaires, des exigences et des critères d’acceptation, des questions ouvertes et du glossaire, correction de l’orthographe et de la typographie.
- **Sources des informations :** les informations factuelles proviennent de la version 2.0 et de l’entretien avec le client. Les exemples chiffrés des critères d’acceptation ont été construits par l’IA. Ce que ces sources ne permettaient pas de trancher figure dans la section 9 (questions ouvertes) et n’a pas été supposé.
- **Autres usages de l’IA sur les versions 1.0 et 2.0 :** [à compléter par le groupe]
- **Vérification par l’équipe :** [à compléter par le groupe : relecture effectuée, corrections apportées]
- **Apport et coût de cet usage (analyse réflexive) :** [à compléter par le groupe]
 
## Conventions d’identification
 
Chaque élément du cahier des charges reçoit un identifiant unique. Ces identifiants permettent d’y faire référence partout : dans le document lui-même, dans les diagrammes UML, les tests, les issues GitHub et lors de la recette. Un identifiant, une fois attribué, n’est jamais modifié ni réutilisé : les nouveaux éléments reçoivent le numéro suivant.
 
| Élément | Format | Exemple |
| --- | --- | --- |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |
| Question ouverte | Q-xx | Q-05 |
| Livrable | L-xx | L-02 |
| Jalon | Jx | J1 |
 
# 1. Contexte
 
## 1.1. Présentation du client / de l’entreprise
 
Le TTC Les Raquettes du Bois est un club de tennis de table situé à Ottignies. Il compte une soixantaine de membres. Son comité est composé de trois personnes : Marc Delvaux, président bénévole, et deux membres du comité, Jacques et René.
 
Le club organise l’Open de la Saint-Nicolas, un tournoi qui réunit, au début du mois de décembre, une centaine de joueurs venus de toute la province. Le tournoi se déroule sur une journée complète : les joueurs, répartis sur quatre tableaux (voir Q-01), disputent des poules le matin, puis un tableau final à élimination directe l’après-midi.
 
L’organisation (inscriptions, poules, feuilles de match) est assurée par Marc Delvaux. Le jour du tournoi, Jacques et René tiennent la table de marque.
 
Pour le club, deux enjeux dominent cette journée : la fiabilité des classements et des scores, et le respect du créneau de salle (de 9 h à 20 h).
 
## 1.2. Présentation du projet
 
**Situation actuelle.** Marc Delvaux prépare le tournoi avec des fichiers Excel conçus en interne (macros comprises) : inscriptions, tirage des poules et préparation des feuilles de match. Le jour J, deux membres du comité tiennent la table de marque : ils encodent les scores en direct et gèrent les joueurs sur place. Cette organisation pose trois problèmes :
 
- **La fiabilité.** Le fichier Excel plante parfois et commet des erreurs dans le calcul des classements de poule, en particulier dans les cas de départage. Avec une centaine de joueurs, la moindre erreur de classement ou de score fausse toute la journée et entraîne des contestations. Marc Delvaux passe aujourd’hui la nuit précédant le tournoi à tout vérifier.
- **Le temps et la capacité d’accueil.** La salle n’est mise à disposition que de 9 h à 20 h. Le club dispose, par convention avec la salle, de 12 tables, et le tournoi ne comporte que des matchs en simple, avec un arbitre par table : au plus 12 matchs (24 joueurs) se jouent donc en même temps. Tous les matchs doivent tenir dans ce créneau, ce qui impose une rotation continue des tables.
- **La transmission des résultats.** Après le tournoi, Marc Delvaux recopie à la main les résultats pour la fédération provinciale (pour chaque match, les numéros de licence des deux joueurs et le score) : une corvée de plusieurs heures.
 
**Parties prenantes.**
 
| **Partie prenante** | **Rôle** |
| --- | --- |
| **Marc Delvaux** (président du club, coordonnateur du tournoi) | Client principal et commanditaire de la solution. Responsable de la préparation globale : inscriptions, constitution des poules, feuilles de match. Valide le cahier des charges et la recette. |
| **Jacques et René** (membres du comité, bénévoles à la table de marque) | Encodent les scores en direct le jour J et gèrent les appels des joueurs sur place. Utilisateurs de l’application. |
| **Le Groupe 2TL2-5** (équipe informatique) | Prestataire. Réalise l’application. |
| **Les participants** | Environ 100 joueurs qui s’affrontent lors du tournoi et qui consultent l’affichage des résultats et des classements. |
| **Les arbitres** | Un arbitre par table. Leur rôle éventuel vis-à-vis de l’outil est à préciser (Q-14). |
| **La fédération provinciale** | Récupère les résultats officiels des matchs (numéros de licence des deux joueurs et score) pour la mise à jour des classements fédéraux individuels. |
 
**Grandes lignes du projet.** Une application qui accompagne l’organisateur de l’inscription des joueurs à la transmission des résultats à la fédération : inscriptions, poules, feuilles de match, saisie des scores, classements, tableau final, affichage des résultats dans la salle et export des résultats.
 
## 1.3. Objectifs du projet
 
1. **Fiabiliser les classements.** L’outil calcule sans erreur les classements de poule, départages compris. *Critère :* sur les cas réels fournis par le client, 100 % des classements calculés sont conformes au règlement (recette, section 7).
2. **Supprimer la vérification manuelle de la veille.** L’organisateur n’a plus à contrôler à la main les poules et les classements. *Critère :* confirmé par le client lors du tournoi test (J5).
3. **Couvrir la préparation et le suivi du tournoi.** Inscriptions, poules, feuilles de match imprimées, encodage des scores et tableau final à élimination directe sont gérés par l’outil. *Critère :* toutes les fonctionnalités indispensables (section 3.1) sont validées en recette.
4. **Faire tenir tous les matchs dans le créneau de 9 h à 20 h.** L’outil permet de suivre l’occupation des 12 tables (F-07). *Critère :* vérifié lors du tournoi test (J5).
5. **Supprimer la recopie manuelle des résultats pour la fédération.** L’outil génère le document destiné à la fédération (F-14). *Critère :* pour chaque match terminé, le document contient les numéros de licence des deux joueurs et le score, conformément au modèle fourni par le client.
 
**Plus-value attendue.** Élimination des erreurs de classement et des contestations le jour du tournoi ; gain de temps pour l’organisateur, qui n’a plus à effectuer les vérifications de la veille ; suppression de la recopie manuelle des résultats destinés à la fédération provinciale (plusieurs heures économisées après l’événement).
 
**Risques en cas de non-réalisation, alternatives.** Les dysfonctionnements du fichier Excel actuel persistent et le risque d’erreur de classement le jour du tournoi demeure ; la vérification manuelle de la nuit précédente se poursuit. Le client a cherché des logiciels de gestion de tournoi : il en existe de génériques, mais aucun ne correspond exactement à son règlement, notamment pour les cas de départage en poule. L’alternative consiste donc à poursuivre avec Excel et ses macros, au détriment de la fiabilité de l’événement.
 
# 2. Description générale
 
## 2.1. Vue d’ensemble du produit et de son environnement
 
- **Environnement cible.** L’application est utilisée le jour du tournoi par les membres du comité, à la table de marque, sur un ordinateur : le client ne souhaite ni tablette ni téléphone. Le matériel disponible est à confirmer (Q-18).
- **Fonctionnement hors ligne.** L’application fonctionne sur l’ordinateur de la table de marque, sans connexion Internet, afin de garantir la fiabilité et de s’affranchir des aléas de réseau dans la salle.
- **Systèmes existants et interfaces :**
  1. **Fichiers Excel du club (entrée).** La liste des inscrits est fournie en amont sous forme de fichier Excel ou CSV et importée dans l’application (F-01). L’application remplace le fichier Excel actuel de gestion du tournoi.
  2. **Fédération provinciale (sortie).** Les résultats lui sont transmis à la fin du tournoi (F-14). Le format exact est à préciser (Q-12).
  3. **Équipements de la salle.** Un moniteur, un écran de télévision ou un vidéoprojecteur sert à l’affichage des résultats (F-13) et une imprimante à l’édition des feuilles de match (F-16). Leur disponibilité est à confirmer (Q-18).
 
## 2.2. Profils utilisateurs (acteurs)
 
**Président (Marc Delvaux)**
 
- *Qui il est :* président bénévole du club et coordonnateur du tournoi. Il prépare les inscriptions, les poules et les feuilles de match. Il valide le cahier des charges et la recette.
- *Attentes :* un outil fiable qui gère le tournoi de l’inscription aux résultats, qui applique le règlement tel qu’il est écrit, et qui met fin aux vérifications de la nuit précédant le tournoi.
- *Familiarité avec l’informatique :* utilise Excel (fichier et macros) pour préparer le tournoi, sans être informaticien.
- *Contraintes particulières :* seul à pouvoir changer un joueur de poule ou modifier le tableau final (RM-09). Il souhaite tester chaque version « sur des cas réels » et vérifier chaque détail avant de valider.
 
**Bénévole de la table de marque (Jacques et René)**
 
- *Qui ils sont :* les deux membres du comité qui tiennent la table de marque le jour du tournoi. Ils encodent et corrigent les scores et vérifient les paiements (RM-09).
- *Attentes :* rapidité d’exécution, calcul automatique sans erreur des classements, gestion fluide des scores et des tableaux.
- *Familiarité avec l’informatique :* non-informaticiens, familiarité bureautique classique.
- *Contraintes particulières :* forte intensité le jour J ; besoin d’une interface claire et tolérante aux erreurs.
 
**Organisateur** : terme générique du cahier des charges désignant un membre de la table de marque (président ou bénévole) lorsqu’aucune restriction de droits ne s’applique (RM-09).
 
**Système** : acteur automatique, qui effectue des traitements sans intervention d’un utilisateur (enregistrement du journal, purge des données).
 
**Participants (lecture seule)** : environ 100 joueurs. Ils consultent l’affichage des résultats dans la salle (F-13) mais n’ont aucun accès direct à l’application.
 
**Fédération provinciale** : destinataire du document de résultats (F-14). Elle n’utilise pas l’application.
 
## 2.3. Périmètre
 
**Inclus**
 
- La gestion des inscriptions des joueurs : import d’un fichier, encodage manuel, consultation de la liste.
- Le pointage de la présence et du paiement sur place (tarif de 8 € par tableau), avec identification et isolement de la liste des joueurs en situation d’impayé.
- La génération des poules (de 3 ou 4 joueurs), leur modification par le président et l’impression des feuilles de match.
- L’attribution et le suivi des tables de match.
- L’encodage et la correction des scores, la déclaration des abandons et forfaits, le calcul automatique des classements de poule (règles de départage).
- La génération automatique du tableau final à élimination directe et sa modification par le président.
- L’affichage public des poules, des matchs et des résultats sur un écran local, sans dépendance à Internet.
- L’export des résultats pour la fédération provinciale.
- L’identification des utilisateurs et la traçabilité des modifications.
- La purge des données personnelles à échéance.
 
**Exclus**
 
- L’accès direct à l’application par les joueurs ou les spectateurs (usage strictement interne à la table de marque).
- La gestion de la buvette et de la logistique matérielle (par exemple le nombre de barrières ou de tables).
- La conservation des données d’un tournoi à l’autre (historique des éditions).
 
Les exclusions seront validées avec le client lors de la validation du cahier des charges (J0).
 
## 2.4. Règles métier
 
- **RM-01 (Format et constitution des poules).** Les joueurs sont répartis en poules de 3 ou 4 joueurs. La constitution des poules n’est pas aléatoire : elle s’effectue selon une méthode en serpentin basée sur les classements officiels des joueurs. Le système veille également, dans la mesure du possible, à éviter de placer deux joueurs issus du même club dans une même poule. (Précisions attendues : Q-04, Q-05.)
- **RM-02 (Format des matchs).** Un match se dispute au meilleur des 5 sets (3 sets gagnants de 11 points). (Précisions attendues : Q-07.)
- **RM-03 (Classement en poule).** Le classement dans une poule s’établit en comparant le nombre de victoires de chaque joueur (les points terrain ne sont pas pris en compte). (Précisions attendues : Q-06.)
- **RM-04 (Départage en poule).** En cas d’égalité de victoires entre plusieurs joueurs d’une même poule, le départage s’effectue selon le cas de figure :
  - *Cas 1 — égalité entre deux joueurs :* la confrontation directe tranche immédiatement (le vainqueur du match opposant les deux joueurs est classé devant).
  - *Cas 2 — égalité entre trois joueurs ou plus :* on isole uniquement les matchs joués entre les joueurs concernés par l’égalité, puis on applique l’ordre suivant :
    - (a) le rapport des sets (sets gagnés / sets perdus) dans les rencontres directes entre les joueurs à égalité ;
    - (b) le rapport des points (points gagnés / points perdus) dans les rencontres directes entre les joueurs à égalité ;
    - (c) en cas d’égalité persistante, un tirage au sort est effectué par le juge-arbitre.
 
  (Précisions attendues : Q-06.)
- **RM-05 (Qualification pour le tableau final).** Seuls les deux premiers de chaque poule sont qualifiés pour accéder au tableau à élimination directe. (Précisions attendues : Q-08.)
- **RM-06 (Têtes de série et placement dans le tableau final).** Les premiers de poule bénéficient du statut de têtes de série. De plus, le premier et le deuxième d’une même poule sont placés dans des moitiés opposées de l’arbre du tableau, afin de ne pouvoir se retrouver qu’en finale. (Précisions attendues : Q-08.)
- **RM-07 (Droit d’inscription).** Le droit d’inscription est de 8 € par tableau, payé sur place.
- **RM-08 (Joueur impayé).** La participation d’un joueur en situation d’impayé est bloquée. Le système permet d’identifier ces joueurs et d’en isoler la liste. (Précisions attendues : Q-09.)
- **RM-09 (Droits au sein du comité).** Seul le président peut changer un joueur de poule ou modifier le tableau final. Les deux bénévoles encodent et corrigent les scores et vérifient les paiements.
- **RM-10 (Traçabilité).** Toute modification est tracée avec son auteur et l’heure. (Précisions attendues : Q-15.)
 
## 2.5. Données
 
### D-01 — Joueur
 
- **Contenu :** nom, prénom, club d’origine, numéro de licence (indispensable pour l’export fédéral), classement officiel (si applicable : voir Q-10), statut de présence (présent / absent), statut du paiement du droit d’inscription (payé / impayé). Le rattachement du joueur à un ou plusieurs tableaux dépend de Q-01.
- **Volume :** environ 100 joueurs par édition.
- **Origine :** import d’un fichier Excel ou CSV en amont, ou saisie manuelle sur place.
- **Conservation et confidentialité :** données strictement confidentielles. Suppression ou anonymisation automatique 30 jours après la fin du tournoi (valeur provisoire reprise de la version 2.0, non encore validée par le client : Q-17).
 
| **Opération** | **Acteur** | **Fonctionnalité** |
| --- | --- | --- |
| Créer / importer | Organisateur | F-01, F-02 |
| Consulter | Organisateur | F-03, F-05, F-14, F-16 |
| Consulter (nom uniquement, lecture seule) | Participants | F-13 |
| Pointer (présence et paiement) | Organisateur | F-04 |
| Anonymiser / purger | Système | F-15 |
| Corriger une fiche | — (à préciser : Q-10) | — |
 
### D-02 — Poule
 
- **Contenu :** numéro de poule, liste des joueurs rattachés (D-01), liste des matchs de la poule (D-03), classement actualisé selon les règles de victoires (RM-03) et de départage (RM-04).
- **Volume :** environ 25 à 30 poules par tournoi (hypothèse à vérifier : Q-01).
- **Origine :** constituée par l’application à partir des joueurs encodés, selon RM-01 ; le classement est calculé par le système.
- **Conservation et confidentialité :** durée à définir (Q-17). Les poules sont affichées publiquement (F-13).
 
| **Opération** | **Acteur** | **Fonctionnalité** |
| --- | --- | --- |
| Générer | Organisateur | F-05 |
| Modifier (déplacer un joueur) | Président | F-06 |
| Calculer le classement | Organisateur (calcul automatique) | F-11 |
| Consulter | Organisateur | F-11, F-12 |
| Consulter (lecture seule) | Participants | F-13 |
 
### D-03 — Match
 
- **Contenu :** identifiant, phase (poule, puis les tours du tableau final : par exemple 16es de finale, 8es, quarts, demi-finales, finale — voir Q-08), joueur 1 (D-01), joueur 2 (D-01), table attribuée, score détaillé par set, vainqueur (D-01), état (à venir, en cours, terminé), mention éventuelle d’un abandon ou d’un forfait (F-10).
- **Volume :** environ 250 à 350 matchs au total sur la journée (hypothèse à vérifier : Q-01).
- **Origine :** généré par l’application lors de la création des poules et du tableau final.
- **Conservation et confidentialité :** durée à définir (Q-17). Les matchs et résultats sont affichés publiquement (F-13).
 
| **Opération** | **Acteur** | **Fonctionnalité** |
| --- | --- | --- |
| Générer | Organisateur | F-05 (matchs de poule), F-12 (matchs du tableau final) |
| Affecter une table | Organisateur | F-07 |
| Encoder un score | Organisateur | F-08 |
| Corriger un score | Organisateur | F-09 |
| Déclarer un abandon ou un forfait | Organisateur | F-10 |
| Consulter | Organisateur | F-07, F-11, F-14, F-16 |
| Consulter (lecture seule) | Participants | F-13 |
 
### D-04 — Tableau final
 
- **Contenu :** les joueurs qualifiés (D-01) avec leur poule d’origine, leur rang et leur statut de tête de série (RM-05, RM-06), la position de chaque joueur dans l’arbre, et les matchs du tableau (D-03).
- **Volume :** un tableau final à élimination directe par tableau ou un seul pour le tournoi (à préciser : Q-01).
- **Origine :** généré à partir des classements de poule (F-12).
- **Conservation et confidentialité :** durée à définir (Q-17). Le tableau final est affiché publiquement (F-13).
 
| **Opération** | **Acteur** | **Fonctionnalité** |
| --- | --- | --- |
| Générer | Organisateur | F-12 |
| Modifier | Président | F-17 |
| Consulter | Organisateur | F-07, F-14, F-16 |
| Consulter (lecture seule) | Participants | F-13 |
 
### D-05 — Journal des modifications
 
- **Contenu :** pour chaque modification : son auteur (D-06), la date et l’heure, la modification effectuée.
- **Volume :** proportionnel au nombre de modifications effectuées pendant le tournoi (non chiffré).
- **Origine :** généré automatiquement à chaque modification (RM-10). Les actions précisément tracées sont à préciser (Q-15).
- **Conservation et confidentialité :** durée à définir (Q-17).
 
| **Opération** | **Acteur** | **Fonctionnalité** |
| --- | --- | --- |
| Enregistrer une modification | Système | Toute fonctionnalité qui modifie des données (RM-10) |
| Consulter | Organisateur (à préciser : Q-15) | F-18 |
 
### D-06 — Utilisateur
 
- **Contenu :** nom, rôle (président ou bénévole), moyen d’identification (à définir : Q-15).
- **Volume :** 3 utilisateurs (le président et les deux bénévoles).
- **Origine :** à définir (Q-15).
- **Conservation et confidentialité :** le moyen d’identification est confidentiel ; durée de conservation à définir (Q-17).
 
| **Opération** | **Acteur** | **Fonctionnalité** |
| --- | --- | --- |
| Consulter (pour identifier l’utilisateur) | Système | F-19 |
| Créer / modifier un utilisateur | — (à préciser : Q-15) | — |
 
# 3. Exigences
 
Une exigence est une condition précise et vérifiable que le système doit satisfaire. Elle répond soit à un besoin fonctionnel du client (ce que le système fait), soit à une précision de ce besoin, soit à un autre impératif (la manière dont il fonctionne).
 
## 3.1. Exigences fonctionnelles
 
### Vue d’ensemble
 
Ce tableau reprend la liste de toutes les fonctionnalités, avec les intervenants concernés par chacune d’elles.
 
| ID | Fonctionnalité | Acteur(s) | Priorité | Livraison |
| --- | --- | --- | --- | --- |
| F-01 | Importer des participants | Organisateur | Indispensable | MVP |
| F-02 | Encoder un participant | Organisateur | Indispensable | MVP |
| F-03 | Consulter la liste des participants | Organisateur | Indispensable | MVP |
| F-04 | Pointer présence et paiement | Organisateur | Indispensable | MVP |
| F-05 | Générer des poules | Organisateur | Indispensable | MVP |
| F-06 | Modifier une poule | Président | Souhaitable | Version intermédiaire |
| F-07 | Attribuer une table et suivre les matchs | Organisateur | Indispensable | Version intermédiaire |
| F-08 | Encoder un résultat | Organisateur | Indispensable | MVP |
| F-09 | Corriger un résultat | Organisateur | Indispensable | MVP |
| F-10 | Déclarer un abandon ou forfait | Organisateur | Indispensable | Version intermédiaire |
| F-11 | Calculer et consulter le classement d’une poule | Organisateur | Indispensable | MVP |
| F-12 | Générer le tableau final | Organisateur | Indispensable | Version intermédiaire |
| F-13 | Afficher les résultats à l’écran | Participants (lecture seule) | Souhaitable | Version finale |
| F-14 | Exporter les résultats pour la fédération | Organisateur | Indispensable | Version finale |
| F-15 | Purger les données | Système | Souhaitable | Version finale |
| F-16 | Imprimer les feuilles de match | Organisateur | Indispensable | Version finale |
| F-17 | Modifier le tableau final | Président | Souhaitable | Version intermédiaire |
| F-18 | Consulter le journal des modifications | Organisateur | Indispensable | MVP |
| F-19 | S’identifier | Président, bénévole | Indispensable | MVP |
 
Priorités : **indispensable**, **souhaitable**, **optionnelle** (si le temps le permet).
 
### Minimum Viable Product
 
**Fonctionnalités du MVP :** F-01, F-02, F-03, F-04 (inscriptions et paiements), F-05 (poules), F-08, F-09 (scores), F-11 (classements), F-18, F-19 (traçabilité).
 
**Justification.** Le problème principal exprimé par le client est la fiabilité des classements de poule. Le MVP rassemble donc ce qui permet de démontrer la phase de poules de bout en bout : encoder et pointer les joueurs, générer les poules, encoder et corriger les scores, obtenir les classements départages compris. La correction d’un score (F-09) est incluse parce qu’une erreur d’encodage ne doit pas bloquer le calcul des classements. L’identification et le journal (F-19, F-18) sont inclus parce que la traçabilité des modifications est demandée par le client (RM-10) et conditionne la confiance dans les résultats. Le tableau final, les abandons, l’affichage, l’export et les feuilles de match dépendent de classements fiables et sont livrés dans les versions suivantes. Ce MVP permet la première démo prévue en 6.3 : le client teste la phase de poules sur des cas réels.
 
### F-01 — Importer des participants
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur importe en une opération la liste des joueurs inscrits depuis un fichier Excel ou CSV fourni en amont du tournoi, plutôt que de les encoder un par un (F-02). Le contenu attendu du fichier est à préciser (Q-11).
 
#### Exigences
 
- **EF-01.1** Le système importe depuis un fichier Excel ou CSV les joueurs qu’il contient et les enregistre comme participants (D-01).
- **EF-01.2** Les mêmes contrôles que pour l’encodage manuel (EF-02.1 et EF-02.2) s’appliquent à chaque ligne du fichier.
- **EF-01.3** À l’issue de l’import, le système indique à l’organisateur le nombre de joueurs importés et les lignes non conformes avec leur motif (le sort réservé aux lignes non conformes est à préciser : Q-11).
- **EF-01.4** Le système refuse un fichier qui n’est ni un fichier Excel ni un fichier CSV et en informe l’organisateur.
 
#### Critères d’acceptation
 
- **EF-01.1 :** l’organisateur importe un fichier valide de 3 joueurs. Les 3 joueurs figurent ensuite dans la liste des participants (F-03) avec leurs informations.
- **EF-01.2 :** le fichier contient un joueur sans club et un joueur dont le numéro de licence figure déjà parmi les participants. Ces deux lignes ne donnent lieu à aucun enregistrement.
- **EF-01.3 :** pour un fichier de 3 lignes dont une est non conforme, le compte rendu d’import mentionne cette ligne et son motif.
- **EF-01.4 :** l’organisateur sélectionne un fichier d’un autre type (par exemple un document texte). Un message d’erreur s’affiche et aucun joueur n’est enregistré.
 
#### Données impliquées
 
Crée des joueurs (D-01) ; consulte D-01 pour contrôler les doublons.
 
### F-02 — Encoder un participant
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur encode manuellement un participant (par exemple sur place, le jour du tournoi) avec son nom, son prénom, son club, son numéro de licence et son classement officiel. Le rattachement du joueur à un ou plusieurs tableaux est à préciser (Q-01).
 
#### Exigences
 
- **EF-02.1** Le système refuse d’enregistrer un joueur dont le nom, le prénom, le club ou le numéro de licence n’est pas renseigné (traitement du classement officiel : Q-10).
- **EF-02.2** Le système refuse d’enregistrer un joueur dont le numéro de licence existe déjà parmi les participants.
- **EF-02.3** Le système enregistre le joueur avec les informations encodées et l’affiche dans la liste des participants (F-03).
 
#### Critères d’acceptation
 
- **EF-02.1 :** l’organisateur encode un joueur sans club. Le système affiche un message d’erreur et n’enregistre pas le joueur. Le résultat est le même si le nom, le prénom ou le numéro de licence est absent.
- **EF-02.2 :** l’organisateur encode un joueur dont le numéro de licence existe déjà. Le système affiche un message d’erreur et n’enregistre pas le joueur.
- **EF-02.3 :** l’organisateur encode un joueur avec des informations valides. Le joueur apparaît dans la liste des participants (F-03) avec ces informations.
 
#### Données impliquées
 
Crée un joueur (D-01) ; consulte D-01 pour contrôler les doublons.
 
### F-03 — Consulter la liste des participants
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur consulte la liste de tous les participants et leur situation (présence, paiement).
 
#### Exigences
 
- **EF-03.1** Le système affiche la liste des participants avec, pour chacun, son nom, son prénom, son club, son numéro de licence, son classement officiel, son statut de présence et son statut de paiement (D-01).
- **EF-03.2** La liste reflète sans action supplémentaire tout encodage, import ou pointage.
 
#### Critères d’acceptation
 
- **EF-03.1 :** après l’encodage de 2 joueurs, les 2 joueurs figurent dans la liste avec tous leurs champs.
- **EF-03.2 :** après le pointage du paiement d’un joueur (F-04), la liste affiche son nouveau statut sans redémarrage de l’application.
 
#### Données impliquées
 
Consulte D-01.
 
### F-04 — Pointer présence et paiement
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
À l’arrivée des joueurs, l’organisateur enregistre leur présence et le paiement du droit d’inscription (RM-07), et dispose de la liste des joueurs en situation d’impayé (RM-08). Les conséquences exactes du statut « impayé » sont à préciser (Q-09).
 
#### Exigences
 
- **EF-04.1** Le système permet d’enregistrer qu’un joueur est présent ou absent.
- **EF-04.2** Le système permet d’enregistrer qu’un joueur a payé ou n’a pas payé (statut « payé » ou « impayé »).
- **EF-04.3** Le système identifie clairement les joueurs en situation d’impayé et permet d’en isoler la liste (RM-08).
 
#### Critères d’acceptation
 
- **EF-04.1 :** l’organisateur marque un joueur « présent » : son statut affiché est « présent ». Il le repasse en « absent » : son statut affiché est « absent ».
- **EF-04.2 :** l’organisateur marque un joueur « payé » : son statut affiché est « payé ». Il le repasse en « impayé » : son statut affiché est « impayé ».
- **EF-04.3 :** parmi 4 joueurs dont 2 sont impayés, la liste isolée contient exactement ces 2 joueurs. Après le paiement de l’un d’eux, elle ne contient plus que l’autre.
 
#### Données impliquées
 
Consulte et modifie D-01 (statuts de présence et de paiement).
 
### F-05 — Générer des poules
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
À partir des joueurs encodés, l’organisateur demande la génération des poules de 3 ou 4 joueurs et de leurs matchs. Les joueurs pris en compte (présents, payés) et plusieurs points de la répartition sont à préciser (Q-04, Q-05, Q-09).
 
#### Exigences
 
- **EF-05.1** Le système répartit les joueurs en poules de 3 ou 4 joueurs (RM-01).
- **EF-05.2** Chaque joueur est affecté à une seule poule.
- **EF-05.3** La répartition suit la méthode du serpentin sur les classements officiels des joueurs (RM-01).
- **EF-05.4** Le système veille à ne pas placer deux joueurs d’un même club dans une même poule, dans les conditions prévues par RM-01 (priorité à préciser : Q-05).
- **EF-05.5** Le système génère, pour chaque poule, les matchs opposant chaque joueur à chacun des autres joueurs de la poule (D-03).
 
#### Critères d’acceptation
 
- **EF-05.1 et EF-05.2 :** avec 30 joueurs, chaque poule générée compte 3 ou 4 joueurs, et chacun des 30 joueurs figure dans une seule poule.
- **EF-05.3 :** 8 joueurs classés de 1 à 8 sont répartis en 2 poules de 4 : la poule A contient les joueurs 1, 4, 5 et 8, la poule B les joueurs 2, 3, 6 et 7 (exemple selon la définition usuelle du serpentin, à confirmer avec le règlement : Q-04).
- **EF-05.4 :** critère à compléter après la réponse à Q-05 (priorité entre le serpentin et l’éloignement des clubs).
- **EF-05.5 :** une poule de 4 joueurs génère 6 matchs, une poule de 3 joueurs en génère 3. Chaque joueur apparaît une fois contre chacun des autres joueurs de sa poule.
 
#### Données impliquées
 
Consulte D-01 ; crée des poules (D-02) et des matchs (D-03).
 
### F-06 — Modifier une poule
 
**Acteur(s) :** président
 
**Priorité :** souhaitable
 
#### Description
 
Le président déplace un joueur d’une poule vers une autre (RM-09).
 
#### Exigences
 
- **EF-06.1** Le système permet au président de déplacer un joueur d’une poule vers une autre.
- **EF-06.2** Le système refuse ce déplacement à un bénévole (RM-09).
- **EF-06.3** Le système refuse un déplacement qui amènerait une poule à moins de 3 ou à plus de 4 joueurs (RM-01).
- **EF-06.4** Après un déplacement, le système met à jour la composition des deux poules concernées et leurs matchs (conséquences sur les matchs déjà joués : Q-16).
 
#### Critères d’acceptation
 
- **EF-06.1 :** le président déplace le joueur X de la poule A (4 joueurs) vers la poule B (3 joueurs). X figure dans la poule B (4 joueurs) et ne figure plus dans la poule A (3 joueurs).
- **EF-06.2 :** un bénévole identifié tente le même déplacement. Le système le refuse avec un message et la composition des poules reste inchangée.
- **EF-06.3 :** le président tente de déplacer un joueur d’une poule de 3 joueurs vers une poule de 4 joueurs. Le système refuse, car la première passerait à 2 joueurs et la seconde à 5.
- **EF-06.4 :** après le déplacement décrit en EF-06.1, la poule B compte 6 matchs et la poule A en compte 3.
 
#### Données impliquées
 
Consulte et modifie D-02 ; met à jour les matchs (D-03).
 
### F-07 — Attribuer une table et suivre les matchs
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
Pendant la journée, l’organisateur attribue chaque match à l’une des 12 tables et suit l’état des matchs (à venir, en cours, terminé) afin de faire tourner les tables sans temps mort. Les règles de décision de l’ordre des matchs et du début d’un match sont à préciser (Q-14).
 
#### Exigences
 
- **EF-07.1** Le système permet d’attribuer un match à l’une des 12 tables de la salle.
- **EF-07.2** Le système refuse d’attribuer un match à une table déjà occupée par un match en cours.
- **EF-07.3** Le système refuse d’attribuer un match à un joueur déjà engagé dans un match en cours.
- **EF-07.4** Le système affiche, pour chaque match, son état (à venir, en cours, terminé) et sa table.
- **EF-07.5** Le système affiche à tout moment quelles tables sont libres et quelles tables sont occupées, avec le match en cours sur chacune.
 
#### Critères d’acceptation
 
- **EF-07.1 :** l’organisateur attribue le match M1 à la table 3. M1 est affiché avec la table 3.
- **EF-07.2 :** la table 3 est occupée par M1 en cours. L’organisateur tente d’y attribuer M2 : le système refuse avec un message.
- **EF-07.3 :** le joueur X est engagé dans un match en cours. L’organisateur tente d’attribuer un autre match impliquant X : le système refuse avec un message.
- **EF-07.4 :** un match terminé grâce à F-08 est affiché « terminé » ; un match non commencé est affiché « à venir ».
- **EF-07.5 :** avec M1 en cours sur la table 3, la vue des tables indique que la table 3 est occupée par M1 et que les 11 autres tables sont libres.
 
#### Données impliquées
 
Consulte D-01, D-03 et D-04 ; modifie D-03 (table attribuée, état).
 
### F-08 — Encoder un résultat
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur encode le score d’un match, set par set. La validation des points de chaque set est à préciser (Q-07).
 
#### Exigences
 
- **EF-08.1** Le système permet d’encoder le score de chaque set d’un match (D-03).
- **EF-08.2** Le système refuse un résultat incompatible avec le format du match (RM-02) : le vainqueur doit avoir gagné exactement 3 sets et son adversaire 0, 1 ou 2 sets.
- **EF-08.3** Le système désigne comme vainqueur le joueur qui a gagné 3 sets.
- **EF-08.4** Après l’encodage, le système passe le match à l’état « terminé » et met à jour les classements concernés (F-11).
 
#### Critères d’acceptation
 
- **EF-08.1 :** l’organisateur encode, pour un match, les sets 11–8, 9–11, 11–6 et 11–7. Le score détaillé est enregistré.
- **EF-08.2 :** l’organisateur encode un résultat où chaque joueur a gagné 3 sets, un résultat où un joueur a gagné 4 sets, ou un résultat où aucun joueur n’a gagné 3 sets (par exemple 2 sets à 1). Le système refuse chacun de ces résultats avec un message.
- **EF-08.3 :** un match est gagné 3 sets à 1 par le joueur A. A est désigné vainqueur.
- **EF-08.4 :** après l’encodage, le match est affiché « terminé » (F-07) et le classement de sa poule est recalculé (F-11).
 
#### Données impliquées
 
Consulte D-03 ; modifie D-03 (score détaillé, vainqueur, état).
 
### F-09 — Corriger un résultat
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur corrige le score d’un match déjà encodé (erreur d’encodage). La correction est tracée (RM-10).
 
#### Exigences
 
- **EF-09.1** Le système permet de corriger le score détaillé d’un match dont le résultat a déjà été encodé.
- **EF-09.2** Les mêmes contrôles que lors de l’encodage (EF-08.2) s’appliquent à la correction.
- **EF-09.3** Après une correction, le système recalcule le vainqueur du match et les classements concernés (F-11). Les conséquences sur un tableau final déjà généré sont à préciser (Q-16).
 
#### Critères d’acceptation
 
- **EF-09.1 :** le résultat 3–1 d’un match est corrigé en 3–2. Le nouveau score est enregistré et remplace l’ancien.
- **EF-09.2 :** le résultat d’un match est corrigé en 3–3. Le système refuse avec un message et l’ancien score est conservé.
- **EF-09.3 :** le match « A bat B » est corrigé en « B bat A ». Le vainqueur devient B et le classement de la poule est recalculé en conséquence.
 
#### Données impliquées
 
Consulte et modifie D-03 ; consulte D-02.
 
### F-10 — Déclarer un abandon ou forfait
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur déclare qu’un joueur abandonne en cours de match ou déclare forfait pour un match à venir. Les conséquences sur le résultat du match, les classements de poule, le tableau final et l’export fédération dépendent de règles du règlement qui ne sont pas encore connues (Q-03) : elles feront l’objet d’une règle métier et d’exigences complémentaires dès que Q-03 sera tranchée.
 
#### Exigences
 
- **EF-10.1** Le système permet de déclarer l’abandon d’un joueur lors d’un match en cours.
- **EF-10.2** Le système permet de déclarer le forfait d’un joueur pour un match à venir.
- **EF-10.3** Le système enregistre la mention d’abandon ou de forfait dans le match concerné (D-03).
 
#### Critères d’acceptation
 
- **EF-10.1 :** l’organisateur déclare l’abandon du joueur X lors d’un match en cours contre Y. Le match est enregistré avec la mention « abandon de X ».
- **EF-10.2 :** l’organisateur déclare le forfait du joueur X pour un match à venir. Le match est enregistré avec la mention « forfait de X ».
- **EF-10.3 :** après la déclaration de l’abandon ou du forfait, la mention figure dans le match consulté par l’organisateur (F-07).
 
#### Données impliquées
 
Consulte et modifie D-03.
 
### F-11 — Calculer et consulter le classement d’une poule
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
Le système calcule le classement de chaque poule à partir des résultats encodés, selon RM-03 et RM-04. L’organisateur consulte ce classement. Les précisions attendues sur le départage sont regroupées dans Q-06.
 
#### Exigences
 
- **EF-11.1** Le système classe les joueurs d’une poule selon leur nombre de victoires (RM-03).
- **EF-11.2** En cas d’égalité entre deux joueurs, le système applique la confrontation directe (RM-04, cas 1).
- **EF-11.3** En cas d’égalité entre trois joueurs ou plus, le système applique successivement le rapport des sets puis le rapport des points sur les seuls matchs joués entre les joueurs à égalité (RM-04, cas 2, critères a et b).
- **EF-11.4** Si l’égalité persiste, le système signale à l’organisateur qu’un tirage au sort est nécessaire entre les joueurs concernés (RM-04, cas 2, critère c ; modalités du tirage : Q-06).
- **EF-11.5** Le système recalcule automatiquement le classement après chaque encodage, correction ou déclaration d’abandon ou de forfait (F-08, F-09, F-10).
- **EF-11.6** Le système affiche le classement d’une poule avec, pour chaque joueur, son rang et son nombre de victoires.
 
#### Critères d’acceptation
 
- **EF-11.1 :** dans une poule de 4 joueurs (A, B, C, D), A bat B, C et D ; B bat C et D ; C bat D. Le classement est A (3 victoires), B (2), C (1), D (0).
- **EF-11.2 :** dans une poule de 4 joueurs, A bat B et C ; D bat A ; B bat C et D ; C bat D. A et B ont 2 victoires, C et D en ont 1. A est classé devant B (A a battu B) et C devant D (C a battu D). Le classement est A, B, C, D.
- **EF-11.3 (critère a) :** dans une poule de 4 joueurs, A bat B 3–0, B bat C 3–1, C bat A 3–2, et A, B et C battent D. A, B et C ont 2 victoires. Sur leurs matchs entre eux, les rapports de sets sont : A 5/3, C 4/5, B 3/4. Le classement est A, C, B, D.
- **EF-11.3 (critère b) :** même cycle (A bat B, B bat C, C bat A), chaque match étant gagné 3–0, avec les points 11–5 à chaque set pour A contre B, 11–7 à chaque set pour B contre C et 11–9 à chaque set pour C contre A. Les rapports de sets sont égaux (1 pour chacun). Les rapports de points sont : A 60/48, C 54/60, B 48/54. Le classement est A, C, B (puis D, battu par tous).
- **EF-11.4 :** même cycle, chaque match étant gagné 3–0 avec les points 11–7, 11–7 et 11–7. Les rapports de sets sont égaux et les rapports de points sont égaux (54/54 pour chacun). Le système signale qu’un tirage au sort est nécessaire entre A, B et C.
- **EF-11.5 :** le résultat d’un match de poule est corrigé (F-09). Le classement de la poule est recalculé sans action supplémentaire.
- **EF-11.6 :** après l’encodage de 3 matchs d’une poule, le classement affiche chaque joueur de la poule avec son rang et son nombre de victoires ; un joueur qui n’a pas encore gagné de match est affiché avec 0 victoire.
 
#### Données impliquées
 
Consulte D-03 et D-02 ; modifie D-02 (classement actualisé).
 
### F-12 — Générer le tableau final
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
Une fois la phase de poules terminée, l’organisateur demande la génération du tableau final à élimination directe. Le traitement d’un nombre de qualifiés qui n’est pas une puissance de 2, l’ordre des têtes de série et le placement des autres qualifiés sont à préciser (Q-08).
 
#### Exigences
 
- **EF-12.1** Le système n’autorise la génération du tableau final que lorsque tous les matchs de poule sont terminés et que tous les classements de poule sont établis (aucun tirage au sort en attente).
- **EF-12.2** Le système retient les deux premiers de chaque poule (RM-05) et uniquement eux.
- **EF-12.3** Les premiers de poule ont le statut de têtes de série (RM-06).
- **EF-12.4** Le premier et le deuxième d’une même poule sont placés dans des moitiés opposées du tableau (RM-06).
- **EF-12.5** Le système génère les matchs du tableau final (D-03, D-04).
 
#### Critères d’acceptation
 
- **EF-12.1 :** une poule compte encore un match non terminé. L’organisateur demande la génération du tableau final : le système refuse avec un message.
- **EF-12.2 :** 4 poules de 4 joueurs sont terminées. Le tableau final contient 8 joueurs : les 2 premiers de chaque poule, et aucun troisième ni quatrième.
- **EF-12.3 :** dans le tableau de l’exemple précédent, les 4 premiers de poule sont marqués comme têtes de série.
- **EF-12.4 :** dans le même tableau, pour chaque poule, le premier et le deuxième sont placés dans des moitiés opposées. Ils ne peuvent se rencontrer qu’en finale.
- **EF-12.5 :** le tableau de 8 joueurs génère 7 matchs : 4 quarts de finale, 2 demi-finales et 1 finale.
 
#### Données impliquées
 
Consulte D-02 et D-03 ; crée le tableau final (D-04) et ses matchs (D-03).
 
### F-13 — Afficher les résultats à l’écran
 
**Acteur(s) :** participants (lecture seule)
 
**Priorité :** souhaitable
 
#### Description
 
Une page d’affichage local est destinée à être projetée sur un moniteur, un écran de télévision ou un vidéoprojecteur dans la salle, pour que les participants suivent les poules et les résultats en temps réel. Le délai de mise à jour acceptable et le détail des informations affichées sont à préciser (Q-17, Q-18).
 
#### Exigences
 
- **EF-13.1** Le système fournit une page d’affichage destinée à être projetée sur un écran de la salle.
- **EF-13.2** La page présente les poules, les matchs et leurs résultats, les classements de poule et le tableau final.
- **EF-13.3** La page se met à jour pour refléter les résultats encodés, sans action manuelle sur la page.
- **EF-13.4** La page n’affiche que les informations nécessaires au suivi du tournoi : elle ne montre ni les numéros de licence ni le statut de paiement des joueurs.
 
#### Critères d’acceptation
 
- **EF-13.1 :** la page d’affichage s’ouvre sur l’écran de projection, distinct de l’écran de la table de marque.
- **EF-13.2 :** après la génération des poules et l’encodage de 2 résultats, la page montre les poules, les matchs et les 2 résultats.
- **EF-13.3 :** l’organisateur encode un résultat. La page affiche ce résultat sans qu’aucune action ne soit faite sur la page.
- **EF-13.4 :** la page d’affichage ne contient aucun numéro de licence ni aucun statut de paiement.
 
#### Données impliquées
 
Consulte D-01 (noms), D-02, D-03 et D-04.
 
### F-14 — Exporter les résultats pour la fédération
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur génère le document destiné à la fédération provinciale : pour chaque match, les numéros de licence des deux joueurs et le score. Le format exact (modèle, fichier, canal), le détail du score attendu et le traitement des matchs abandonnés sont à préciser (Q-03, Q-12).
 
#### Exigences
 
- **EF-14.1** Le système génère, pour chaque match terminé, une ligne comportant les numéros de licence des deux joueurs et le score du match (format du score : Q-12).
- **EF-14.2** Le document généré respecte le modèle fourni par le client (Q-12).
- **EF-14.3** Les matchs qui ne sont pas terminés ne figurent pas dans le document.
 
#### Critères d’acceptation
 
- **EF-14.1 :** avec 3 matchs terminés, le document comporte exactement 3 lignes. Chaque ligne reprend les numéros de licence des deux joueurs et le score encodés.
- **EF-14.2 :** lors de la recette, le document généré est comparé au modèle fourni par le client ; il lui est conforme.
- **EF-14.3 :** avec 1 match en cours parmi les matchs du tournoi, ce match ne figure pas dans le document.
 
#### Données impliquées
 
Consulte D-01 (numéros de licence), D-03 et D-04.
 
### F-15 — Purger les données
 
**Acteur(s) :** système
 
**Priorité :** souhaitable
 
#### Description
 
Le système supprime ou anonymise automatiquement les données personnelles des joueurs (D-01) à l’issue de leur durée de conservation. La durée, le choix entre suppression et anonymisation et l’ordre par rapport à l’export fédération sont à préciser (Q-17).
 
#### Exigences
 
- **EF-15.1** Le système supprime ou anonymise les données personnelles des joueurs 30 jours après la fin du tournoi (valeur provisoire : Q-17).
- **EF-15.2** Après la purge, les données personnelles des joueurs ne sont plus consultables, ni dans l’application ni dans les documents générés.
 
#### Critères d’acceptation
 
- **EF-15.1 :** pour un tournoi terminé depuis 29 jours, les données personnelles des joueurs sont encore consultables. Pour un tournoi terminé depuis 31 jours, elles ne le sont plus.
- **EF-15.2 :** après la purge, ni la liste des participants ni un nouvel export ne contiennent le nom, le prénom, le club ou le numéro de licence d’un joueur.
 
#### Données impliquées
 
Anonymise ou supprime des données de D-01.
 
### F-16 — Imprimer les feuilles de match
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur imprime les feuilles de match, qu’il prépare aujourd’hui à la main avec Excel. Le modèle de feuille existant, son contenu et son format papier sont à préciser (Q-13).
 
#### Exigences
 
- **EF-16.1** Le système génère une feuille de match imprimable pour chaque match (D-03).
- **EF-16.2** La feuille de match identifie le match : les noms des deux joueurs et la phase (contenu complet : Q-13).
 
#### Critères d’acceptation
 
- **EF-16.1 :** après la génération d’une poule de 4 joueurs, 6 feuilles de match sont imprimables, une par match.
- **EF-16.2 :** la feuille du match entre A et B mentionne A, B et la phase « poule ».
 
#### Données impliquées
 
Consulte D-01, D-03 et D-04.
 
### F-17 — Modifier le tableau final
 
**Acteur(s) :** président
 
**Priorité :** souhaitable
 
#### Description
 
Le président peut modifier le tableau final généré (RM-09). La nature des modifications possibles est à préciser (Q-16).
 
#### Exigences
 
- **EF-17.1** Le système permet au président de modifier le tableau final (D-04).
- **EF-17.2** Le système refuse toute modification du tableau final à un bénévole (RM-09).
 
#### Critères d’acceptation
 
- **EF-17.1 :** le président effectue une modification du tableau final. Elle est enregistrée et reflétée dans le tableau (critère à détailler après la réponse à Q-16).
- **EF-17.2 :** un bénévole identifié tente de modifier le tableau final. Le système refuse avec un message et le tableau reste inchangé.
 
#### Données impliquées
 
Consulte et modifie D-04 ; met à jour les matchs concernés (D-03).
 
### F-18 — Consulter le journal des modifications
 
**Acteur(s) :** organisateur
 
**Priorité :** indispensable
 
#### Description
 
L’organisateur consulte le journal qui retrace les modifications effectuées dans l’application (RM-10). Les utilisateurs autorisés à le consulter et les actions tracées sont à préciser (Q-15).
 
#### Exigences
 
- **EF-18.1** Le système affiche la liste des modifications enregistrées, avec pour chacune son auteur, sa date et son heure, et la modification effectuée (D-05).
- **EF-18.2** Les modifications sont classées par date et heure.
 
#### Critères d’acceptation
 
- **EF-18.1 :** un bénévole identifié modifie un score à 14 h 32. Le journal affiche une entrée avec ce bénévole, l’heure 14 h 32 et la modification du score.
- **EF-18.2 :** après deux modifications successives, le journal les présente dans l’ordre chronologique.
 
#### Données impliquées
 
Consulte D-05.
 
### F-19 — S’identifier
 
**Acteur(s) :** président, bénévole
 
**Priorité :** indispensable
 
#### Description
 
Chaque membre de la table de marque s’identifie avant d’utiliser l’application, afin d’appliquer les droits (RM-09) et de tracer les modifications (RM-10). Les modalités d’identification sont à préciser (Q-15).
 
#### Exigences
 
- **EF-19.1** Le système demande à l’utilisateur de s’identifier avant de lui donner accès aux fonctionnalités qui modifient des données.
- **EF-19.2** Le système distingue le rôle de président et le rôle de bénévole (RM-09).
- **EF-19.3** Le système associe chaque modification de données à l’utilisateur identifié (RM-10).
 
#### Critères d’acceptation
 
- **EF-19.1 :** sans identification, aucune fonctionnalité de modification n’est accessible.
- **EF-19.2 :** le président identifié accède à F-06 et à F-17. Un bénévole identifié n’y accède pas.
- **EF-19.3 :** une modification est effectuée par un bénévole identifié. Le journal (F-18) indique ce bénévole comme auteur.
 
#### Données impliquées
 
Consulte D-06.
 
## 3.2. Exigences non fonctionnelles
 
| ID | Exigence | Vérification |
| --- | --- | --- |
| ENF-01 | **Utilisabilité par des non-informaticiens.** Les bénévoles réalisent seuls, sans aide, les tâches courantes du jour du tournoi : encoder un joueur, pointer un paiement, encoder et corriger un score, déclarer un abandon, imprimer une feuille de match, générer le document pour la fédération. | Test d’utilisabilité avec Jacques et René (voir 6.3) : chacun réalise ces tâches seul, sans aide. |
| ENF-02 | **Sobriété de l’interface.** L’interface est sobre, sans couleurs ni éléments superflus, avec des étapes claires. | Revue des écrans avec le client lors des démos (J1, J2, J3). |
| ENF-03 | **Fonctionnement hors ligne.** Toutes les fonctionnalités indispensables sont utilisables sans connexion Internet. | Exécution des critères d’acceptation des fonctionnalités indispensables sur un ordinateur déconnecté d’Internet. |
| ENF-04 | **Disponibilité et conservation des données encodées.** L’application reste utilisable pendant toute la durée du tournoi (de l’installation, vers 8 h 30, à la fin, vers 19 h–20 h) et aucune donnée encodée n’est perdue, y compris en cas d’arrêt brutal de l’application ou de l’ordinateur. | Arrêt forcé de l’application après l’encodage de plusieurs résultats, puis relance : tous les résultats encodés sont présents. Simulation d’une journée complète lors du tournoi test (J5). |
| ENF-05 | **Traçabilité.** Toute modification de données est enregistrée dans le journal avec son auteur et l’heure (RM-10). | Pour chaque fonctionnalité qui modifie des données, effectuer une modification et contrôler l’entrée correspondante dans le journal (F-18). |
| ENF-06 | **Données personnelles.** Aucune donnée personnelle n’est collectée en dehors de celles listées en 2.5 (D-01) et les durées de conservation qui y sont indiquées sont respectées. | Revue des formulaires de saisie ; vérification de la purge (critères de F-15). |
| ENF-07 | **Volumétrie.** L’application gère environ 100 joueurs, 25 à 30 poules et 250 à 350 matchs (valeurs à vérifier : Q-01). | Exécution de scénarios de recette avec un jeu de données de test à ces volumes. |
| ENF-08 | **Tolérance aux erreurs.** Chaque refus de saisie prévu dans les critères d’acceptation s’accompagne d’un message explicite indiquant la cause du refus et n’entraîne aucune perte des données déjà encodées. | Exécution des critères d’acceptation décrivant un refus (par exemple EF-02.1, EF-08.2, EF-12.1) : lecture du message et contrôle des données. |
 
# 4. Contraintes
 
- **Règlement du tournoi.** Le règlement du club (douze pages, dont les articles 5 et 7 cités lors de l’entretien) fait foi : l’outil applique le règlement tel qu’il est écrit et n’invente aucune règle. Le client ne transmet pas le règlement complet : les points sont clarifiés par questions précises (section 9), et chaque clarification est consignée en annexe et rattachée à la règle métier concernée.
- **Format de la fédération provinciale.** Les résultats transmis à la fédération comportent, pour chaque match, les numéros de licence des deux joueurs et le score. Le modèle exact du formulaire sera fourni par le client ; le détail du score attendu est à préciser (Q-12).
- **Protection des données personnelles (RGPD).** Le système traite des données personnelles (nom, prénom, numéro de licence, club, classement). Leur accès est limité au comité (3 personnes). L’écran d’affichage destiné aux joueurs ne montre que les informations nécessaires. La durée de conservation est à valider avec le client (Q-17).
- **Matériel du jour J.** L’outil est utilisé sur un écran d’ordinateur à la table de marque ; le client ne souhaite ni tablette ni téléphone. L’outil ne dépend pas d’Internet, pour s’affranchir des aléas de réseau dans la salle.
- **Capacité et horaires.** La salle est mise à disposition de 9 h à 20 h, avec 12 tables et des matchs en simple uniquement, un arbitre par table. L’heure d’installation indiquée (8 h 30) est à concilier avec la mise à disposition de la salle (Q-19).
- **Exploitation en direct, sur une seule journée.** L’Open se déroule en une journée (fin vers 19 h–20 h) : l’outil doit rester disponible pendant toute la journée et ne perdre aucune donnée encodée (ENF-04). Aucune maintenance n’est possible pendant le tournoi.
- **Échéance fixe.** L’outil doit être livré, testé et validé avant l’Open de la Saint-Nicolas, dont la date exacte est à confirmer (Q-02). Cette date ne peut pas être déplacée. Le calendrier du cours (démos jusqu’en S12, défense en janvier) est à concilier avec la date de l’Open, qui a lieu au début du mois de décembre.
- **Disponibilité du client.** Le client souhaite tester chaque version « sur des cas réels » et vérifier chaque détail avant de valider : sa disponibilité pour les démos et la recette conditionne le planning.
- **Technologies.** Aucune technologie (langage, base de données, hébergement) n’a été imposée par le client lors de l’entretien : ces choix relèvent de la conception. Le cadre du cours impose néanmoins l’usage de Python, avec une interface en mode texte (TUI) pour le MVP puis une interface graphique (GUI) dans les versions suivantes.
 
# 5. Budget
 
Le budget n’a pas été abordé lors de l’entretien avec le client. Il est approximé à partir des heures convenues par l’équipe de développement.
 
| Lot | Contenu | Heures prévues |
| --- | --- | --- |
| Analyse et conception | Cahier des charges, modélisation, maquettes | [à compléter] |
| MVP | F-01 à F-05, F-08, F-09, F-11, F-18, F-19 (inscriptions, paiements, poules, scores, classements, journal) | [à compléter] |
| Version intermédiaire | F-06, F-07, F-10, F-12, F-17 (modification des poules, suivi des matchs, abandons, tableau final) | [à compléter] |
| Version finale | F-13, F-14, F-15, F-16 (affichage, export fédération, purge, feuilles de match) et documentation utilisateur | [à compléter] |
| Tests et recette | Tests sur cas réels, correction des anomalies, tournoi test | [à compléter] |
| Gestion de projet | Réunions, démos, suivi | [à compléter] |
| **Total** | | [à compléter] |
 
Les fonctionnalités de priorité « souhaitable » sont les premières à être sacrifiées en cas de dépassement du budget.
 
# 6. Livrables et planning
 
## 6.1. Livrables
 
- **L-01** L’application de gestion de tournoi, installée et prête à l’emploi.
- **L-02** Le code source, avec les instructions d’installation et de configuration.
- **L-03** La documentation utilisateur : un guide pas à pas, rédigé pour des non-informaticiens (Jacques et René), couvrant les tâches du jour du tournoi (encoder un joueur, suivre les paiements, encoder et corriger un score, déclarer un abandon, imprimer une feuille de match, générer le document pour la fédération).
- **L-04** Le document destiné à la fédération, généré par l’application (F-14).
- **L-05** Le jeu de données de test et le cahier de recette, utilisés pour la validation.
 
## 6.2. Échéances
 
| Jalon | Contenu | Échéance |
| --- | --- | --- |
| J0 — Validation du cahier des charges | Validation écrite par le client, questions ouvertes critiques tranchées | Remise du cahier des charges : fin S5 / début S6 ; validation par le client : en attente |
| J1 — MVP | Démo au client | TP S7 |
| J2 — Version intermédiaire | Démo et test sur cas réels | S9 |
| J3 — Version finale | Démo, documentation utilisateur | S12 |
| J4 — Recette finale | Validation par le client | À confirmer (Q-02) |
| J5 — Tournoi test | Simulation d’une journée avec le comité, avant l’Open | À confirmer (Q-02) |
| J6 — Open de la Saint-Nicolas | Mise en service le jour du tournoi | Début décembre ; date à confirmer (Q-02) |
 
Jalons internes du projet, fixés par le cours :
 
| Jalon | Échéance |
| --- | --- |
| Modélisation (diagrammes de cas d’utilisation, de classes et de séquence) | Fin S6 / début S7 |
| Spécifications PRE/POST | TP S8 |
| Tests unitaires | TP S11 |
| Bilan du projet avant la défense | S13 |
| Défense finale | Janvier |
 
## 6.3. Retours vers le client
 
- **Après la rédaction du cahier des charges (J0)** : relecture et validation par Marc Delvaux, avec les questions ouvertes de la section 9.
- **Démo du MVP (J1)** : le client teste la phase de poules sur des cas réels (classements, départages à trois joueurs ou plus) et confirme la direction du projet.
- **Démo de la version intermédiaire (J2)** : test des abandons, du tableau final et du suivi des matchs sur des cas réels fournis par le client.
- **Démo de la version finale (J3)** : démonstration de l’ensemble des fonctionnalités et remise de la documentation utilisateur.
- **Test d’utilisabilité avec Jacques et René** : chaque bénévole réalise seul les tâches courantes, sans aide, pour valider la simplicité de l’interface (ENF-01).
- **Recette finale (J4)** : validation de la version finale par le client, selon la section 7.
- **Tournoi test (J5)** : simulation d’une journée complète avec le comité.
- **Clarifications du règlement** : au fil de l’eau, par questions précises adressées à Marc Delvaux ; les réponses sont consignées en annexe et rattachées aux règles métier concernées.
 
# 7. Validation du projet
 
- **Qui valide et quand.** La validation est prononcée par Marc Delvaux, président du club et seul décideur. Jacques et René participent aux tests d’utilisabilité. La recette est réalisée en trois étapes : MVP (J1, fonctionnalités du MVP), version intermédiaire (J2) et version finale (J4, toutes les fonctionnalités indispensables puis souhaitables).
- **Sur quelle base.** La validation s’appuie sur :
  - les critères d’acceptation de la section 3.1, au minimum un par exigence des fonctionnalités indispensables ;
  - la vérification des exigences non fonctionnelles, selon les modalités indiquées dans le tableau de la section 3.2 ;
  - des cas réels fournis par le client (par exemple les résultats d’un tournoi précédent) : les classements, abandons et tableaux calculés par l’outil sont comparés au règlement, en particulier le départage à trois joueurs ou plus, les abandons et la construction du tableau final.
- **Suivi des anomalies.** Chaque anomalie est consignée dans une issue GitHub qui cite l’identifiant de l’exigence concernée (par exemple EF-11.3) et sa gravité (bloquante, majeure ou mineure).
- **Conditions d’acceptation.** La version finale est acceptée lorsque tous les critères d’acceptation des fonctionnalités indispensables sont satisfaits et qu’aucune anomalie bloquante ou majeure n’est ouverte. Les anomalies mineures restantes sont listées et planifiées.
 
# 8. Maintenance *(optionnel)*
 
- **Qui et jusqu’à quand.** L’équipe informatique (Groupe 2TL2-5) corrige les anomalies, c’est-à-dire les écarts par rapport au cahier des charges, signalées jusqu’à la défense du projet en janvier.
- **Comment signaler.** Les anomalies sont signalées et suivies comme décrit en section 7 (issue GitHub citant l’identifiant de l’exigence et la gravité).
- **Évolutions.** Les demandes d’évolution (hors cahier des charges) ne font pas partie de cette maintenance ; elles sont notées dans GitHub.
- **Facturation.** Aucune facturation n’a été discutée avec le client à ce stade (voir section 5).
- **Après janvier.** La reprise éventuelle de la maintenance pour les éditions suivantes est à préciser (Q-20).
 
# 9. Questions ouvertes
 
| **ID** | **Question** | **À poser à** | **Éléments impactés** | **Statut** |
| --- | --- | --- | --- | --- |
| Q-01 | Que recouvre l’expression « quatre tableaux » (catégories, niveaux) ? Un joueur peut-il s’inscrire à plusieurs tableaux, sachant que le droit d’inscription est de 8 € par tableau ? Y a-t-il un tableau final par tableau ? Les volumes de poules et de matchs indiqués sont-ils cohérents avec cette organisation ? | Marc Delvaux | D-01, D-02, D-03, D-04, F-02, F-05, F-12, RM-01, RM-07, ENF-07, glossaire | Ouverte |
| Q-02 | Quelle est la date exacte de l’Open de la Saint-Nicolas ? L’outil doit-il servir à l’édition de décembre 2026 ou à une édition suivante ? | Marc Delvaux | Section 4 (échéance fixe), 6.2, 6.3 | Ouverte |
| Q-03 | Quelles règles s’appliquent à l’abandon d’un joueur en cours de match, au forfait et à l’absence d’un joueur le jour du tournoi (résultat du match, effet sur le classement de poule et sur le tableau final, transmission à la fédération) ? | Marc Delvaux | F-10, F-11, F-12, F-14, D-03, nouvelle règle métier | Ouverte |
| Q-04 | Comment le règlement définit-il précisément le serpentin ? Comment traiter les joueurs sans classement officiel et les joueurs à classement égal ? | Marc Delvaux | RM-01, F-05, D-01 | Ouverte |
| Q-05 | Quand le nombre de joueurs ne permet pas de former uniquement des poules de 3 ou 4 (par exemple 5 joueurs), que faire ? Comment choisir entre plus de poules de 3 ou plus de poules de 4 ? En cas de conflit entre le serpentin et l’éloignement des joueurs du même club, lequel l’emporte ? | Marc Delvaux | RM-01, F-05 | Ouverte |
| Q-06 | Que recouvre l’expression « points terrain » (RM-03) ? Comment traiter un rapport de sets ou de points quand un joueur n’a perdu aucun set ou aucun point ? Quand un critère de départage sépare un joueur mais laisse les autres à égalité, repart-on de la confrontation directe ? Qui effectue le tirage au sort (le juge-arbitre) et le système doit-il le proposer ? Qui tient le rôle de juge-arbitre ? | Marc Delvaux | RM-03, RM-04, F-11, glossaire | Ouverte |
| Q-07 | Un set se joue-t-il en 11 points avec deux points d’écart ? Le format du match (3 sets gagnants) est-il identique en poules et dans le tableau final ? | Marc Delvaux | RM-02, F-08 | Ouverte |
| Q-08 | Combien de joueurs sont qualifiés au total ? Quand le nombre de qualifiés n’est pas une puissance de 2, y a-t-il des exempts et lesquels ? Comment sont ordonnées les têtes de série et placés les autres qualifiés ? | Marc Delvaux | RM-05, RM-06, F-12, D-03, D-04 | Ouverte |
| Q-09 | Quel est exactement l’effet du statut « impayé » (exclusion de la génération des poules, pas de feuille de match, autre) ? Les joueurs absents ou impayés sont-ils inclus dans la génération des poules ? | Marc Delvaux | RM-08, F-04, F-05 | Ouverte |
| Q-10 | Faut-il pouvoir corriger la fiche d’un joueur après son encodage, ou retirer un joueur qui se désiste avant le tirage ? Le classement officiel est-il obligatoire pour tous les joueurs ? | Marc Delvaux | D-01, F-02, F-03, F-05 | Ouverte |
| Q-11 | Quelles colonnes et quel format contient le fichier Excel ou CSV des inscrits ? Que faire si une ligne est invalide : importer les lignes valides ou refuser tout le fichier ? | Marc Delvaux | F-01, D-01 | Ouverte |
| Q-12 | Quel est le format exact attendu par la fédération (modèle de formulaire, fichier, canal) ? Le score à transmettre est-il le score du match ou le détail set par set ? Tous les matchs, y compris ceux des poules, sont-ils transmis ? | Marc Delvaux | F-14, section 4, 1.2 | Ouverte |
| Q-13 | Existe-t-il un modèle actuel de feuille de match ? Quel en est le contenu, le format papier, et faut-il une feuille par match ? | Marc Delvaux | F-16, L-03 | Ouverte |
| Q-14 | Qui décide de l’ordre des matchs et de l’attribution des tables ? Comment débute un match dans l’outil (attribution de la table ou action distincte) ? Quel est le rôle des arbitres vis-à-vis de l’outil ? | Marc Delvaux | F-07, D-03, 1.2, 2.2 | Ouverte |
| Q-15 | Comment identifier le président et les bénévoles sur un même ordinateur (nom, code) ? Qui peut consulter le journal ? Quelles actions sont précisément tracées ? | Marc Delvaux | F-18, F-19, D-05, D-06, RM-09, RM-10 | Ouverte |
| Q-16 | Que doit-il se passer si un score de poule est corrigé après la génération du tableau final ? Que se passe-t-il si le président déplace un joueur alors que des matchs de poule ont été joués ? Quelles modifications du tableau final le président doit-il pouvoir effectuer ? | Marc Delvaux | F-06, F-09, F-12, F-17 | Ouverte |
| Q-17 | Quelle durée de conservation des données personnelles (30 jours provisoires) et faut-il les supprimer ou les anonymiser ? Quelle conservation pour les poules, matchs, résultats, tableau final et journal ? Faut-il retarder la purge tant que l’export fédération n’a pas été fait ? Quelles informations exactes l’affichage peut-il montrer (club, classement) ? | Marc Delvaux | D-01 à D-06, F-13, F-15, section 4, ENF-06 | Ouverte |
| Q-18 | Quel matériel est disponible à la table de marque (ordinateur et son système, écran ou vidéoprojecteur pour l’affichage, imprimante) ? Quel délai de mise à jour de l’affichage est acceptable ? | Marc Delvaux | 2.1, F-13, F-16, ENF | Ouverte |
| Q-19 | La salle est-elle accessible dès 8 h 30 pour l’installation, alors qu’elle est mise à disposition de 9 h à 20 h ? | Marc Delvaux | 1.2, section 4 | Ouverte |
| Q-20 | Qui assure la maintenance et les évolutions après la défense de janvier (éditions suivantes) ? Une assistance est-elle attendue le jour de l’Open ? | Marc Delvaux | Section 8 | Ouverte |
 
# 10. Glossaire
 
| **Terme** | **Définition** |
| --- | --- |
| **Abandon** | Arrêt d’un match par l’un des joueurs avant sa fin. Conséquences à préciser (Q-03). |
| **Affichage public** | Page d’affichage local projetée dans la salle, qui présente les poules, les matchs, les résultats et les classements (F-13). |
| **Arbitre** | Personne qui encadre un match à une table (un arbitre par table). |
| **Bénévole** | Membre du comité (Jacques ou René) qui tient la table de marque le jour du tournoi. |
| **Classement officiel** | Classement attribué au joueur par la fédération ; il sert à constituer les poules (RM-01). |
| **Comité** | Groupe de trois personnes (le président et deux membres) qui gère le club et le tournoi. |
| **Départage** | Procédure qui permet de classer des joueurs à égalité de victoires dans une poule (RM-04). |
| **Exempt** | Place du tableau final dont le joueur passe un tour sans jouer, lorsque le nombre de qualifiés n’est pas une puissance de 2 (voir Q-08). |
| **Fédération provinciale** | Organisme qui récupère les résultats officiels des matchs pour mettre à jour les classements fédéraux. |
| **Feuille de match** | Document imprimé qui identifie un match (F-16). |
| **Forfait** | Non-participation d’un joueur à un match à venir. Conséquences à préciser (Q-03). |
| **Impayé** | Statut d’un joueur qui n’a pas payé le droit d’inscription (RM-08). |
| **Jour J** | Jour de l’Open de la Saint-Nicolas. |
| **Juge-arbitre** | Personne chargée de l’application du règlement pendant le tournoi, notamment du tirage au sort de départage (RM-04) ; son identité est à préciser (Q-06). |
| **Licence (numéro de)** | Identifiant fédéral d’un joueur, indispensable à l’export vers la fédération. |
| **MVP** | Minimum Viable Product : première version livrée, qui contient les fonctionnalités minimales apportant une plus-value au client (section 3.1). |
| **Open de la Saint-Nicolas** | Tournoi de tennis de table organisé par le TTC Les Raquettes du Bois au début du mois de décembre. |
| **Participant / joueur** | Personne inscrite au tournoi. |
| **Points terrain** | Expression employée dans RM-03 ; sa définition est à confirmer (Q-06). |
| **Poule** | Groupe de 3 ou 4 joueurs qui se rencontrent tous (RM-01). |
| **Président** | Marc Delvaux, président du club et coordonnateur du tournoi. |
| **Rapport des points** | Points gagnés divisés par points perdus, calculé sur les rencontres directes entre joueurs à égalité (RM-04). |
| **Rapport des sets** | Sets gagnés divisés par sets perdus, calculé sur les rencontres directes entre joueurs à égalité (RM-04). |
| **Recette** | Vérification par le client que le produit livré satisfait les critères d’acceptation. |
| **RGPD** | Règlement général sur la protection des données. |
| **Serpentin** | Méthode de répartition qui alterne le sens d’attribution des joueurs classés dans les poules (le 1er dans la poule A, le 2e dans la B, puis le 3e dans la B, le 4e dans la A, et ainsi de suite). Définition précise à confirmer avec le règlement (Q-04). |
| **Simple** | Match opposant un joueur à un autre joueur ; le tournoi ne comporte que des matchs en simple. |
| **Table de marque** | Table où les bénévoles encodent les scores et gèrent les joueurs le jour du tournoi. |
| **Tableau** | Division du tournoi dans laquelle les joueurs sont inscrits ; le droit d’inscription est de 8 € par tableau. Définition à préciser (Q-01). |
| **Tableau final** | Phase à élimination directe jouée l’après-midi, avec les deux premiers de chaque poule (RM-05). |
| **Tête de série** | Joueur placé dans le tableau final de façon à éviter une rencontre précoce avec un autre favori ; les premiers de poule sont têtes de série (RM-06). |
| **TUI / GUI** | Interface en mode texte (TUI) et interface graphique (GUI), imposées par le cadre du cours (section 4). |
 
# Annexes
 
- **Annexe A — Entretien avec le client.** Transcription de l’entretien avec le client (S4), disponible dans la page « Comptes-rendus des échanges client » du Wiki.
- **Annexe B — Clarifications du règlement.** Clarifications obtenues auprès du client, rattachées aux règles métier concernées (section 4).
 
| **Date** | **Règle concernée** | **Clarification obtenue** |
| --- | --- | --- |
| [à compléter] | [à compléter] | [à compléter] |
  