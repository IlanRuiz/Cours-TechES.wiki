# Bref introduction à Git

1. Installer [Git](https://git-scm.com/download/win)

2. Ouvrir le terminal bash de Git. 

   1. Le moyen simple, CLDR à l'emplacement du dossier


   <img src="./assets/image-20240118125607189.png" alt="image-20240118125607189" style="zoom: 50%;" />


## Initier un nouveau repo

Sur le terminal **git bash**, faire un `git init` dans un dossier qui sera notre repo

```
git init
```

## Cloner un repo existant

Sur le **terminal git bash**, faire un `git clone` avec le lien du repo.

```
git clone <lien-repos-github>
```

## Appliquer les changements 

Ajouter les fichiers avec la commande `git add`

**Tous les fichiers modifiés**

```
git add .
```

**Choix des fichiers**

```
git add <nom-fichier1> <nom-fichier2>
```

Ensuite il faut faire un `commit` de nos modifications

```
git commit -m "message du commit"
```

On peut vérifier chaque étape avec la commande `status`

```
git status
```

Une fois notre commit passé, envoyer les modifications sur le repo github

```
git push
```

