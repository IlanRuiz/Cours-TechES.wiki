Installation d'une machine linux sous debian 11 et une machine windows 10 pro

Les deux machines sont des clones d'un template de base que j'ai crée au préalable

Configuration réseaux des clients

Attributions d'une adresse IP static

```
allow-hotplug ens33
iface ens33 inet static
        address 10.10.10.20/24
        gateway 10.10.10.2
        dnsnameserver 10.10.10.2
```

```
Carte Ethernet Ethernet0 :

   Suffixe DNS propre à la connexion. . . :
   Adresse IPv6 de liaison locale. . . . .: fe80::3e56:a1df:92df:91ee%6
   Adresse IPv4. . . . . . . . . . . . . .: 10.10.10.30
   Masque de sous-réseau. . . . . . . . . : 255.255.255.0
   Passerelle par défaut. . . . . . . . . : 10.10.10.2
```

Communications entre les hôtes

validation

input

```
ping 10.10.10.30
ping 10.10.10.15
```

output

```
deb@debian:~$ ping 10.10.10.30
PING 10.10.10.30 (10.10.10.30) 56(84) bytes of data.
64 bytes from 10.10.10.30: icmp_seq=1 ttl=128 time=0.565 ms
64 bytes from 10.10.10.30: icmp_seq=2 ttl=128 time=1.26 ms
^C
--- 10.10.10.30 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1006ms
rtt min/avg/max/mdev = 0.565/0.914/1.263/0.349 ms
deb@debian:~$ ping 10.10.10.15
PING 10.10.10.15 (10.10.10.15) 56(84) bytes of data.
64 bytes from 10.10.10.15: icmp_seq=1 ttl=64 time=0.919 ms
64 bytes from 10.10.10.15: icmp_seq=2 ttl=64 time=1.27 ms
^C
--- 10.10.10.15 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.919/1.096/1.274/0.177 ms
```

input

```
ping 10.10.10.15
ping 10.10.10.20
```

output

```
C:\Users\cas>ping 10.10.10.15 -n 2

Envoi d’une requête 'Ping'  10.10.10.15 avec 32 octets de données :
Réponse de 10.10.10.15 : octets=32 temps<1ms TTL=64
Réponse de 10.10.10.15 : octets=32 temps=1 ms TTL=64

Statistiques Ping pour 10.10.10.15:
    Paquets : envoyés = 2, reçus = 2, perdus = 0 (perte 0%),
Durée approximative des boucles en millisecondes :
    Minimum = 0ms, Maximum = 1ms, Moyenne = 0ms

C:\Users\cas>ping 10.10.10.20 -n 2

Envoi d’une requête 'Ping'  10.10.10.20 avec 32 octets de données :
Réponse de 10.10.10.20 : octets=32 temps=1 ms TTL=64
Réponse de 10.10.10.20 : octets=32 temps=1 ms TTL=64

Statistiques Ping pour 10.10.10.20:
    Paquets : envoyés = 2, reçus = 2, perdus = 0 (perte 0%),
Durée approximative des boucles en millisecondes :
    Minimum = 1ms, Maximum = 1ms, Moyenne = 1ms
```

