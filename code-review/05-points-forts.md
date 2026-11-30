# 05 — Les points forts du projet

Ce que le projet fait remarquablement bien — chaque affirmation est
vérifiable aux références indiquées. C'est le pendant positif de la
review : une review qui ne dit que des défauts est une review qui
n'a pas lu.

## 1. Sécurité au-dessus du standard pédagogique

- **Mots de passe** : PBKDF2-HMAC-SHA256, 260 000 itérations
  (`conseiller/utils.py:102`), sel aléatoire **par compte**
  (`conseiller/users.py:71`), comparaison à temps constant
  `hmac.compare_digest` (`users.py:96`, `routes/auth.py:86`).
- **OAuth Google en PKCE S256 complet** (`conseiller/routes/auth.py:106-119`)
  : verifier + challenge S256, state à usage unique (`pop`, `:132`),
  échange de code et userinfo **côté serveur**. C'est le modèle
  recommandé actuel, rarement implémenté à la main.
- **Secrets jamais exposés** : `X-Team-Key` et clés API restent côté
  serveur (`conseiller/fournisseur.py:63-67`, `AGENT.md:82-85`) ;
  les traces d'agent sont **expurgées par regex** avant persistances
  (`conseiller/traces.py:15-41`) et l'expurgation est testée
  (`tests/test_traces.py`).
- **Cookies** : `HttpOnly; SameSite=Strict`
  (`conseiller/httpd/handler.py:120-125`) ; le serveur fournisseur
  ajoute `Secure` sur TLS, une vérification same-origin anti-CSRF et
  une **CSP** sur les assets (`server/httpd/handler.py:47-48, 64-66,
  106-114`).
- **Ids non fiables par défaut** : jamais pris au modèle
  (`agent.py:747-748`), jamais au client — commentaire explicite
  « Never trust a client-supplied owner id »
  (`conseiller/routes/demandes.py:45-46`).
- **404 plutôt que 403** sur les ressources d'autrui
  (`httpd/gardes.py:75, 81, 85`) pour ne pas confirmer l'existence
  d'un id à un attaquant énumérateur.

## 2. Le contrat d'agent « le modèle propose, le programme valide »

Le projet applique avec une rigueur rare la règle « l'IA ne décide
jamais » :

- Les arguments de **décision** (`accept`, `refuse`, `envoyer`...) sont
  retirés avant exécution des tool calls (`agent.py:81-89`,
  `:734-749`).
- L'acteur `agent` est **refusé au niveau du store**
  (`store.py:62-66`, `propositions.py:388-392`) : même un bug dans
  l'agent ne pourrait pas signer une décision.
- La boucle d'outils est bornée (`MAX_TOOL_ITERATIONS = 3`,
  `utils.py:20`).
- Les **prix sont toujours sourcés** : une ligne « vérifiée » porte
  prix + dispo + source + horodatage ISO (`propositions.py:69-80`) ;
  les totaux ne somment que le vérifié (`propositions.py:156-159`) ;
  les quantités sont calculées par le programme
  (`propositions.py:247-263`).
- Et le tout est **testé par des tests d'invariant** :
  `tests/test_guardrails_chat.py:296-371` démarre un vrai serveur HTTP
  et vérifie qu'aucun chemin de chat ne change un statut.

## 3. Des tests qui testent des invariants, pas des lignes

- **628 tests Python** — plus de lignes de tests que de source
  (9 130 contre 6 867).
- Les tests d'agent sont **déterministes** : le modèle est scripté
  (`_scripted`, `tests/test_guardrails_chat.py:94-103` remplace
  `Agent._call_model`) — pas de réseau, pas de clé API, pas de
  flakes.
- `tests/test_router.py:54-115` maintient un **registre exhaustif de
  toutes les routes** — toute route non déclarée fait échouer la CI.
- Des tests pour des angles morts oubliés des projets ordinaires :
  heures ouvrées et DST (`test_horaires.py`, 61 tests), dates de
  départ passées (`test_past_departed.py`), approbation voyageur
  (`test_traveler_approval.py`).
- Côté front : tests de **charte de marque en statique** (« no old
  palette hex values », `web/src/pages/brandGuard.test.ts:39`),
  tests responsive multi-viewports (`responsive.test.tsx:41-58`),
  test de sécurité du markdown (« escapes HTML instead of executing
  it », `lib/markdown.test.tsx:42`).

## 4. Une structure assumée, documentée, respectée

- `AGENT.md:94-96` énonce où va chaque type de code ; le code y
  conforme (routes par domaine, gardes dans `httpd/gardes.py`, SQL
  confiné au repository — docstring `sqlite_repository.py:4-5`).
- **Entrypoints fins** : `conseiller/app.py:49-96` et `server/app.py:25-34`
  ne font que du câblage — aucune logique métier dedans.
- **Machines à états déclaratives** : `TRANSITIONS_DEMANDE`
  (`utils.py:85-97`) et `TRANSITIONS_PROPOSITION` (`utils.py:137-145`)
  en frozensets, appliquées en un point unique (`store.py:836-838`)
  plutôt que dispersées en `if/else`.
- **Journal append-only** des décisions (`store.py:69-88`) : auteur,
  date, motif, avant/après.
- Le pattern **Repository est complet** : interface
  (`repository.py:10-40`), implémentation SQLite
  (`sqlite_repository.py:57-174`), migration outillée (`migrate.py`),
  et les docstrings anticipent `PostgresRepository`
  (`repository.py:5-6`).

## 5. Une hygiène de projet de niveau professionnel

- **Conventional Commits** avec référence d'issue sur tout l'historique
  (`feat(agent): LLM provider abstraction... (#196) (#204)` — voir
  `git log`) : chaque commit raconte son intention.
- **CI obligatoire** : 5 jobs par PR (`.github/workflows/test.yml`) —
  tests Python 3.13, lint (Prettier → ESLint → typecheck), build,
  tests front, audit sécurité. `main` protégée : une review
  approbative, pas de push direct.
- **Pré-commit front** : husky + lint-staged
  (`web/.husky/pre-commit`) — formatage au moment du commit.
- **Docstrings qui tracent les exigences** : numéros d'issues dans le
  code (« #52 », « #117 », « ticket #197 ») — la traçabilité
  exigence → code est rare, et précieuse en pédagogie.
- **Typage strict côté front** : `web/tsconfig.json:13-17`
  (`strict`, `noUnusedLocals`, `noUnusedParameters`), `satisfies`
  sur les données éditoriales (`data/detourContent.ts:82, 119`).

## 6. Accessibilité et design system

- Skip-links (`web/src/components/landing/PublicNav.tsx:41-43`,
  `pages/Login.tsx:71-73`), `role="alert"` systématique sur les
  erreurs, `aria-live` sur les succès, `aria-pressed` sur les choix,
  `<caption class="sr-only">` (`workspace/ServicesTable.tsx:32`),
  `:focus-visible` global (`index.css:109-114`),
  `prefers-reduced-motion` (`index.css:192-196`).
- Design tokens centralisés dans `@theme` Tailwind v4
  (`web/src/index.css:7-45`), contenu éditorial sorti des composants
  (`data/detourContent.ts`), libellés métier mutualisés
  (`workspace/labels.ts`, `lib/format.ts`).
- Markdown rendu **en nœuds React** (`lib/markdown.tsx:128-166`) :
  aucun `dangerouslySetInnerHTML` dans tout le dépôt.

## 7. Des erreurs propres, jamais simulées

- `ApiError` typée `{status, code, message}` (`httpd/errors.py:4-9`) ;
  500 générique sans détail interne (`handler.py:165-168`).
- Client fournisseur : les `HTTPError` deviennent des `SupplierError`
  typées par statut (`fournisseur.py:35-60`), et la règle du projet est
  **« never simulate a success »** (`AGENT.md:93`, `fournisseur.py:69-101`) :
  si le fournisseur est injoignable, l'erreur remonte — jamais de
  fausse disponibilité.
- Écritures disque atomiques : temporaire + `os.replace`
  (`users.py:38-45`, `server/state.py:48-50`).

## Ce qu'il faut en retenir

Ces points forts sont **démontrables** — chacun a une référence de
fichier vérifiable, pas une impression. C'est la marque d'un projet où
la review a du grain à moudre : les défauts réels existent (voir
[06-defauts-trouves.md](06-defauts-trouves.md)), mais ils vivent dans
un cadre qui les rend détectables et corrigeables. Une review commence
toujours par établir ce cadre.