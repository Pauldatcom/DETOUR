# 02 — Métriques du projet

Tous les chiffres de ce document ont été mesurés par script sur le
dépôt au jour de la review (commandes de mesure en fin de document).

## Vue d'ensemble

| Zone | Lignes de code | Commentaire |
|---|---|---|
| Python source (`server/` + `conseiller/`, hors tests) | **6 867** | stdlib uniquement, zéro dépendance |
| Python tests (30 fichiers) | **9 130** | **plus de tests que de source** (ratio ≈ 1,3) |
| Front source (`web/src`, hors tests, ts/tsx/css) | **7 079** | React 19 + TS strict |
| Front tests (21 fichiers) | **2 963** | Vitest + Testing Library |
| Charte (`brand-2026/`) | ~718 | un seul gros `charte/index.html` |
| Observabilité | ~210 | docker-compose + configs |
| **Total analysé** | **≈ 26 000 LOC** | hors node_modules, dist, lockfiles |

Faits saillants :

- **628 méthodes de test Python** (30 fichiers), dont 608 côté
  `conseiller/` et 20 côté `server/`.
- **173 cas de test front** (21 fichiers `.test.*`).
- Le README (`README.md:101`) annonce « 485 tests » pour
  `conseiller/` : **obsolète**, il y en a 608. (Détail dans
  [06-defauts-trouves.md](06-defauts-trouves.md), F-30.)

## Les fichiers les plus longs

### Côté Python (source, hors tests)

| # | Fichier | Lignes | Rôle |
|---|---|---|---|
| 1 | `conseiller/store.py` | **877** | DemandStore : validation, qualification, machine à états, journal |
| 2 | `conseiller/agent.py` | **846** | Agent LLM : prompts, outils, garde-fous, génération |
| 3 | `conseiller/propositions.py` | 571 | PropositionStore : CRUD, statuts, alignement serveur |
| 4 | `server/state.py` | 268 | État simulé du fournisseur (options, réservations, incidents) |
| 5 | `conseiller/llm.py` | 260 | Abstraction LLMProvider (OpenRouter + Anthropic) |
| 6 | `conseiller/horaires.py` | 248 | Heures ouvrées Europe/Paris (24 h / 48 h) |
| 7 | `conseiller/users.py` | 218 | Comptes PBKDF2 + liaison Google |
| 8 | `conseiller/utils.py` | 207 | Transitions d'états, constantes, validation de prénoms |
| 9 | `conseiller/lecture.py` | 192 | Lecture interprétée des réponses du serveur |
| 10 | `conseiller/tests/test_conseiller.py` | 1 375 | **le plus long fichier du dépôt Python** |

**Le fichier le plus long du projet est un fichier de test**
(`test_conseiller.py`, 1 375 lignes) — et c'est une bonne nouvelle :
la complexité du projet est massivement couverte. Le plus long fichier
*exécutable* est `conseiller/store.py` (877 lignes).

### Côté front

| # | Fichier | Lignes | Rôle |
|---|---|---|---|
| 1 | `web/src/components/conseiller/workspace/ProposalReview.tsx` | **472** | Revue de proposition : 4 composants dans un fichier |
| 2 | `web/src/components/conseiller/workspace/RequestFile.tsx` | 383 | Poste de pilotage conseiller : 4 sous-composants |
| 3 | `web/src/components/landing/TravelRequestForm.tsx` | 360 | Modale de demande voyageur : **12 `useState`** (`:34-44`) |
| 4 | `web/src/pages/Login.tsx` | 302 | 3 onglets (client / inscription / conseiller) |
| 5 | `web/src/pages/ParametresCompte.tsx` | 253 | **15 `useState`** (`:13-26`) |
| 6 | `web/src/index.css` | 254 | Design tokens `@theme` Tailwind v4 |
| 7 | `web/src/types.ts` | 267 | Contrat de domaine typé |
| 8 | `web/src/lib/api.ts` | 163 | Le seul point de sortie HTTP |

Les composants de 300-470 lignes sont un choix discutable — chaque
fichier contient plusieurs composants, pas un composant énorme (voir
[06-defauts-trouves.md](06-defauts-trouves.md), F-21).

## Les fonctions les plus complexes

Complexité cyclomatique estimée par analyse AST : 1 + branches
(`if`/`for`/`while`/`except`/`with`/`assert`/ternaires) + opérations
booléennes + compréhensions. Méthode complète en fin de document.

### Top 10 (Python source)

| # | Cplx ≈ | Lignes | Fonction | Où |
|---|---|---|---|---|
| 1 | **52** | 67 | `verifier_acces` | `conseiller/httpd/gardes.py:42` |
| 2 | **32** | 101 | `chat_conseiller` | `conseiller/agent.py:500` |
| 3 | **32** | 51 | `_normaliser_champ` | `conseiller/store.py:188` |
| 4 | **30** | 75 | `construire_donnees_v2` | `conseiller/versions.py:68` |
| 5 | **29** | 100 | `valider_demande` | `conseiller/store.py:307` |
| 6 | **29** | 52 | `aligner_sur_serveur` | `conseiller/propositions.py:177` |
| 7 | 24 | 45 | `chat` | `conseiller/routes/chat.py:12` |
| 8 | 23 | 61 | `verifier_contraintes` | `conseiller/contraintes.py:24` |
| 9 | 21 | 64 | `chat` | `conseiller/agent.py:435` |
| 10 | 20 | 43 | `search` | `server/state.py:137` |

Autres fonctions notables : `_execute_tool`
(`conseiller/agent.py:716`, **132 lignes**, cplx ≈ 19) est **la
fonction la plus longue** du projet ; `enregistrer_reponses`
(`store.py:537`, 74 lignes, cplx ≈ 19) ; `repondre` (`store.py:756`,
67 lignes, 8 arguments).

Lecture :

- Les 6 premières dépassent 25 — le seuil d'alerte usuel est 10 à 15.
- `verifier_acces` est **2× plus complexe que la deuxième** : c'est le
  point chaud absolu du projet (analyse détaillée dans
  [04-zoom-complexite.md](04-zoom-complexite.md)).
- Aucune fonction ne dépasse ~130 lignes : le projet n'a pas de
  « monstre » de taille, il a des **points de décision très denses**.

### Répartition par domaine

| Domaine | Fonctions les plus denses |
|---|---|
| Autorisation | `verifier_acces` (52), `verifier_contraintes` (23) |
| Agent LLM | `chat_conseiller` (32), `chat` (21), `_execute_tool` (19 lignes max), `criteres_conseiller` (18) |
| Validation / normalisation | `_normaliser_champ` (32), `valider_demande` (29), `enregistrer_reponses` (19) |
| Propositions | `aligner_sur_serveur` (29), `enregistrer_decision` (18), `decider` (16) |
| Versions / v2 | `construire_donnees_v2` (30) |
| Fournisseur | `search` (`server/state.py:137`, 20) |

La complexité se concentre sur **le filtrage des entrées et la
défense des invariants** — pas sur l'algorithme de recherche ou le
rendu. C'est le signe d'un projet dont la difficulté est
« métier/sécurité », pas « algorithmique ».

## Tests : la cartographie

| Thème | Fichiers (extrait) | Ce qu'ils prouvent |
|---|---|---|
| Validation demandes | `test_conseiller.py` (93), `test_db_store.py` (17) | chaque champ invalide a son test négatif |
| Propositions & prix | `test_propositions.py`, `test_price_summary.py`, `test_quantities.py`, `test_verification_states.py` | provenance des prix, totaux sur le vérifié |
| Garde-fous agent | `test_guardrails_chat.py`, `test_chatbot_flows.py`, `test_conseiller_chat.py`, `test_llm_providers.py` | le chat ne peut PAS décider — testé au niveau HTTP |
| Auth / sécurité | `test_auth_users.py` (40), `test_traces.py`, `test_router.py` | pas de mot de passe en clair, registre exhaustif des routes, non-fuite de la team key |
| Persistance | `test_sqlite_repository.py` | CRUD, upsert, idempotence du seed |
| Horaires | `test_horaires.py` (61) | arithmétique ouvrée (week-ends, DST Europe/Paris) |
| Front | `ChatWidget.test.tsx` (507 l.), `brandGuard.test.tsx`, `responsive.test.tsx`, `markdown.test.tsx` | invariants agent au niveau UI, charte en statique, sécurité du markdown |

Deux propriétés remarquables pour un cours :

1. **Les tests testent des invariants, pas des fonctions.**
   Exemple : `conseiller/tests/test_guardrails_chat.py:296-371`
   démarre un vrai serveur HTTP et vérifie qu'aucun échange de chat ne
   change de statut.
2. **Le modèle LLM est scripté** (`_scripted`,
   `test_guardrails_chat.py:94-103` remplace `Agent._call_model`) :
   tests déterministes, sans réseau ni clé API.

## Mesures complètes

Ce qu'il faut pour reproduire ces chiffres :

```bash
# Totaux par zone
find server conseiller -name "*.py" -not -path "*/tests/*" | xargs wc -l | tail -1
find server/tests conseiller/tests -name "*.py" | xargs wc -l | tail -1

# Nombre de tests Python
grep -rE "^\s*(def test_|async def test_)" server/tests conseiller/tests --include="*.py" | wc -l

# Nombre de tests front
grep -rE "\b(it|test)\(" web/src --include="*.test.ts" --include="*.test.tsx" | wc -l
```

La complexité cyclomatique a été estimée avec un script AST standard
(`python3 -c` + module `ast`, une vingtaine de lignes) : 1 point par
branche de contrôle (`If`, `For`, `While`, `ExceptHandler`, `With`,
`Assert`, `IfExp`), 1 par opérande booléen supplémentaire, 1 par
compréhension. C'est l'estimation classique dite « de McCabe simplifiée » —
suffisante pour comparer des fonctions entre elles, sans prétendre
remplacer un outil formel.