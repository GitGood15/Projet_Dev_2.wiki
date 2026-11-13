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
| --- | --- | --- |
| `[]`| `score_a`| `None` (`self.__scores == [score_a]`)             |
| `[score_a]`|`score_b`| `None` (`self.__scores == [score_a, score_b]`)    |
| `[score_a]`| `score_a`| `None` (`self.__scores` reste `[score_a]`)        |

- **Spécification PRE / POST :**
  * **PRE :** `score` est une valeur valide de `Score` et `self.__scores` est une liste
  * **POST :** Si `score` n'est pas  dans `self.__scores` il est sera alors ajouté à la fin  sinon `self.__scores` reste inchangé, Retourne `None`

---

### 2. `Equipe.calculer_score_total`

- **Signature :** `def calculer_score_total(self) -> int`
- **Code source :** [models/equipe.py](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/equipe.py#L49)
- **Valeurs d'entrée / sortie :**

| État interne (`self.__scores`, points de base de chaque `Score`) | Valeur de sortie |
| --- | ---|
| `[]` (aucune manche jouée)| `0`|
| `[Score(10), Score(15)]` | `25`  |
| `[Score(15), Score(-5)]` (une mise perdue)| `10` |

- **Spécification PRE / POST :**
  * **PRE :** `self` est une valeur valide de `Equipe` et chaque élément de `self.__scores` possède une méthode `calculer_points_manche()` qui retourne un entier
  * **POST :** Retourne la somme de `calculer_points_manche()` de tous les scores de `self.__scores` (`0` si la liste est vide), sans modifier l'état interne de l'objet

---

### 3. `Equipe.definir_vainqueur_subsidiaire`

- **Signature :** `def definir_vainqueur_subsidiaire(self, est_vainqueur: bool) -> None`
- **Code source :** [models/equipe.py](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/equipe.py#L53)
- **Valeurs d'entrée / sortie :**

| État initial (`self.__vainqueur_subsidiaire`) | Paramètre (`est_vainqueur`)     | Valeur de sortie / Effet       |
| --- | ---| ---|
| `False` | `True`| `None` (`self.__vainqueur_subsidiaire == True`)  |
| `True` | `False`  | `None` (`self.__vainqueur_subsidiaire == False`) |
| `False` | `False`| `None` (`self.__vainqueur_subsidiaire == False`) |

- **Spécification PRE / POST :**
  * **PRE :** `est_vainqueur` est un booléen et `self` est une valeur valide de `Equipe`
  * **POST :** `self.__vainqueur_subsidiaire` vaut `est_vainqueur` les autres attributs (`__id`, `__nom_soiree`, `__nb_participants`, `__capitaine`, `__scores`) restent inchangés ,retourne `None`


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

## Gildas KOCKEROLS

### 1. `enregistrer_score`

- **Signature :** `def enregistrer_score(self, e: Equipe, pts: int, mise: int, correcte: bool) -> Score`
- **Code source :** `models/question.py`
- **Valeurs d'entrée / sortie :**

| Paramètres d'entrée | État interne | Valeur de sortie / Effet |
|---|---|---|
| `e = None`, `pts = 10`, `mise = 0`, `correcte = True` | Peu importe | `ValueError("L'équipe ne peut pas être nulle.")` |
| `e = equipe1`, `pts = 20`, `mise = 0`, `correcte = True` | `self.__est_a_miser = False` | Retourne `Score(20, 0, True)` et ajoute le score à `self.__scores` et à l'équipe |
| `e = equipe1`, `pts = -5`, `mise = 0`, `correcte = False` | `self.__est_a_miser = False` | `ValueError("Dans une manche classique, le score ne peut pas être négatif.")` |
| `e = equipe1`, `pts = 10`, `mise = 5`, `correcte = True` | `self.__est_a_miser = True` | Retourne un `Score` calculé avec la mise de `5`, ajouté à `self.__scores` et à l'équipe |
| `e = equipe1`, `pts = 10`, `mise = 5`, `correcte = False` | `self.__est_a_miser = True` | Retourne un `Score` calculé avec une réponse incorrecte, ajouté à `self.__scores` et à l'équipe |

- **Spécification PRE / POST :**
  - **PRE :** `e` est une instance de `Equipe` non nulle, `pts` et `mise` sont des entiers et `correcte` est un booléen. Si `self.__est_a_miser == False`, alors `pts >= 0`.
  - **POST :** Retourne un objet `Score`. Si `self.__est_a_miser == True`, le score est calculé avec `calculer_score_miser(correcte, mise)`. Sinon, le score est créé avec `Score(pts, 0, correcte)`. Le score est ajouté à `self.__scores` et à l'équipe `e`.


### 2. `est_disponible`

- **Signature :** `def est_disponible(self, date_soiree: date) -> bool`
- **Code source :** `models/question.py`
- **Valeurs d'entrée / sortie :**

| État interne (`self.__derniere_utilisation`) | Paramètre (`date_soiree`) | Valeur de sortie |
|---|---|---|
| `None` | `date(2026, 11, 13)` | `True` (question jamais utilisée) |
| `date(2024, 5, 10)` | `date(2025, 5, 9)` | `False` (moins d'un an écoulé) |
| `date(2024, 5, 10)` | `date(2025, 5, 10)` | `True` (un an exactement) |
| `date(2024, 5, 10)` | `date(2025, 6, 10)` | `True` (plus d'un an écoulé) |
| `date(2024, 2, 29)` | `date(2025, 2, 28)` | `False` (cas particulier du 29 février) |
| `date(2024, 2, 29)` | `date(2025, 3, 1)` | `True` (un an écoulé, report au 1er mars) |

- **Spécification PRE / POST :**
  - **PRE :** `date_soiree` est un objet de type `date` et `self.__derniere_utilisation` est soit `None`, soit un objet de type `date`.
  - **POST :** Retourne `True` si `self.__derniere_utilisation == None` ou si `date_soiree` est supérieure ou égale à la date de dernière utilisation augmentée d'un an. Sinon, retourne `False`. Si la dernière utilisation était un 29 février et que l'année suivante n'est pas bissextile, la date de disponibilité est fixée au 1er mars. Ne modifie pas `self.__derniere_utilisation`.


### 3. `marquer_utilisee`

- **Signature :** `def marquer_utilisee(self, date_soiree: date) -> None`
- **Code source :** `models/question.py`
- **Valeurs d'entrée / sortie :**

| État initial (`self.__derniere_utilisation`) | Paramètre (`date_soiree`) | Valeur de sortie / Effet |
|---|---|---|
| `None` | `date(2026, 11, 13)` | `None` (`self.__derniere_utilisation == date(2026, 11, 13)`) |
| `date(2025, 5, 10)` | `date(2026, 5, 10)` | `None` (`self.__derniere_utilisation == date(2026, 5, 10)`) |
| `date(2026, 1, 15)` | `date(2026, 6, 20)` | `None` (`self.__derniere_utilisation == date(2026, 6, 20)`) |

- **Spécification PRE / POST :**
  - **PRE :** `date_soiree` est un objet de type `date` et `self.__derniere_utilisation` est soit `None`, soit un objet de type `date`.
  - **POST :** `self.__derniere_utilisation == date_soiree`. L'ancienne date de dernière utilisation est remplacée par `date_soiree`. La méthode retourne `None`.

