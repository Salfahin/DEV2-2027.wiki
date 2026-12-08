Page de modélisation
Groupe 2TL2-5 · Basée sur le cahier des charges version 3.0

## Déclaration d’usage de l’IA

- **Outil et modèle :** Claude Sonnet 5.5 (Anthropic), via claude.ai.
- **Étapes concernées :** modélisation (diagramme de classes, fiches de Use Case, diagramme Use Case).
- **Ce que l’IA a produit :** première version des diagrammes (code Mermaid), des fiches et des justifications, à partir du CdC v3 et du cours de modélisation.
- **Sources :** uniquement le CdC v3. Les points que le CdC ne tranche pas sont signalés par leur identifiant Q-xx et n’ont pas été supposés.

---
# 1. Diagramme de classes (modèle du domaine)

Ce diagramme ne contient que les classes du domaine, sans méthodes et sans interface. Les méthodes seront ajoutées à partir des diagrammes de séquence.

```mermaid
classDiagram
    direction TB

    class Joueur {
        -nom: str
        -prenom: str
        -club: str
        -numero_licence: str
        -classement_officiel: int [0..1]
        -statut_presence: StatutPresence
        -statut_paiement: StatutPaiement
    }

    class Poule {
        -numero: int
    }

    class LigneClassement {
        -rang: int
        -nombre_victoires: int
    }

    class Match {
        -identifiant: int
        -phase: PhaseMatch
        -numero_table: int [0..1]
        -etat: EtatMatch
        -mention: MentionMatch
    }

    class ScoreSet {
        -points_joueur1: int
        -points_joueur2: int
    }

    class TableauFinal {
    }

    class Qualification {
        -rang_poule: int
        -tete_de_serie: bool
        -position_arbre: int
    }

    class Utilisateur {
        -nom: str
        -role: RoleUtilisateur
        -moyen_identification: str
    }

    class EntreeJournal {
        -date_heure: datetime
        -description: str
    }

    class StatutPresence {
        <<enumeration>>
        PRESENT
        ABSENT
    }
    class StatutPaiement {
        <<enumeration>>
        PAYE
        IMPAYE
    }
    class EtatMatch {
        <<enumeration>>
        A_VENIR
        EN_COURS
        TERMINE
    }
    class MentionMatch {
        <<enumeration>>
        AUCUNE
        ABANDON
        FORFAIT
    }
    class PhaseMatch {
        <<enumeration>>
        POULE
        TOUR_ELIMINATOIRE
    }
    class RoleUtilisateur {
        <<enumeration>>
        PRESIDENT
        BENEVOLE
    }

    Poule "0..1" o-- "3..4" Joueur : regroupe
    Poule "1" *-- "3..4" LigneClassement : classement
    LigneClassement "*" --> "1" Joueur : concerne
    Poule "0..1" *-- "3..6" Match : comprend
    TableauFinal "0..1" *-- "1..*" Match : comprend
    TableauFinal "1" *-- "1..*" Qualification : qualifies
    Qualification "*" --> "1" Joueur : joueur qualifie
    Qualification "*" --> "1" Poule : poule d'origine
    Match "*" --> "0..1" Joueur : joueur1
    Match "*" --> "0..1" Joueur : joueur2
    Match "*" --> "0..1" Joueur : vainqueur
    Match "*" --> "0..1" Joueur : joueur concerne par abandon ou forfait
    Match "1" *-- "0..5" ScoreSet : sets
    EntreeJournal "*" --> "1" Utilisateur : auteur

    Joueur ..> StatutPresence
    Joueur ..> StatutPaiement
    Match ..> EtatMatch
    Match ..> MentionMatch
    Match ..> PhaseMatch
    Utilisateur ..> RoleUtilisateur
```

## 1.1. Origine des classes dans le CdC

| Classe | Source dans le CdC |
| --- | --- |
| Joueur | D-01 ; RM-07 et RM-08 pour le paiement |
| Poule | D-02 ; RM-01 pour la taille de 3 ou 4 joueurs |
| LigneClassement | « classement actualisé » de D-02 ; EF-11.6 |
| Match | D-03 ; EF-07.1 (table), EF-07.4 (état), EF-10.3 (mention) |
| ScoreSet | « score détaillé par set » de D-03 ; RM-02 (au plus 5 sets) |
| TableauFinal | D-04 |
| Qualification | D-04 : poule d’origine, rang, tête de série, position dans l’arbre |
| Utilisateur | D-06 ; RM-09 (deux rôles) |
| EntreeJournal | D-05 ; RM-10 |

## 1.2. Choix de modélisation

- **Agrégation Poule → Joueur.** Un joueur existe avant d’être placé dans une poule (F-01, F-02) et peut changer de poule (F-06). La multiplicité 0..1 côté Poule vient de EF-05.2, et 3..4 de RM-01.
- **Composition Poule → Match et TableauFinal → Match.** Un match n’existe que dans sa poule ou son tableau (EF-05.5, EF-12.5). Il appartient à l’un ou à l’autre, jamais aux deux : cette contrainte sera exprimée dans le code. Une seule classe Match, comme dans D-03.
- **3..6 matchs par poule.** Une poule de 3 joueurs compte 3 matchs, une poule de 4 en compte 6 (EF-05.5). Le diagramme n’exprime pas le « soit 3, soit 6 ».
- **Joueurs d’un match en 0..1.** Les matchs du tableau final sont générés d’un coup (EF-12.5) ; les joueurs des tours suivants ne sont pas connus à la création. Le vainqueur est connu seulement quand le match est terminé.
- **ScoreSet en composition.** Le départage (RM-04) utilise les sets et les points ; un match compte de 0 à 5 sets (RM-02).
- **LigneClassement en composition de Poule.** Le classement est une donnée de D-02. Les tirages au sort en attente (EF-11.4) seront précisés avec le diagramme de séquence de F-11.
- **Qualification, classe d’association.** D-04 attache au joueur qualifié des informations propres au tableau (rang, tête de série, position), qui ne peuvent pas être des attributs de Joueur.
- **Numéro de table en attribut de Match.** D-03 parle de « table attribuée » sans autre information. Les 12 tables sont une contrainte de F-07.
- **Phase du match.** POULE et TOUR_ELIMINATOIRE, à affiner après Q-08.
- **Énumérations** pour les statuts et rôles, qui ont des valeurs fixes dans D-01, D-03 et D-06.

## 1.3. Ce qui n’est volontairement pas modélisé

- **Classe Tournoi :** le CdC exclut la conservation d’un tournoi à l’autre (2.3).
- **Les « quatre tableaux » :** leur nature est inconnue (Q-01). Une classe pourrait apparaître ensuite.
- **Fédération, Participants, Organisateur :** ce sont des acteurs, pas des concepts du domaine.
- **Conservation et purge (F-15) :** ce sont des comportements, pas de la structure.

---

# 2. Fiches de Use Case

**Lecture des fiches**

- Chaque fiche porte l’identifiant et le nom de la fonctionnalité du CdC (F-xx).
- Les règles sont citées (EF-xx.y, RM-xx), pas réécrites.
- **Précondition commune :** pour toute fonctionnalité qui modifie des données, l’utilisateur est identifié (EF-19.1).
- Quand une règle dépend d’une question ouverte, la fiche renvoie à la question (Q-xx) sans présumer de la réponse.

## F-19 : S’identifier

**Acteur :** président, bénévole

**Précondition :** l’application est lancée ; l’utilisateur existe dans le système (D-06 ; création : Q-15).

**Scénario nominal :**
1. L’utilisateur demande à s’identifier.
2. Le système demande les éléments d’identification (modalités : Q-15).
3. L’utilisateur les fournit.
4. Le système reconnaît l’utilisateur et son rôle (président ou bénévole, EF-19.2).
5. Le système donne accès aux fonctionnalités correspondant à son rôle.

**Alternatives :**
- 3a. L’identification échoue : le système refuse l’accès ; aucune fonctionnalité de modification n’est accessible (EF-19.1) et un message explicite s’affiche (ENF-08).

**Postcondition :** l’utilisateur est identifié avec son rôle ; toute modification qu’il effectue lui est associée (EF-19.3, RM-10).

## F-01 : Importer des participants

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; un fichier Excel ou CSV contenant la liste des inscrits est disponible (contenu : Q-11).

**Scénario nominal :**
1. L’organisateur sélectionne le fichier à importer.
2. Le système vérifie que le fichier est de type Excel ou CSV (EF-01.4).
3. Le système contrôle chaque ligne avec les mêmes contrôles que l’encodage manuel (EF-01.2).
4. Le système enregistre les lignes conformes comme participants (EF-01.1, D-01).
5. Le système affiche le nombre de joueurs importés et les lignes non conformes avec leur motif (EF-01.3).

**Alternatives :**
- 2a. Le fichier n’est ni Excel ni CSV : message d’erreur, aucun joueur enregistré (EF-01.4).
- 3a. Une ligne est non conforme (champ obligatoire absent, numéro de licence déjà présent) : elle n’est pas enregistrée et figure dans le compte rendu (EF-01.2, EF-02.1, EF-02.2). Sort exact des lignes non conformes : Q-11.

**Postcondition :** les joueurs des lignes conformes figurent dans la liste des participants (F-03) ; l’import est tracé (RM-10).

## F-02 : Encoder un participant

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19).

**Scénario nominal :**
1. L’organisateur saisit le nom, le prénom, le club, le numéro de licence et le classement officiel du joueur.
2. Il valide.
3. Le système contrôle les informations (EF-02.1, EF-02.2).
4. Le système enregistre le joueur (D-01) et l’affiche dans la liste des participants (EF-02.3).

**Alternatives :**
- 3a. Le nom, le prénom, le club ou le numéro de licence n’est pas renseigné : refus avec message, joueur non enregistré (EF-02.1 ; traitement du classement officiel : Q-10).
- 3b. Le numéro de licence existe déjà : refus avec message, joueur non enregistré (EF-02.2).

**Postcondition :** le joueur figure dans la liste des participants (F-03) ; l’encodage est tracé (RM-10).

## F-03 : Consulter la liste des participants

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19).

**Scénario nominal :**
1. L’organisateur demande la liste des participants.
2. Le système affiche chaque participant avec son nom, son prénom, son club, son numéro de licence, son classement officiel, son statut de présence et son statut de paiement (EF-03.1).

**Alternatives :** aucune prévue au CdC.

**Postcondition :** la liste reflète, sans action supplémentaire, tout encodage, import ou pointage (EF-03.2). Aucune donnée n’est modifiée.

## F-04 : Pointer présence et paiement

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; le joueur est enregistré (F-01 ou F-02).

**Scénario nominal :**
1. L’organisateur sélectionne un joueur.
2. Il indique s’il est présent ou absent (EF-04.1).
3. Il indique s’il a payé ou non le droit d’inscription (EF-04.2, RM-07).
4. Le système enregistre les statuts et les affiche.
5. L’organisateur peut demander la liste isolée des joueurs en situation d’impayé (EF-04.3, RM-08).

**Alternatives :** aucune prévue au CdC. Les conséquences du statut « impayé » sont à préciser (Q-09).

**Postcondition :** les statuts de présence et de paiement du joueur sont à jour dans la liste (F-03) ; le pointage est tracé (RM-10).

## F-05 : Générer des poules

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; les joueurs sont encodés. Les joueurs pris en compte (présents, payés) restent à préciser (Q-09).

**Scénario nominal :**
1. L’organisateur demande la génération des poules.
2. Le système répartit les joueurs en poules de 3 ou 4 joueurs (EF-05.1), chaque joueur dans une seule poule (EF-05.2), selon la méthode du serpentin (EF-05.3), en évitant, dans les conditions prévues, deux joueurs du même club dans une poule (EF-05.4, RM-01).
3. Le système génère les matchs de chaque poule, chaque joueur rencontrant chacun des autres (EF-05.5).
4. Le système affiche les poules.

**Alternatives :**
- 2a. Le nombre de joueurs ne permet pas de former uniquement des poules de 3 ou 4 : comportement à préciser (Q-05).
- 2b. Conflit entre le serpentin et l’éloignement des joueurs du même club : priorité à préciser (Q-05).

**Postcondition :** les poules (D-02) et leurs matchs (D-03) existent ; la génération est tracée (RM-10).

## F-06 : Modifier une poule

**Acteur :** président

**Précondition :** président identifié (F-19) ; les poules sont générées (F-05).

**Scénario nominal :**
1. Le président choisit un joueur et la poule de destination.
2. Le système vérifie que les deux poules concernées conservent 3 ou 4 joueurs (EF-06.3, RM-01).
3. Le système déplace le joueur et met à jour la composition des deux poules et leurs matchs (EF-06.1, EF-06.4).

**Alternatives :**
- 1a. L’utilisateur identifié est un bénévole : refus avec message, composition inchangée (EF-06.2, RM-09).
- 2a. Le déplacement amènerait une poule à moins de 3 ou à plus de 4 joueurs : refus avec message (EF-06.3).
- 3a. Des matchs de poule ont déjà été joués : conséquences à préciser (Q-16).

**Postcondition :** le joueur figure dans sa nouvelle poule uniquement ; le déplacement est tracé (RM-10).

## F-07 : Attribuer une table et suivre les matchs

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; des matchs « à venir » existent (F-05).

**Scénario nominal :**
1. L’organisateur choisit un match à venir.
2. Il choisit l’une des 12 tables (EF-07.1).
3. Le système vérifie que la table est libre et qu’aucun des deux joueurs n’est engagé dans un match en cours (EF-07.2, EF-07.3).
4. Le système attribue la table et affiche le match avec son état et sa table (EF-07.4).
5. Le système met à jour la vue des tables libres et occupées (EF-07.5).

**Alternatives :**
- 3a. La table est occupée par un match en cours : refus avec message (EF-07.2).
- 3b. Un des joueurs est déjà engagé dans un match en cours : refus avec message (EF-07.3).
- 4a. Le début effectif d’un match (attribution ou action distincte) est à préciser (Q-14).

**Postcondition :** le match porte sa table et son état ; la vue des tables est à jour (EF-07.5).

## F-08 : Encoder un résultat

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; le match existe et ses deux joueurs sont connus.

**Scénario nominal :**
1. L’organisateur sélectionne le match.
2. Il encode le score de chaque set (EF-08.1).
3. Le système vérifie que le résultat est compatible avec le format du match (EF-08.2, RM-02).
4. Le système désigne le vainqueur (EF-08.3).
5. Le système passe le match à l’état « terminé » (EF-08.4).
6. Le système recalcule le classement de la poule concernée (F-11, « include »).

**Alternatives :**
- 3a. Le résultat est incompatible avec le format du match : refus avec message, rien n’est enregistré (EF-08.2, ENF-08). Validation des points d’un set : Q-07.

**Postcondition :** le score détaillé, le vainqueur et l’état « terminé » sont enregistrés ; le classement est à jour ; l’encodage est tracé (RM-10).

## F-09 : Corriger un résultat

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; le résultat du match a déjà été encodé (F-08).

**Scénario nominal :**
1. L’organisateur sélectionne un match dont le résultat est encodé.
2. Il corrige le score détaillé (EF-09.1).
3. Le système applique les mêmes contrôles que lors de l’encodage (EF-09.2, EF-08.2).
4. Le système remplace l’ancien score et recalcule le vainqueur (EF-09.3).
5. Le système recalcule le classement concerné (F-11, « include »).

**Alternatives :**
- 3a. Le nouveau résultat est incompatible avec le format du match : refus avec message, ancien score conservé (EF-09.2).
- 5a. Un tableau final a déjà été généré : conséquences à préciser (Q-16).

**Postcondition :** le nouveau score et le nouveau vainqueur remplacent les anciens ; le classement est à jour ; la correction est tracée (RM-10).

## F-10 : Déclarer un abandon ou forfait

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; pour un abandon, le match est en cours ; pour un forfait, le match est à venir.

**Scénario nominal :**
1. L’organisateur sélectionne le match et le joueur concerné.
2. Il déclare l’abandon (EF-10.1) ou le forfait (EF-10.2).
3. Le système enregistre la mention dans le match (EF-10.3, D-03).
4. Le système recalcule les classements concernés (EF-11.5, F-11, « include »).

**Alternatives :**
- 3a. Les conséquences sur le résultat du match, les classements, le tableau final et l’export dépendent de règles du règlement non encore connues : alternatives à compléter après Q-03.

**Postcondition :** le match porte la mention « abandon de X » ou « forfait de X » ; la déclaration est tracée (RM-10).

## F-11 : Calculer et consulter le classement d’une poule

**Acteur :** organisateur (le calcul est automatique)

**Précondition :** organisateur identifié (F-19) ; la poule existe (F-05).

**Scénario nominal :**
1. Un résultat est encodé, corrigé ou un abandon ou forfait est déclaré (F-08, F-09, F-10), ou l’organisateur demande à consulter un classement.
2. Le système classe les joueurs de la poule selon leur nombre de victoires (EF-11.1, RM-03).
3. S’il n’y a pas d’égalité, le classement est établi.
4. Le système affiche le classement avec, pour chaque joueur, son rang et son nombre de victoires (EF-11.6).

**Alternatives :**
- 3a. Égalité entre deux joueurs : confrontation directe (EF-11.2, RM-04 cas 1).
- 3b. Égalité entre trois joueurs ou plus : rapport des sets puis rapport des points sur les seuls matchs entre les joueurs à égalité (EF-11.3, RM-04 cas 2 a et b).
- 3c. L’égalité persiste : le système signale qu’un tirage au sort est nécessaire entre les joueurs concernés (EF-11.4, RM-04 cas 2 c ; modalités : Q-06).

**Postcondition :** le classement de la poule est actualisé sans action supplémentaire (EF-11.5, D-02) ; la génération du tableau final (F-12) n’est possible que sans tirage au sort en attente.

## F-12 : Générer le tableau final

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; tous les matchs de poule sont terminés et tous les classements sont établis, sans tirage au sort en attente (EF-12.1).

**Scénario nominal :**
1. L’organisateur demande la génération du tableau final.
2. Le système retient les deux premiers de chaque poule, et eux seuls (EF-12.2, RM-05).
3. Le système attribue aux premiers de poule le statut de têtes de série (EF-12.3, RM-06).
4. Le système place le premier et le deuxième d’une même poule dans des moitiés opposées du tableau (EF-12.4, RM-06).
5. Le système génère les matchs du tableau final et l’affiche (EF-12.5).

**Alternatives :**
- 1a. Un match de poule n’est pas terminé ou un tirage au sort est en attente : refus avec message (EF-12.1).
- 2a. Le nombre de qualifiés n’est pas une puissance de 2 : traitement à préciser (Q-08).

**Postcondition :** le tableau final (D-04) et ses matchs (D-03) existent ; la génération est tracée (RM-10).

## F-13 : Afficher les résultats à l’écran

**Acteur :** participants (lecture seule)

**Précondition :** la page d’affichage est ouverte sur l’écran de projection de la salle, distinct de l’écran de la table de marque (EF-13.1 ; matériel : Q-18).

**Scénario nominal :**
1. Les participants consultent la page d’affichage.
2. Le système présente les poules, les matchs et leurs résultats, les classements et le tableau final (EF-13.2).
3. Un résultat est encodé à la table de marque : la page se met à jour sans action manuelle (EF-13.3).

**Alternatives :** aucune prévue au CdC. Délai de mise à jour acceptable : Q-18.

**Postcondition :** l’affichage reflète l’état actuel du tournoi. Il ne montre ni numéros de licence ni statut de paiement (EF-13.4). Aucune donnée n’est modifiée.

## F-14 : Exporter les résultats pour la fédération

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; des matchs sont terminés.

**Scénario nominal :**
1. L’organisateur demande l’export des résultats.
2. Le système retient les matchs terminés (EF-14.3).
3. Le système génère une ligne par match avec les numéros de licence des deux joueurs et le score (EF-14.1), conformément au modèle du client (EF-14.2).
4. Le système fournit le document à l’organisateur.

**Alternatives :**
- 2a. Un match n’est pas terminé : il ne figure pas dans le document (EF-14.3).
- 3a. Format exact, détail du score et traitement des matchs abandonnés : à préciser (Q-12, Q-03).

**Postcondition :** le document destiné à la fédération est disponible (L-04). L’ordre de l’export et de la purge (F-15) est à préciser (Q-17).

## F-15 : Purger les données

**Acteur :** système

**Précondition :** la durée de conservation est écoulée (30 jours après la fin du tournoi, valeur provisoire : Q-17).

**Scénario nominal :**
1. Le système constate que l’échéance est atteinte.
2. Le système supprime ou anonymise les données personnelles des joueurs (EF-15.1, D-01 ; choix : Q-17).
3. Les données personnelles ne sont plus consultables dans l’application ni dans les documents générés (EF-15.2).

**Alternatives :**
- 1a. L’échéance n’est pas atteinte (par exemple 29 jours après la fin) : les données restent consultables (EF-15.1).

**Postcondition :** ni la liste des participants ni un nouvel export ne contiennent le nom, le prénom, le club ou le numéro de licence d’un joueur (EF-15.2).

## F-16 : Imprimer les feuilles de match

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19) ; des matchs existent (F-05, F-12) ; une imprimante est disponible (Q-18).

**Scénario nominal :**
1. L’organisateur choisit les matchs dont il veut les feuilles.
2. Le système génère une feuille imprimable par match (EF-16.1).
3. Chaque feuille identifie le match : noms des deux joueurs et phase (EF-16.2).
4. L’organisateur imprime les feuilles.

**Alternatives :** aucune prévue au CdC. Modèle, contenu complet et format papier : Q-13.

**Postcondition :** les feuilles de match sont imprimées ; aucune donnée n’est modifiée.

## F-17 : Modifier le tableau final

**Acteur :** président

**Précondition :** président identifié (F-19) ; le tableau final est généré (F-12).

**Scénario nominal :**
1. Le président choisit la modification à effectuer (nature des modifications possibles : Q-16).
2. Le système enregistre la modification et la reflète dans le tableau et dans les matchs concernés (EF-17.1).

**Alternatives :**
- 1a. L’utilisateur identifié est un bénévole : refus avec message, tableau inchangé (EF-17.2, RM-09).

**Postcondition :** le tableau final reflète la modification ; elle est tracée (RM-10).

## F-18 : Consulter le journal des modifications

**Acteur :** organisateur

**Précondition :** organisateur identifié (F-19). Les utilisateurs autorisés à consulter le journal sont à préciser (Q-15).

**Scénario nominal :**
1. L’organisateur demande le journal.
2. Le système affiche les modifications enregistrées, avec pour chacune son auteur, sa date et son heure, et la modification effectuée (EF-18.1, D-05).
3. Les modifications sont présentées par ordre chronologique (EF-18.2).

**Alternatives :** aucune prévue au CdC. Actions précisément tracées : Q-15.

**Postcondition :** aucune donnée n’est modifiée.

---

# 3. Diagramme Use Case

```mermaid
flowchart LR
    PAR(["👤 Participants<br/>(lecture seule)"])
    ORG(["👤 Organisateur<br/>(rôle générique)"])
    PRE(["👤 Président"])
    BEN(["👤 Bénévole"])
    SYS_A(["⚙️ Système<br/>(acteur automatique)"])

    PRE -- "hérite de" --> ORG
    BEN -- "hérite de" --> ORG

    subgraph SYS["Système : application de gestion de l'Open de la Saint-Nicolas"]
        direction TB
        F19(["S'identifier<br/>F-19"])
        F01(["Importer des participants<br/>F-01"])
        F02(["Encoder un participant<br/>F-02"])
        F03(["Consulter la liste des participants<br/>F-03"])
        F04(["Pointer présence et paiement<br/>F-04"])
        F05(["Générer des poules<br/>F-05"])
        F06(["Modifier une poule<br/>F-06"])
        F07(["Attribuer une table et suivre les matchs<br/>F-07"])
        F08(["Encoder un résultat<br/>F-08"])
        F09(["Corriger un résultat<br/>F-09"])
        F10(["Déclarer un abandon ou forfait<br/>F-10"])
        F11(["Calculer et consulter le classement d'une poule<br/>F-11"])
        F12(["Générer le tableau final<br/>F-12"])
        F13(["Afficher les résultats à l'écran<br/>F-13"])
        F14(["Exporter les résultats pour la fédération<br/>F-14"])
        F15(["Purger les données<br/>F-15"])
        F16(["Imprimer les feuilles de match<br/>F-16"])
        F17(["Modifier le tableau final<br/>F-17"])
        F18(["Consulter le journal des modifications<br/>F-18"])
    end

    ORG --- F01
    ORG --- F02
    ORG --- F03
    ORG --- F04
    ORG --- F05
    ORG --- F07
    ORG --- F08
    ORG --- F09
    ORG --- F10
    ORG --- F11
    ORG --- F12
    ORG --- F14
    ORG --- F16
    ORG --- F18
    ORG --- F19
    PRE --- F06
    PRE --- F17
    PAR --- F13
    SYS_A --- F15

    F08 -. "«include»" .-> F11
    F09 -. "«include»" .-> F11
    F10 -. "«include»" .-> F11
```

**Légende :** ovale = acteur ou use case ; cadre = frontière du système ; trait plein = association ; « hérite de » = généralisation (le président et le bénévole sont des organisateurs) ; pointillé « include » = le use case de départ déclenche toujours celui d’arrivée.

## 3.1. Choix de modélisation

- **Acteurs.** Ils viennent de la section 2.2 du CdC : Organisateur, Président, Bénévole, Système et Participants. Le président et le bénévole héritent de l’organisateur (RM-09) ; le président a en plus F-06 et F-17 (EF-06.2, EF-17.2).
- **F-19 « S’identifier ».** Aucun « include » n’est tracé vers tous les use cases qui modifient des données (EF-19.1) pour garder le diagramme lisible. Cette précondition figure dans les fiches.
- **Les trois « include » vers F-11** viennent de EF-08.4, EF-09.3 et EF-11.5 : le classement est recalculé après chaque encodage, correction, abandon ou forfait.
- **F-12 n’« include » pas F-11.** EF-12.1 la rend seulement conditionnelle ; c’est une précondition de la fiche.
- **Fédération provinciale non dessinée :** le CdC précise qu’elle n’utilise pas l’application (2.2) ; elle reçoit le document produit par F-14.
- **Système (F-15) :** le CdC en fait l’acteur de la purge.
4. Diagramme de séquence
4.1
4.2
4.3

