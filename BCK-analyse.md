# Analyse Implémentation backup 

## Situation initiale

L'entreprise Kontoso demande la mise en place d'une solution de backup pour leur PME afin de garantir l'intégrité de leurs données et le maintient de leurs opérations. À ce jour, elle comptabilise 100 employés. L'environnement informatique de Kontoso est composé de:

- 30 postes nomades sous Windows 10
  - Taille: 5Go par postes
- Un serveur Web sous Debian
  - Taille: 10Go 
- Un Active Directory sous Windows server 2022
  - Taille: 40Go
- Un serveur de fichier
  - 4 secteurs RAID
    - Taille: 10Go par secteur
  - Répertoires personnels
    - Taille: 5Go par secteur

Cela représente un total de **740Go** de données. 

## Analyse 

### Eléments à sauvegarder

Les 3 serveurs de l'infrastructure sont indispensables à leurs activités. C'est envisageable de sauvegarder les 30 postes Windows, ce qui permettrait de faire une restauration rapide du système en cas de pannes, mais je considère que ce n'est pas nécessaire. Les raisons sont: Les données utilisateurs doivent être enregistré sur le serveur de fichier et une machine est rapidement remplaçable par une nouvelle en cas de panne Cela permet de libérer **150Go** de données sur le serveur de backup.

Pour les besoin du CDC, les 30 postes seront sauvegardés.

### Méthodes

Une sauvegarde est requis pour l'implémentation des autres types de sauvegarde. Initialement, une sauvegarde complète de tous les éléments sera effectuée, suivit d'une nouvelle chaque fin de semaine. Le service de fichiers quant à lui fera l'objet de sauvegarde différentiel. Ses données étant sujet à des modifications constantes et de tailles variables. Celle-ci offre la possibilité de restauré plus précisément les données dans le temps. 

Une sauvegarde incrémentiel est également une possibilité, mais je considère les risques de pertes trop importants. Une sauvegarde différentiels pendra plus de temps, cependant elle garantira l'intégrité des données en tout temps. 

Ces sauvegardes effectueront sur les lecteurs en commun des différents départements et les dossiers personnel de chaque utilisateur. 

### Intervalle

Le plan de sauvegarde sur une semaine se présente ainsi:

![image-20240201100045217](./assets/image-20240201100045217.png)

Des sauvegardes complètes seront effectuées chaque dimanche soir. Comme il s'agit d'un jour férié, c'est le meilleurs moment pour effectuer une sauvegarde. Les raisons sont: le trafique réseau sera au plus bas, la modification des données sera restreinte voir inexistante et limite au maximum le dérangement causé par un possible dénie de service de la sauvegarde. 

Des sauvegardes différentiels se produiront en semaine sur le serveur de fichiers. Elles seront effectuées aux heures ou les utilisateurs seront le moins actifs. L'idéale serait d'en faire une en milieu et fin de journée. Cependant cela demandera des ressources supplémentaires. La sauvegarde en fin de journée sera garantie.

### Intégrité

Le serveur de sauvegarde étant soumis lui aussi à des risques de défaillances, il est judicieux de prévoir une copie de nos sauvegardes dans l'éventualité d'un scénario catastrophe. Une solution est l'export d'une copie sur un serveur distant ou dans le cloud. 

La limitations de ces deux méthodes resident en ces points: 

Il est nécessaire pour les deux méthodes de posséder une bande passantes suffisante pour supporter l'export d'une quantité importante de données et ne pas paralyser le réseau. Elle influe également sur le temps nécessaire à l'export.

Un serveur distant fait en sorte que les données sont toujours entre "nos mains"  mais implique la mise en place, un maintient et un coût supplémentaire. Le cloud elimine la problématique du matien et de la mise en place, mais en contre partie les données de l'entreprise ne seront plus réelement en leur possession. Le coût de service d'un cloud est aujourd'hui intéressant du fait de sa normalisation au sein des entreprises. Il faut également faire attention au niveau légal concernant le cloud, surtout sur le point de la localisation des données (les données sont elles toujours stocké en suisse?).

### Support de sauvegarde

Le serveur de sauvegarde peut etre présent sur le site de l'entreprise ou dans le cloud. 

### Sur site

Pour une sécurité accrue, il est vivement conseillé de l'isoler dans un sous-réseau dans l'évantualité d'une attaque type randsomeware. Ce serveur peut être physique ou virtuelle. La mise en place d'un hyperviseur permettrai entre autre une meilleure gestions des différents serveurs et services. Les coûts d'une infrastructure virtuelle sera également reduite comparé à une infrastructure entièrement physique.

### Cloud

Dépendant de l'implémentation, un serveur peut ne pas être requis pour la mise en place, mais demandera une bande passante suffisante pour faire les opérations de sauvegardes.

### Temps de conservation des sauvegardes

Il est requis de prêter attention au temps de conservation des données. Plus ce temps est long, plus grande sera la quantité de données. Je choisi une rétention de donnée d'une durée de 31 jours. Cela permet de faire des restaurations sur un intervalle de 1 mois ce qui peux s'avéré utiles. Au-delà, cela demande trop de ressources de stockage.

### Taille des sauvegardes

### Règle de calcule

Pour déterminer la taille requis pour stocker nos sauvegardes, l'on va utiliser les formules suivantes:

#### Formule sauvegarde complète

$$
D*R
$$

D = Espace de donnée en GO

R = Temps de conservation des sauvegarde en SEMAINE

#### Formule sauvegarde différentiel

![image-20240208094858432](./assets/image-20240208094858432.png)

D = Espace de donnée en GO

L = Taux de modification en %

I = Incrémentation de la somme 

n = nombre de jours

#### Calcules et résultats

Le résultat sera exprimé en TO est s'obtient en additionnant les sommes de chaque élément.

Pour se simplifier la tâche. Les différents calcules se trouvent en annexe sous le fichier Excel "calcule-taille-sauvegarde"

### Choix du service de sauvegarde

Le service de sauvegarde doit permettre la prise en charges de systèmes Linux et Windows. Il sera également requis de sa part d'être capable d'effectuer des sauvegardes complètes et différentielles. Il faudra adapter le serveur de sauvegarde selon les prérequis demandés ainsi que de toutes les autres limitations et contraites aux quelles il faudra preter attention. Il peut également y avoir une grande influence au niveau du budget étant donnée que le prix peut beaucoup varié. Concernant les solutions qui sont hébergés dans le cloud ce qui nous assure une haute disponibilité mais clea peut poser problème au niveau légale encore une fois.

## Solution de sauvegarde choisi

J'ai choisi "Swiss backup" proposé par Infomaniak comme solution de backup: https://www.infomaniak.com/fr/swiss-backup

Cette solution nous permet grâce au logiciel Acronis de sauvegarder l'intégralité de notre parc informatique pour couvrir nos besoins: 

- La prise en charge des différents environnements Windows et linux
- La possibilité d'effectuer des sauvegardes complète et différentiel
- Permet de faire des sauvegarde en local ou depuis le cloud
  - Etant proposé par Infomaniak, les données sont stockées en Suisse
  - Nous donne la possibilité d'implémenter la règle 3-2-1 facilement
- Configurer nos différents sauvegarde avec les paramètres shouaiter

Acronis propose également une sécurité accrue contre les attaques de type randsomware.

Le principal défaut de cette solution est son prix relativement élevé par rapport à ses concurrents sur le marché.

### Coût Final

Prix de la solution pour 5to cloud, 100cli et 3srv: 

344.62.-/mois

4 135,44.-/année









