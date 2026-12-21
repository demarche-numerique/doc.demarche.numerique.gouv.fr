---
description: Les données structurées renvoyées par chaque type de champ
---

# Les colonnes des champs

Un champ renvoie sa valeur sous forme de texte (`stringValue`), mais certains types de champ portent plus de données : une adresse a un code postal, un numéro SIRET a une raison sociale, etc. Ces données sont renvoyées sous forme de **colonnes**, dans le champ `columns` de chaque champ.

## Récupérer les colonnes

```graphql
query getDossier($dossierNumber: Int!) {
  dossier(number: $dossierNumber) {
    champs {
      __typename
      label
      columns {
        __typename
        label
        stringValue
        ... on TextColumn { value }
        ... on EnumColumn { value }
        ... on EnumsColumn { value }
        ... on DateColumn { value }
        ... on DateTimeColumn { value }
        ... on IntegerColumn { value }
        ... on DecimalColumn { value }
        ... on BooleanColumn { value }
        ... on AttachmentsColumn { value { filename url } }
        ... on GeoJSONColumn { value { geometry { type coordinates } } }
      }
    }
  }
}
```

Chaque colonne a :

* un **libellé** (`label`) : celui du champ, suivi de la donnée qu'elle porte (`Adresse du demandeur – Code postal (5 chiffres)`). Le libellé du champ peut être modifié par l'administrateur de la démarche : ne vous en servez pas comme identifiant. Repérez une colonne par sa **position** dans la liste, qui suit l'ordre donné sur cette page ;
* une **valeur typée** (`value`), selon le type de la colonne ;
* sa **valeur sous forme texte** (`stringValue`), quel que soit son type.

| Type de colonne     | Type de `value`                    |
| ------------------- | ---------------------------------- |
| `TextColumn`        | `String`                           |
| `EnumColumn`        | `String` : un code ou une option   |
| `EnumsColumn`       | `[String]` : plusieurs options     |
| `DateColumn`        | `ISO8601Date` (`2026-04-24`)       |
| `DateTimeColumn`    | `ISO8601DateTime`                  |
| `IntegerColumn`     | `BigInt`                           |
| `DecimalColumn`     | `Float`                            |
| `BooleanColumn`     | `Boolean`                          |
| `AttachmentsColumn` | `[File]` : les fichiers joints     |
| `GeoJSONColumn`     | `[GeoJSONFeature]` : les zones dessinées |

Une colonne vide renvoie `null`.

{% hint style="info" %}
Les colonnes **Département** et **Région** renvoient des **codes** (`38`, `84`), et non des noms. Pour les champs adresse, SIRET, RNA et RNF, une dernière colonne **Région**, conservée pour compatibilité, renvoie le **nom** de la région (`Auvergne-Rhône-Alpes`).
{% endhint %}

## Les colonnes par type de champ

Les colonnes sont listées dans l'ordre où l'API les renvoie. Le type GraphQL indiqué est celui du champ quand la requête ne demande pas de fragment particulier : par exemple, un champ adresse est un `TextChamp`, sauf si la requête contient un fragment `... on AddressChamp`. Les colonnes sont les mêmes dans les deux cas.

### Champs à une seule colonne

| Type de champ                                                 | Type GraphQL                 | Colonne                                    |
| ------------------------------------------------------------- | ---------------------------- | ------------------------------------------ |
| Texte court, Texte long, Adresse électronique, Téléphone, Numéro IBAN, Champ formaté, Référentiel configurable, Lien vers un autre dossier | `TextChamp`, `DossierLinkChamp` | `TextColumn` : la valeur saisie |
| Engagement juridique (Chorus)                                 | `EngagementJuridiqueChamp`   | `TextColumn` : le numéro                   |
| Nombre entier                                                 | `IntegerNumberChamp`         | `IntegerColumn`                            |
| Nombre décimal                                                | `DecimalNumberChamp`         | `DecimalColumn`                            |
| Date                                                          | `DateChamp`                  | `DateColumn`                               |
| Date et heure                                                 | `DateChamp` (`DatetimeChamp` avec fragment) | `DateTimeColumn`            |
| Case à cocher seule                                           | `CheckboxChamp`              | `BooleanColumn`                            |
| Oui/Non                                                       | `CheckboxChamp` (`YesNoChamp` avec fragment) | `BooleanColumn`            |
| Choix simple                                                  | `TextChamp` (`DropDownListChamp` avec fragment) | `EnumColumn` : l'option choisie |
| Civilité                                                      | `CiviliteChamp`              | `EnumColumn` : `M.` ou `Mme`               |
| Pays                                                          | `TextChamp` (`PaysChamp` avec fragment) | `EnumColumn` : le nom du pays   |
| Champ pré-rempli non modifiable                               | `TextChamp`                  | `EnumColumn`                               |
| Choix multiple                                                | `MultipleDropDownListChamp`  | `EnumsColumn` : les options choisies       |
| Pièce à joindre, Titre d'identité                             | `PieceJustificativeChamp` (`TitreIdentiteChamp` avec fragment) | `AttachmentsColumn` : les fichiers |
| Carte                                                         | `CarteChamp`                 | `GeoJSONColumn` : les zones dessinées      |

Les champs **Titre de section**, **Explication** et **Bloc répétable** ne renvoient aucune colonne. Pour un bloc répétable, les colonnes se lisent sur les champs de chaque ligne, dans `rows { champs { columns { … } } }`.

### Adresse

Type GraphQL : `TextChamp` (`AddressChamp` avec fragment).

| # | Colonne                  | Type          |
| - | ------------------------ | ------------- |
| 1 | Adresse complète         | `TextColumn`  |
| 2 | Code postal (5 chiffres) | `TextColumn`  |
| 3 | Commune                  | `TextColumn`  |
| 4 | Département (code)       | `EnumColumn`  |
| 5 | Région (code)            | `EnumColumn`  |
| 6 | Région (nom), conservée pour compatibilité | `EnumColumn` |

### Commune française actuelle

Type GraphQL : `TextChamp` (`CommuneChamp` avec fragment).

| # | Colonne                  | Type          |
| - | ------------------------ | ------------- |
| 1 | Code postal (5 chiffres) | `TextColumn`  |
| 2 | Commune                  | `TextColumn`  |
| 3 | Département (code)       | `EnumColumn`  |
| 4 | Région (code)            | `EnumColumn`  |
| 5 | Nom de la commune, conservé pour compatibilité | `TextColumn` |
| 6 | Code postal, conservé pour compatibilité | `TextColumn` |
| 7 | Code du département, conservé pour compatibilité | `TextColumn` |
| 8 | Code INSEE de la commune | `TextColumn`  |

### Département

Type GraphQL : `TextChamp` (`DepartementChamp` avec fragment).

| # | Colonne                  | Type          |
| - | ------------------------ | ------------- |
| 1 | Département (code)       | `EnumColumn`  |
| 2 | Région (code)            | `EnumColumn`  |
| 3 | Département (code), conservé pour compatibilité | `EnumColumn` |

### Région

Type GraphQL : `TextChamp` (`RegionChamp` avec fragment).

| # | Colonne                  | Type          |
| - | ------------------------ | ------------- |
| 1 | Région (code)            | `EnumColumn`  |
| 2 | Région (code), conservée pour compatibilité | `EnumColumn` |

### EPCI

Type GraphQL : `EpciChamp`.

| # | Colonne                  | Type          |
| - | ------------------------ | ------------- |
| 1 | Nom de l'EPCI            | `TextColumn`  |
| 2 | Département (code)       | `EnumColumn`  |
| 3 | Région (code)            | `EnumColumn`  |

### Deux menus déroulants liés

Type GraphQL : `LinkedDropDownListChamp`.

| # | Colonne                                  | Type          |
| - | ---------------------------------------- | ------------- |
| 1 | Valeur complète (`primaire / secondaire`) | `TextColumn` |
| 2 | Valeur primaire                          | `EnumColumn`  |
| 3 | Valeur secondaire                        | `EnumColumn`  |

### Numéro SIRET

Type GraphQL : `SiretChamp`. Les colonnes 2 à 8 décrivent l'entreprise, les suivantes l'adresse de l'établissement.

| #  | Colonne                       | Type          |
| -- | ----------------------------- | ------------- |
| 1  | Numéro SIRET                  | `TextColumn`  |
| 2  | Entreprise raison sociale     | `TextColumn`  |
| 3  | Entreprise SIREN              | `TextColumn`  |
| 4  | Entreprise nom commercial     | `TextColumn`  |
| 5  | Entreprise forme juridique    | `TextColumn`  |
| 6  | Entreprise date de création   | `DateColumn`  |
| 7  | Libellé NAF                   | `TextColumn`  |
| 8  | Libellé NAF 2025              | `TextColumn`  |
| 9  | Code postal (5 chiffres)      | `TextColumn`  |
| 10 | Commune                       | `TextColumn`  |
| 11 | Département (code)            | `EnumColumn`  |
| 12 | Région (code)                 | `EnumColumn`  |
| 13 | Région (nom), conservée pour compatibilité | `EnumColumn` |

### RNA (Répertoire national des associations)

Type GraphQL : `RNAChamp`.

| #  | Colonne                                        | Type          |
| -- | ---------------------------------------------- | ------------- |
| 1  | Numéro RNA                                     | `TextColumn`  |
| 2  | Code postal (5 chiffres)                       | `TextColumn`  |
| 3  | Commune                                        | `TextColumn`  |
| 4  | Département (code)                             | `EnumColumn`  |
| 5  | Région (code)                                  | `EnumColumn`  |
| 6  | Région (nom), conservée pour compatibilité     | `EnumColumn`  |
| 7  | Association RNA                                | `TextColumn`  |
| 8  | Association titre                              | `TextColumn`  |
| 9  | Association objet                              | `TextColumn`  |
| 10 | Association date de création                   | `TextColumn`  |
| 11 | Association date de déclaration                | `TextColumn`  |
| 12 | Association date de publication                | `TextColumn`  |
| 13 | Titre au répertoire national des associations  | `TextColumn`  |

Les trois dates de l'association sont renvoyées en texte, et non en `DateColumn`.

### RNF (Répertoire national des fondations)

Type GraphQL : `RNFChamp`.

| # | Colonne                                     | Type          |
| - | ------------------------------------------- | ------------- |
| 1 | Numéro RNF                                  | `TextColumn`  |
| 2 | Code postal (5 chiffres)                    | `TextColumn`  |
| 3 | Commune                                     | `TextColumn`  |
| 4 | Département (code)                          | `EnumColumn`  |
| 5 | Région (code)                               | `EnumColumn`  |
| 6 | Région (nom), conservée pour compatibilité  | `EnumColumn`  |
| 7 | Titre au répertoire national des fondations | `TextColumn`  |

### Établissement scolaire (Annuaire de l'éducation)

Type GraphQL : `TextChamp`.

| #  | Colonne                               | Type            |
| -- | ------------------------------------- | --------------- |
| 1  | Valeur saisie                         | `TextColumn`    |
| 2  | Code postal (5 chiffres)              | `TextColumn`    |
| 3  | Commune                               | `TextColumn`    |
| 4  | Département (code)                    | `EnumColumn`    |
| 5  | Région (code)                         | `EnumColumn`    |
| 6  | Nom de l'établissement                | `TextColumn`    |
| 7  | Identifiant de l'établissement (UAI)  | `TextColumn`    |
| 8  | SIREN/SIRET                           | `TextColumn`    |
| 9  | Adresse (numéro et voie)              | `TextColumn`    |
| 10 | Code commune (INSEE)                  | `TextColumn`    |
| 11 | Académie                              | `TextColumn`    |
| 12 | Nature de l'établissement             | `TextColumn`    |
| 13 | Type de contrat privé                 | `TextColumn`    |
| 14 | Nombre d'élèves                       | `IntegerColumn` |
| 15 | Téléphone                             | `TextColumn`    |
| 16 | Adresse électronique                  | `TextColumn`    |
| 17 | Site internet                         | `TextColumn`    |

### Champs liés à API Particulier

Type GraphQL : `TextChamp`. Voir [Champs liés à API Particulier](../tutoriels/champs-lies-a-api-particulier.md).

**Statut allocation adulte handicapé (AAH)**

| # | Colonne                  | Type            |
| - | ------------------------ | --------------- |
| 1 | Bénéficiaire de l'AAH    | `BooleanColumn` |
| 2 | Date de début de droit   | `DateColumn`    |

**Statut allocation d'éducation de l'enfant handicapé (AEEH)** et **Statut allocation de rentrée scolaire (ARS)**

| # | Colonne                  | Type          |
| - | ------------------------ | ------------- |
| 1 | Statut                   | `TextColumn`  |
| 2 | Date de début de droit   | `DateColumn`  |

**Statut étudiant boursier**

| # | Colonne                      | Type            |
| - | ---------------------------- | --------------- |
| 1 | Boursier                     | `BooleanColumn` |
| 2 | Radié                        | `BooleanColumn` |
| 3 | Début de versement           | `DateColumn`    |
| 4 | Nombre de mois de versement  | `IntegerColumn` |
| 5 | Commune d'études             | `TextColumn`    |
| 6 | Nom de l'établissement       | `TextColumn`    |
| 7 | Echelon de la bourse         | `TextColumn`    |
| 8 | Nom                          | `TextColumn`    |
| 9 | Prénoms                      | `TextColumn`    |

**Quotient familial**

| # | Colonne                            | Type            |
| - | ---------------------------------- | --------------- |
| 1 | [Allocataire 1] Nom de naissance   | `TextColumn`    |
| 2 | [Allocataire 1] Prénoms            | `TextColumn`    |
| 3 | [Allocataire 2] Nom de naissance   | `TextColumn`    |
| 4 | [Allocataire 2] Prénoms            | `TextColumn`    |
| 5 | Valeur du QF                       | `IntegerColumn` |
| 6 | Période du QF                      | `DateColumn`    |
