# 01 · Commits et `git log`

## L'idée

Un **commit** est une photo (un *snapshot*) de ton projet à un instant donné.
Chaque commit contient :

- l'état des fichiers suivis,
- un **message** qui explique le changement,
- l'**auteur** et la date,
- un lien vers son **parent** (le commit d'avant),
- un **identifiant unique** (hash), par exemple `a3f9c21`.

Les commits forment une chaîne : chacun pointe vers son parent. C'est ce qu'on voit dans Learn Git Branching (C0 ← C1 ← C2…).

## Les 3 zones

```
 Répertoire de travail   →   Zone d'index (staging)   →   Dépôt (.git)
   (tes fichiers)            git add                       git commit
```

1. Tu modifies un fichier : il est **modifié** (rouge dans `git status`).
2. `git add` : il passe dans la **zone d'index**, prêt à être commité (vert).
3. `git commit` : la photo est enregistrée dans l'historique.

## Commandes

| Commande | Rôle |
|---|---|
| `git status` | Voir l'état des fichiers (modifiés, indexés, non suivis) |
| `git add fichier` | Ajouter un fichier à la zone d'index |
| `git add .` | Ajouter tous les changements du dossier |
| `git commit -m "message"` | Créer un commit avec les fichiers indexés |
| `git log` | Historique complet |
| `git log --oneline` | Historique compact, un commit par ligne |
| `git log --oneline --graph --all` | Historique avec le graphe des branches |
| `git show <hash>` | Détail d'un commit (message + changements) |
| `git diff` | Changements **pas encore** indexés |
| `git diff --staged` | Changements indexés, qui partiront au prochain commit |

## Exercice

```bash
echo "ligne 1" > notes.txt
git status                 # notes.txt est "untracked"
git add notes.txt
git status                 # notes.txt est prêt à être commité
git commit -m "Ajout de notes.txt"

echo "ligne 2" >> notes.txt
git diff                   # on voit la ligne ajoutée
git commit -am "Ajout ligne 2"   # -a = add des fichiers déjà suivis + commit

git log --oneline
git show HEAD              # le dernier commit
```

## Bonnes pratiques

- Un commit = **un** changement logique.
- Message court, au présent, qui dit **quoi** : `Ajout de la fiche commits`, `Correction du lien README`.
- Commiter souvent : des petits commits sont faciles à relire et à annuler.

## Animation

Ouvre `animation/index.html` et tape `git commit` plusieurs fois, puis `git log`.
