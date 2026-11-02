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

# Fiche F-02 : Gérer et importer les questions (Auteur : Ismail Mehane)

| Rubrique | F-02 Gérer et importer les questions | Réf. CdC |
| -------- | ------- | ------- |