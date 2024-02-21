# Distribution certificats wifi

## Groupe de distribution

Créer un group de sécurité

<img src="./assets/2024-01-31_11-20.png" alt="2024-01-31_11-20" style="zoom:50%;" />

Ce groupe servira à distribuer les certificats machine à tout pc membre

## Template de certificat

Dupliquer le template computer 

![2024-01-31_11-21](./assets/2024-01-31_11-21.png)

Apporter les modifications ci-dessous

<img src="./assets/2024-01-31_11-26.png" alt="2024-01-31_11-26" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-31.png" alt="2024-01-31_11-31" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-32.png" alt="2024-01-31_11-32" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-32-1706697590790-7.png" alt="2024-01-31_11-32" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-33.png" alt="2024-01-31_11-33" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-35.png" alt="2024-01-31_11-35" style="zoom:67%;" />

Ce template servira à crée les certificats qui seront distribué au PC membre du groupe.

## Stratégie de distribution

Créer une nouvelle GPO et appliquer les modifications suivantes

![2024-02-09_15-22](./assets/2024-02-09_15-22.png)

Maintenant, chaque pc membre du groupe recevera un certificat type computer grâce au template

## WPA2 AP

Sur l'AP, ajouter une nouvelle règle de sécurité pour se connecter en WPA2-Entreprise

![2024-02-09_15-29](./assets/2024-02-09_15-29.png)

![2024-02-09_15-29_1](./assets/2024-02-09_15-29_1.png)

![2024-02-09_15-30](./assets/2024-02-09_15-30.png)

![2024-02-09_15-30_1](./assets/2024-02-09_15-30_1.png)

N'oublier pas de changer la règle de sécurité dans la configuration du WLAN 1

## NPS

### Client RADIUS

Créer un nouveau client pour l'AP

![2024-02-09_15-24](./assets/2024-02-09_15-24.png)

Configurer le serveur RADIUS sur l'AP

![2024-02-09_15-30_2](./assets/2024-02-09_15-30_2.png)

### Règle d'accès

Faire une configuration simplifé avec le standard de configuration

![2024-02-09_15-24_1](./assets/2024-02-09_15-24_1.png)

Appliquer les modifications ci-dessous pour vos deux politiques

![2024-02-09_15-24_2](./assets/2024-02-09_15-24_2.png)

![2024-02-09_15-25_1](./assets/2024-02-09_15-25_1.png)![2024-02-09_15-25_2](./assets/2024-02-09_15-25_2.png)![2024-02-09_15-25_3](./assets/2024-02-09_15-25_3.png)![2024-02-09_15-26](./assets/2024-02-09_15-26.png)![2024-02-09_15-26_1](./assets/2024-02-09_15-26_1.png)![2024-02-09_15-25](./assets/2024-02-09_15-25.png)

## GPO 802.11

Ajouter le SID dans la GPO crée précédament et appliquer les modifications suivantes

![2024-02-09_15-28](./assets/2024-02-09_15-28.png)

Attention, le SID doit être identique à celui de l'AP

## Conclusion

Maintenant, un pc s'étant connecter via Ethernet sera capable de se connecter au wifi sans demander de mot de passe. Les autres appareils n'ayant pas de certificats seront dans l'incapacité de s'y connecter