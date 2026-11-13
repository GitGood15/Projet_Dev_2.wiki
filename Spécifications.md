## Florent Chiappelloni

### 1. `Capitaine.calculer_points_top10`
* **Signature :** `def calculer_points_top10(self) -> int`
* **Code source :** [models/capitaine.py](../blob/main/models/capitaine.py#L45)
* **Valeurs d'entrée / sortie :**

| État interne (`self.__points_soirees`) | Valeur de sortie |
| :--- | :--- |
| `[]` (aucune soirée jouée) | `0` |
| `[18, 12, 20]` (moins de 10 soirées) | `50` |
| `[20, 18, 18, 16, 16, 14, 14, 12, 12, 10, 8, 6]` (12 soirées) | `150` (somme des 10 meilleurs, `8` et `6` exclus) |

* **Spécification PRE / POST :**
  * **PRE :** `self.__points_soirees` est une liste d'entiers positifs.
  * **POST :** Retourne la somme des `min(10, len(self.__points_soirees))` plus grandes valeurs de `self.__points_soirees` sans modifier l'ordre ni le contenu de `self.__points_soirees`.

---

### 2. `Capitaine.ajouter_points_championnat`
* **Signature :** `def ajouter_points_championnat(self, pts: int) -> None`
* **Code source :** [models/capitaine.py](../blob/main/models/capitaine.py#L40)
* **Valeurs d'entrée / sortie :**

| État initial (`self.__points_soirees`) | Paramètre (`pts`) | Valeur de sortie / Effet |
| :--- | :--- | :--- |
| `[20, 16]` | `18` | `None` (`self.__points_soirees == [20, 16, 18]`) |
| `[20, 16]` | `0` | `None` (`self.__points_soirees` reste `[20, 16]`) |
| `[20, 16]` | `-5` | `None` (`self.__points_soirees` reste `[20, 16]`) |

* **Spécification PRE / POST :**
  * **PRE :** `pts` est un entier et `self.__points_soirees` est une liste d'entiers.
  * **POST :** Si `pts > 0`, `pts` est ajouté à la fin de `self.__points_soirees` ; sinon `self.__points_soirees` reste inchangée.

---

### 3. `Capitaine.reinitialiser_points_saison`
* **Signature :** `def reinitialiser_points_saison(self) -> None`
* **Code source :** [models/capitaine.py](../blob/main/models/capitaine.py#L49)
* **Valeurs d'entrée / sortie :**

| État initial (`self.__points_soirees`) | Valeur de sortie / Effet |
| :--- | :--- |
| `[20, 18, 14, 12]` | `None` (`self.__points_soirees == []`) |
| `[]` | `None` (`self.__points_soirees == []`) |

* **Spécification PRE / POST :**
  * **PRE :** `self` est une instance valide de `Capitaine`.
  * **POST :** `self.__points_soirees` est une liste vide (`[]`), tandis que les attributs d'identité (`__id`, `__nom`, `__prenom`, `__telephone`) restent inchangés.

## Ismail Mehane
### 1. `Equipe.ajouter_score`

- **Signature :** `def ajouter_score(self, score: 'Score') -> None`
- **Code source :** [models/equipe.py](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/equipe.py#L44)
- **Valeurs d'entrée / sortie :**

| État initial (`self.__scores`) |       Paramètre (`score`) | Valeur de sortie / Effet                          |
| ------------------------------ | ------------------- | ------------------------------------------------- |
| `[]`| `score_a`| `None` (`self.__scores == [score_a]`)             |
| `[score_a]`|`score_b`| `None` (`self.__scores == [score_a, score_b]`)    |
| `[score_a]`| `score_a`| `None` (`self.__scores` reste `[score_a]`)        |

- **Spécification PRE / POST :**
  * **PRE :** `score` est une instance valide de `Score` et `self.__scores` est une liste.
  * **POST :** Si `score` n'est pas déjà dans `self.__scores`, il est ajouté à la fin ; sinon `self.__scores` reste inchangée. Retourne `None`.

---

### 2. `Equipe.calculer_score_total`

- **Signature :** `def calculer_score_total(self) -> int`
- **Code source :** [models/equipe.py](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/equipe.py#L49)
- **Valeurs d'entrée / sortie :**

| État interne (`self.__scores`, points de base de chaque `Score`) | Valeur de sortie |
| ---------------------------------------------------------------- | ---------------- |
| `[]` (aucune manche jouée)| `0`|
| `[Score(10), Score(15)]` | `25`  |
| `[Score(15), Score(-5)]` (une mise perdue)| `10` |

- **Spécification PRE / POST :**
  * **PRE :** `self` est une instance valide de `Equipe` et chaque élément de `self.__scores` possède une méthode `calculer_points_manche()` qui retourne un entier.
  * **POST :** Retourne la somme de `calculer_points_manche()` de tous les scores de `self.__scores` (`0` si la liste est vide), sans modifier l'état interne de l'objet.

---

### 3. `Equipe.definir_vainqueur_subsidiaire`

- **Signature :** `def definir_vainqueur_subsidiaire(self, est_vainqueur: bool) -> None`
- **Code source :** [models/equipe.py](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/equipe.py#L53)
- **Valeurs d'entrée / sortie :**

| État initial (`self.__vainqueur_subsidiaire`) | Paramètre (`est_vainqueur`) | Valeur de sortie / Effet                         |
| --------------------------------------------- | --------------------------- | ------------------------------------------------ |
| `False` | `True`| `None` (`self.__vainqueur_subsidiaire == True`)  |
| `True` | `False`  | `None` (`self.__vainqueur_subsidiaire == False`) |
| `False` | `False`| `None` (`self.__vainqueur_subsidiaire == False`) |

- **Spécification PRE / POST :**
  * **PRE :** `est_vainqueur` est un booléen et `self` est une instance valide de `Equipe`.
  * **POST :** `self.__vainqueur_subsidiaire` vaut `est_vainqueur`. Les autres attributs (`__id`, `__nom_soiree`, `__nb_participants`, `__capitaine`, `__scores`) restent inchangés. Retourne `None`.


## Ilian Benzakour
### 1. `Score.calculer_score_miser`
* **Signature :** `def calculer_score_miser(self, est_correcte: bool, valeur_mise: int) -> int`
* **Code source :** [models/score.py](../blob/main/models/score.py#L25)
* **Valeurs d'entrée / sortie :**

| État initial (`self.__points_base`, `self.__mise`, `self.__bonne_reponse_mise`) | Paramètres (`est_correcte`, `valeur_mise`) | Valeur de sortie / Effet |
| :--- | :--- | :--- |
| `(10, 0, False)` | `est_correcte = True`, `valeur_mise = 3` | `3` (`self.__points_base == 3`, `self.__mise == 3`, `self.__bonne_reponse_mise == True`) |
| `(10, 0, False)` | `est_correcte = False`, `valeur_mise = 4` | `-4` (`self.__points_base == -4`, `self.__mise == 4`, `self.__bonne_reponse_mise == False`) |
| `(10, 0, False)` | `est_correcte = True`, `valeur_mise = 6` | Lève une exception `ValueError` ("La mise doit être comprise entre 1 et 5 points.") et l'état interne reste inchangé. |

* **Spécification PRE / POST :**
  * **PRE :** `est_correcte` est un booléen, `valeur_mise` est un entier, et `self` est une instance valide de `Score`.
  * **POST :** 
    * Si `1 <= valeur_mise <= 5`, met à jour `self.__mise` à `valeur_mise`, `self.__bonne_reponse_mise` à `est_correcte`, redéfinit `self.__points_base` à `0`, puis ajoute ou retranche `valeur_mise` selon la valeur de `est_correcte`, et retourne le nouveau total (`valeur_mise` ou `-valeur_mise`).
    * Si `valeur_mise` est strictement inférieur à 1 ou supérieur à 5, lève une exception `ValueError` sans modifier l'état interne de l'objet.
### 2. `Score.calculer_points_manche`
* **Signature :** `def calculer_points_manche(self) -> int`
* **Code source :** [models/score.py](../blob/main/models/score.py#L19)
* **Valeurs d'entrée / sortie :**

| État interne (`self.__points_base`) | Valeur de sortie |
| :--- | :--- |
| `0` (aucun point de base) | `0` |
| `15` (points de base initiaux) | `15` |
| `-5` (points de base après une mise perdue) | `-5` |

* **Spécification PRE / POST :**
  * **PRE :** `self` est une instance valide de `Score` et `self.__points_base` est un entier.
  * **POST :** Retourne la valeur actuelle de `self.__points_base` sans modifier l'état interne de l'objet.
### 3. `Score.ajouter_points`
* **Signature :** `def ajouter_points(self, valeur_mise: int) -> None`
* **Code source :** [models/score.py](../blob/main/models/score.py#L40)
* **Valeurs d'entrée / sortie :**

| État initial (`self.__points_base`) | Paramètre (`valeur_mise`) | Valeur de sortie / Effet |
| :--- | :--- | :--- |
| `10` | `3` | `None` (`self.__points_base == 13`) |
| `0` | `5` | `None` (`self.__points_base == 5`) |
| `10` | `0` | `None` (`self.__points_base == 10`) |

* **Spécification PRE / POST :**
  * **PRE :** `self` est une instance valide de `Score`, `self.__points_base` est un entier, et `valeur_mise` est un entier positif ou nul.
  * **POST :** Ajoute `valeur_mise` à `self.__points_base` (`self.__points_base` est incrémenté de la valeur de `valeur_mise`) et retourne `None`.