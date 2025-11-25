# man-filter-repo

Dépôt pédagogique pour s'exercer à nettoyer un historique Git lorsqu'un fichier confidentiel (par exemple `config.php`) a été commité et poussé par erreur.

L'objectif de l'exercice est de :

1. Constater que le fichier confidentiel n'est plus présent dans la version courante, mais qu'il reste dans l'historique.
2. Publier ce dépôt sur votre propre compte GitHub sous un nom légèrement différent.
3. Utiliser `git filter-repo` pour supprimer `config.php` de tous les commits.
4. Réécrire l'historique sur votre dépôt GitHub et vérifier que le nettoyage est correct.

---

## 1. Pré-requis

- Git installé sur votre machine.
- `git-filter-repo` installé (par exemple sous Arch Linux) :
```
sudo pacman -S git-filter-repo
```

---

## 2. Récupérer le dépôt pédagogique et observer le problème

### 2.1. Cloner ce dépôt

```
git clone https://github.com/patrick-etcheverry/man-filter-repo.git
```
```
cd man-filter-repo
```

### 2.2. Observer l'état courant du projet
```
ls
```
```
cat .gitignore
```

Vous devriez constater que :

- Le fichier `config.php` n'est pas présent dans la version courante.
- Le nom `config.php` figure dans `.gitignore`, ce qui empêche de le versionner à nouveau.

### 2.3. Visualiser le problème dans l'historique
```
git log -p -- config.php
```

Cette commande permet de :

- Lister tous les commits où `config.php` apparaît.
- Voir le contenu du fichier tel qu'il a été commité (mot de passe fictif inclus).

Conclusion : même si `config.php` a été supprimé de la version courante, il reste accessible dans l'historique Git, ce qui constitue une fuite de données.

---

## 3. Publier ce projet sur VOTRE compte GitHub

### 3.1. Créer un nouveau dépôt vide sur GitHub

Créez un dépôt vide dans votre compte GitHub, sans README ni .gitignore.  
Donnez-lui un nom différent, par exemple :

```
man-filter-repo-votreNom
```

### 3.2. Changer le remote et pousser votre copie
```
git remote -v
```
```
git remote remove origin
```

```
git remote add origin https://github.com/VOTRE_LOGIN/VOTRE_DEPOT.git
```
```
git remote -v
```
```
git push -u origin main
```
---

## 4. Nettoyer l'historique avec `git filter-repo`

Nous allons réécrire l'historique sur une copie technique du dépôt.

### 4.1. Cloner VOTRE dépôt en mode mirror
```
mkdir -p ~/git-filter-repo-tests
```
```
cd ~/git-filter-repo-tests
```

```
git clone --mirror https://github.com/VOTRE_LOGIN/VOTRE_DEPOT.git
```
```
cd VOTRE_DEPOT.git
```

### 4.2. Supprimer `config.php` de tous les commits
```
git filter-repo --force --path config.php --invert-paths
```

- `git filter-repo` : outil pour réécrire l'historique Git.
- `--path config.php` : cible le fichier `config.php`.
- `--invert-paths` : supprime ce fichier de tous les commits.
- `--force` : autorise l'opération même si elle a déjà été faite.

### 4.3. Vérifier que `config.php` n'existe plus dans l'historique
```
git log -p -- config.php
```

### 4.4. Recréer le remote si nécessaire et pousser le nouvel historique
```
git remote add origin https://github.com/VOTRE_LOGIN/VOTRE_DEPOT.git
```
```
git remote -v
```


```
# Pousse tous les tags locaux vers le dépôt distant "origin"
# en les écrasant également. Certains tags peuvent pointer
# vers des commits réécrits ; ils doivent donc être mis à jour.
git push origin --force --all
```



```    
# Pousse tous les tags locaux vers le dépôt distant "origin"
# en les écrasant également. Certains tags peuvent pointer
# vers des commits réécrits ; ils doivent donc être mis à jour.
git push origin --force --tags
```

---

## 5. Vérifier le nettoyage sur un clone propre

```
cd ~
```
```
mkdir -p ~/git-filter-repo-clean
```
```
cd ~/git-filter-repo-clean
```
```
git clone https://github.com/VOTRE_LOGIN/VOTRE_DEPOT.git
```
```
cd VOTRE_DEPOT
```
```
git log -p -- config.php
```
Si la commande n'affiche rien, l'historique est propre.

---

## 6. Rappel important

- Le mot de passe utilisé dans cet exercice est fictif.
- Dans un cas réel :
  - le mot de passe doit être immédiatement changé,
  - le dépôt doit être nettoyé,
  - les contributeurs doivent se resynchroniser (`git fetch` + `git reset`, ou recloner).

Ne mettez jamais de mots de passe ou clés d'API dans un dépôt Git, même privé.
