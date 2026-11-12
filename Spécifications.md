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
