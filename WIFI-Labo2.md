# Distribution certificats wifi

Installer les outils RSAT

Sur le serveur, aller dans add roles and features 

<img src="./assets/2024-01-31_11-18.png" alt="2024-01-31_11-18" style="zoom: 67%;" />

Sur le client, dans les fonctionnalités falcultatives sous paramètres

Crée un group de sécurité pour les pc 

<img src="./assets/2024-01-31_11-20.png" alt="2024-01-31_11-20" style="zoom:50%;" />



Dupliquer le template computer sous cerntificate templates à l'aide d'une console mmc

![2024-01-31_11-21](./assets/2024-01-31_11-21.png)

Apporter les modifications ci-dessous

<img src="./assets/2024-01-31_11-26.png" alt="2024-01-31_11-26" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-31.png" alt="2024-01-31_11-31" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-32.png" alt="2024-01-31_11-32" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-32-1706697590790-7.png" alt="2024-01-31_11-32" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-33.png" alt="2024-01-31_11-33" style="zoom:67%;" />

<img src="./assets/2024-01-31_11-35.png" alt="2024-01-31_11-35" style="zoom:67%;" />

Créer une nouvelle GPO 

Editer la et se rendre sous user settings

documentation utilisé parmi celles fournit par la fiche de données du laboratoire