# MVP - Minimum Viable Product

## Objectif

Le MVP est une interface terminal simplifiée qui permet au gérant de piloter le parcours essentiel d'une soirée quiz : créer la soirée, inscrire les équipes, encoder les scores et consulter le classement.

Il s'agit d'une version de démonstration minimale. L'interface Kivy et le menu complet de gestion sont des modes distincts.

## Lancer le MVP

```powershell
python main.py --mvp
```

Le mode MVP utilise l'interface terminal définie dans `ui/interface_demo.py`.

## Parcours couvert

1. Créer une soirée avec un nombre de manches et un nombre de questions par manche.
2. Inscrire une équipe avec son capitaine et son nombre de participants.
3. Encoder les scores des équipes pour une manche.
4. Consulter le classement calculé à partir des scores saisis.
5. Terminer la soirée et afficher son classement final.

Le programme empêche notamment de créer une seconde soirée tant que la soirée en cours n'est pas terminée, et d'inscrire deux fois le même capitaine à une soirée.

## Données et persistance

- Les scores classiques doivent être compris entre zéro et le nombre de questions de la manche.
- Les données du café sont chargées au démarrage depuis `data/donnees_cafe.json`, si ce fichier existe.
- Les modifications sont sauvegardées automatiquement dans ce fichier.
- En quittant le programme, l'état est sauvegardé avant de fermer l'interface.
- À la clôture, le classement final est affiché et les points de championnat sont attribués selon les règles du modèle.

## Limites de cette version

Le MVP terminal simplifié ne propose pas les parcours complets de gestion des questions, de l'historique, du championnat annuel, de la sauvegarde externe ou de l'annulation. Ces fonctions relèvent du mode complet ou d'évolutions ultérieures.

La démo graphique Kivy se lance séparément avec `python main.py --demo-graphique`.
