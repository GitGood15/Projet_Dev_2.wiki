_L’intelligence artificielle a été utilisée comme outil d’assistance pour contribuer à la structuration des diagrammes ainsi qu’à la reformulation de certaines phrases, dans le but d’améliorer la clarté et la cohérence du document._
# Diagramme 1 : F-06 Calcul du classement du championnat (Auteur : Florent Chiappelloni)
```mermaid
sequenceDiagram
    actor M as M. Mertens
    participant UI as ui : Interface
    participant C as champ : ChampionnatAnnuel
    participant CAP as cap : Capitaine

    M->>UI: consulter_championnat_annuel()
    activate UI
    UI->>C: calculer_classement_annuel()
    activate C

    loop Pour chaque Capitaine du championnat
        C->>CAP: calculer_points_top10() (RM-12, EF-06.3)
        activate CAP
        CAP-->>C: total_10_meilleurs_points
        deactivate CAP
    end

    C->>C: trier_capitaines_par_points()
    C-->>UI: liste_capitaines_classee
    deactivate C
    UI-->>M: affichage_classement_annuel
    deactivate UI
```
- **Fragment loop :** Nous avons utilisé un fragment loop pour montrer que le programme répète la même opération pour chaque capitaine enregistré afin de récupérer ses résultats.

- **Application de la règle métier RM-12 :** Le message calculer_points_top10() est envoyé à la classe Capitaine, car c'est elle qui possède l'historique des scores. Il est donc logique que ce soit cette classe qui s'occupe de calculer le total en prenant uniquement les 10 meilleurs résultats de chaque capitaine. Cela permet de respecter la règle métier RM-12.


# Diagramme 02 :  F‐02 — Gérer et importer les questions         (Auteur : Ismail Mehane)

<img width="1378" height="855" alt="image" src="https://github.com/user-attachments/assets/494d06c5-f0b8-42bc-89c4-53625b3db052" />

- Ce diagramme représente l'ajout des questions par M.mertens dans la base de données des questions.Le programme vérifie d'abord que aucune partie ne se joue car si une partie est active l'ajoute d'une question est impossible et l'ajout sera refusé(on peut encoder la difficulté de 1 à 3).
- j'ai également séparé les responsabilités entre les classes pour faciliter la gestion des questions.


# Diagramme 03 :  F-03 — Organiser une soirée         (Auteur: Ilian Benzakour)

<img width="521" height="594" alt="Capture d’écran, le 2026-11-02 à 21 46 34" src="https://github.com/user-attachments/assets/cce8be8b-3542-447b-9340-85639f6147bc" />


-Ce diagramme représente la création d'une partie par M.Mertens. Il peut ajuster le nombre de manches, de questions et de manches spéciales. Le programme vérifie si une équipe existe déjà en base de données ou s'il faut en créer une. Le programme fini par créer le partie

# Diagramme 4 : F-07 Traitement d'une manche à miser (Auteur : Gildas Kockerols)
```mermaid
sequenceDiagram
    actor M as M. Mertens
    participant UI as ui : Interface
    participant MANCHE as m : Manche
    participant SC as sc : Score

    M->>UI: enregistrer_mise(equipe, valeur_mise, est_correcte)
    activate UI
    UI->>MANCHE: enregistrer_score(equipe, 0, valeur_mise, est_correcte)
    activate MANCHE
    MANCHE->>SC: calculer_score_miser(est_correcte, valeur_mise)
    activate SC

    alt est_correcte == true (EF-07.3)
        SC->>SC: ajouter_points(valeur_mise)
    else est_correcte == false (EF-07.4)
        SC->>SC: retrancher_points(valeur_mise)
        Note over SC: Le solde peut devenir négatif (EF-07.4)
    end

    SC-->>MANCHE: score_manche_calcule
    deactivate SC
    MANCHE-->>UI: confirmation_mise_enregistree
    deactivate MANCHE
    UI-->>M: affichage_score_mis_a_jour
    deactivate UI
```
- **Gestion des différents cas :** Le fragment alt permet de montrer les deux situations possibles : lorsque le joueur gagne des points ou lorsqu'il en perd. La note explicative précise également que le score peut être négatif, comme indiqué dans l'exigence EF-07.4 et dans le critère d'acceptation de la manche à miser.

- **Responsabilité du calcul :** Nous avons placé la méthode calculer_score_miser dans la classe Score, car c'est cette classe qui est directement liée au résultat obtenu. Cela permet de garder le calcul au bon endroit et d'éviter de répartir cette logique dans plusieurs classes.
