## Questionnaire

Combien de fichiers sont nécessaires pour la création de la base de données ?

- B. 2 fichiers

Quel est le rôle de la base Model ?

​     C'est un model qui sera utilisé lors de l'utilisation de l'instruction CREATE DATABASE.

Si des modifications sont apportées à la base Model, qui va en bénéficier ?

- C. Les bases qui sont créées par la suite

Quels sont les groupes de fichiers créés par défaut sur une base de données ?

- C. Primary

Quel est le nom du groupe de fichiers utilisé par les tables systèmes ?

- B. Primary

Est-il possible de définir une table sur un fichier précis ?

- B. Non

Dans quel sens est-il possible de partitionner une table ?

- A. Verticalement
- B. Horizontalement

 

Combien de fichiers, contient, au minimum un groupe de fichiers ?

- A. 0
- B. 1
- C. 2

 

Est-il possible de déplacer un fichier d'un groupe de fichiers vers un autre ?

- A. Oui
- B. Oui, à l'exception des fichiers qui appartiennent au groupe PRIMARY
- C. Non

 

Lorsque l'option AUTO_SHRINK est activée, à partir de quelle  quantité d'espace libre le fichier est-il réduit de façon automatique ?

- A. 10 % d'espace libre
- B. 20% d'espace libre
- C. 25 % d'espace libre
- D. 33% d'espace libre
- E. Le pourcentage d'espace libre est à fixer lorsque l'option AUTO_SHRINK est activée

 

Le fichier principal de données ppal.mdf a été créé en même temps que la base avec une taille initiale de 10 Mo. Ce fichier est paramétré en croissance automatique. Des tables utilisateurs ont été définies sur le groupe de fichiers PRIMARY, tant et si bien que le fichier a atteint une taille de 20 Mo. Les tables utilisateurs sont supprimées. Le  fichier ne contient plus que 4 Mo d'information. Le paramètre  AUTO_SHRINK est activé sur la base de données. Quelle est la taille du  fichier ppal.mdf après que le processus de réduction automatique a été  exécuté ?

- A. 20 Mo
- B. 10 Mo
- C. 4 Mo

 

Sur une table de base de données combien d'index non-clustered est-il possible de définir ?

- A. Aucun car ce type d'index est réservé aux vues
- B. 1 seul index de ce type peut être défini sur chaque table
- C. 249 à condition qu'une clé primaire soit définie sur la table
- D. 249 sur SQL Server 2005 qu'il y ait ou pas de clé primaire
- E. 999 sur SQL Server 2008 qu'il y ait ou pas de clé primaire

https://msdn.microsoft.com/en-us/library/ms143432(v=SQL.100).aspx 

Pour être en mesure de définir un index sur une colonne de type  xml, la table doit-elle obligatoirement disposer d'une contrainte de clé primaire ?

- A. Oui
- B. Non un index unique est suffisant
- C. Non le mécanisme d'indexation est indépendant de celui des contraintes d'intégrité

 

La compression des données est :

- A. Configurable au niveau de la base
- B. Configurable au niveau des groupes de fichiers
- C. Configurable au niveau de chaque table
- D. Disponible uniquement pour les sauvegardes

# Labo

## Créer une base de données

```
CREATE DATABASE SSMS;
```

```
USE master;
GO
CREATE DATABASE TSQL
ON
( NAME = TSQL_dat,
    FILENAME = '/var/opt/mssql/data/TSQL.mdf',
    SIZE = 10MB,
    MAXSIZE = 50MB,
    FILEGROWTH = 5MB )
LOG ON
( NAME = TSQL_log,
    FILENAME = '/var/opt/mssql/data/TSQL_log.ldf',
    SIZE = 2MB,
    MAXSIZE = 25MB,
    FILEGROWTH = 5MB ) ;
```

### Définir un groupe de fichiers

Sous proprietés

![image-20240129115103084](./assets/image-20240129115103084.png)

```
USE master
GO
ALTER DATABASE TSQL
ADD FILEGROUP TPTSQL;
```

### Ajouter des fichiers de données

![image-20240129120010831](./assets/image-20240129120010831.png)

```
USE master;
GO
ALTER DATABASE TSQL
ADD FILE
(
    NAME = TSQL_2,
    FILENAME = '/var/opt/mssql/data/TSQL_2.mdf',
    SIZE = 10MB,
    MAXSIZE = 20MB,
    FILEGROWTH = 2MB
);
GO
```

### Ajouter un fichier journal

![image-20240129120837372](./assets/image-20240129120837372.png)

```
USE master;
GO
ALTER DATABASE TSQL
ADD LOG FILE
(
    NAME = TSQL_log2,
    FILENAME = '/var/opt/mssql/data/TSQL_log2.ldf',
    SIZE = 10MB,
    MAXSIZE = 50MB,
    FILEGROWTH = 5MB
);
GO
```



### sources

https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql?view=sql-server-ver16&tabs=sqlpool

https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options?view=sql-server-ver16