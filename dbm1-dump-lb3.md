## dbm labo3 point 1

```
USE Master;
ALTER LOGIN [sa] WITH PASSWORD = 'Qaywsx123456'
```

### dbm labo3 point 2

![image-20240323161046721](./assets/image-20240323161046721.png)

### 2

```
USE TSQL
CREATE LOGIN Pierre   
    WITH PASSWORD = 'Qaywsx123456';
```

```
ALTER LOGIN Pierre WITH DEFAULT_DATABASE = TSQL
```

## dbm labo3 point 3

![image-20240323161349947](./assets/image-20240323161349947.png)



![image-20240323161439778](./assets/image-20240323161439778.png)

![image-20240323161645659](./assets/image-20240323161645659.png)

```
Use master;
go
create login  [DBM\leon] from windows with default_database=TSQL;
```

![image-20240323161911382](./assets/image-20240323161911382.png)

![image-20240323162504107](./assets/image-20240323162504107.png)



![image-20240323162101334](./assets/image-20240323162101334.png)

![image-20240323162112067](./assets/image-20240323162112067.png)

![image-20240323162234741](./assets/image-20240323162234741.png)

![image-20240323162247173](./assets/image-20240323162247173.png)

![image-20240323162413831](./assets/image-20240323162413831.png)

![image-20240323162428925](./assets/image-20240323162428925.png)



## dbm labo3 point 4

### 1

![image-20240323153856559](https://github.com/IlanRuiz/Cours-TechES/assets/42832268/6008a351-48c3-4684-b770-0714a7b5d9ff)

### 2

```
use tsql; 
go 
create user leon from login [DBM\leon];
```

## dbm labo3 point 5

![image-20240323163059611](./assets/image-20240323163059611.png)

```
USE TSQL;
GO
grant connect to guest;
```

## dbm labo3 point 6

![image-20240323163414224](./assets/image-20240323163414224.png)

```
USE TSQL;
GO
grant create table, create view, create procedure to leon;
```

## dbm labo3 point 7

![image-20240323164042807](./assets/image-20240323164042807.png)

```
USE TSQL;
GO
create role roleTSQL;
grant create table, create view, create procedure to roleTSQL;
```

## dbm labo3 point 8

### 1

![image-20240323154046368](./assets/image-20240323154046368.png)

![image-20240323154116522](./assets/image-20240323154116522.png)

![image-20240323154300096](./assets/image-20240323154300096.png)

![image-20240323154337923](./assets/image-20240323154337923.png)

### 2

```
USE TSQL;
GO
EXEC sp_addrolemember @rolename='db_datareader', @membername='DBM\leon'
EXEC sp_addrolemember @rolename='db_datawriter', @membername='guest'
EXEC sp_addrolemember @rolename='db_datawriter', @membername='roleTSQL'
```

## dbm labo3 point 9

```
USE TSQL;
GO
revoke create procedure, create function to leon;
```

## dbm labo3 point 10

![image-20240323164438122](./assets/image-20240323164438122.png)

```
use SSMS;
go
grant create table, create view to roleApplication;
```

## dbm labo3 point 11

![image-20240323165051548](./assets/image-20240323165051548.png)

L'utilisateur n'a pas les permissions

