# Configuration routeur Mikrotik 

## Connexion à l'interface

Il existe deux manière de configurer le routeur: Via winbox (interface graphique) et terminal

### Terminal

Le terminal est accessible directement depuis l'onglet vmware de la machine

<img src="./assets/image-20240212081642687.png" alt="image-20240212081642687" style="zoom:67%;" />

### Winbox

Le logiciel est disponible sur le site de mikrotik

Trouver le périphérique dans la liste des neighbors

![image-20240212081906809](./assets/image-20240212081906809.png)

Entrer le login ainsi que le mot de passe pour s'y connecter

## Ajout nouveau réseau laboratoire

1. Eteindre le routeur si il est actif et configurer un vmnet sur vmware

2. Ajouter une nouvelle carte réseau au routeur et appliquer le vmnet correspondant

3. Allumer le routeur, se connecter via winbox

4. Sous Interfaces, verifier que la carte Ethernet soit présent![image-20240212084042027](./assets/image-20240212084042027.png)

   Il est recommandé d'ajouter un commentaire pour s'y retrouver

5. Créer une nouveau bridge et associer la carte Ethernet ![image-20240212084315908](./assets/image-20240212084315908.png)

6. Ajouter une IP à l'interface bridge <img src="./assets/image-20240212084447935.png" alt="image-20240212084447935" style="zoom:67%;" />

7. Sous IP > Firewall, Ajouter une nouvelle règle NAT masquarade <img src="./assets/image-20240212084624190.png" alt="image-20240212084624190"  />

8. Vérifier qu'une route est bien présente (Elle est ajouté automatiquement) ![image-20240212084807721](./assets/image-20240212084807721.png)

Maintenant, il suffit d'ajouter une nouvelle machine en associant la même carte vmnet et tester que la machine puisse pinger 8.8.8.8