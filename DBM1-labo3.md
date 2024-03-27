## Questionnaire

1. *Les utilisateurs sont définis au niveau* :
- B. Base de données

2. *Pour travailler sur une base de données, est-il nécessaire de posséder un compte utilisateur nominatif ?*
- B. Non.

3. *À quoi servent les rôles ?*
- C. Définir des groupes de privilèges

4. *Quel(s) type(s) de rôle est-il possible d'accorder à un utilisateur ?*
   - B. Rôle de base de données
   - C. Rôle personnalisé

5. *Quelle instruction faut-il utiliser pour enlever un privilège à un utilisateur ?*
- B. REVOKE.

6. *À quel niveau est-il possible de définir ses propres rôles ?*
- C. Base de données

7. *Quel rôle permet d'accorder les privilèges d'administration d'une base ?*
- D. db_owner

8. *En tant qu'administrateur du serveur sur lequel s'exécute l'instance SQL server, de quels privilèges je dispose par défaut au niveau de SQL Server ?*
- D. SysAdmin

9. *Est-il possible d'utiliser un rôle d'application depuis un script Transact SQL ?*
- A. Oui

10. *Quel type de privilège peut être accordé à un rôle d'application ?*
    - A. Privilèges systèmes
    - B. Privilèges objets

11. *Quel est le rôle du compte d'utilisateur de base de données guest* 

    C'est un compte qui est utilisé pour permettre de se connecter aux base de données lorsque la connexion utilisé n'est pas associé à un compte dans la base de donnée choisi

12. *Si aucun schéma n'est associé à l'utilisateur de base de données, quel sera son schéma par défaut ?*
- B. DBO

## 1. Configurer le mode de sécurité

```
USE Master;
ALTER LOGIN [sa] WITH PASSWORD = 'Qaywsx123456'
```

## 2. Définir une nouvelle connexion

1.

![image-20240323161046721](./assets/image-20240323161046721.png)

2.

```
USE TSQL
CREATE LOGIN Pierre   
    WITH PASSWORD = 'Qaywsx123456';
```

```
ALTER LOGIN Pierre WITH DEFAULT_DATABASE = TSQL
```

## 3. Integrer des comptes et groupes Windows

1.

![image-20240323161349947](./assets/image-20240323161349947.png)



![image-20240323161439778](./assets/image-20240323161439778.png)

2.

![image-20240323161645659](./assets/image-20240323161645659.png)

3.

```
Use master;
go
create login  [DBM\leon] from windows with default_database=TSQL;
```

4.

![image-20240323161911382](./assets/image-20240323161911382.png)

### Validation des authentifications

![image-20240323162504107](./assets/image-20240323162504107.png)



![image-20240323162101334](./assets/image-20240323162101334.png)

![image-20240323162112067](./assets/image-20240323162112067.png)

![image-20240323162234741](./assets/image-20240323162234741.png)

![image-20240325141850017](./assets/image-20240325141850017.png)

![image-20240323162413831](./assets/image-20240323162413831.png)

![image-20240323162428925](./assets/image-20240323162428925.png)



## 4. Définir des utilisateurs de base de données

1.

![image-20240323153856559](https://github.com/IlanRuiz/Cours-TechES/assets/42832268/6008a351-48c3-4684-b770-0714a7b5d9ff)

2.

```
use tsql; 
go 
create user leon from login [DBM\leon];
```

## 5. Travailler avec le compte guest

1.

![image-20240323163059611](./assets/image-20240323163059611.png)

2.

```
USE TSQL;
GO
grant connect to guest;
```

Pierre parvient à accéder aux deux bases en utilisant la commande `use <dbname>;`

## 6. Accorder des droits spécifiques

1.

![image-20240323163414224](./assets/image-20240323163414224.png)

2.

```
USE TSQL;
GO
grant create table, create view, create procedure to leon;
```

## 7. Définir un rôle de base de données

1.

![image-20240323164042807](./assets/image-20240323164042807.png)

```
use ssms;
go
grant create table, create view, create procedure to roleSSMS;
```

2.

```
USE TSQL;
GO
create role roleTSQL;
grant create table, create view, create procedure to roleTSQL;
```

## 8. Accorder des rôles de bases de données à des utilisateurs

1.

![image-20240323154046368](./assets/image-20240323154046368.png)

![image-20240323154116522](./assets/image-20240323154116522.png)

1.2

![image-20240323154300096](./assets/image-20240323154300096.png)

![image-20240323154337923](./assets/image-20240323154337923.png)

2

```
USE TSQL;
GO
EXEC sp_addrolemember @rolename='db_datareader', @membername='DBM\leon'
EXEC sp_addrolemember @rolename='db_datawriter', @membername='guest'
EXEC sp_addrolemember @rolename='roleTSQL', @membername='guest'
```

## 9. Interdire l'utilisation de certains privilèges

```
USE TSQL;
GO
revoke create procedure, create function to leon;
```

## 10. Définir un rôle d'application

1.

![image-20240323164438122](./assets/image-20240323164438122.png)

2.

```
use SSMS;
go
grant create table, create view to roleApplication;
```

## 11. Utiliser un rôle d'application

1.

![image-20240323165051548](./assets/image-20240323165051548.png)

L'utilisateur n'a pas les permissions

2.

![image-20240325103044211](./assets/image-20240325103044211.png)

![image-20240325102527832](./assets/image-20240325102527832.png)

L'utilisateur utilise le rôle d'application qui possède les privilèges pour effectuer l'opération

### source

https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-ad-auth-adutil-tutorial?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/create-login-transact-sql?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-transact-sql?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/create-user-transact-sql?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/relational-databases/policy-based-management/guest-permissions-on-user-databases?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/create-role-transact-sql?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addrolemember-transact-sql?view=sql-server-ver16

https://learn.microsoft.com/en-us/sql/t-sql/statements/revoke-transact-sql?view=sql-server-ver16
