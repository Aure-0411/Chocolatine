# Infinite Calc

## Intégration continue (Chocolatine)

Le workflow [`.github/workflows/chocolatine.yml`](.github/workflows/chocolatine.yml) vérifie le code à chaque push et ne pousse vers le dépôt miroir que du code prêt pour la production.

```
push ──► verif_cli (CLI en C)        ─┐
     └─► verif_gui (GUI TypeScript)  ─┴─► mirror (main uniquement) ──► dépôt Epitech
```

### Déclencheurs

| Événement | Rôle |
| --- | --- |
| `push` (toutes les branches) | Exigé par le sujet : chaque push est vérifié. |
| `pull_request` | Vérifie une PR avant son merge. |
| `workflow_dispatch` | Bouton « Run workflow » pour relancer à la main. |

### Jobs

| Job | Environnement | Étapes (le job échoue à la première erreur) |
| --- | --- | --- |
| `verif_cli` | `ubuntu-latest` + paquets `apt` (clang, criterion, gcovr, llvm, libclang-rt-dev, clang-tidy) | `make` → `make tests_run` → `make lint` |
| `verif_gui` | conteneur `node:24` | `npm ci` → `npm run build` → `npm test` → `npm run lint` |
| `mirror` | `ubuntu-latest` | `actions/checkout` (historique complet) puis `yesolutions/mirror-action` |

`verif_cli` et `verif_gui` tournent en parallèle. `mirror` dépend des deux (`needs`) : si une seule vérification échoue, rien n'est poussé vers le miroir.

Le miroir ne tourne que si les trois conditions sont réunies :
- le dépôt est `Aure-0411/Chocolatine`, et non le miroir, qui reçoit aussi ce fichier ;
- l'événement est un `push`, car une PR n'est pas encore du code intégré ;
- la branche est `main`, la seule considérée comme prête pour la production.

### Secrets à configurer

Dans *Settings → Secrets and variables → Actions → Repository secrets* :

| Secret | Contenu |
| --- | --- |
| `MIRROR_URL` | URL SSH du dépôt miroir (`git@github.com:<org>/<repo>.git`) |
| `GIT_SSH_PRIVATE_KEY` | Clé privée SSH dont la clé publique a le droit d'écriture sur le miroir |

Aucune valeur sensible n'est écrite dans le dépôt.

### Choix et bonnes pratiques

- **Actions épinglées par SHA de commit** (version en commentaire) : contrairement à un tag comme `v7`, un SHA ne peut pas être déplacé. On exécute exactement le code vérifié, ce qui protège d'une attaque de la chaîne d'approvisionnement.
- **Uniquement les actions autorisées** (`actions/checkout`, `actions/cache`, `yesolutions/mirror-action`). Tout le reste passe par des `run:`, et Node 24 vient de l'image Docker officielle `node:24`.
- **`permissions: contents: read`** : le `GITHUB_TOKEN` ne peut que lire (principe du moindre privilège). Le miroir utilise sa propre clé SSH.
- **`concurrency` avec `cancel-in-progress`** : deux pushes rapprochés sur la même branche annulent le run précédent, ce qui économise des minutes et évite de mirrorer un commit déjà dépassé.
- **`timeout-minutes`** : un test bloqué ne consomme pas les 6 h par défaut.
- **Cache npm** (`~/.npm`, clé = hash de `package-lock.json`) : installation plus rapide. Le cache est invalidé dès que les dépendances changent.
- **`npm ci`** plutôt que `npm install` : installation reproductible, strictement conforme au lockfile.
- **Une étape par vérification** (build, tests, lint) : on voit immédiatement ce qui a échoué.
- **Vérification d'hôte SSH désactivée** (`GIT_SSH_NO_VERIFY_HOST`) : la version 0.7.0 de `mirror-action` écrit `known_hosts` dans `$HOME/.ssh` mais demande à SSH de le lire dans `~/.ssh`, que SSH résout en `/root` dans son conteneur. La vérification échoue donc toujours (« Host key verification failed »). Le risque est faible, puisque la connexion part de l'infrastructure GitHub vers GitHub.
- **Clé SSH dédiée au mirroring**, révocable à tout moment. Une Deploy key limitée au dépôt miroir aurait été préférable, mais elle demande les droits admin sur le dépôt Epitech.

---

A calculator evaluating expressions on integers of any size, written twice. It handles any number of operations (`+`, `-`, `*`, `/`, `%`, `^`), the usual priorities, parentheses and unary minus.

| Folder | Version | Stack |
| --- | --- | --- |
| [`cli/`](cli) | Command line | C, Makefile, Clang, Criterion, gcovr, clang-tidy |
| [`gui/`](gui) | Web page | TypeScript, React, Vite, Vitest, ESLint |

Both versions share the same use case and the same algorithms (numbers are decimal strings, no native big integers).

> [!WARNING]
> This code base is **not in a good state**. Your workflow is expected to catch it.

## CLI version (`cli/`)

Requirements: `clang`, `make`, `libcriterion-dev`, `gcovr`, `llvm` (for `llvm-cov`), `libclang-rt-dev`, `clang-tidy`.

| Command | Purpose |
| --- | --- |
| `make` | Build the `infinite_calc` executable |
| `make tests_run` | Build and run the unit tests |
| `make coverage` | Print the coverage report of the last `make tests_run` |
| `make lint` | Check the code quality with `clang-tidy` |
| `make clean` / `make fclean` / `make re` | Usual cleaning rules |

Usage:

```sh
./infinite_calc "(2 + 3) * 4 - 10 / 3"
./infinite_calc 123456789123456789 x 987654321987654321 + 1
```

The arguments are joined with spaces, so the expression can be quoted as a whole or not. Quote it when it contains `*` or parentheses, as the shell interprets them; `x` can be used instead of `*`.
`/` is the integer division, truncated toward zero, and `%` its remainder (same sign as the dividend). `^` is the power: it has the highest priority and is right associative (`2 ^ 3 ^ 2` is `2 ^ 9`, `-2 ^ 2` is `-4`); negative exponents are rejected.
The program exits with `84` on error (invalid expression, division by zero, negative exponent).

## GUI version (`gui/`)

Requirements: Node.js 24 (LTS).

| Command | Purpose |
| --- | --- |
| `npm ci` | Install the dependencies from `package-lock.json` |
| `npm run build` | Type-check and build the site into `dist/` |
| `npm test` | Run the unit tests |
| `npm run coverage` | Run the unit tests and print the coverage report |
| `npm run lint` | Check the code quality with ESLint |
| `npm run dev` | Start a local server to use the calculator |
