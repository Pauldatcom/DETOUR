# 01 — Architecture du projet DÉTOUR

DÉTOUR est une agence de voyage fictive : un projet de cours qui
simule deux applications Python (bibliothèque standard uniquement),
un front React, une stack d'observabilité et un kit de marque.

## Les quatre blocs

```mermaid
flowchart LR
    subgraph navigateur[Navigateur]
        react[React SPA<br/>web/ — :5173 en dev]
    end
    subgraph portail[Portail conseiller — :8766]
        handler[httpd/handler.py]
        gardes[gardes.py]
        routes[routes/*.py]
        agent[agent.py<br/>+ llm.py]
        stores[store.py · propositions.py<br/>users.py · repository]
        fournisseur[fournisseur.py]
    end
    subgraph api[API fournisseur — :8765]
        sapp[server/app.py]
        sstate[state.py — état simulé]
        scat[catalogue.py — 9 prestations]
    end
    observability[Prometheus :9090<br/>Loki :3100<br/>Grafana :3000]

    react -- proxy /api --> handler
    handler --> gardes --> routes
    routes --> stores
    routes --> agent --> fournisseur --> sapp
    stores --> fournisseur
    sapp --> sstate
    sapp --> scat
    handler -- /metrics scrape 15s --> observability
    sapp -- /metrics --> observability
```

- `server/` — l'API « fournisseur » fictive (catalogue, disponibilité,
  options, réservations simulées, dashboard), sur `:8765`.
- `conseiller/` — le portail (auth, demandes, propositions, chat
  voyageur, assistant conseiller, OAuth Google, `/metrics`), sur `:8766`.
- `web/` — le SPA React/Vite (TypeScript strict, Tailwind v4, React
  Router v7). En prod, `pnpm build` produit `web/dist/`, servi par le
  portail en fallback de route.
- `observability/` — Grafana + Prometheus + Loki (+ Alloy vers Grafana
  Cloud), qui scrape `/metrics` des deux backends.
- `brand-2026/` — la source de vérité visuelle (charte, logos, photos),
  servie telle quelle par le portail sur `/brand/…`.

Les deux applications Python partagent la même philosophie : un
**entrypoint fin** qui ne fait que du câblage, de la **plomberie HTTP
générique** (`httpd/`), des **routes métier par domaine** (`routes/`),
et des **stores de domaine**. Le docstring de
`conseiller/httpd/router.py:3` revendique explicitement l'inspiration
Next.js App Router.

## Structure du portail (conseiller/)

| Chemin | Rôle |
|---|---|
| `app.py` | Entrypoint : construit stores et services, assemble un `Context` (`app.py:63-74`), un `Router` (`app.py:75`), une sous-classe de `HttpHandler` qui mappe les erreurs métier en JSON (`app.py:77-92`), charge `.env` sans écraser l'environnement (`app.py:33-46`) |
| `httpd/handler.py` | Dispatch méthode → router → route, cookies de session (`:120-125`), lecture JSON bornée à 50 Ko (`:108-118`), fallback SPA `web/dist` (`:149-156`) |
| `httpd/router.py` | Registre de routes décorées `@router.route(m, pattern)`, regex `fullmatch`, groupes nommés obligatoires (`:36-38`) |
| `httpd/gardes.py` | Le middleware d'autorisation de tout `/api/*` : listes de routes publiques (`:20-24`), règles par rôle/méthode/regex, `verifier_acces` (`:42-108`) |
| `httpd/sessions.py` | Sessions en mémoire, token `secrets.token_hex(24)`, `threading.Lock`, invalidation par utilisateur (`:46-51`) |
| `httpd/context.py` | L'injection de dépendances : un objet portant store/supplier/agent/users/team_key/propositions/sessions (`:22-38`) |
| `routes/` | 10 modules métier (auth, account, demandes, propositions, chat, conseiller_chat, stats, catalogue, meta, pages), chacun expose `enregistrer(router)`, assemblés par `routes/__init__.py:13-18` |
| `store.py` | `DemandStore` : validation des demandes, qualification, machine à états, journal append-only |
| `propositions.py` | `PropositionStore` : CRUD, statuts, alignement sur le serveur, décisions |
| `users.py` | `UserStore` : comptes PBKDF2 + liaison Google |
| `agent.py` | L'agent conversationnel : prompts système, tool-calling, garde-fous anti-décision |
| `llm.py` | Abstraction `LLMProvider` : OpenRouter + Anthropic |
| `repository.py` / `sqlite_repository.py` | Le pattern Repository : interface + implémentation SQLite (le SQL est confiné au repository) |
| `horaires.py` | Source unique de vérité des heures ouvrées Europe/Paris (24 h / 48 h) |
| `fournisseur.py` | Client HTTP du fournisseur (clé `X-Team-Key` côté serveur uniquement) |
| `traces.py` | Traces d'agent expurgées (anti-fuite de secrets) |
| `db.py` | ANCIENNE couche SQLite — **code mort**, plus importé nulle part |

## Le flux d'une requête API (portail)

Exemple : `PATCH /api/demandes/d-42/statut` par un conseiller.

1. `ThreadingHTTPServer` → `HttpHandler._handle`
   (`conseiller/httpd/handler.py:138`) : parse URL + query, lit le cookie
   de session (`:142`).
2. Résolution de route par regex dans le `Router` (`:143`) — les groupes
   nommés `demande_id` deviennent des kwargs.
3. Construction de l'objet `Request` (`:144`).
4. **Garde d'accès** : toute route `/api/*` passe par
   `verifier_acces` (`:145-146` → `httpd/gardes.py:42`) — public ?
   voyageur ? conseiller ? propriétaire de la ressource ?
5. Appel du handler de domaine (`:148`), ex.
   `routes/demandes.py` → `DemandStore`.
6. En retour : `ApiError` et `SessionError` sont converties en JSON
   (`:158-163`), les erreurs métier via la surcharge d'`app.py:78-92`,
   le reste en 500 générique sans détail.

Les routes sensibles ajoutent un **second contrôle** en plus du
middleware : `req.admin_exige()` / `req.client_exige()`
(`httpd/request.py:45-62`), appelés dans les handlers (par ex.
`routes/demandes.py:23, 71, 85, 101`). Deux couches pour le même
invariant — à débattre : redondance défensive ou complexité ?

## Le flux « l'agent propose, le conseiller décide »

C'est le cœur métier du projet (contrat :
`docs/agent-contract.md`) :

```mermaid
sequenceDiagram
    participant V as Voyageur (chat)
    participant A as agent.py
    participant L as LLM (OpenRouter/Anthropic)
    participant S as stores (store/propositions)
    participant C as Conseiller (workspace)

    V->>A: POST /api/chat (message)
    A->>L: prompt système + outils (MAX 3 itérations)
    L-->>A: tool calls proposés (recherche…)
    A->>A: valider arguments (DECISION_ARGS retirés)
    A->>S: lire/exécuter (jamais écrire de décision)
    A-->>V: réponse + traces
    C->>S: GET demandes → qualifier, générer, décider
    C->>S: POST propositions/{id}/accepter (signée du prénom)
```

- Le modèle **ne peut pas** décider : `agent.py:81-89` définit la liste
  `DECISION_ARGS`, retirée avant exécution (`agent.py:745-748`) ; les
  ids ne viennent jamais du modèle ; l'acteur « agent » est refusé au
  niveau store (`store.py:62-66`, `propositions.py:388-392`).
- Les prix sont **toujours sourcés** : une ligne « vérifiée » a un prix
  + une disponibilité + une source + un horodatage ISO
  (`propositions.py:69-80`) ; les totaux ne somment que le vérifié
  (`propositions.py:156-159`).
- La boucle d'outils est bornée : `MAX_TOOL_ITERATIONS = 3`
  (`utils.py:20`).

## Les patterns identifiés (avec références)

| # | Pattern | Où | Référence |
|---|---|---|---|
| 1 | **Router pattern** (registre décentralisé par décorateur) | `httpd/router.py` | `router.py:28-44`, résolution `:46-54` |
| 2 | **Repository** (interface + implémentation) | `repository.py` / `sqlite_repository.py` | interface `repository.py:10-40`, impl `sqlite_repository.py:57-174`, rétro-compat `store.py:423-428` |
| 3 | **Middleware d'autorisation** | `httpd/gardes.py` | `gardes.py:42-108`, appelé depuis `handler.py:145-146` |
| 4 | **Défense en profondeur** (double contrôle de rôle) | `httpd/request.py` + routes | `request.py:45-62`, ex. `routes/demandes.py:23` |
| 5 | **Sessions opaques en mémoire** | `httpd/sessions.py` | `sessions.py:20-70`, invalidation ciblée `:46-51` |
| 6 | **Injection de dépendances par Context** | `httpd/context.py` | `context.py:22-38`, branché `app.py:94` |
| 7 | **Machine à états déclarative** | `utils.py` → stores | `TRANSITIONS_DEMANDE utils.py:85-97`, `TRANSITIONS_PROPOSITION utils.py:137-145`, appliquées `store.py:836-838`, `propositions.py:407-409` |
| 8 | **Journal append-only** (audit) | `store.py` | `_journaliser store.py:69-88` |
| 9 | **Strategy / abstraction de provider** | `llm.py` | `LLMProvider llm.py:44-53`, sélection par `LLM_PROVIDER` (`app.py:120-136`) |
| 10 | **Adapter** (formats OpenAI ↔ Anthropic) | `llm.py` | `llm.py:122-214` |
| 11 | **Anti-corruption** (client HTTP fournisseur) | `fournisseur.py` | `HTTPError` → `SupplierError` typée `fournisseur.py:35-60` |
| 12 | **Guardrails d'agent** | `agent.py` | `DECISION_ARGS :81-89`, boucle bornée `:477`, filtre `:734-749` |
| 13 | **Single source of truth métier** | `horaires.py` | consommé par `agent.py:444-457`, `routes/meta.py:23-29`, `store.py:43-53` |
| 14 | **Rendu sécurisé sans moteur** | `httpd/handler.py`, front | liste blanche assets + CSP `handler.py:80-97` ; markdown en nœuds React (`web/src/lib/markdown.tsx:128-166`) |

Côté front, les patterns notables : un **unique point de sortie HTTP**
(`web/src/lib/api.ts:15-29`, `credentials: "include"`), des
**machines à états de vérification** (`web/src/lib/verification.ts`)
partagées entre la page voyageur et l'espace conseiller, et un hook de
chat partagé par deux surfaces (`web/src/hooks/useChat.ts:41-148`).

## Le front en deux mots

- `web/src/App.tsx` (143 lignes) : tout le routage React Router v7 au
  même endroit, gardes d'accès inline (conseiller `:128-137`, client
  `:104-112`, redirection login `:87-101`).
- `web/src/types.ts` (267 lignes) : le contrat de domaine typé
  (`Session`, `Demande`, `Proposition`, `Prestation`…), consommateur
  des routes Python documentées dans `docs/openapi-portal.yaml`.
- Aucun store global : `useState` local + props, session via
  `useSession` (`hooks/useSession.ts:5-38`).

## Ce qu'il faut retenir pour la review

1. La structure est **assumée et documentée** : `AGENT.md:94-96`
   énonce où va chaque type de code (routes, gardes, plomberie).
2. Les deux backends sont **jumeaux mais dupliqués** : `httpd/` existe
   des deux côtés avec des diverences (voir
   [06-defauts-trouves.md](06-defauts-trouves.md), F-05 à F-07).
3. La complexité est **dans les stores** (`store.py` 877 lignes,
   `agent.py` 846 lignes) : c'est là qu'une review a le plus de valeur.