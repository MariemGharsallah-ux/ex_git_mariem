# 📘 Atelier Pratique 1 : Premiers Pas avec Git et GitHub

## 👩‍💻 Réalisé par

**Maryam Gharsallah**

---

## 🎯 Objectif du TP

Ce TP a pour but de découvrir les bases de Git et GitHub, notamment :

* Initialiser un dépôt Git
* Suivre les modifications d’un projet
* Comprendre les différentes zones de Git (Working Directory, Staging Area, Repository)
* Effectuer des commits

---

## ⚙️ Configuration initiale

Avant de commencer, nous avons configuré l’identité Git avec les commandes suivantes :

```bash
git config --global user.name "Maryam Gharsallah"
git config --global user.email "ton_email@gmail.com"
```

Vérification :

```bash
git config --list
```

---

## 📁 Étape 1 : Préparation de l’environnement

* Création d’un dossier : `ex-git-maryam`
* Ouverture du dossier avec Visual Studio Code
* Ouverture du terminal intégré

---

## 🚀 Étape 2 : Initialisation du dépôt

```bash
git init
```

Cette commande permet de transformer le dossier en dépôt Git.

---

## 📝 Étape 3 : Création du fichier

* Création du fichier : `journal.txt`
* Contenu initial :

```
Aujourd'hui, j'apprends Git.
```

---

## 📌 Étape 4 : Ajout (Staging)

```bash
git add journal.txt
```

Le fichier est ajouté à la zone de staging.

---

## 💾 Étape 5 : Premier commit

```bash
git commit -m "Initial commit: création du journal"
```

Le fichier est enregistré dans l’historique Git.

---

## ✏️ Étape 6 : Modification du fichier

Ajout d’une nouvelle ligne dans `journal.txt` :

```
Git est génial avec VS Code !
```

---

## 👀 Étape 7 : Visualisation des changements

```bash
git diff
```

Permet de voir les modifications effectuées.

---

## ❌ Étape 8 : Annulation des modifications

```bash
git restore journal.txt
```

Permet de revenir à la version précédente du fichier.

---

## 🔁 Étape 9 : Nouveau commit

```bash
git add .
git commit -m "Ajout d'une nouvelle ligne"
```

---

## 🧠 Conclusion

Ce TP m’a permis de :

* Comprendre le fonctionnement de base de Git
* Manipuler les commandes principales
* Gérer les versions d’un fichier
* Utiliser Git avec Visual Studio Code de manière simple et efficace

---

## 🛠️ Outils utilisés

* Git
* GitHub
* Visual Studio Code

---

## 📌 Remarque

Git est un outil essentiel pour tout développeur. La pratique régulière permet de mieux maîtriser ses fonctionnalités.
