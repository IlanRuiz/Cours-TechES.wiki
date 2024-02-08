# Analyse Implémentation backup 

## Situation initiale

L'entreprise Kontoso requiert la mise en place d'une solution de backup pour leur PME afin de garantir l'intégrité de leurs données et le matient de leurs opérations. à ce jour elle comptabilise 100 employés. L'environnement informatique de Kontoso est composé de:

- 30 postes nomades sous Windows 10
  - Taille: 5Go par postes
- Un serveur Web sous Debian
  - Taille: 10Go 
- Un Active Directory sous Windows server 2022
  - Taille: 40Go
- Un serveur de fichier
  - 4 secteurs RAID
    - Taille: 10Go par secteur
  - Répertoires personnelles
    - Taille: 5Go par secteur

Cela représente un total de **740Go** de données. 

## Analyse 

### Eléments à sauvegarder

Les 3 serveurs (AD, Web et Fichier) de l'infrastructure sont indispensable à leurs activités. Les données des utilisateurs et secteurs sont également clefs. Il est également possible de sauvegarder les 30 postes windows, ce qui permeterai de faire une restauration rapide en cas de pannes mais je considère que ce n'est pas nécessaire contenu des risques. La première raison est que les utilisateurs stockeront leurs données sur le serveur de fichier. La seconde, une machine de ce type est remplacable facilement en cas de panne et il est très peu problable d'avoir de nombreuse pannes liés au system de l'ordinateurs en simultanés. Cela permet de libérer **150Go** de données sur le serveur de backup.

Pour les besoin du CDC, les 30 postes seront sauvegardés.

### Méthodes

Une sauvegarde est recommandée et sera même requise pour l'implémentations des autres type de sauvegarde. Initalement, une sauvegarde complète de tous les éléments sera éffectué suivit d'une nouvelle chaque fin de semaine. Le service de fichiers offert par le serveur de fichier quant à lui fera l'objet de sauvegarde différentiel, ces données étant sujet à des modifications constantes et de tailles variables.

Une sauvegarde incrémentiel est elle aussi possible mais je considère les risques de pertes trop importants. Une différentiels pendra plus de temps, cependent elle garantira l'intégrité des données en tout temps. Ces sauvegardes s'éffectueront sur les lecteurs en commun des différents départements et les dossier personnel de chaque utilisateur. Celles-ci permettront égalements au utilisateurs de retrouvés les données à un moment T en cas d'erreur / pertes.

### Interval

Le plan de sauvegarde sur une semaine se présente Ainsi:

![image-20240201100045217](./assets/image-20240201100045217.png)

Des sauvegardes complètes seront effectuées chaque dimanche soir. Comme il s'agit d'un jour ferier, c'est le meilleurs moment pour éffectuer une sauvegrade. Les raisons sont: le trafique réseaux à ce moment sera au plus bas, Aucun/peu d'utilisateur sera en train d'effectuer des modifications sur les données présentes sur les différents serveurs, limite au maximum le dérangement causé par un possible dénie de service de la sauvegarde. 

Des sauvegardes différentiels se produiront en semaine sur le serveur de fichiers. Elle seront effectué aux heures ou les utilisateurs seront le moins actifs. L'idéale serai d'en faire une en millieu de journée et une autre le soir. Cependents cela demandera des ressources supplémentaires. Si l'implémentation en milleu de journée n'est pas possible, elle s'effectuera le soir après les heures de travail.

### Intégrité

Le serveur de sauvegarde étant soumis lui aussi à des risques de défaillances, il est judicieu de prévoir une copie de nos sauvegarde dans l'éventualité d'un sénario catastrophe. Une solution est l'export d'une copie sur un serveur distant ou dans le cloud. 

La limitations de ces deux méthodes resident en ces points: 

Il est nécessaire pour les deux méthodes de possèder une bande passantes suffisante pour supporter l'export d'une quantité importante de données. Elle influe également sur le temps nécessaire à l'export.

Un serveur distant fait en sorte que les données sont toujours entre "nos mains"  mais implique la mise en place, un maintient et un coût supplémentaire. Le cloud elimine la problématique du matien et de la mise en place, mais en contre partie les données de l'entreprise ne seront plus réelement en leur possession. Le coût de service d'un cloud est aujourd'hui intéressant du fait de sa normalisation au sein des entreprises. Il faut également faire attention au niveau légal concernant le cloud, surtout sur le point de la localisation des données (les données sont elles toujours stocké en suisse?).

### Support de sauvegarde

Le serveur de sauvegarde peut etre présent sur le site de l'entreprise ou dans le cloud. 

### Sur site

Pour une sécurité accrue, il est vivement conseillé de l'isoler dans un sous-réseau dans l'évantualité d'une attaque type randsomeware. Ce serveur peut être physique ou virtuelle. La mise en place d'un hyperviseur permettrai entre autre une meilleure gestions des différents serveurs et services. Les coûts d'une infrastructure virtuelle sera également reduite comparé à une infrastructure entièrement physique.

### Cloud

Un serveur ne sera dès lors par requis pour l'utilisation du service de sauvegarde. Cependent cela demandera une bande passante supérieure et une connexion internet en tout temps.

### Temps de conservation des sauvegardes

Il est requis de préter attention au temps de conservation des données. Plus ce temps est long, plus grande sera la quantité de données. Je choisi une retention de donnée d'une durée de 31 jours. Cela permet de faire des restaurations sur une durée d'un mois, ce qui peux s'avéré utiles. Au dela, cela demande trop de ressources memoire.

### Taille des sauvegardes

### Règle de calcule

Pour déterminer la taille requis pour stocker nos sauvegardes, l'on va utiliser les formules suivantes:

#### Complète

$$
D*R
$$

D = Espace de donnée en GO

R = Temps de conservation des sauvegarde en SEMAINE

#### Différentiel

![image-20240208094858432](./assets/image-20240208094858432.png)

D = Espace de donnée en GO

L = Taux de modification en %

I = Incrémentation de la somme 

n = nombre de jours

#### Résultats

La taille final sera par conséquent la somme de chaque élément à sauvegarder.

#### Calcules

Pour se simplifier la tâche. Les différents calcules se trouvent en annex sous le fichier excel "calcule-taille-sauvegarde"

La taille requise sera exprimé en TO.

### Choix du service de sauvegarde

Le service de sauvegarde doit permetre la prise en charges de systèmes Linux et Windows. Il sera également requis de sa part d'être capable d'effectuer des sauvegardes complètes et différentielles. Il faudra adapter le serveur de sauvegarde selon les prérequis demandés ainsi que de toutes les autres limitations et contraites aux quelles il faudra preter attention. Il peut également y avoir une grande influence au niveau du budget étant donnée que le prix peut beaucoup varié. Concernant les solutions qui sont hébergés dans le cloud ce qui nous assure une haute disponibilité mais clea peut poser problème au niveau légale encore une fois.

## Solution de sauvegarde choisi

J'ai choisi Swiss backup proposé par Infomaniak comme solution de backup: https://www.infomaniak.com/fr/swiss-backup

Cette solution nous permet grâce au logiciel Acronis de sauvegarder l'intégralité de notre parc informatique pour couvrir nos besoins: 

- La prise en charge des différents environnements windows et linux
- La possibilité d'effectuer des sauvegardes complètes et différentiel
- Permet de faire des sauvegarde en local ou depuis le cloud
  - Etant proposé par Infomaniak, les données sont stockées en Suisse
  - Nous donne la possibilité d'implémenter la règle 3-2-1 facilement
- Configurer nos différents sauvegarde avec les paramètres shouaiter

Acronis propose également une sécurité accrue contre les attaques de type randsomware.

Le principal défaut de cette solution est son prix relativement élevé par rapport à ses concurents sur le marché.

### Coût Final

Prix de la solution pour 5to cloud, 100cli et 3srv: 

344.62.-/mois

4 135,44.-/année

Prix disque dure pour sauvegarde local: 

https://www.digitec.ch/fr/s1/product/seagate-barracuda-5-to-25-smr-disque-dur-5961136

1 disque de 5to: 124.-





