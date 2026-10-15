---
creation-date: 2026-10-11
---
# Cahier des charges - Application gestion d'une soirée quiz

*Dans ce template, seuls les titres sont à conserver : supprimez les explications et les exemples avant d'y ajouter le contenu propre à votre projet*

*Bien que divers exemples dans différents domaines sont présentés dans ce document, l'exemple principal utilisé concerne un système de prise de rendez-vous dans un cabinet médical.*  

*Ce template a été rédigé le 27/09/2026 par V. Van den Schrieck dans sa version initiale, et corrigé/amélioré par interaction avec l'outil IA Claude Opus 5.5. (Moyen) le même jour (détection des incohérences et typos + diverses suggestions dont l'usage d'une convention d'identification)

# Informations sur le document

- **Titre :** Application de gestion d'une soirée quiz
- **Auteurs :** 2TL1-1
- **Validation par le client :** xxx

| Version | Date | Modification |
| --- | --- | --- |
| 1.0 | 10/10 | Première version, après l'entretien avec le gérant du café |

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

## 1.1. Présentation du client / de l'entreprise

Le Comptoir des Curieux est un café situé à Louvain-la-Neuve, représenté par M. Mertens, qui organise chaque semaine des soirées quiz. Ces soirées réunissent généralement entre 10 et 16 équipes qui s'affrontent sur plusieurs manches.

M. Mertens prépare les questions, anime les soirées et assure le suivi des scores et du classement. Il souhaite simplifier l'organisation de ces événements tout en conservant leur ambiance conviviale et compétitive.

## 1.2. Présentation du projet

**Situation actuelle.** Les questions sont préparées et projetées avec PowerPoint. Les équipes inscrivent leurs réponses sur papier, puis corrigent celles des autres équipes. Gaët récupère les scores et établit manuellement le classement. La manche à miser nécessite également un suivi particulier des mises et des points gagnés ou perdus.

Cette organisation pose plusieurs problèmes :

* les calculs manuels entraînent des risques d'erreurs et ralentissent les soirées ;
* la préparation des questions est longue, notamment lorsqu'elles proviennent de fichiers PowerPoint ou Excel ;
* le suivi du championnat annuel, basé sur les dix meilleurs résultats de chaque équipe, demande du temps ;
* les changements de nom des équipes compliquent la conservation de leur historique.

**Parties prenantes**

| Parties prenantes | Rôle |
| --- | --- |
| M. Mertens, Gérant du café | Client et utilisateur principal. Définit les besoins et valide la solution. |
| Équipes participantes | Bénéficiaires indirects du système, grâce à un suivi plus fiable des scores.  |
| Groupe 2TL1-1 (étudiants) | Prestataire. Réalise l'application |

**Grandes lignes du projet.** Développer une application permettant de gérer les équipes, les scores, les mises et les classements. PowerPoint sera conservé pour projeter les questions, les images et la musique. L'application fonctionnera sur l'ordinateur du café, sans dépendre d'Internet, et permettra de sauvegarder les données sur une clé USB.

## 1.3. Objectifs du projet 

1. **Automatisation des scores :** calculer automatiquement les points des équipes, y compris ceux de la manche à miser.
2. **Classement automatique :** mettre à jour le classement de chaque soirée dès que les scores sont modifiés.
3. **Gestion des questions :** faciliter l'importation et l'organisation des questions et éviter leur réutilisation avant un an.
4. **Suivi des équipes :** conserver l'historique des résultats malgré les changements de nom des équipes.
5. **Gestion du championnat :** calculer automatiquement le classement annuel en retenant les dix meilleurs résultats de chaque équipe.
6. **Protection des données :** sauvegarder les données et permettre d'annuler la dernière modification en cas d'erreur.

**Plus-value attendue.** Réduction du temps consacré aux calculs et à la préparation, diminution des erreurs de classement et meilleure gestion du championnat annuel. Gaët pourra ainsi se concentrer davantage sur l'animation des soirées.

**Risques en cas de non-réalisation, alternatives.** Les calculs manuels, les risques d'erreurs et les difficultés de suivi du championnat persisteront. Le maintien de PowerPoint et des méthodes actuelles reste possible, mais ne résout pas ces problèmes.

# 2. Description générale

## 2.1. Vue d'ensemble du produit et de son environnement

L'application sera utilisé par M. Mertens depuis l'ordinateur du Comptoir des Curieux. Elle permettra de gérer les équipes, les questions, les scores des soirées et le classement du championnat annuel.

Le café utilise actuellement PowerPoint pour préparer et projeter les questions. Celui-ci sera conservé pour afficher les questions, les images et diffuser la musique. L'application fonctionnera localement, sans connexion internet obligatoire. Les données seront enregistrées automatiquement sur l'ordinateur et pourront être sauvegardées sur clé USB.

## 2.2. Profils utilisateurs (acteurs)

| Acteur | Description |
| --- | --- |
| M. Mertens | Responsable du café et utilisateur principal. Prépare et anime les quiz, encode les scores et consulte les classements. |
| Équipes participantes | Participent aux soirées quiz. Elles bénéficient d'un calcul plus fiable des scores et d'un suivi du championnat.  |
| Groupe 2TL1-1 (étudiants) | Conçoit, développe et teste l'application selon les besoins exprimés par M. Mertens. |

## 2.3. Périmètre

**Inclus :**
* La gestion des équipes et de leurs capitaines.
* La gestion et l’importation des questions depuis des fichiers.
* Le suivi de l’historique des questions et la prévention de leur réutilisation pendant un an.
* L’encodage et le calcul automatique des scores, y compris ceux de la manche à miser.
* L’affichage du classement de chaque soirée.
* Le calcul du classement annuel en retenant les dix meilleurs résultats de chaque équipe.
* La sauvegarde des données et l’annulation de la dernière modification.

**Exclus :**
* Le remplacement de PowerPoint pour la projection des questions, des images et de la musique.
* La nécessité d’une connexion Internet ou d’un service en ligne pour utiliser l’application.

## 2.4. Règles métier

- *RM-01 : Une partie dure environ 2H30, cette partie est divisée en 6 manches de 8 questions.*
- *RM-02 : La soirée quiz se déroulera chaque mardi de 20H à 22H30.*
- *RM-03 : Une équipe est représentée par un nom ainsi qu'un capitaine.*
- *RM-04 : Une équipe peut changer de nom, elle reste la même équipe et son historique est conservé.*
- *RM-05 : Une question a un délais d'un an avant de pouvoir être reposée.*
- *RM-06 : Les équipes corrigent les réponses des autres et les scores sont ensuite encodés dans l'application.*
- *RM-07 : Le classement final est établi selon le nombre de points accumulés à chaque manche.*
- *RM-08 : Si 2 équipes sont à égalité une question subsidiaire sort pour départager les équipes.*
- *RM-09 : Une bonne réponse rapporte 1 point. Une mauvaise réponse ne fait perdre aucun point, sauf dans les manche à miser.*
- *RM-10 : Lors de la manche à miser, chaque équipe mise entre 1 et 5 points par question. Une bonne réponse rapporte le montant misé et une mauvaise réponse le fait perdre.*
- *RM-11 : Le nombre d'équipes participantes est généralement compris entre 10 et 16. Des équipes peuvent être ajoutées en cours de soirée.*
- *RM-12 : Le classement du championnat annuel est calculé à partir des dix meilleurs résultats de chaque équipe.*
- *RM-13 : Le classement d’une soirée attribue des points de championnat selon la position obtenue. Le premier reçoit 20 points et le dernier au minimum 5 points. Les règles exactes de répartition selon le nombre d’équipes restent à préciser.*
- *RM-14 : Les données doivent être enregistrées automatiquement pendant l’utilisation. Une sauvegarde manuelle sur clé USB doit également être possible, avec un rappel à la fin de chaque soirée.*
- *RM-15 : L’utilisateur doit pouvoir annuler sa dernière modification en cas d’erreur d’encodage.*


## 2.5. Données

**D-01 Équipe**

* _Contenue :_ identifiant unique, nom de l'équipe et capitaine.
* _Volume :_ environ 10 à 16 équipes par soirée.
* _Origine :_ équipes créées ou encodées au début de chaque soirée.
* _Conservation :_ l'identifiant permet de conserver l'historique des résultats malgré les changements de nom ou de capitaine.

**D-02 Question**

* _Contenue :_ énoncé, réponse attendue, thème, niveau de difficulté et historique d’utilisation.
* _Origine :_ questions créées par M. Mertens ou reçues dans des fichiers PowerPoint ou Excel.
* _Conservation :_ les questions sont conservées pour éviter leur réutilisation pendant un an après leur utilisation.

**D-03 Soirée quiz**

* _Contenue :_ date, équipes participantes, manches et résultats.

| *Opération* | *Acteur* | *Fonctionnalité* |
| --- | --- | --- |
| Création | --- | --- |
| Consultation | --- | --- |
| Suivi des résultats d'une soirée | --- | --- |

* _Conservation :_ les résultats sont conservés pour permettre le calcul du championnat annuel.

**D-04 Score**

* _Contenue :_ équipe concernée, manche, points obtenus et, pour la manche à miser, mise et résultat de la question.

| *Opération* | *Acteur* | *Fonctionnalité* |
| --- | --- | --- |
| Encodage | --- | --- |
| Calcul automatique | --- | --- |
| Consultation | --- | --- |
| Correction | --- | --- |

* _Particularité :_ le classement de la soirée est actualisé automatiquement après chaque modification des scores.

**D-05 Championnat annuel**

* _Contenue :_ équipes, résultats des soirées et points de championnat.
* _Calcul :_ classement établi sur base des dix meilleurs résultats de chaque équipe.

| *Opération* | *Acteur* | *Fonctionnalité* |
| --- | --- | --- |
| Mise à jour du classement | --- | --- |
| Consultation du classement  | --- | --- |

**D-06 Sauvegarde**

* _Contenu :_ données de l’application.
* _Destination :_ ordinateur du café et clé USB pour les sauvegardes manuelles.
* _Fonctionnement :_ sauvegarde automatique pendant l’utilisation et rappel pour effectuer une sauvegarde manuelle à la fin de chaque soirée.

# 3. Exigences

Une exigence est une condition **précise et vérifiable** que le système doit satisfaire. Elle répond soit à un besoin fonctionnel (ce que le système fait), soit à un autre impératif (la manière dont il fonctionne : performances, fiabilité, ...).


## 3.1. Exigences fonctionnelles



| ID     | Fonctionnalité            | Acteur(s) | Priorité        |
| ------ | ------------------------- | --------- | --------------- |
| *F-01* | *Gérer les équipes*       | *M.Mertens* | *Indispensable* |
| *F-02* | *Gérer et importer les question* | *M.Mertens*| *Indispensable*|
| *F-03* | *Organiser une soirée*    | *M.Mertens*| *Souhaitable*|
| *F-04* | *Encoder les scores ainsi que les résultats*| *M.Mertens*| *Indispensable*|
| *F-05* | *Consulter le classement d'une soirée*| *M.Mertens*| *Indispensable* |
| *F-06* | *Sauvegarder,restaurer ou annuler la dernière modification* | *M.Mertens*| *Souhaitable* |



### Minimum Viable Product

Le Minimum Viable Product est la première itération du projet : elle doit contenir le minimum de fonctionnalités possibles permettant d'offrir une plus-value au client.  
Ce MVP doit permettre une première démo rapide au client et/ou aux utilisateurs afin de tester si le projet part dans la bonne direction.  Il s'agit en quelque sorte d'un prototype.  

Pour définir le MVP : Listez la ou les fonctionnalités (ID et descriptif court) qui vous paraissent les plus prioritaires en terme de "business value", tout en constituant un produit cohérent bien que minimal.  Justifiez ce choix.  

### F-01 — Gérer les équipes

**Acteur(s) :** *M.Mertens* 

**Priorité :** *indispensable*

#### Description

*Au début de chaque soirée quizz, les chefs d'équipe viendront s'identifier chez M.Mertens et donnerons leur nom d'équipe du soir. Ils devront aussi indiquer le nombre de participants dans leur équipe (sans oublier de se compter lui même). A la fin de chaque soirée, le nombre de points accumuler par l'équipe sera ajouter au profil du chef d'équipe. Ainsi, le suivi des équipes sera moins hasardeux*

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

Le développement de ce projet ce fait dans le cadre d'un projet étudiant, il n'y'a donc pas de coût à prévoir pour le gérant du bar. La charge de travail est encore à être déterminée.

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