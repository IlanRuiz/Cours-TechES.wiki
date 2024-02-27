## 1. Configurer le mode de sécurité

```
USE Master;
ALTER LOGIN [sa] WITH PASSWORD = 'Qaywsx123456'
```

### 2.1 Définir une nouvelle connexion via Management Studio

![image-20240219100750455](./assets/image-20240219100750455.png)

<img src="./assets/image-20240219102956641.png" alt="image-20240219102956641" style="zoom:67%;" />

Le reste des paramètres est laissés par défaut

### 2.2 Définir une nouvelle connexion via TSQL

```
USE TSQL
CREATE LOGIN Pierre   
    WITH PASSWORD = 'Qaywsx123456';
```

```
ALTER LOGIN Pierre WITH DEFAULT_DATABASE = TSQL
```

## 3. Integrer des comptes et groupes Windows

Création des utilisateurs via powershell

```
New-ADUser leon -AccountPassword (Read-Host -AsSecureString "Enter password") -PasswordNeverExpires $true -Enabled $true                                                  New-ADUser rene -AccountPassword (Read-Host -AsSecureString "Enter password") -PasswordNeverExpires $true -Enabled $true
New-ADUser geraldine -AccountPassword (Read-Host -AsSecureString "Enter password") -PasswordNeverExpires $true -Enabled $true
```

mdp leon Tgbzhn123456

Application du SPN

```
setspn -A MSSQLSvc/dbm1-lin-sqlsrv:1433 DBM\leon
setspn -A MSSQLSvc/dbm1-lin-sqlsrv.dbm.irs:1433 DBM\leon
```

note: ne trouve pas le netbios du srv linux, donc passe la deuxième commande

Sur le srv linux

installer kinit avec sudo apt install krb5-user

```
sudo kinit leon@DBM.IRS

sudo kvno leon@DBM.IRS
#OUTPUT
leon@DBM.IRS: kvno = 2

sudo kvno MSSQLSvc/dbm1-lin-sqlsrv:1433@DBM.IRS
#OUTPUT
MSSQLSvc/dbm1-lin-sqlsrv:1433@DBM.IRS: kvno = 2
```

sur le srv de domain

```
ktpass /princ MSSQLSvc/dbm1-lin-sqlsrv:1433@DBM.IRS /ptype KRB5_NT_PRINCIPAL /crypto aes256-sha1 /mapuser DBM\leon /out mssql.keytab -setpass -setupn /kvno 2 /pass Tgbzhn123456

ktpass /princ MSSQLSvc/dbm1-lin-sqlsrv.dbm.irs:1433@DBM.IRS /ptype KRB5_NT_PRINCIPAL /crypto aes256-sha1 /mapuser DBM\leon /out mssql.keytab -setpass -setupn /kvno 2 /pass Tgbzhn123456

#OUTPUT
Targeting domain controller: dbm1-win-dc.dbm.irs
Using legacy password setting method
Successfully mapped MSSQLSvc/dbm1-lin-sqlsrv:1433 to Leon.
Key created.
Output keytab to mssql.keytab:
Keytab version: 0x502
keysize 88 MSSQLSvc/dbm1-lin-sqlsrv:1433@DBM.IRS ptype 1 (KRB5_NT_PRINCIPAL) vno 2 etype 0x12 (AES256-SHA1) keylength 32 (0xb27a053b7588a690c3a6a4bfa7b03f8173295cd37787c2faa8161a4c06c7e931)
PS C:\Users\Administrator>
```

Le fichier mssql.keytab se trouvera sous `C:\Users\Administrator`

Envoyer le fichier au serveur sql

```
scp mssql.keytab ubu@192.168.6.40:/home/ubu
```

Deplacement du fichier

```
sudo mv mssql.keytab /var/opt/mssql/secrets
sudo chown mssql:mssql /var/opt/mssql/secrets/mssql.keytab
sudo chmod 400 /var/opt/mssql/secrets/mssql.keytab
```

Application des permissions

```
sudo /opt/mssql/bin/mssql-conf set network.privilegedadaccount leon
```

utilistion du keytab

```
sudo /opt/mssql/bin/mssql-conf set network.kerberoskeytabfile /var/opt/mssql/secrets/mssql.keytab
```

voir ca pour corriger erreur https://learn.microsoft.com/en-us/answers/questions/1283121/how-to-fix-login-failed-the-login-is-from-an-untru

https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-active-directory-authentication?view=sql-server-ver16

Essayer avec cette doc

https://www.nocentino.com/posts/2021-12-1-sql-server-linux-active-directory/

Installation des tools

```
curl https://packages.microsoft.com/config/ubuntu/20.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
sudo apt-get update 
sudo apt-get -y install mssql-tools unixodbc-dev

echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bash_profile
echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc
source ~/.bashrc
```

test

```
sqlcmd  -S localhost -U sa
```

output

```
ubu@dbm1-lin-sqlsrv:~$ sqlcmd  -S localhost -U sa
Password:
1> select @@version
2> go





------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Microsoft SQL Server 2022 (RTM-CU11) (KB5032679) - 16.0.4105.2 (X64)
        Nov 14 2023 18:33:19
        Copyright (C) 2022 Microsoft Corporation
        Developer Edition (64-bit) on Linux (Ubuntu 22.04.3 LTS) <X64>


(1 rows affected)
```

test de kerberos

Install des tools

```
sudo apt-get install -y realmd krb5-user software-properties-common python3-software-properties packagekit adcli libpam-sss libnss-sss sssd sssd-tools adutil
```

creation du ticket kerberos

```
#utilisateur ad john doe
kinit john.doe@DBM.IRS
```

validation

```
ubu@dbm1-lin-sqlsrv:~$ klist
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: john.doe@DBM.IRS

Valid starting       Expires              Service principal
02/26/2024 10:06:04  02/26/2024 20:06:04  krbtgt/DBM.IRS@DBM.IRS
        renew until 02/27/2024 10:06:01
```

test avec le ssh

```
#Dns cofiguré sur ad
ssh -l john.doe@dbm.irs dbm1-lin-sqlsrv.dbm.irs
```

OK

sql server service account 

avoir un ticket kerberos 

purger l'ancien avec kdestroy

```
ubu@dbm1-lin-sqlsrv:~$ kinit administrator@DBM.IRS
Password for administrator@DBM.IRS:
ubu@dbm1-lin-sqlsrv:~$ klist
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: administrator@DBM.IRS

Valid starting       Expires              Service principal
02/26/2024 10:14:12  02/26/2024 20:14:12  krbtgt/DBM.IRS@DBM.IRS
        renew until 02/27/2024 10:14:07
```

