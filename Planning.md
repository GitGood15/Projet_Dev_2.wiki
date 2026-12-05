# Planning

Après le MVP, le projet évoluera selon les étapes suivantes :

# [DONE] Sprint 1 : Parcours principal et démonstration Kivy

- EF-01.1 : Ajouter un capitaine et associer une équipe à une soirée
- EF-01.2 : Rechercher un capitaine déjà enregistré
- EF-01.3 : Définir le nombre de participants de l'équipe
- EF-03.1 : Configurer le nombre de manches d'une soirée
- EF-03.2 : Configurer le nombre de questions par manche
- EF-03.3 : Inscrire les équipes participantes sans doublon
- EF-04.1 : Encoder les scores d'une équipe pour une manche
- EF-04.4 : Clôturer une soirée et afficher le classement final
- EF-08.1 : Sauvegarder automatiquement les données locales
- Démo CLI et démo graphique Kivy avec création de soirée, inscription, scores et classement

# Sprint 2 : Banque de questions et manches spéciales

- EF-02.1 : Ajouter une question avec sa réponse, son thème et son niveau de difficulté
- EF-02.2 : Supprimer une question du programme
- EF-02.3 : Empêcher la réutilisation d'une question pendant un an
- EF-07.1 : Sélectionner une manche à miser
- EF-07.2 : Encoder une mise comprise entre 1 et 5 points
- EF-07.3 : Ajouter la mise lors d'une bonne réponse
- EF-07.4 : Retirer la mise lors d'une mauvaise réponse
- Améliorer la gestion des manches via l'interface graphique

# Sprint 3 : Historique et championnat annuel

- EF-05.1 : Consulter l'historique des soirées
- EF-05.2 : Rechercher une soirée par date
- EF-05.3 : Rechercher une soirée par nom d'équipe
- EF-05.4 : Rechercher une soirée par profil de capitaine
- EF-06.1 : Conserver le résultat de chaque équipe à la clôture
- EF-06.2 : Ajouter les points de championnat selon le classement
- EF-06.3 : Calculer le classement annuel sur les dix meilleurs résultats
- EF-06.4 : Consulter le classement du championnat annuel
- EF-06.5 : Désigner le vainqueur puis réinitialiser les points après validation

# Sprint 4 : Interfaces utilisateur complètes

- Finaliser l'interface Kivy pour toutes les fonctionnalités du cahier des charges
- Unifier les parcours CLI, Kivy et interfaces disponibles
- EF-04.2 : Permettre la correction des scores après saisie
- EF-04.3 : Afficher ou masquer le classement pendant une soirée
- EF-08.2 : Exporter une sauvegarde sur un support externe
- EF-08.3 : Restaurer les données à partir d'une sauvegarde
- EF-09.1 : Annuler la dernière modification

# Etat d'avancement global

## [DONE] F-01 : Gérer les équipes

- EF-01.0 : Les profils de capitaines peuvent être créés pour un nouveau participant
- EF-01.1 : Un capitaine existant peut être retrouvé puis identifié
- EF-01.2 : Le nom de l'équipe est enregistré pour la soirée
- EF-01.3 : Le nombre de participants est enregistré et contrôlé
- EF-01.4 : Les points de soirée sont ajoutés au profil du capitaine à la clôture

## [PARTIEL] F-02 : Gérer et importer les questions

- EF-02.1 : Le modèle permet d'ajouter une question avec son niveau de difficulté
- EF-02.2 : Le modèle permet de supprimer une question
- EF-02.3 : Une question peut être bloquée pendant un an après utilisation

Le modèle et l'import depuis CSV/JSON sont présents dans l'application CLI, mais ce parcours reste à finaliser dans la démo Kivy.

## [DONE] F-03 : Organiser une soirée

- EF-03.1 : Le nombre de manches est configurable
- EF-03.2 : Le nombre de questions par manche est configurable
- EF-03.3 : Une équipe ou un capitaine ne peut pas être inscrit deux fois à la même soirée

## [PARTIEL] F-04 : Encoder les scores ainsi que les résultats

- EF-04.1 : Les scores classiques peuvent être enregistrés pour chaque équipe et manche
- EF-04.2 : Le modèle permet de modifier un score déjà encodé
- EF-04.3 : Le classement peut être masqué dans l'interface CLI
- EF-04.4 : Les points de championnat sont ajoutés au capitaine à la clôture

La saisie et l'affichage sont disponibles en CLI et dans la démo Kivy ; la correction complète reste à unifier dans la démo graphique.

## [PARTIEL] F-05 : Consulter le classement d'une soirée

- EF-05.1 : Le modèle permet de retrouver les soirées enregistrées
- EF-05.2 : La recherche par date est prise en charge
- EF-05.3 : La recherche par nom d'équipe est prise en charge
- EF-05.4 : La recherche par nom ou prénom de capitaine est prise en charge

La consultation détaillée de l'historique reste à exposer complètement dans les interfaces.

## [PARTIEL] F-06 : Gérer le championnat annuel

- EF-06.1 : Le résultat de chaque équipe est conservé à la clôture
- EF-06.2 : Les points de championnat sont attribués selon le rang
- EF-06.3 : Le classement annuel conserve les dix meilleurs résultats
- EF-06.4 : Le classement annuel peut être calculé et consulté dans l'interface CLI
- EF-06.5 : Le gagnant peut être déterminé et les points peuvent être réinitialisés par le modèle

## [PARTIEL] F-07 : Gérer les manches à miser

- EF-07.1 : Une manche peut être définie comme manche à miser
- EF-07.2 : Une mise peut être encodée entre 1 et 5 points
- EF-07.3 : Une bonne réponse ajoute la mise au score
- EF-07.4 : Une mauvaise réponse retranche la mise du score

La fonctionnalité existe dans le domaine et une interface de démonstration séparée ; elle reste à intégrer pleinement à la démo Kivy.

## [PARTIEL] F-08 : Sauvegarder et restaurer les données

- EF-08.1 : Les modifications sont sauvegardées automatiquement dans le fichier local JSON
- EF-08.2 : Un service d'export peut écrire une sauvegarde sur un chemin externe
- EF-08.3 : Le service permet de lire et restaurer une sauvegarde

La détection et la sélection du support USB restent à finaliser dans l'interface utilisateur.

## [DONE] F-09 : Annuler la dernière modification

- EF-09.1 : L'application peut conserver un état temporaire, le restaurer et sauvegarder l'état rétabli
