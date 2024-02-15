# Schéma d'infrastructure

![BCK-infra-v1](./assets/BCK-infra-v1-1707916153423-1.png)

# Configuration

## Serveur web

Installation de apache2 avec une simple page de test 

```
<h1> IRS BACKUP TEST PAGE </h1>
```

## Nomade

Aucune installation spécifique. Le poste est un windows 10 pro join au domain irs.bck

## Serveur fichiers

Création de la forêt irs.bck et promotion du serveur en contrôleur de domaine

Ajout d'un dns conditionnel pour le dns vmnet permettant d'aller sur internet

Le DNS est utilisé par tous les clients

Ajout d'un nouveau disque dur de 60gb pour les partages réseaux

Création de deux groupes: RH et IT

Création de deux utilisateurs: John et Jane Doe

