# Florent Chiappelloni
### Méthode 1 : `Capitaine.associer_equipe`

**Signature et pointeur vers le code**

```python
def associer_equipe(self, e: 'Equipe') -> None
```

[`models/capitaine.py`, lignes 35 à 38](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/capitaine.py#L35-L38)

**Tableau entrées / sorties**

Le capitaine a déjà 12 points de championnat.

| Entrée `e` | Sortie : `points_soirees` | Résultat |
|---|---|---|
| Équipe valide | `[12]`, inchangée | Aucune erreur, aucun changement |
| `None` | `[12]`, inchangée | `ValueError` |

**Spécification PRE / POST**

- **PRE** : `e` est une instance de `Equipe` ou `None`.
- **POST** :
  - si `e` vaut `None`, une `ValueError` est levée ;
  - sinon, aucun attribut du capitaine n'est modifié, et `e` reste liée à ce capitaine ;
  - la méthode ne renvoie rien (`None`).

**Pointeur vers le fichier de test**

[`tests/test_Florent.py`, lignes 44 à 66](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Florent.py#L44-L66), classe `TestAssocierEquipe`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_equipe_valide_ne_leve_pas_d_erreur` | équipe valide | aucune exception |
| `test_equipe_none_renvoie_une_erreur` | équipe `None` | `ValueError` |
| `test_equipe_valide_ne_modifie_pas_les_points` | équipe valide | `points_soirees` reste `[12]` |
| `test_equipe_reste_liee_au_meme_capitaine` | équipe valide | `equipe.capitaine` est le même capitaine |

***

### Méthode 2 : `Capitaine.ajouter_points_championnat`

**Signature et pointeur vers le code**

```python
def ajouter_points_championnat(self, pts: int) -> None
```

[`models/capitaine.py`, lignes 40 à 43](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/capitaine.py#L40-L43)

**Tableau entrées / sorties**

| Entrée `pts` | Historique avant | Sortie : `points_soirees` | Résultat |
|---|---|---|---|
| `12` | `[]` | `[12]` | Points ajoutés |
| `0` | `[]` | `[]` | Ignoré : non positif |
| `-4` | `[]` | `[]` | Ignoré : négatif |
| `8` | `[5]` | `[5, 8]` | Points ajoutés à la fin |
| `0` | `[5]` | `[5]` | Ignoré : historique inchangé |

**Spécification PRE / POST**

- **PRE** : `pts` est un entier.
- **POST** :
  - si `pts` est strictement positif, il est ajouté à la fin de `points_soirees` ;
  - sinon, `points_soirees` n'est pas modifiée ;
  - l'ordre d'ajout est conservé ;
  - la méthode ne renvoie rien (`None`).

**Pointeur vers le fichier de test**

[`tests/test_Florent.py`, lignes 16 à 42](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Florent.py#L16-L42), classe `TestAjouterPointsChampionnat`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_points_positifs_sont_ajoutes` | `12` ajouté à une liste vide | `[12]` |
| `test_zero_point_est_ignore` | `0` | `[]` |
| `test_points_negatifs_sont_ignores` | `-4` | `[]` |
| `test_ordre_d_ajout_est_conserve` | `5` puis `8` | `[5, 8]` |
| `test_valeur_ignoree_ne_modifie_pas_l_historique` | `5` puis `0` | `[5]` |


***

### Méthode 3 : `ChampionnatAnnuel.calculer_classement_annuel`

**Signature et pointeur vers le code**

```python
def calculer_classement_annuel(self) -> list
```

[`models/championnat_annuel.py`, lignes 21 à 26](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/championnat_annuel.py#L21-L26)

**Tableau entrées / sorties**

| Entrée : capitaines (dans cet ordre) | Sortie : ordre du classement | Points Top 10 | Remarque |
|---|---|---|---|
| B `[15]`, C `[5, 5, 5]`, A `[10, 10]` | A, B, C | A : 20, B : 15, C : 15 | Tri décroissant |
| aucun capitaine | liste vide | — | Cas limite |
| C `[15]`, B `[15]` | C, B | 15 et 15 | Égalité : ordre d'origine conservé |
| A `[1] * 12`, B `[11]` | B, A | A : 10, B : 11 | Seuls les 10 meilleurs comptent |

**Spécification PRE / POST**

- **PRE** : les éléments de `capitaines` sont des objets `Capitaine`.
- **POST** :
  - la méthode renvoie une nouvelle liste triée par points Top 10 décroissants ;
  - à points égaux, l'ordre d'origine est conservé ;
  - la liste interne `capitaines` n'est pas modifiée.

**Pointeur vers le fichier de test**

[`tests/test_Florent.py`, lignes 68 à 102](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Florent.py#L68-L102), classe `TestCalculerClassementAnnuel`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_classement_par_points_top10_decroissants` | trois capitaines, points différents | `[A, B, C]` |
| `test_aucun_capitaine_renvoie_liste_vide` | aucun capitaine | `[]` |
| `test_egalite_conserve_l_ordre_d_origine` | deux capitaines à 15 points | `[C, B]` |
| `test_seuls_les_10_meilleurs_resultats_comptent` | 12 résultats contre 1 | `[B, A]` |
| `test_liste_des_capitaines_non_modifiee` | appel répété | ordre interne inchangé |

# Ilian Benzakour
### Méthode 1 : `Cafe.rechercher_capitaine`

**Signature et pointeur vers le code**

```python
def rechercher_capitaine(self, nom: str, prenom: str) -> Capitaine
```

[`models/cafe.py`, lignes 44 à 51](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/cafe.py#L44-L51)

**Tableau entrées / sorties**

Le café contient un capitaine `Dupont Jean`.

| Entrée `nom` | Entrée `prenom` | Sortie |
|---|---|---|
| `"Dupont"` | `"Jean"` | le capitaine `Dupont Jean` |
| `"  DUPONT "` | `" jean"` | le même capitaine `Dupont Jean` |
| `"Martin"` | `"Paul"` | `None` |
| `"Dupont"` | `"Paul"` | `None` |

**Spécification PRE / POST**

- **PRE** : `nom` et `prenom` sont des chaînes de caractères.
- **POST** :
  - la méthode compare `nom` et `prenom` aux capitaines du café, après suppression des espaces aux extrémités et passage en minuscules ;
  - elle renvoie le premier capitaine dont le nom **et** le prénom correspondent ;
  - si aucun capitaine ne correspond, elle renvoie `None` ;
  - le café n'est pas modifié.

**Pointeur vers le fichier de test**

[`tests/test_Ilian.py`, lignes 44 à 62](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Ilian.py#L44-L62), classe `TestCafeCapitaines`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_creer_capitaine_puis_rechercher` | recherche exacte | renvoie le capitaine créé |
| `test_recherche_insensible_a_la_casse_et_aux_espaces` | casse et espaces différentes | renvoie le même capitaine |
| `test_rechercher_capitaine_absent_renvoie_none` | capitaine absent du café | `None` |
| `test_rechercher_capitaine_nom_identique_prenom_different_renvoie_none` | nom identique, prénom différent | `None` |

***

