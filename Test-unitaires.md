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

# Ismail Mehane
### Méthode : `Manche.enregistrer_score`

**Signature et pointeur vers le code**

```python
def enregistrer_score(self, e: Equipe, pts: int, mise: int, correcte: bool) -> Score
```

[`tests/test_Ismail.py`, lignes 48 à 92](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Ismail.py#L48-L92), classe `TestEnregistrerScore`

**Tableau entrées / sorties**

| Manche à miser | Entrée `e` | Entrée `pts` | Entrée `mise` | Entrée `correcte` | Sortie : `points_base` | Résultat |
|---|---|---|---|---|---|---|
| Non | équipe sans score | `6` | `0` | `True` | `6` | Score ajouté à la manche et à l'équipe |
| Oui | équipe sans score | `0` | `3` | `False` | `-3` | Score ajouté, mise de `3` enregistrée |
| Oui | équipe sans score | `0` | `5` | `True` | `5` | Score ajouté |
| Non | équipe sans score | `-1` | `0` | `True` | — | `ValueError` : points négatifs |
| Non | équipe déjà scorée | `4` | `0` | `True` | — | `ValueError` : score déjà encodé |
| Non | `None` | `3` | `0` | `True` | — | `ValueError` |
| Oui | équipe sans score | `0` | `9` | `True` | — | `ValueError` : mise hors bornes |

**Spécification PRE / POST**

- **PRE** :
  - `e` n'est pas `None` ;
  - en manche classique, `pts` est positif ou nul ;
  - en manche à miser, `mise` est compris entre 1 et 5 ;
  - `e` n'a pas encore de score dans cette manche.
- **POST** :
  - si une condition PRE n'est pas respectée, une `ValueError` est levée et aucun score n'est ajouté ;
  - sinon, un objet `Score` est ajouté aux scores de la manche et à ceux de l'équipe ;
  - en manche à miser, `points_base` vaut `mise` si `correcte` est vrai, et `-mise` sinon ;
  - la méthode renvoie ce `Score`.

**Pointeur vers le fichier de test**

[`tests/test_Ismail.py`, lignes 94 à 114](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Ismail.py#L94-L114), classe `TestEstDisponible`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_manche_classique_enregistre_les_points` | manche classique, 6 points | score de 6, total de l'équipe à 6 |
| `test_manche_a_miser_perdue_retranche_la_mise` | mise de 3 perdue | `points_base` à `-3` |
| `test_manche_a_miser_gagnee_ajoute_la_mise` | mise de 5 gagnée | `points_base` à `5` |
| `test_points_negatifs_en_manche_classique_renvoient_une_erreur` | `-1` point | `ValueError`, aucun score |
| `test_equipe_deja_scoree_renvoie_une_erreur` | second encodage | `ValueError`, total inchangé |
| `test_equipe_none_renvoie_une_erreur` | équipe `None` | `ValueError` |
| `test_mise_hors_bornes_renvoie_une_erreur` | mise de 9 | `ValueError`, aucun score |

### Méthode : `Question.est_disponible`

**Signature et pointeur vers le code**

```python
def est_disponible(self, date_soiree: date) -> bool
```

[`tests/test_Ismail.py`, lignes 13 à 46](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Ismail.py#L13-L46), classe `TestPoserQuestion`

**Tableau entrées / sorties**

| Entrée : `derniere_utilisation` | Entrée `date_soiree` | Sortie | Remarque |
|---|---|---|---|
| jamais posée (`None`) | `2026-01-01` | `True` | Toujours disponible |
| `2025-03-10` | `2026-03-09` | `False` | Un jour trop tôt |
| `2025-03-10` | `2026-03-10` | `True` | Exactement un an après |
| `2024-02-29` | `2025-02-28` | `False` | Année suivante non bissextile, pas encore un an |
| `2024-02-29` | `2025-03-01` | `True` | Le 1er mars, date de référence pour le 29 février |
| `2020-01-01` | `2026-01-01` | `True` | Posée il y a longtemps |

**Spécification PRE / POST**

- **PRE** : `date_soiree` est une date ; `derniere_utilisation` est `None` ou une date.
- **POST** :
  - si la question n'a jamais été posée, la méthode renvoie `True` ;
  - sinon, elle renvoie `True` si `date_soiree` est au moins égale à la date de la dernière utilisation augmentée d'un an ;
  - si la dernière utilisation tombe le 29 février, la date de disponibilité est le 1er mars de l'année suivante ;
  - la méthode ne modifie pas la question.

**Pointeur vers le fichier de test**

[`tests/test_est_disponible.py`, lignes 7 à 31](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_est_disponible.py#L7-L31), classe `TestEstDisponible`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_question_jamais_posee_est_disponible` | question jamais posée | `True` |
| `test_question_posee_depuis_moins_d_un_an_n_est_pas_disponible` | un jour avant la date de disponibilité | `False` |
| `test_question_disponible_exactement_un_an_apres` | date exacte d'un an plus tard | `True` |
| `test_question_posee_le_29_fevrier_disponible_le_1er_mars` | cas du 29 février | `False` puis `True` |
| `test_question_posee_il_y_a_longtemps_est_disponible` | posée depuis plusieurs années | `True` |


### Méthode : `Manche.poser_question`

**Signature et pointeur vers le code**

```python
def poser_question(self, question, date_soiree) -> None
```

[`models/manche.py`, lignes 43 à 52](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/manche.py#L43-L52)

**Tableau entrées / sorties**

| Entrée `question` | Entrée `date_soiree` | Sortie : `questions` | Sortie : `derniere_utilisation` | Résultat |
|---|---|---|---|---|
| Question jamais posée | `2026-03-14` | `[question]` | `2026-03-14` | Question ajoutée et datée |
| `None` | `2026-03-14` | `[]` | — | `ValueError` |
| Question déjà posée dans la manche | `2026-03-14` | inchangée | inchangée | `ValueError` |
| Question posée le `2025-06-01` | `2026-01-01` | `[]` | inchangée | `ValueError` : moins d'un an |
| Question posée le `2025-03-10` | `2026-03-10` | `[question]` | `2026-03-10` | Question ajoutée : un an écoulé |

**Spécification PRE / POST**

- **PRE** : `question` est une instance de `Question` ou `None`, et `date_soiree` est une date.
- **POST** :
  - si `question` vaut `None`, ou si elle figure déjà dans `questions`, une `ValueError` est levée ;
  - si `question` n'est pas disponible à `date_soiree` (moins d'un an depuis sa dernière utilisation), une `ValueError` est levée ;
  - sinon, `derniere_utilisation` de la question vaut `date_soiree`, et la question est ajoutée à `questions` ;
  - la méthode ne renvoie rien (`None`).

**Pointeur vers le fichier de test**

[`tests/test_poser_question.py`, lignes 8 à 45](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_poser_question.py#L8-L45), classe `TestPoserQuestion`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_question_valide_est_ajoutee_et_datee` | question neuve | ajoutée, datée au `2026-03-14` |
| `test_question_none_renvoie_une_erreur` | question `None` | `ValueError`, liste vide |
| `test_meme_question_deux_fois_renvoie_une_erreur` | même question deux fois | `ValueError`, une seule question |
| `test_question_posee_depuis_moins_d_un_an_renvoie_une_erreur` | question posée depuis moins d'un an | `ValueError`, liste vide |
| `test_question_disponible_apres_un_an_est_ajoutee` | question posée il y a exactement un an | ajoutée |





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

### Méthode 2 : `Cafe.ajouter_question`

**Signature et pointeur vers le code**

```python
def ajouter_question(self, q: Question) -> None
```

[`models/cafe.py`, lignes 95 à 103](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/cafe.py#L95-L103)

**Tableau entrées / sorties**

| Entrée `q` | Soirée en cours | Sortie : `questions` | Sortie : `a_un_etat_precedent()` | Résultat |
|---|---|---|---|---|
| Question valide | Non | contient `q` | `True` | Question ajoutée |
| `None` | Non | inchangée | inchangé | `ValueError` |
| Question valide | Oui | inchangée | inchangé | `ValueError` |
| Question valide | Non, soirée clôturée | contient `q` | `True` | Question ajoutée |

**Spécification PRE / POST**

- **PRE** : `q` est une instance de `Question` ou `None`.
- **POST** :
  - si une soirée est en cours, ou si `q` vaut `None`, une `ValueError` est levée et la banque de questions n'est pas modifiée ;
  - sinon, l'état du café est sauvegardé, puis `q` est ajoutée à la fin de la banque de questions ;
  - la méthode ne renvoie rien (`None`).

**Pointeur vers le fichier de test**

[`tests/test_Ilian.py`, lignes 9 à 42](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Ilian.py#L9-L42), classe `TestAjouterQuestion`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_question_valide_sans_soiree_est_ajoutee` | question valide, aucune soirée | la question est dans `questions` |
| `test_etat_precedent_sauvegarde_avant_ajout` | sauvegarde de l'état | `a_un_etat_precedent()` passe de `False` à `True` |
| `test_question_none_renvoie_une_erreur` | question `None` | `ValueError`, liste vide |
| `test_soiree_en_cours_renvoie_une_erreur` | soirée en cours | `ValueError`, liste vide |
| `test_soiree_cloturee_permet_l_ajout` | soirée clôturée | la question est ajoutée |

***

### Méthode 3 : `Cafe.supprimer_question`

**Signature et pointeur vers le code**

```python
def supprimer_question(self, id: str) -> None
```

[`models/cafe.py`, lignes 105 à 116](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/cafe.py#L105-L116)

**Tableau entrées / sorties**

| Entrée `id` | Soirée en cours | Question d'identifiant `id` présente | Sortie : `questions` | Résultat |
|---|---|---|---|---|
| identifiant d'une question | Non | Oui | sans cette question | Question supprimée |
| identifiant d'une question | Non | Oui, parmi plusieurs | sans cette question, les autres sont conservées | Seule la question indiquée est supprimée |
| `"inexistant"` | Non | Non | inchangée | `ValueError` |
| identifiant d'une question | Oui | Oui | inchangée | `ValueError` |

**Spécification PRE / POST**

- **PRE** : `id` est une chaîne de caractères.
- **POST** :
  - si une soirée est en cours, une `ValueError` est levée et la banque de questions n'est pas modifiée ;
  - si aucune question n'a l'identifiant `id`, une `ValueError` est levée et la banque n'est pas modifiée ;
  - sinon, l'état du café est sauvegardé, puis la question d'identifiant `id` est retirée de la banque, et les autres questions sont conservées ;
  - la méthode ne renvoie rien (`None`).

**Pointeur vers le fichier de test**

[`tests/test_Ilian.py`, lignes 65 à 105](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Ilian.py#L65-L105), classe `TestSupprimerQuestion`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_question_existante_est_supprimee` | suppression d'une question existante | liste vide |
| `test_seule_la_question_indiquee_est_supprimee` | deux questions, suppression de la seconde | la première reste |
| `test_identifiant_inconnu_renvoie_une_erreur` | identifiant inconnu | `ValueError`, liste inchangée |
| `test_soiree_en_cours_renvoie_une_erreur` | soirée en cours | `ValueError`, liste inchangée |
| `test_suppression_annulable` | annulation après suppression | la question est rétablie |

# Gildas

### Méthode 1 : `Score.calculer_score_miser`

**Signature et pointeur vers le code**

```python
def calculer_score_miser(self, est_correcte: bool, valeur_mise: int) -> int
```

[`models/score.py`, lignes 25 à 38](https://github.com/GitGood15/Projet_Dev_2/blob/main/models/score.py#L25-L38)

**Tableau entrées / sorties**

| Entrée `est_correcte` | Entrée `valeur_mise` | Points avant | Sortie | Résultat |
|---|---|---|---|---|
| `True` | `4` | `0` | `4` | Mise gagnée |
| `False` | `3` | `0` | `-3` | Mise perdue |
| `True` | `2` | `10` | `2` | Les anciens points sont ignorés |
| `True` | `1` | `0` | `1` | Mise minimale acceptée |
| `True` | `5` | `0` | `5` | Mise maximale acceptée |
| `True` | `0` ou `6` | `10` | — | `ValueError`, score inchangé |

**Spécification PRE / POST**

- **PRE** : `est_correcte` est un booléen et `valeur_mise` est un entier.
- **POST** :
  - si la mise est inférieure à 1 ou supérieure à 5, une `ValueError` est levée et le score n'est pas modifié ;
  - si la mise est valide, l'attribut `mise` prend la valeur de `valeur_mise` ;
  - l'attribut `bonne_reponse_mise` prend la valeur de `est_correcte` ;
  - si la réponse est correcte, `points_base` prend la valeur de la mise ;
  - sinon, `points_base` prend la valeur négative de la mise ;
  - les anciens points ne sont pas pris en compte ;
  - la méthode renvoie `points_base`.

**Pointeur vers le fichier de test**

[`tests/test_Gildas.py`, lignes 8 à 36](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Gildas.py#L8-L36), classe `TestCalculerScoreMiser`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_mise_correcte_ajoute_la_mise` | Bonne réponse avec une mise de 4 | Renvoie `4`, `mise` vaut `4` et `bonne_reponse_mise` vaut `True` |
| `test_mise_incorrecte_retranche_la_mise` | Mauvaise réponse avec une mise de 3 | Renvoie `-3` et `bonne_reponse_mise` vaut `False` |
| `test_points_precedents_sont_ignores` | 10 points précédents et une mise de 2 | Renvoie `2` |
| `test_bornes_1_et_5_sont_acceptees` | Mises de 1 et 5 | Les deux mises sont acceptées |
| `test_mise_hors_bornes_renvoie_une_erreur_sans_modifier_le_score` | Mises de 0 et 6 | `ValueError`, `points_base` reste à `10` et `mise` reste à `0` |

---

### Méthode 2 : `Sauvegarde.importer_donnees`

**Signature et pointeur vers le code**

```python
def importer_donnees(self, chemin_fichier: str) -> str
```

[`services/sauvegarde.py`, lignes 42 à 48](https://github.com/GitGood15/Projet_Dev_2/blob/main/services/sauvegarde.py#L42-L48)

**Tableau entrées / sorties**

| Entrée `chemin_fichier` | Sortie | Résultat |
|---|---|---|
| Fichier contenant `{"nom": "Test"}` | `'{"nom": "Test"}'` | Contenu du fichier récupéré |
| `"/chemin/qui/nexiste/pas.json"` | `FileNotFoundError` | Fichier inexistant |
| `""` | `FileNotFoundError` | Chemin vide |
| Chemin vers un dossier | `FileNotFoundError` | Le chemin ne correspond pas à un fichier |
| Fichier contenant le caractère `é` | Texte contenant `é` | Lecture correcte en UTF-8 |

**Spécification PRE / POST**

- **PRE** : `chemin_fichier` est une chaîne de caractères.
- **POST** :
  - si le chemin est vide ou ne correspond pas à un fichier existant, une `FileNotFoundError` est levée ;
  - si le fichier existe, son contenu est lu avec l'encodage UTF-8 ;
  - la méthode renvoie le contenu du fichier sous forme de chaîne de caractères ;
  - le fichier d'origine n'est pas modifié.

**Pointeur vers le fichier de test**

[`tests/test_Gildas.py`, lignes 38 à 64](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Gildas.py#L38-L64), classe `TestImporterDonnees`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_fichier_existant_renvoie_son_contenu` | Lecture d'un fichier existant | Renvoie le contenu exact du fichier |
| `test_fichier_inexistant_renvoie_une_erreur` | Fichier inexistant | `FileNotFoundError` |
| `test_chemin_vide_renvoie_une_erreur` | Chemin vide | `FileNotFoundError` |
| `test_dossier_au_lieu_de_fichier_renvoie_une_erreur` | Dossier donné à la place d'un fichier | `FileNotFoundError` |
| `test_contenu_utf8_est_lu_correctement` | Fichier contenant un caractère accentué | Le caractère `é` est présent dans le résultat |

---

### Méthode 3 : `Sauvegarde.verifier_support_externe`

**Signature et pointeur vers le code**

```python
def verifier_support_externe(self, chemin_usb: str) -> bool
```

[`services/sauvegarde.py`, lignes 19 à 23](https://github.com/GitGood15/Projet_Dev_2/blob/main/services/sauvegarde.py#L19-L23)

**Tableau entrées / sorties**

| Entrée `chemin_usb` | Sortie | Résultat |
|---|---|---|
| `""` | `False` | Chemin vide |
| `"   "` | `False` | Chemin composé uniquement d'espaces |
| `"/chemin/qui/nexiste/pas"` | `False` | Dossier inexistant |
| Chemin vers un fichier | `False` | Le chemin ne correspond pas à un dossier |
| Dossier accessible en écriture | `True` | Support utilisable pour la sauvegarde |

**Spécification PRE / POST**

- **PRE** : `chemin_usb` est une chaîne de caractères.
- **POST** :
  - si le chemin est vide, ne correspond pas à un dossier existant ou si le dossier n'est pas accessible en écriture, la méthode renvoie `False` ;
  - si le chemin correspond à un dossier existant et accessible en écriture, la méthode renvoie `True` ;
  - aucun attribut n'est modifié et aucun fichier n'est créé.

**Pointeur vers le fichier de test**

[`tests/test_Gildas.py`, lignes 66 à 84](https://github.com/GitGood15/Projet_Dev_2/blob/main/tests/test_Gildas.py#L66-L84), classe `TestVerifierSupportExterne`

| Test | Cas couvert | Résultat attendu |
|---|---|---|
| `test_chemin_vide_renvoie_false` | Chaîne de caractères vide | `False` |
| `test_chemin_compose_d_espaces_renvoie_false` | Chemin contenant uniquement des espaces | `False` |
| `test_chemin_inexistant_renvoie_false` | Dossier inexistant | `False` |
| `test_fichier_au_lieu_d_un_dossier_renvoie_false` | Fichier donné à la place d'un dossier | `False` |
| `test_dossier_accessible_en_ecriture_renvoie_true` | Dossier temporaire accessible en écriture | `True` |