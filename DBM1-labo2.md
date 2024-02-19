## Questionnaire

Combien de fichiers sont nécessaires pour la création de la base de données ?

- B. 2 fichiers

Quel est le rôle de la base Model ?

​     C'est un model/template qui sera utilisé lors de l'utilisation de l'instruction CREATE DATABASE.

Si des modifications sont apportées à la base Model, qui va en bénéficier ?

- C. Les bases qui sont créées par la suite qui vont utiliser ce model

Quels sont les groupes de fichiers créés par défaut sur une base de données ?

- C. Primary

Quel est le nom du groupe de fichiers utilisé par les tables systèmes ?

- B. Primary

Est-il possible de définir une table sur un fichier précis ?

- B. Non

Dans quel sens est-il possible de partitionner une table ?

- B. Horizontalement

Combien de fichiers, contient, au minimum un groupe de fichiers ?

- A. 0

Est-il possible de déplacer un fichier d'un groupe de fichiers vers un autre ?

- B. Oui, à l'exception des fichiers qui appartiennent au groupe PRIMARY

Lorsque l'option AUTO_SHRINK est activée, à partir de quelle quantité d'espace libre le fichier est-il réduit de façon automatique ?

- E. Le pourcentage d'espace libre est à fixer lorsque l'option AUTO_SHRINK est activée

Le fichier principal de données ppal.mdf a été créé en même temps que la base avec une taille initiale de 10 Mo. Ce fichier est paramétré en croissance automatique. Des tables utilisateurs ont été définies sur le groupe de fichiers PRIMARY, tant et si bien que le fichier a atteint une taille de 20 Mo. Les tables utilisateurs sont supprimées. Le  fichier ne contient plus que 4 Mo d'information. Le paramètre  AUTO_SHRINK est activé sur la base de données. Quelle est la taille du  fichier ppal.mdf après que le processus de réduction automatique a été  exécuté ?

- C. 4 Mo

Sur une table de base de données combien d'index non-clustered est-il possible de définir ?

- E. 999 sur SQL Server 2008 qu'il y ait ou pas de clé primaire

https://msdn.microsoft.com/en-us/library/ms143432(v=SQL.100).aspx 

Pour être en mesure de définir un index sur une colonne de type  xml, la table doit-elle obligatoirement disposer d'une contrainte de clé primaire ?

- B. Non un index unique est suffisant

La compression des données est :

- C. Configurable au niveau de chaque table

  

## Labo

### Créer une base de données

![image-20240208153334655](./assets/image-20240208153334655.png)

<img src="./assets/image-20240208153406864.png" alt="image-20240208153406864" style="zoom:67%;" />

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

![image-20240208153624434](./assets/image-20240208153624434.png)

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

### Modifier un fichier de données

<img src="./assets/image-20240201153131275.png" alt="image-20240201153131275" style="zoom:67%;" />

```
USE TSQL;
GO

DBCC SHRINKFILE ('TSQL_2', 2);
```

### Réduire la taille d'une base de données

<img src="./assets/image-20240201154834984.png" alt="image-20240201154834984" style="zoom:67%;" />

```
USE TSQL;
GO

DBCC SHRINKDATABASE (TSQL,10);
```

### Créer une table sur un groupe de fichiers

```
USE SSMS
GO
ALTER DATABASE SSMS
ADD FILEGROUP TPSSMS;
GO
ALTER DATABASE SSMS
ADD FILE
( NAME = 'TPSSMS_dat',
    FILENAME ='/var/opt/mssql/data/TPSSMS_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=10MB,
    FILEGROWTH=1MB)
TO FILEGROUP TPSSMS;
GO
CREATE TABLE CLIENTS (
    numero  INT CONSTRAINT pl_clients PRIMARY KEY,
    nom     NVARCHAR(50) NOT NULL,
    prenom  NVARCHAR(50) NOT NULL,
    adresse NVARCHAR(100),
    codepostal CHAR(5),
    ville   NVARCHAR(50)
    ) ON TPSSMS;
```

<img src="./assets/image-20240201160318263.png" alt="image-20240201160318263" style="zoom:67%;" />

### Créer une table partitionnée

```
USE SSMS
GO
ALTER DATABASE SSMS
ADD FILEGROUP Ile_De_France;
ALTER DATABASE SSMS
ADD FILEGROUP Centre_Nord;
ALTER DATABASE SSMS
ADD FILEGROUP Nord_Est;
ALTER DATABASE SSMS
ADD FILEGROUP Ouest;
ALTER DATABASE SSMS
ADD FILEGROUP Sud_Ouest;
ALTER DATABASE SSMS
ADD FILEGROUP Sud_Est;
ALTER DATABASE SSMS
ADD FILEGROUP Sud;
GO
ALTER DATABASE SSMS
ADD FILE
( NAME = 'IDF_dat',
    FILENAME ='/var/opt/mssql/data/IDF_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=20MB,
    FILEGROWTH=1MB)
TO FILEGROUP Ile_De_France;
ALTER DATABASE SSMS
ADD FILE
( NAME = 'CN_dat',
    FILENAME ='/var/opt/mssql/data/CN_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=20MB,
    FILEGROWTH=1MB)
TO FILEGROUP Centre_Nord;
ALTER DATABASE SSMS
ADD FILE
( NAME = 'NE_dat',
    FILENAME ='/var/opt/mssql/data/NE_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=20MB,
    FILEGROWTH=1MB)
TO FILEGROUP Nord_Est;
ALTER DATABASE SSMS
ADD FILE
( NAME = 'O_dat',
    FILENAME ='/var/opt/mssql/data/O_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=20MB,
    FILEGROWTH=1MB)
TO FILEGROUP Ouest;
ALTER DATABASE SSMS
ADD FILE
( NAME = 'SO_dat',
    FILENAME ='/var/opt/mssql/data/SO_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=20MB,
    FILEGROWTH=1MB)
TO FILEGROUP Sud_Ouest;
ALTER DATABASE SSMS
ADD FILE
( NAME = 'SE_dat',
    FILENAME ='/var/opt/mssql/data/SE_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=20MB,
    FILEGROWTH=1MB)
TO FILEGROUP Sud_Est;
ALTER DATABASE SSMS
ADD FILE
( NAME = 'S_dat',
    FILENAME ='/var/opt/mssql/data/S_dat.ndf',
    SIZE = 5MB,
    MAXSIZE=20MB,
    FILEGROWTH=1MB)
TO FILEGROUP Sud;
GO
CREATE PARTITION FUNCTION regionpartition (int)
AS RANGE LEFT FOR VALUES (1,2,3,4,5,6);
GO
CREATE PARTITION SCHEME regionscheme
AS PARTITION regionpartition
TO (Ile_De_France, Centre_Nord, Nord_Est, Ouest, Sud_Ouest, Sud_Est, Sud);
GO
CREATE TABLE CLIENTS (
    numero  INT,
    nom     NVARCHAR(50) NOT NULL,
    prenom  NVARCHAR(50) NOT NULL,
    adresse NVARCHAR(100),
    codepostal CHAR(5),
    ville   NVARCHAR(50),
    region int,
	CONSTRAINT pl_clients PRIMARY KEY (numero, region)
    ) ON regionscheme(region);
```
Pour supprimer la partition et le schema en cas d'erreur:
```
USE SSMS
DROP PARTITION FUNCTION regionpartition;
USE SSMS
DROP PARTITION SCHEME regionscheme;
```

### Mettre en place des index

```
USE TSQL;
GO
CREATE TABLE ARTICLES (
  refart char(10) constraint pk_articles primary key,
  designation nvarchar(100),
  prixht money
  );
GO
ALTER TABLE ARTICLES
REBUILD PARTITION = ALL WITH (
    DATA_COMPRESSION = ROW
);
```

### Mettre en place des index

```
USE TSQL;
GO
CREATE TABLE produits (
  id int identity(1,1) constraint pk_produits primary key,
  libelle nvarchar(200),
  description xml,
  categorie varchar(10),
  marque varchar(50)
  );
CREATE INDEX produitsdistinc ON produits (id);
```
Correction: remplacer Id par marque and la creation de l'index

### Indexer une colonne de type xml

```
USE TSQL
GO
CREATE PRIMARY XML INDEX XML_desc_prod on dbo.produits (description)
```

### Définir un index couvrant

```
USE TSQL
GO
CREATE NONCLUSTERED INDEX [IX_libelle_marque] ON produits (libelle, marque)
```

#### Lister les index

<img src="./assets/image-20240205112835898.png" alt="image-20240205112835898" style="zoom:67%;" />

```
SELECT 
    TableName = t.Name,
    i.*
FROM 
    sys.indexes i
INNER JOIN 
    sys.tables t ON t.object_id = i.object_id
WHERE
    T.Name = 'nomtable'
```

### sources

https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql?view=sql-server-ver16&tabs=sqlpool

https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-shrinkdatabase-transact-sql?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-partition-function-transact-sql?view=sql-server-ver16

https://www.sqlservertutorial.net/sql-server-administration/sql-server-table-partitioning/

https://learn.microsoft.com/en-us/sql/t-sql/language-elements/sql-server-utilities-statements-go?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql?view=sql-server-ver16

https://www.sqlshack.com/tracing-and-tuning-queries-using-sql-server-indexes/

https://learn.microsoft.com/en-us/sql/t-sql/statements/create-xml-index-transact-sql?view=sql-server-ver16

https://www.mssqltips.com/sqlservertip/7521/covering-index-in-sql-server-key-non-key-columns-performance/