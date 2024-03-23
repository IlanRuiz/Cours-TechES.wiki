## dbm labo3 point 4

### 1

![image-20240323153856559](https://github.com/IlanRuiz/Cours-TechES/assets/42832268/6008a351-48c3-4684-b770-0714a7b5d9ff)

### 2

```
use tsql; 
go 
create user leon from login [DBM\leon];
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

