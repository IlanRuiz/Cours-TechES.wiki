

# DHCP Domain controler

Mise en place d'un dhcp sur le DC. 

En utilisant powershell

```
Install-WindowsFeature DHCP -IncludeManagementTools
```

```
Add-DhcpServerv4Scope -Name "wifi" -StartRange 192.168.4.100 -EndRange 192.168.4.120 -SubnetMask 255.255.255.0 -Description "Wifi network”
```

```
Set-DhcpServerv4OptionValue -DnsServer 192.168.4.10 -DnsDomain secu04.loc -Router 192.168.4.1
```

```
Add-DhcpServerInDC -DnsName secu04.loc
```

### Validation

À l'aide d'une machine windows 10

Input

```
ipconfig /release
ipconfig /renew
```

output

```

```

# Client windows LAN

Ajout d'un nouveau client windows 10 dans le LAN secu04 selon la procédure habituelle.

Ajout de la machine au domain secu04.local

### Validation

input:

connexion à un compte de l'AD sur la machine

output:



# Access point mikrotik

## Paramétrage du routeur

Se connecter au routeur avec l'outils winbox.

Ajout des 2 bridge 

reste à attribuer ip au bridge cpnv

