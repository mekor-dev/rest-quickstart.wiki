
# Introduction
Les requêtes récupérant des listes d'entités incluent un système de pagination et de filtres dynamiques.
Le paramétrage de ce système se fait par le biais de query parameters dans l'URI de la requête.

Les paramètres disponibles sont les suivants:
 - **deleted** : Permet de récupérer les éléments supprimés (uniquement pour les admins) (default false)
 - **headerOnly** : Permet de ne récupérer que le header (optimisation pour compter les entités) (default false)
 - **offset** : Décalage de la requête. (default 0)
 - **limit** : Taille maximale de la requête. (default 10)
 - **filter** : Une liste de filtres à appliquer à la requête.
 - **order** : Une liste d'orders à appliquer à la requête.

Des informations sur la pagination seront alors retournés dans le header de la réponse.

# Fichiers et méthodes important(e)s
 - `GenericRepository`: findAllLazyLoading() et countAllLazyLoading() permettent de construire la requête grâce à QueryDSL, et de compter le total pour la pagination. handleFilter() et handleOrder() gèrent les filtres et les order. elles peuvent être surchargées dans chaque repository pour prendre en charge des filtres ou ordres particuliers.
 - `LazyLoadingConfiguration` : Récupère les queryparams de la requête client et les stocke pour la future requête. Cette classe permet également d'utiliser le système de requête de manière programmatique.
 - `LazyLoadingConfigurationToDSL` : Transforme la LazyLoadingConfiguration en objets QueryDSL pour pouvoir les intégrer à la requête.
 - `LazyLoadingResult` : Objet renvoyé par findAllLazyLoading(). Contient le résultat de la requête, et les informations de pagination.

# Utilisation
Pour construire une requête il faut : 
 - Créer un objet de type LazyLoadingConfiguration (peut prendre les queryparams en paramètre pour les parser automatiquement)
 - Ajouter les paramètres que l'on souhaite programmatiquement
 - Exécuter la méthode findAllLazyLoading() du repository correspondant

**Exemple :**

```java
// Création de l'objet LazyLoadingConfiguration. Queryparams en paramètre.
LazyLoadingConfiguration config = new LazyLoadingConfiguration(uriInfo.getQueryParameters(), locale, false, false);

// Ajout de filtre programmatiquement (utilisation de QueryDSL pour avoir une clé TypeSafe). 
// On peut aussi écrire : String userIDKey = "user.id";
String userIDKey = new StringJoiner(".")
			.add(QNotification.notification.user.getMetadata().getName())
			.add(QUser.user.id.getMetadata().getName())
			.toString();
config.addFilter(userIDKey, LazyLoadingFilterOperator.EQUALS, userID);

//Execution de la requête
LazyLoadingResult<Notification> res = notifService.findLazyLoading(config);
```

# Locale
La locale est récupérée dans le header Accept-Language (https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language) et stockée dans la classe `CurrentRequest`.
Elle peut alors être passée en paramètre du constructeur de `LazyLoadingConfiguration`.

Dans le cas ou aucune locale supportée n'est trouvée, la locale par défaut sera utilisée.

# Pagination
Pour paginer notre requête, il faut utiliser les deux paramètres offset et limit.

**ex** : `http://host.com/api/users?offset=10&limit=50`

Cette requête récupérera 50 utilisateurs, en partant du 11ème.

# Réponse Header
Le header de la réponse indiquera des information permettant de gérer la pagination:
 - **X-Total-Count** : Nombre total d'entités récupérables avec cette requête.
 - **X-Page-Count** : Nombre de pages pour cette requête et la limit actuelle.
 - **X-Page-Limit** : Nombre maximum d'entités à afficher dans une page. (rappel du paramètre indiqué)

Il est possible de ne récupérer que le header (et aucune autre donnée) en ajoutant le queryparams `headerOnly=true`. Cela permet d'effectuer des requêtes de type "COUNT" en utilisant le même système.

# Filters
Il est possible d'indiquer un ou plusieurs filtres à appliquer à la requête.

## Format
Le format du query parameter devra  être le suivant: 

`?filter=key1=op1:val1!key2=op2:val2,val3...`

La clé peut être composée de plusieurs jointure séparées par un point.

**ex** : `orga.users.id`

## Filtres custom
Il est possible de ne pas spécifier d'opérateur. Auquel cas, la requête effectuera l'un des filtres custom (écrits dans le Repository de l'entité) ou une requête `like` sur un champs de type `String` (Il est cependant recommandé d'utiliser un opérateur pour ce cas et tout filtre n'étant pas un filtre custom).

`?filter=customKey=val`

Les filtres custom suivants sont déjà implémentés pour la totalité des entités:

| **Filtre**      | **Mot clé**   | **Description**                                                                                  | **Exemple**                                |
|--------------------|---------------|--------------------------------------------------------------------------------------------------|--------------------------------------------|
| **LOCALIZED_TEXT** | localizedText | Cherche une chaîne de caractère dans le texte de la locale choisie dans un objet `LocalizedText` | `?filter=title.localizedText=blabla` |

## Caractères clés
 - **.** : Permet d'effectuer une jointure dans une clé
 - **!** : Permet de séparer les filtres entre eux dans le cas où il y en a plusieurs.
 - **=** : Sépare la clé sur laquelle appliquer le filtre et le reste de la requête (opérateur et valeur).
 - **:** : Sépare l'opérateur du filtre et sa valeur.
 - **,** : Sépare plusieurs valeurs.

## Liste des opérateurs supportés

**Précisions** : 
 - Les opérateurs **btw** et **nbtw** doivent avoir deux valeurs
 - Les opérateurs **in** et **nin** acceptent une liste de valeurs
 - Les opérateurs **null** et **notNull** n'acceptent aucune valeur

| **Opérateur**           | **Mot clé** | **Description**                                          | **exemple**                      |
|-------------------------|-------------|----------------------------------------------------------|----------------------------------|
| **EQUALS**              | eq          | Vérifie si la clé est égale à la valeur                  | `?filter=firstname=eq:paul`      |
| **NOT EQUALS**          | neq         | Vérifie si la clés n'est pas égale à la valeur           | `?filter=firstname=neq:fred`      |
| **CONTAINS**            | cts         | Vérifie si la clé contient la valeur                     | `?filter=firstnam=cts:au`         |
| **LOWER THAN**          | lt          | Vérifie si la clé est strictement inférieure à la valeur | `?filter=age=lt:18`               |
| **NULL OR LOWER THAN**          | lt          | Vérifie si la clé est nulle ou strictement inférieure à la valeur | `?filter=age=nullOrLt:18`               |
| **LOWER THAN EQUALS**   | lte         | Vérifie si la clé est inférieur ou égale à la valeur     | `?filter=age=lte:18`              |
| **NULL OR LOWER THAN EQUALS**   | lte         | Vérifie si la clé est nulle ou inférieur ou égale à la valeur     | `?filter=age=nullOrLte:18`              |
| **GREATER THAN**        | gt          | Vérifie si la clé est strictement supérieure à la valeur | `?filter=age=gt:18`               |
| **NULL OR GREATER THAN**        | gt          | Vérifie si la clé est nulle ou strictement supérieure à la valeur | `?filter=age=nullOrGt:18`               |
| **GREATER THAN EQUALS** | gte         | Vérifie si la clé est strictement supérieure à la valeur | `?filter=age=gte:18`              |
| **NULL OR GREATER THAN EQUALS** | gte         | Vérifie si la clé est nulle ou strictement supérieure à la valeur | `?filter=age=nullOrGte:18`              |
| **IN**                  | in          | Vérifie si la clé est égale à l'une des valeurs          | `?filter=firstname=in:paul,fred`  |
| **NOT IN**              | nin         | Vérifie si la clé n'est égale à aucune des valeurs          | `?fitler=firstname=nin:paul,fred` |
| **BETWEEN**             | btw         | Vérifie si la clé est entre deux valeurs                 | `?filter=age=btw:10,18`           |
| **NOT BETWEEN**         | nbtw        | Vérifie si la clé n'est pas entre deux valeurs           | `?fitler=age=nbtw:10,18`          |
| **NULL**                | null        | Vérifie si la clé est nulle                              | `?filter=address=null`            |
| **NOT NULL**            | notNull     | Vérifie si la clé n'est pas nulle                        | `?filter=address=notNull`         |

# Orders
Il est possible d'indiquer un ou plusieurs orders à appliquer à la requête.

## Format
Le format du query parameter devra  être le suivant: 

`?order=key1:op1!key2:op2`

La clé peut être composée de plusieurs jointure séparées par un point.

**ex** : `orga.users.id`

## Caractères clés
 - **.** : Permet d'effectuer une jointure dans une clé
 - **!** : Permet de séparer les orders entre eux dans le cas où il y en a plusieurs.
 - **:** : Permet de séparer la clé et l'opérateur.

## Liste des opérateurs supportés
| **Opérateur**  | **Mot clé** | **Description**                    | **exemple**            |
|----------------|-------------|------------------------------------|------------------------|
| **ASCENDANT**  | asc         | Trie la clé de manière ascendante  | `?order=firstname:asc` |
| **DESCENDANT** | desc        | Trie la clé de manière descendante | `?order=firstname:desc` |