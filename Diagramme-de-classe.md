_L’intelligence artificielle a été utilisée comme outil d’assistance pour contribuer à la reformulation de certaines phrases, dans le but d’améliorer la clarté et la cohérence du document._
```mermaid
classDiagram
    class Cafe {
        -String nom
        -Object etat_precedent
        +rechercher_capitaine(String nom, String prenom) Capitaine
        +creer_capitaine(String nom, String prenom, String tel) Capitaine
        +creer_equipe(Capitaine cap, String nom_soiree, int nb_participants) Equipe
        +rechercher_soirees(String critere, String valeur) List~SoireeQuiz~
        +ajouter_question(Question q) void
        +supprimer_question(String id) void
        +importer_questions(String chemin_fichier) void
        +a_soiree_en_cours() bool
        +serialiser_etat() String
        +restaurer_etat(String donnees) void
        +sauvegarder_etat_temporaire() void
        +a_un_etat_precedent() bool
        +restaurer_etat_precedent() void
    }

    class Sauvegarde {
        -Date date_sauvegarde
        -String chemin_usb
        +verifier_support_externe(String chemin_usb) bool
        +exporter_donnees(Cafe cafe, String chemin_usb) void
        +importer_donnees(String chemin_fichier) String
    }

    class SoireeQuiz {
        -Date date
        -int nb_manches
        -int nb_questions_par_manche
        -bool en_cours
        +creer_soiree(Date date, int nb_manches, int nb_questions) SoireeQuiz$
        +inscrire_equipe(Equipe e) void
        +ajouter_manche(Manche m) void
        +enregistrer_score_equipe(Equipe e, int manche_num, int pts) void
        +modifier_score_equipe(Equipe e, int manche_num, int nouveaux_pts) void
        +calculer_classement_soiree() List~Equipe~
        +departager_egalite(Equipe e1, Equipe e2, Equipe gagnante) void
        +correspond_critere(String critere, String valeur) bool
        +obtenir_classement_detaille() List~Score~
        +cloturer_soiree() void
    }

    class Manche {
        -int numero
        -bool est_a_miser
        +enregistrer_score(Equipe e, int pts, int mise, bool correcte) Score
    }

    class Question {
        -String id
        -String enonce
        -String reponse
        -String theme
        -int niveau_difficulte
        -Date derniere_utilisation
        +est_disponible(Date date_soiree) bool
        +marquer_utilisee(Date date_soiree) void
    }

    class Capitaine {
        -String id
        -String nom
        -String prenom
        -String telephone
        -List~int~ points_soirees
        +associer_equipe(Equipe e) void
        +ajouter_points_championnat(int pts) void
        +calculer_points_top10() int
        +reinitialiser_points_saison() void
    }

    class Equipe {
        -String id
        -String nom_soiree
        -int nb_participants
        -bool vainqueur_subsidiaire
        +calculer_score_total() int
    }

    class Score {
        -int points_base
        -int mise
        -bool bonne_reponse_mise
        +calculer_points_manche() int
        +modifier_points(int nouveaux_points) void
        +calculer_score_miser(bool est_correcte, int valeur_mise) int
        +ajouter_points(int valeur_mise) void
        +retrancher_points(int valeur_mise) void
    }

    class ChampionnatAnnuel {
        -int annee
        +calculer_classement_annuel() List~Capitaine~
        +trier_capitaines_par_points() List~Capitaine~
        +determiner_gagnant() Capitaine
        +reinitialiser_points() void
    }

    Cafe "1" *-- "0..*" SoireeQuiz : organise
    Cafe "1" o-- "0..*" Capitaine : enregistre
    Cafe "1" o-- "0..*" Question : stocke
    Cafe "1" *-- "0..*" ChampionnatAnnuel : gere
    Cafe "1" ..> "0..*" Sauvegarde : utilise
    SoireeQuiz "1" *-- "1..*" Manche : compose
    SoireeQuiz "1" -- "0..*" Equipe : participe
    Capitaine "1" -- "0..*" Equipe : represente
    Equipe "1" -- "0..*" Score : obtient
    Manche "1" -- "0..*" Score : contient
    ChampionnatAnnuel "1" o-- "0..*" Capitaine : regroupe
    Manche "0..*" -- "0..*" Question : utilise
```
- **Pas de classe qui regroupe tout :** Nous n'avons pas créé de classe générale comme GestionnaireSysteme qui s'occuperait de toutes les fonctionnalités. Nous avons préféré répartir les différentes responsabilités dans les classes auxquelles elles correspondent réellement.

- **Séparation entre Capitaine et Equipe :** Pour respecter la règle RM-04, qui demande de garder l'historique même lorsqu'une équipe change de nom, nous avons choisi de séparer les classes Capitaine et Equipe. Une équipe correspond à celle qui participe à une soirée précise, avec son nom du moment (nom_soiree). Le capitaine, quant à lui, permet de conserver les résultats et l'historique sur plusieurs soirées.

- **Compositions et agrégations :**
- **SoireeQuiz → Manche :** Nous avons utilisé une relation de composition (losange plein), car une manche n'existe pas sans la soirée à laquelle elle appartient.
- **ChampionnatAnnuel → Capitaine :** Nous avons utilisé une relation d'agrégation (losange vide), car un capitaine peut exister indépendamment d'un championnat annuel.
- **Multiplicités :** Nous avons indiqué les multiplicités sur chaque association afin de préciser combien d'objets peuvent être liés entre eux. Par exemple, une Equipe peut avoir zéro ou plusieurs Score (0..*).

- **Répartition des responsabilités :** Les méthodes ont été attribuées aux classes en fonction de leur rôle et des échanges présentés dans les diagrammes de séquence. Par exemple, la méthode calculer_points_top10() est placée dans la classe Capitaine, tandis que est_disponible() est placée dans la classe Question. Cela permet de garder une organisation logique et cohérente du code.
