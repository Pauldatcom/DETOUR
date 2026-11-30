# Dossier de code review — DÉTOUR

Support pédagogique pour apprendre à faire de la code review sur ce
projet. Le dossier a été constitué par une revue complète du dépôt
(backends Python `server/` et `conseiller/`, front React `web/`,
charte `brand-2026/`, observabilité `observability/`).

## Comment utiliser ce dossier

Ordre de lecture recommandé :

| # | Document | Contenu |
|---|---|---|
| 1 | [01-architecture.md](01-architecture.md) | Comment le projet est construit : blocs, flux, patterns |
| 2 | [02-metriques.md](02-metriques.md) | Les chiffres : tailles de fichiers, complexité, tests |
| 3 | [03-fichiers-cles.md](03-fichiers-cles.md) | Quels fichiers ouvrir en premier, et quoi y regarder |
| 4 | [04-zoom-complexite.md](04-zoom-complexite.md) | Les fonctions les plus complexes, décortiquées |
| 5 | [05-points-forts.md](05-points-forts.md) | Ce que le projet fait remarquablement bien |
| 6 | [06-defauts-trouves.md](06-defauts-trouves.md) | Les défauts réels trouvés, classés par gravité |
| 7 | [07-methode-review.md](07-methode-review.md) | La méthode : comment conduire une review soi-même |
| 8 | [08-atelier.md](08-atelier.md) | Exercices « trouve le bug » avec corrigés |

Une approche possible d'une séance de 2 à 3 heures :

1. **Contexte** (15 min) — lire `01` et `02` ensemble, poser le décor.
2. **Lecture guidée** (45 min) — ouvrir 3 ou 4 fichiers de `03` dans
   l'éditeur, commenter au fil de la lecture.
3. **Zoom complexité** (20 min) — débattre des fonctions de `04` :
   faut-il simplifier, ou est-ce une complexité nécessaire ?
4. **Chasse aux bugs** (45 min) — atelier `08` en petits groupes,
   restitution avec les corrigés.
5. **Synthèse** (15 min) — points forts (`05`) et défauts (`06`),
   puis la méthode (`07`) pour la prochaine review.

## Conventions de ce dossier

- Toutes les références sont au format `fichier:ligne`, par exemple
  `conseiller/store.py:307` désigne la ligne 307 de ce fichier. Les
  chemin sont relatifs à la racine du dépôt.
- Les numéros de ligne correspondent à l'état du dépôt au moment de la
  review. Si le code a évolué depuis, cherchez le symbole
  (`def valider_demande`, `class OpenRouterError`...) plutôt que la ligne.
- La complexité cyclomatique est estimée par analyse AST (méthode
  décrite dans `02-metriques.md`), pas mesurée par un outil externe —
  le projet n'a volontairement aucune dépendance Python.
- Les chiffres de tests (628 Python, 173 front) ont été comptés par
  script le jour de la review.

## Ce que ce projet n'est pas

La review porte sur un projet de cours : certaines simplifications
(sessions en mémoire, persistance SQLite mono-fichier, absence de
rate-limiting) sont des choix pédagogiques assumés, pas des oublis.
La review distingue donc systématiquement « à corriger »,
« à débattre en contexte prod » et « acceptable pour un projet de
cours ».

Voir aussi : [AGENT.md](../AGENT.md) et [CONTRIBUTING.md](../CONTRIBUTING.md)
pour les conventions du dépôt, [docs/agent-contract.md](../docs/agent-contract.md)
pour le contrat de l'agent.