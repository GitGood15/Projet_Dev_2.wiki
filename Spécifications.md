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
