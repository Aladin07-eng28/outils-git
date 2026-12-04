# Guide outils-git

Ce guide explique comment utiliser ce repo pour apprendre Git : d'abord en local, puis avec GitHub.
Prends ton temps : l'objectif est de **comprendre ce qui se passe**, pas de taper des commandes vite.

---

## 1. Le principe

Chaque notion se travaille en 4 temps :

1. **Lire** la fiche dans `principal/` ou `distant/`.
2. **Voir** : tester dans l'animation (`animation/index.html`) ou dans [Learn Git Branching](https://learngitbranching.js.org/?locale=fr_FR). Aucun risque, rien n'est réel.
3. **Pratiquer en vrai** dans un dépôt d'entraînement sur ton PC.
4. **Garder une trace** : compléter la fiche, cocher l'étape dans le `README.md`, faire un commit et un push dans `outils-git`.

### Deux dépôts, deux rôles

| Dépôt | Rôle | On peut tout casser ? |
|---|---|---|
| `~/Documents/git-labo` | Terrain d'entraînement local (parties 1) | **Oui**, c'est fait pour |
| `~/Documents/outils-git` | Tes fiches + l'animation, publié sur GitHub (partie 2) | Non, on le garde propre |

Pourquoi un labo séparé ? Pour faire des `reset`, des `rebase` et des conflits sans abîmer ton vrai repo. Si le labo devient un chantier, tu le supprimes et tu le recrées.

---

## 2. Mise en place

### Organiser les fichiers

```
outils-git/
├── README.md            plan + progression
├── GUIDE.md             ce guide
├── principal/
│   └── 01-commits.md    fiche de l'étape 01
├── distant/             (vide pour l'instant)
└── animation/
    └── index.html       le visualiseur
```

Copie les fichiers de l'archive dans `~/Documents/outils-git` en respectant cette structure. Le `README.md` remplace l'ancien.

### Les enregistrer dans Git

Avec ce que tu sais déjà (`status`, `add`, `commit`, `push`) : ajoute les fichiers et fais **un commit par fichier ou par dossier**, avec un message clair. Vérifie avec `git log --oneline`, puis pousse sur GitHub.

### Mettre l'animation en ligne (GitHub Pages)

Sur GitHub : **Settings → Pages → Source : Deploy from a branch → Branch : `main`, dossier `/ (root)` → Save**.
Après une minute, elle est accessible à :
`https://aladin07-eng28.github.io/outils-git/animation/`

### Créer le labo

Crée un dossier `git-labo` dans `~/Documents`, place-toi dedans et initialise-le avec `git init -b main`. C'est ton bac à sable.

### Réglage utile : l'éditeur

Certaines commandes (`commit` sans `-m`, `rebase -i`, `merge`) ouvrent un éditeur. Par défaut, c'est souvent **vim**, qui déroute au début. Pour utiliser nano :

```
git config --global core.editor "nano"
```

(ou `"code --wait"` pour VS Code).

---

## 3. Les 3 réflexes

1. **`git status` avant et après chaque action.** Il dit où tu es et quoi faire ensuite.
2. **`git log --oneline --graph --all`** pour voir le graphe, comme dans Learn Git Branching. Astuce : crée un raccourci une fois pour toutes :
   `git config --global alias.lg "log --oneline --graph --all"`, puis tape juste `git lg`.
3. **Lire le message d'erreur en entier.** Git propose presque toujours la solution (« hint: … »).

Et le filet de sécurité : **`git reflog`** liste tout ce que HEAD a pointé récemment. Un commit « perdu » après un reset ou un rebase s'y retrouve presque toujours.

---

## 4. Partie 1 — Local (dans `git-labo`)

Pour chaque étape : un **objectif**, ce qu'il faut **faire**, ce qu'il faut **observer**, et une **question** pour vérifier que tu as compris. Ne passe à l'étape suivante que si tu sais répondre.

Le niveau Learn Git Branching correspondant est indiqué : fais-le avant (ou refais-le).

### 01 · Commits et `git log`
*LGB : Introduction aux commits*

- **Objectif** : comprendre les 3 zones (travail → index → dépôt).
- **Faire** : crée un fichier texte, regarde `status`, ajoute-le, regarde `status`, commite. Modifie-le, regarde `git diff`, ajoute, regarde `git diff --staged`, commite. Fais 3 ou 4 commits.
- **Observer** : la couleur des fichiers dans `status` à chaque moment ; `git log --oneline` ; `git show` sur un commit.
- **Question** : quelle est la différence entre `git diff` et `git diff --staged` ?

### 02 · Branches
*LGB : Gérer les branches avec Git*

- **Objectif** : une branche n'est qu'une étiquette qui pointe vers un commit.
- **Faire** : crée une branche `feature`, bascule dessus, modifie un fichier et commite. Reviens sur `main`.
- **Observer** : **ouvre le fichier** après être revenu sur `main` : ta modification a disparu. Retourne sur `feature` : elle revient. Regarde `git lg`.
- **Question** : quand tu fais un commit, quelle branche avance, et pourquoi pas les autres ?

### 03 · Merge
*LGB : Faire des 'merge'*

- **Objectif** : distinguer le *fast-forward* du *commit de merge*.
- **Faire** :
  1. Cas simple : branche avec des commits, `main` n'a pas bougé, merge depuis `main`.
  2. Cas divergent : des commits sur les deux branches, puis merge.
  3. **Conflit** : modifie **la même ligne** du même fichier sur les deux branches, puis merge.
- **Observer** : le message « Fast-forward » ou non ; le graphe ; dans le fichier en conflit, les marqueurs `<<<<<<<`, `=======`, `>>>>>>>`. Résous à la main (garde la bonne version, supprime les marqueurs), puis `add` et `commit`.
- **Question** : pourquoi le cas 1 ne crée-t-il pas de nouveau commit ?

### 04 · Rebase
*LGB : Introduction à rebase*

- **Objectif** : rejouer des commits ailleurs pour obtenir un historique linéaire.
- **Faire** : recrée le cas divergent de l'étape 03, mais cette fois, depuis la branche `feature`, fais un rebase sur `main`.
- **Observer** : les identifiants (hash) des commits de `feature` **ont changé** (ce sont des copies, comme C2' dans LGB). Compare le graphe avec celui du merge.
- **Question** : pourquoi dit-on qu'il ne faut pas rebaser des commits déjà poussés et partagés ?

### 05 · HEAD et HEAD détachée
*LGB : Détacher votre HEAD*

- **Objectif** : HEAD = « là où je suis ». En général HEAD pointe sur une branche, parfois directement sur un commit.
- **Faire** : passe en HEAD détachée sur un ancien commit (avec son hash) ; regarde le fichier ; fais un commit ; reviens sur `main`.
- **Observer** : le message d'avertissement de Git ; ton commit en HEAD détachée n'apparaît plus dans `git lg` (il n'appartient à aucune branche). Retrouve-le avec `git reflog`.
- **Question** : comment aurais-tu pu « sauver » ce commit avant de quitter ? (indice : créer une branche).

### 06 · Références relatives
*LGB : Références relatives (^) et (~)*

- **Objectif** : se déplacer sans copier des hash.
- **Faire** : utilise `HEAD~1`, `HEAD~3`, `main^` avec `git show` et `git switch --detach`. Déplace une branche de force avec `git branch -f`.
- **Observer** : `~N` remonte de N parents ; `^` choisit un parent (utile sur un commit de merge, qui en a deux).
- **Question** : pourquoi `HEAD~5` échoue-t-il si tu n'as que 3 commits ?

### 07 · Annuler : `reset`, `revert`, `--amend`
*LGB : Annuler des changements avec Git*

- **Objectif** : savoir annuler **selon que le commit est partagé ou non**.
- **Faire** :
  - `git commit --amend` : corrige le message du dernier commit.
  - `git reset --soft HEAD~1`, puis `--mixed`, puis `--hard` (sur des commits de test) : regarde à chaque fois `status` et le contenu des fichiers.
  - `git revert` sur un commit : un **nouveau** commit qui défait l'ancien.
- **Observer** : `--soft` garde les changements indexés, `--mixed` les garde non indexés, `--hard` les **supprime**. `revert` ne réécrit pas l'historique.
- **Question** : sur un commit déjà poussé sur GitHub, tu utilises `reset` ou `revert` ? Pourquoi ?

### 08 · `cherry-pick`
*LGB : Introduction à cherry-pick*

- **Objectif** : copier un commit précis d'une branche vers une autre.
- **Faire** : sur une branche, fais 3 commits ; depuis `main`, récupère seulement celui du milieu.
- **Observer** : le commit copié a un nouveau hash ; les deux autres ne sont pas venus.
- **Question** : dans quel cas réel cherry-pick est-il utile ? (indice : un correctif urgent).

### 09 · Rebase interactif
*LGB : Introduction au rebase interactif*

- **Objectif** : nettoyer son historique **avant** de le partager.
- **Faire** : fais 4 petits commits, puis lance un rebase interactif sur les 4 derniers. Dans l'éditeur, chaque ligne est un commit :
  - change l'**ordre** des lignes pour réordonner,
  - `pick` → `squash` (ou `s`) pour fusionner un commit avec le précédent,
  - `pick` → `drop` (ou `d`) pour supprimer un commit,
  - `pick` → `reword` (ou `r`) pour changer un message.
  Enregistre et quitte l'éditeur.
- **Observer** : `git lg` avant/après.
- **Question** : quelle différence entre `squash` et `drop` ?

---

## 5. Partie 2 — Remote (avec GitHub et `outils-git`)

### Simuler un coéquipier

Pour pratiquer seul le travail en équipe, clone ton propre repo une seconde fois dans un autre dossier, par exemple `~/Documents/coequipier`. Tu as alors **deux copies locales du même repo GitHub** :

```
         GitHub (origin)
          /          \
  outils-git       coequipier
   (toi)          (ton « collègue »)
```

Pour ces exercices, travaille dans un fichier à part, par exemple `distant/exercices.md`, pour ne pas abîmer les fiches.

### 10 · `clone` et branches distantes
*LGB (onglet Distant) : Introduction à clone, Branches distantes*

- **Faire** : clone ton repo dans `coequipier`. Dans ce dossier, liste toutes les branches avec `git branch -a` et regarde `git remote -v`.
- **Observer** : `origin/main` existe à côté de `main`. C'est **la dernière position connue** de `main` sur GitHub, et tu ne peux pas commiter dessus.
- **Question** : `origin/main` se met-il à jour tout seul quand quelqu'un pousse sur GitHub ?

### 11 · `fetch`
*LGB : Git fetch*

- **Faire** : dans `coequipier`, commite et pousse. Puis dans `outils-git`, fais `git fetch`.
- **Observer** : `git lg` montre `origin/main` **en avance** sur `main`, et `git status` dit « Your branch is behind ». Tes fichiers, eux, **n'ont pas changé**.
- **Question** : qu'est-ce que `fetch` télécharge, et qu'est-ce qu'il ne touche pas ?

### 12 · `pull`
*LGB : Git pull*

- **Faire** : dans `outils-git`, fais `git pull`.
- **Observer** : `main` rejoint `origin/main` et les fichiers sont mis à jour.
- **À retenir** : `pull` = `fetch` + `merge`. Il existe aussi `pull --rebase` = `fetch` + `rebase`.

### 13 · `push`
*LGB : Git push*

- **Faire** : commite dans `outils-git` et pousse. Crée ensuite une nouvelle branche et pousse-la : Git refuse tant que tu n'as pas précisé `-u origin <branche>`.
- **Observer** : sur GitHub, la nouvelle branche apparaît.
- **Question** : à quoi sert `-u` ?

### 14 · Historique divergent et conflits
*LGB : Historique divergent*

- **Faire** :
  1. Dans les **deux** dossiers, modifie **la même ligne** du même fichier et commite.
  2. Pousse depuis `coequipier` : ça passe.
  3. Pousse depuis `outils-git` : **refusé** (« rejected… fetch first »).
  4. Fais `git pull` : conflit. Résous-le comme à l'étape 03, commite, puis pousse.
- **Observer** : le message de refus, et le commit de merge dans le graphe.
- **Question** : pourquoi GitHub refuse-t-il ton push à l'étape 3, et pourquoi faut-il éviter `--force` ici ?

### 15 · Pull Requests
*LGB : Locked Main*

- **Faire** :
  1. Dans `outils-git`, crée une branche (par exemple `fiche-02`), commite la fiche suivante, pousse la branche.
  2. Sur GitHub, ouvre une **Pull Request** vers `main`. Lis le diff, ajoute un commentaire sur une ligne.
  3. Fais un commit de plus sur la branche et pousse : la PR se met à jour toute seule.
  4. **Merge** la PR sur GitHub, puis supprime la branche.
  5. En local : reviens sur `main`, fais `pull`, et `git fetch --prune` pour nettoyer les branches distantes supprimées.
- **Bonus** : dans **Settings → Branches**, protège `main` (interdire les push directs) : tu es alors obligé de passer par des PR, comme en entreprise.
- **Question** : pourquoi les équipes interdisent-elles les push directs sur `main` ?

---

## 6. Quand ça bloque

| Message | Ce que ça veut dire | Piste |
|---|---|---|
| `pathspec '...' did not match any files` | Le fichier n'existe pas à cet endroit | Vérifie avec `ls` et le nom exact |
| `not a git repository` | Tu n'es pas dans un dossier Git | Vérifie le dossier avec `pwd` |
| `rejected ... (fetch first)` | GitHub a des commits que tu n'as pas | `git pull`, puis `push` |
| `CONFLICT (content)` | Même zone modifiée des deux côtés | Édite le fichier, retire les marqueurs, `add`, `commit` |
| `You are in 'detached HEAD' state` | HEAD pointe sur un commit, pas une branche | Crée une branche si tu veux garder ton travail |
| `Authentication failed` | Mot de passe refusé par GitHub | Utilise un *Personal Access Token* ou une clé SSH |
| « J'ai perdu un commit » | Il est sûrement encore là | `git reflog` |

---

## 7. Suivi

- Coche chaque étape dans le `README.md` quand tu sais répondre à sa question.
- Écris la fiche de chaque étape **avec tes propres mots** dans `principal/` ou `distant/`, sur le modèle de `01-commits.md`.
- L'animation couvre les deux parties :
  - **local** : commit, amend, branch, switch, checkout, HEAD détachée, merge, rebase, rebase -i, cherry-pick, reset, revert, tag, describe, show, reflog ;
  - **distant** : `git clone` fait apparaître origin (GitHub) à droite, puis fetch, pull, pull --rebase, push, push -u, push --force, push --delete, branches distantes `origin/…` (étiquettes orange). La commande `coequipier` simule un collègue qui pousse sur origin, pour t'entraîner aux push refusés et aux pull.
- Tape `help` pour la liste complète, et `undo` pour annuler une commande.
- Les commandes qui agissent sur les **fichiers** (`add`, `diff`, `stash`, `restore`…) ne se voient pas sur un graphe : l'animation te renvoie vers ton terminal pour celles-là.