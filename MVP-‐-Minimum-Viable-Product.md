# MVP — Minimum Viable Product

## 1. Objectif du MVP

Le MVP est une première version utilisable depuis le terminal pour piloter le parcours essentiel d'une soirée quiz. Il permet au gérant de créer une soirée, d'y inscrire les équipes, d'encoder leurs scores et de consulter le classement.

Le MVP privilégie la validation du parcours métier et des règles de calcul, sans dépendre d'une interface graphique. La démo Kivy reste un mode séparé.

### 1.1. Lancement

```powershell
python main.py --mvp
```

Le mode utilise l'interface terminal simplifiée de `ui/interface_demo.py`. Le mode terminal complet reste accessible sans option ; la démo Kivy se lance avec `python main.py --demo-graphique`.

## 2. Périmètre fonctionnel

Le MVP couvre une version simplifiée de F-01, F-03, F-04 et F-06 : le gérant crée une soirée, inscrit des équipes, encode les scores de chaque manche et affiche le classement. La clôture attribue également des points de championnat aux capitaines.

### 2.1. Parcours nominal

1. Le gérant crée une soirée et indique le nombre de manches et de questions par manche.
2. Il inscrit chaque équipe avec le nom et le prénom du capitaine, le nom de l'équipe pour la soirée et le nombre de participants.
3. Pour chaque manche, il encode le score de chaque équipe.
4. Le programme sauvegarde les scores et affiche le classement provisoire.
5. Le gérant confirme la clôture de la soirée.
6. Le programme attribue les points de championnat et affiche le classement final.

Par défaut, la soirée comporte 3 manches de 5 questions. Le gérant peut remplacer ces valeurs lors de la création.

### 2.2. Règles appliquées

| Situation | Comportement du MVP |
| --- | --- |
| Création d'une soirée alors qu'une autre est active | Refusée |
| Inscription sans soirée active | Refusée |
| Inscription d'un capitaine déjà présent dans la soirée | Refusée |
| Nom du capitaine, prénom ou nom de l'équipe vide | La saisie est redemandée |
| Nombre de participants | Entier supérieur ou égal à 1, capitaine inclus |
| Score d'une équipe pour une manche classique | Entier compris entre 0 et le nombre de questions par manche |
| Score déjà encodé pour une équipe et une manche | Non demandé une seconde fois |
| Affichage du classement | Tri décroissant sur les scores cumulés des manches |
| Confirmation de clôture | La soirée est clôturée, les points de championnat sont attribués, puis le classement final est affiché |
| Refus de clôture | La soirée reste active |
| Quitter le MVP | Les données sont sauvegardées localement |

À la clôture, le modèle attribue 20 points à la première équipe, puis retire 2 points par rang, avec un minimum de 5 points. Le barème est appliqué dans le modèle de domaine.

### 2.3. Hors périmètre du MVP

| Fonctionnalité | Motif |
| --- | --- |
| Gestion et importation de la banque de questions (F-02) | Le MVP encode directement les scores ; il ne présente pas les questions aux équipes. |
| Manches à miser (F-07) | Le parcours MVP ne saisit que les scores des manches classiques. |
| Correction des scores après leur enregistrement | La démo simplifiée bloque la ressaisie ; la correction est disponible dans le mode complet. |
| Recherche et consultation détaillée de l'historique (F-05) | Le MVP se concentre sur la soirée active et son classement. |
| Consultation et clôture du championnat annuel (F-06) | La clôture attribue les points, mais le MVP ne propose pas de menu annuel. |
| Sauvegarde externe et restauration à la demande (F-08) | Seule la persistance locale automatique est incluse dans ce parcours. |
| Annulation de la dernière modification (F-09) | Non exposée dans l'interface simplifiée. |
| Interface graphique Kivy | Fournie séparément comme démonstration graphique. |

## 3. Modèle utilisé par le MVP

Le MVP réutilise les classes métier du projet ; il ne crée pas de modèle de données parallèle.

```mermaid
classDiagram
    Cafe "1" o-- "0..*" SoireeQuiz : conserve
    SoireeQuiz "1" o-- "1..*" Manche : contient
    SoireeQuiz "1" o-- "0..*" Equipe : inscrit
    Equipe "*" --> "1" Capitaine : représentée par
    Equipe "1" o-- "0..*" Score : cumule
    Manche "1" o-- "0..*" Score : enregistre
```

- `Cafe` conserve les soirées et les profils de capitaines, et sérialise/restaure l'état complet.
- `SoireeQuiz` gère les manches, les équipes participantes, les scores cumulés et le classement.
- `Manche` permet d'enregistrer un score pour une équipe.
- `Equipe` conserve son nom pour la soirée, son nombre de participants, son capitaine et ses scores.
- `Capitaine` conserve son historique de points de championnat.
- `Score` représente les points attribués à une équipe pour une manche.

## 4. Données et persistance

- Au démarrage, le programme charge `data/donnees_cafe.json` si le fichier existe et contient des données.
- Après la création d'une soirée, l'inscription d'une équipe et chaque score saisi, le programme sauvegarde l'état dans ce fichier.
- Les données sont également sauvegardées à la sortie du MVP.
- Les données restent disponibles lors d'un prochain lancement si le fichier local est valide.
- Le MVP fonctionne localement et ne requiert pas de connexion Internet.

## 5. Critères d'acceptation

Le MVP est validé lorsque les scénarios suivants sont démontrés :

| # | Scénario | Résultat attendu |
| --- | --- | --- |
| 1 | Lancer `python main.py --mvp` | Le menu terminal du parcours simplifié apparaît. |
| 2 | Créer une soirée en acceptant les valeurs par défaut | Une soirée de 3 manches de 5 questions est créée. |
| 3 | Tenter de créer une autre soirée pendant qu'une soirée est active | L'opération est refusée et un message explicatif est affiché. |
| 4 | Inscrire un capitaine et son équipe avec des valeurs valides | L'équipe apparaît parmi les équipes inscrites et les données sont sauvegardées. |
| 5 | Inscrire à nouveau le même capitaine à la soirée | L'inscription est refusée. |
| 6 | Saisir un score hors de l'intervalle autorisé | La saisie est refusée et redemandée. |
| 7 | Encoder les scores d'une manche | Les scores sont enregistrés et le classement provisoire est affiché dans l'ordre décroissant. |
| 8 | Encoder à nouveau une manche dont les scores sont déjà saisis | Le programme indique que les scores de cette manche ont déjà été saisis. |
| 9 | Refuser la confirmation de clôture | La soirée n'est pas clôturée et reste active. |
| 10 | Confirmer la clôture | Le classement final est affiché et les points de championnat sont attribués. |
| 11 | Quitter puis relancer avec un fichier de données valide | Les données précédemment sauvegardées sont restaurées. |

## 6. Points à confirmer ou à améliorer

- Le barème de championnat actuel (20 points, diminution de 2, minimum de 5) est codé dans le modèle ; le cahier des charges indique que la répartition selon le nombre d'équipes reste à confirmer (Q-02).
- Le MVP ne vérifie pas que toutes les équipes ont un score pour toutes les manches avant d'autoriser la clôture.
- En cas d'égalité, le MVP simplifié affiche les équipes dans l'ordre fourni par le calcul du classement ; il ne demande pas de question subsidiaire.
- L'identification d'un capitaine repose sur la paire nom/prénom ; aucune désambiguïsation supplémentaire n'est proposée.
- La prochaine évolution peut enrichir l'interface terminal avec la correction de scores, l'historique et la sélection d'une manche à miser, avant d'exposer ces parcours dans l'interface Kivy.
