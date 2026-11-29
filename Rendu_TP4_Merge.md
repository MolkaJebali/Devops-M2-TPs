# Compte Rendu - TP4 : Git — Merge et Rebase

**Module :** DevOps / Gestion de Versions Distribuées

**Niveau :** Master 2 - Big Data

**Sujet :** TP4 : Merge et Rebase

**Date :** 28 Novembre 2026

---

## 1. Objectifs du TP

- Créer des branches et se déplacer entre elles.
- Fusionner une branche de correctif dans la branche principale.
- Lire un historique de commits sous forme de graphe.
- Comparer une fusion classique (`merge`) à une fusion condensée (`merge --squash`).
- Comprendre le principe du rebasage (`rebase`) et ses précautions.

---

## 2. Préparation et conventions

Les commandes du TP s'exécutent dans un dépôt d'exercice indépendant. Cette séparation évite de mélanger l'historique de l'exercice avec celui du dépôt qui rassemble les rendus. Dans le dossier de travail du TP :

```bash
git init -b main
echo "État initial du projet TP4." > base.txt
git add base.txt
git commit -m "Initialisation du dépôt TP4"
```

![Initialisation du dépôt TP4 et commit de départ](TP4/Captures/01-initialisation.png)

*Figure 1 — Création du dépôt d'exercice et du commit initial.*

Si Git a créé la branche `master` par défaut, utilisez `master` à la place de `main` dans toutes les commandes, ou renommez-la :

```bash
git branch -m main
```

Le sujet emploie parfois `master`, parfois `main`, et écrit `squashBranch` avec deux casses différentes. Dans ce compte rendu, la branche principale est appelée `main` et la branche de l'exercice squash `squashBranch`, de manière cohérente.

---

## 3. Fusion classique de la branche `hotfix`

### 1) Créer la branche et s'y positionner

```bash
git switch -c hotfix
git branch
```

L'astérisque indique la branche active :

```text
* hotfix
  main
```

### 2) Ajouter deux fichiers et créer un commit pour chacun

```bash
echo "Correctif urgent : validation de la saisie." > HotfixFile1.txt
git add HotfixFile1.txt
git commit -m "Ajout du premier correctif hotfix"

echo "Correctif urgent : gestion du cas limite." > HotfixFile2.txt
git add HotfixFile2.txt
git commit -m "Ajout du second correctif hotfix"
```

![Branche hotfix avec ses deux commits](TP4/Captures/02-hotfix.png)

*Figure 2 — Création de la branche `hotfix` et commits indépendants.*

Chaque commit enregistre un changement indépendant. Les deux fichiers sont présents dans le dossier [TP4](./TP4/).

### 3) Revenir sur la branche principale et vérifier `HEAD`

```bash
git switch main
git status -sb
git branch
```

La branche courante est `main` et `HEAD` la désigne. Les commits effectués sur `hotfix` ne sont pas encore dans l'historique de `main`.

### 4) Ajouter les deux fichiers de `main` avec deux commits distincts

```bash
echo "Fichier de référence de la branche principale." > MasterFile1.txt
git add MasterFile1.txt
git commit -m "Ajout du premier fichier sur main"

echo "Deuxième fichier de référence de la branche principale." > MasterFile2.txt
git add MasterFile2.txt
git commit -m "Ajout du second fichier sur main"
```

Les commits sur `main` et `hotfix` sont maintenant divergents : chacun contient des changements propres.

### 5) Fusionner `hotfix` dans `main`

Vérifier la branche avant la fusion, car la branche courante reçoit le résultat :

```bash
git switch main
git merge hotfix
```

Les branches ayant avancé séparément, Git crée normalement un commit de fusion. Si les deux branches ne divergent pas, Git peut effectuer une avance rapide (*fast-forward*) à la place.

### 6) Vérifier les fichiers après la fusion

```bash
git ls-files
```

Les fichiers de `hotfix` sont désormais présents sur `main`, avec ceux ajoutés directement à `main` :

```text
HotfixFile1.txt
HotfixFile2.txt
MasterFile1.txt
MasterFile2.txt
```

### 7) Visualiser le graphe de commits

```bash
git log --oneline --graph --decorate
```

Le graphe montre les deux lignes de développement qui se rejoignent sur le commit de fusion. Les identifiants dépendent de l'exécution :

```text
*   <commit-merge> (HEAD -> main) Merge branch 'hotfix'
|\
| * <commit-hotfix-2> (hotfix) Ajout du second correctif hotfix
| * <commit-hotfix-1> Ajout du premier correctif hotfix
* | <commit-main-2> Ajout du second fichier sur main
* | <commit-main-1> Ajout du premier fichier sur main
|/
* <commit-initial> Commit initial
```

Le commit de merge conserve les deux parents et rend visible la réunion des historiques.

![Fusion hotfix dans main et graphe Git](TP4/Captures/03-merge-hotfix.png)

*Figure 3 — Fusion classique de `hotfix` dans `main`, liste des fichiers et graphe des commits.*

---

## 4. Fusion `--squash` de `squashBranch`

La fusion squash est réalisée dans la branche principale : les différences apportées par la branche source sont préparées dans l'index, puis enregistrées par un commit normal. Les commits individuels de la branche source ne deviennent pas des ancêtres de `main`.

### 8) Créer `squashBranch` et son premier commit

```bash
git switch -c squashBranch
echo "Premier changement développé sur la branche squash." > squashtest1.txt
git add squashtest1.txt
git commit -m "Ajout de squashtest1"
```

### 9) Ajouter un commit distinct sur `main`

```bash
git switch main
echo "Changement réalisé directement sur main." > MainSquashtest1.txt
git add MainSquashtest1.txt
git commit -m "Ajout de MainSquashtest1"
```

### 10) Ajouter un second commit sur `squashBranch`

```bash
git switch squashBranch
echo "Deuxième changement développé sur la branche squash." > squashtest2.txt
git add squashtest2.txt
git commit -m "Ajout de squashtest2"
```

![Commits réalisés sur squashBranch](TP4/Captures/04-squash-commits.png)

*Figure 4 — Deux commits successifs sur `squashBranch`, séparés par un commit sur `main`.*

### 11) Appliquer le squash sur `main` et observer le log

```bash
git switch main
git merge --squash squashBranch
git status
git log --oneline --graph --decorate -6
```

`git merge --squash` prépare les changements dans l'index, sans créer de commit de merge et sans déplacer `HEAD`. Le log consulté immédiatement ne montre donc pas encore les deux nouveaux fichiers comme un commit sur `main`; ils sont prêts à être validés. Il ne faut pas oublier l'étape suivante.

![Changements préparés par merge squash](TP4/Captures/05-squash-staged.png)

*Figure 5 — Les deux fichiers sont staged après `git merge --squash`, avant la création du commit.*

### 12) Créer le commit demandé

```bash
git commit -m "Merge squash into main"
```

### 13) Vérifier le nouvel historique

```bash
git log --oneline --graph --decorate
```

Le log montre un seul commit sur `main` pour les changements de `squashBranch`. Contrairement au merge classique, il n'y a pas de commit de merge ni de lien de parenté entre les commits de `squashBranch` et `main`. La branche source reste présente tant qu'elle n'est pas supprimée explicitement.

Vérification des fichiers :

```bash
git ls-files
```

On doit retrouver `squashtest1.txt`, `squashtest2.txt` et `MainSquashtest1.txt`, en plus des quatre fichiers de la partie `hotfix`.

![Historique final du squash et fichiers suivis](TP4/Captures/06-squash-final.png)

*Figure 6 — Commit `Merge squash into main`, historique complet, fichiers suivis et dépôt propre.*

---

## 5. Merge ou squash merge ?

| Opération | Historique sur la branche cible | Utilisation courante |
|---|---|---|
| `git merge hotfix` | Préserve les commits de la branche et, si nécessaire, crée un commit à deux parents. | Conserver le détail du travail et la structure de branche. |
| `git merge --squash squashBranch` puis `git commit` | Enregistre l'ensemble des différences dans un commit normal, sans lien de merge vers les commits sources. | Présenter une seule unité de changement sur la branche principale. |

Un squash ne supprime pas automatiquement la branche source et ne crée pas automatiquement le commit final.

---

## 6. Complément : principe du rebase

Le rebase rejoue les commits d'une branche au-dessus d'un nouvel emplacement de base. Il produit un historique linéaire, mais crée de nouveaux identifiants de commits. Exemple, depuis une branche de fonctionnalité :

```bash
git switch feature
git rebase main
```

Cette opération rejoue les commits propres à `feature` sur le sommet actuel de `main`. Si des conflits surviennent, les résoudre puis continuer :

```bash
git status
# Corriger les fichiers concernés, puis :
git add <fichier-corrige>
git rebase --continue
```

Pour interrompre le rebase et revenir à son état initial :

```bash
git rebase --abort
```

**Précaution :** éviter de rebaser une branche déjà partagée et utilisée par d'autres personnes, car la réécriture de ses commits peut nécessiter un push forcé et compliquer le travail collaboratif. Le merge conserve l'historique existant; le rebase le réécrit pour déplacer les commits.

---

## 7. Tableau récapitulatif des commandes

| Commande | Rôle |
|---|---|
| `git switch -c <branche>` | Créer une branche et s'y déplacer |
| `git switch <branche>` | Basculer vers une branche existante |
| `git branch` | Lister les branches locales et repérer la branche courante |
| `git merge <branche>` | Fusionner une branche dans la branche courante |
| `git merge --squash <branche>` | Préparer les changements d'une branche sans enregistrer son historique de merge |
| `git commit -m "<message>"` | Enregistrer le contenu préparé après un squash |
| `git log --oneline --graph --decorate` | Visualiser les commits, branches et merges |
| `git rebase <branche>` | Rejouer les commits de la branche courante au-dessus d'une autre branche |
| `git rebase --continue` / `--abort` | Continuer ou annuler un rebase interrompu par des conflits |

---

**Conclusion :** Le TP4 met en pratique la fusion de branches et la lecture du graphe Git. Le merge classique conserve les relations entre branches, alors que le squash rassemble leurs changements dans un commit unique. Le rebase permet quant à lui de réorganiser une série de commits, avec prudence lorsqu'ils ont déjà été partagés.
