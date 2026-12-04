# 14 · Historique divergent et conflits

## La situation

Deux personnes partent du même commit et travaillent chacune de leur côté :

```
GitHub     : A ─ B        (Aladin a poussé B)
Coéquipier : A ─ C        (le coéquipier a commité C sans faire de pull)
```

## 1. Push refusé

```
! [rejected]   main -> main (fetch first)
hint: Updates were rejected because the remote contains work that you do not have locally.
```

GitHub n'accepte un push que si c'est une **simple avance** (fast-forward).
Ici, accepter `A ─ C` effacerait B : Git refuse pour protéger le travail des autres.

## 2. `git pull` = `fetch` + `merge`

- **fetch** : télécharge B et déplace `origin/main`. Ni `main` ni les fichiers ne bougent.
- **merge** : combine `origin/main` dans `main`.
  - modifications différentes → commit de merge automatique ;
  - même fichier modifié des deux côtés → **CONFLICT**, Git s'arrête.

Si Git demande comment réconcilier les branches : `git pull --no-rebase`
(ou une fois pour toutes : `git config --global pull.rebase false`).

## 3. Résoudre un conflit

1. `git status` → les fichiers en conflit sont dans **Unmerged paths**.
2. Décider quoi garder :
   - conflit de contenu : éditer le fichier, garder la bonne version, supprimer les marqueurs `<<<<<<<`, `=======`, `>>>>>>>` ;
   - conflit *modify/delete* (un côté a supprimé, l'autre a modifié) : garder le fichier avec `git add`, ou le supprimer avec `git rm`.
3. `git status` → « All conflicts fixed but you are still merging ».
4. `git commit` pour terminer le merge.
5. `git push` → accepté, car le merge contient B **et** C.

Pour tout annuler pendant un merge : `git merge --abort`.

## Ce que j'ai fait en vrai

Aladin avait déplacé `equipe.txt` dans `distant/` (avec `mv`) et l'avait modifié ;
le coéquipier avait modifié `equipe.txt` à la racine.
→ Conflit **modify/delete**. Résolution : `git rm equipe.txt`, ajout de la ligne du coéquipier
dans `distant/equipe.txt`, puis `git add`, `git commit`, `git push`.

```
*   179ad18 Merge : equipe.txt déplacé dans distant/ avec les deux versions
|\
| * 40e9df9 aladin modifier equipe.txt
* | 3e4e5f7 Coéquipier modifie equipe.txt
|/
* 77b3368 Ajout equipe.txt par le coéquipier
```

## À retenir

- `git status` ne contacte pas GitHub : faire `git fetch` pour savoir si on est vraiment à jour.
- Toujours `git pull` **avant** de commencer à travailler.
- Pour déplacer un fichier suivi : `git mv` (Git comprend le renommage).
- **Jamais `git push --force`** sur une branche partagée : il efface le travail des autres.
