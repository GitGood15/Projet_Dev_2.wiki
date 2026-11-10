# Fiche F-02 : Gérer et importer les questions (Auteur : Ismail Mehane)

| Rubrique | F-02 Gérer et importer les questions | Réf. CdC |
| -------- | ------- | ------- |
Acteur | M. Mertens | F-02
Précondition | Aucune partie n'est en cours. | EF-02.1
Scénario nominal | 1. M. Mertens demande l'ajout d'une question au programme. | EF-02.1
  | 2. Le système affiche un formulaire permettant d'encoder une nouvelle question. | EF-02.1
  | 3. M. Mertens encode la question, sa réponse et son niveau de difficulté (de 1 à 3). | EF-02.1
  | 4. Le système vérifie si les informations saisies sont valides. | EF-02.1
  | 5. Le système enregistre la question dans la banque de questions. | D-02
  | 6. Le système confirme que la question est bien enregistrée. | EF-02.1
Alternative 1a | Une partie est en cours : le système refuse l'ajout et affiche un message demandant d'attendre la fin de la partie. | EF-02.1
Alternative 4a | Les informations saisies sont incorrectes : le système affiche un message d'erreur et demande de les corriger. | EF-02.1
Postcondition | La question, sa réponse et son niveau de difficulté sont enregistrés dans la banque de questions. | D-02


# Fiche F-03 : Organiser une soirée (Ilian Benzakour)

| Rubrique | F-03 — Organiser une soirée | Réf. CdC |
| -------- | ------- | ------- |
| **Acteur** | M. Mertens | F-03 |
| **Précondition** | Les équipes participantes sont enregistrées dans l'application et disposent d'un nom et d'un capitaine. | RM-03 |
| **Scénario nominal** | 1. M. Mertens ouvre la fonctionnalité « Organiser une soirée ». | F-03 |
|  | 2. Le système affiche le formulaire de création d'une soirée quiz. | F-03 |
|  | 3. M. Mertens définit le nombre de manches de la partie. | EF-03.1 |
|  | 4. M. Mertens définit le nombre de questions par manche. | EF-03.2 |
|  | 5. M. Mertens sélectionne les éventuelles manches spéciales. | F-03 |
|  | 6. M. Mertens sélectionne les équipes participantes à la partie. | EF-03.3, RM-03 |
|  | 7. Le système vérifie que les paramètres sont valides et qu'aucune équipe n'est inscrite deux fois à la même soirée. | EF-03.1, EF-03.2, EF-03.3 |
|  | 8. Le système crée la partie et enregistre les équipes participantes. | EF-03.3, RM-14 |
|  | 9. Le système confirme la création de la soirée à M. Mertens. | F-03 |
| **Alternative 7a** | Paramètres invalides : le système détecte des paramètres incorrects et affiche un message d'erreur à M. Mertens. Celui-ci corrige les informations et valide à nouveau. | EF-03.1, EF-03.2 |
| **Alternative 7b** | Équipe déjà inscrite : le système détecte qu'une équipe est déjà inscrite à la même soirée et affiche un message d'erreur à M. Mertens. Celui-ci doit modifier sa sélection avant de valider à nouveau. | EF-03.3 |
| **Postcondition** | La partie est créée et ses paramètres ainsi que les équipes participantes sont enregistrés dans la base de données. | EF-03.1, EF-03.2, EF-03.3, RM-14 |

# Fiche F-06 : Gérer le championnat annuel (Auteur : Florent Chiappelloni)

| Rubrique | F-06 Gérer le championnat annuel | Réf. CdC |
| -------- | ------- | ------- |
| **Acteur** | M. Mertens | F-06 |
| **Précondition** | Une soirée quiz vient de se terminer et son classement final est validé. | F-04, EF-06.1 |
| **Scénario nominal** | 1. Le système attribue automatiquement les points de championnat à chaque équipe selon sa position finale lors de la soirée. | EF-06.2, RM-13 |
|  | 2. Le système associe ces points au capitaine représentatif de l'équipe. | RM-03, D-01 |
|  | 3. Le système filtre l'historique annuel de chaque capitaine pour ne conserver que ses 10 meilleurs scores. | EF-06.3, RM-12 |
|  | 4. Le système calcule la somme des 10 meilleurs résultats et met à jour le classement général du championnat. | EF-06.4 |
| **Alternative 4a** | Fin de saison / Clôture du championnat : M. Mertens demande la désignation du vainqueur. Le système affiche le capitaine en tête du classement annuel puis demande confirmation avant de remettre les points de championnat à zéro. | EF-06.5 |
| **Postcondition** | Le classement du championnat annuel est recalculé et sauvegardé dans le profil des capitaines. | D-05 |

# Fiche F-07 : Gérer les manches à miser (Auteur : Gildas Kockerols)

| Rubrique | F-07 Gérer les manches à miser | Réf. CdC |
| -------- | ------- | ------- |
| **Acteur** | M. Mertens | F-07 |
| **Précondition** | La soirée est en cours et M. Mertens lance la manche spéciale à miser. | EF-07.1, RM-10 |
| **Scénario nominal** | 1. M. Mertens sélectionne une équipe et saisit sa mise pour la question (valeur entre 1 et 5 points). | EF-07.2, RM-10 |
|  | 2. Il indique si la réponse donnée par l'équipe est correcte ou incorrecte. | RM-06 |
|  | 3. En cas de bonne réponse, le système ajoute le montant de la mise au score de la manche. | EF-07.3 |
|  | 4. En cas de mauvaise réponse, le système retranche le montant de la mise du score de l'équipe. | EF-07.4 |
|  | 5. Le système enregistre le nouveau solde et met à jour le classement. | D-04 |
| **Alternative 1a** | Mise supérieure au capital de points : L'équipe possède 2 points et mise 5 points. Le système accepte la mise sans restriction. | EF-07.2 |
| **Alternative 4a** | Basculement en score négatif : L'équipe échoue sur sa mise et la déduction rend son total inférieur à zéro. Le système autorise le résultat négatif et l'affiche au classement. | EF-07.4 |
| **Postcondition** | Les points de la manche à miser sont comptabilisés dans le total de la soirée pour chaque équipe participante. | D-04, ENF-05 |