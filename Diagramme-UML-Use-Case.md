```mermaid
flowchart LR
    subgraph App ["Application de gestion d'une soirée quiz"]
        F01(["F-01 Gérer les équipes"])
        F02(["F-02 Gérer et importer les questions"])
        F03(["F-03 Organiser une soirée"])
        F04(["F-04 Encoder les scores et résultats"])
        F05(["F-05 Consulter le classement d'une soirée"])
        F06(["F-06 Gérer le championnat annuel"])
        F07(["F-07 Gérer les manches à miser"])
        F08(["F-08 Sauvegarder et restaurer les données"])
        F09(["F-09 Annuler la dernière modification"])
    end

    Mertens["👤 M. Mertens (Gérant)"] --- F01
    Mertens --- F02
    Mertens --- F03
    Mertens --- F04
    Mertens --- F05
    Mertens --- F06
    Mertens --- F07
    Mertens --- F08
    Mertens --- F09