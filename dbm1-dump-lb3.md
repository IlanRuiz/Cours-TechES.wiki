# DBM Labo 3 point 8

Ilan

![image-20240323145759324](./assets/image-20240323145759324.png)

![image-20240323145828440](./assets/image-20240323145828440.png)

![image-20240323145919952](./assets/image-20240323145919952.png)

![image-20240323150312343](./assets/image-20240323150312343.png)

![image-20240323150323617](./assets/image-20240323150323617.png)

```
USE TSQL;
GO
EXEC sp_addrolemember @rolename='db_datareader', @membername='DBM\leon'
EXEC sp_addrolemember @rolename='db_datawriter', @membername='guest'
EXEC sp_addrolemember @rolename='db_datawriter', @membername='roleTSQL'
```