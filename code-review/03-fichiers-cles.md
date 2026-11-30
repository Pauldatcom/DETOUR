# 03 — Les fichiers clés à ouvrir en review

Quinze fichiers, par ordre d'ouverture recommandé. Pour chacun :
le rôle, puis **quoi regarder** — les questions que la lecture doit
susciter. Tous ces fichiers sont du vrai code du projet, et non des
exemples écrits pour le cours.

## Backend — 8 fichiers

### 1. `conseiller/httpd/gardes.py` (108 lignes) — le meilleur point d'entrée

**Rôle** : tout le modèle d'autorisation du portail en un seul
fichier : routes publiques (`:20-24`), règles par rôle, contrôle de
propriété.

**Quoi regarder** :

- La fonction `verifier_acces` (`:42-108`) : 52 de complexité, 67
  lignes. Qui autorise quoi ? La lisibilité des règles vous
  paraît-elle évidente en 5 minutes ?
- La duplication de la logique de propriétaire (`_proprietaire`,
  `_proprietaire_proposition`, `:27-39`) alors que les stores ont déjà
  la leur (`store.py:504-524`, `propositions.py:333-340`) — deux
  versions de « appartient-il au voyageur ? » qui peuvent dériver.
- L'import de `propositions` (`:16`) : la plomberie importe le métier.
  Acceptable ? Inévitable ?

### 2. `conseiller/store.py` (877 lignes) — le cœur métier

**Rôle** : le `DemandStore` — validation, qualification, transitions
de statut, journal, réponse conseiller.

**Quoi regarder** :

- `valider_demande` (`:307-407`) : 100 lignes de validation. Cherchez
  le champ qui manque (indice : que se passe-t-il pour un email
  malformé ?).
- La machine à états : `_qualifier` (`:261-283`) et l'application des
  `TRANSITIONS_DEMANDE` (`:824-844`). Pourquoi « repondue » est
  interdit par simple changement de statut (`:831-834`) ?
- Le journal append-only `_journaliser` (`:69-88`) : trace-t-il assez
  pour rejouer une décision ?
- `save()` (`:435-438`) réécrit TOUTES les demandes à chaque
  mutation : cohérent avec `Repository.save_demande` par enregistrement
  (`sqlite_repository.py:83-93`) ? Non — laquelle des deux vues est
  la bonne ?

### 3. `conseiller/agent.py` (846 lignes) — le sujet le plus riche

**Rôle** : l'agent conversationnel : prompts système, définitions
d'outils, boucle de tool-calling, génération de proposition, garde-fous.

**Quoi regarder** :

- `DECISION_ARGS` (`:81-89`) puis le filtre (`:734-749`) : les
  arguments de décision sont retirés AVANT exécution. Cherchez ce qui
  arrive à un id envoyé par le modèle (`:747-748`).
- **Deux défauts authentiques à trouver en lecture** (corrigés dans
  [08-atelier.md](08-atelier.md)) : une classe définie deux fois
  (`:92` et `:250`) et une coquille de clé de trace (`:581`).
- `_execute_tool` (`:716`) : la plus longue fonction du projet (132
  lignes). Que feriez-vous pour la découper ?
- Les prompts système (`:103-133`, `:256-341`) : du français dans les
  docstrings ? Non — vérifiez la convention (`AGENT.md:92` : anglais
  pour le code, français pour l'UI).

### 4. `conseiller/propositions.py` (571 lignes) — la provenance des prix

**Rôle** : le `PropositionStore` : CRUD, statuts, alignement sur le
serveur, décisions conseiller, v2.

**Quoi regarder** :

- La ligne « vérifiée » = prix + dispo + source + horodatage
  (`:69-80`) et le statut « manquant » (`:31-33`).
- `aligner_sur_serveur` (`:177-228`) : réaligne les lignes sur le
  catalogue **sans jamais inventer de prix**. Comment le code
  s'y prend-il ?
- Les quantités : calculées par le programme (`:247-263`), pas par le
  modèle. Pourquoi est-ce essentiel ?
- `decider` (`:374-426`) et `enregistrer_decision` (`:464`) : le refus
  de l'acteur « agent » (`:388-392`).

### 5. `conseiller/routes/auth.py` (180 lignes) — toute l'authentification

**Rôle** : session, login voyageur, inscription, login conseiller,
OAuth Google **PKCE**.

**Quoi regarder** :

- `compare_digest` à chaque comparaison de secret (`:86`).
- PKCE S256 (`:106-119`) : le verifier est-il bien gardé ? Le state
  (`:110`, consommé par `pop` `:132`) à usage unique ?
- Ce qui manque : expiration des états OAuth (`EtatsOAuth` `:19-34`,
  `ts` stocké mais jamais vérifié — voir
  [06-defauts-trouves.md](06-defauts-trouves.md) F-10), et
  `email_verified` non contrôlé dans le callback (`:158-162`).
- Le login conseiller (`:82-95`) : une clé d'équipe + un prénom —
  lequel des deux « signe » les propositions ?

### 6. `conseiller/users.py` (218 lignes) — les mots de passe

**Rôle** : comptes voyageurs, hachage PBKDF2, liaison Google.

**Quoi regarder** :

- Le sel : aléatoire **par compte** (`:71`), jamais global.
- La comparaison : `hmac.compare_digest` (`:96`), jamais `==`.
- L'écriture atomique : fichier temporaire puis `os.replace`
  (`:38-45`) — pourquoi pas un simple `open(..., "w")` ?
- La politique de mots de passe : 6 caractères minimum (`:57-59`).
  Suffisant ? (Non — mais c'est un projet de cours.)

### 7. `conseiller/httpd/handler.py` (168 lignes) + `router.py` (58 lignes) — la plomberie

**Rôle** : dispatch, cookies, bornage du corps JSON, fallback SPA,
gestion d'erreurs centralisée.

**Quoi regarder** :

- La lecture JSON bornée (`:108-118`, 50 Ko) : et si
  `Content-Length` ment ? Comparez avec `server/httpd/handler.py:83-86`
  qui, lui, répond 400. Deux applications, deux comportements.
- Les cookies de session (`:120-125`) : `HttpOnly; SameSite=Strict`.
  Pas de `Secure` — pourquoi ? (HTTP local — voir F-14.)
- Le fallback SPA (`:149-156`) : toute route GET inconnue sert
  `index.html`. Quelles routes API échappent au fallback ?

### 8. `server/state.py` (268 lignes) — l'API fournisseur simulée

**Rôle** : l'état fictif : catalogue, disponibilité, options,
réservations, incidents du formateur.

**Quoi regarder** :

- Le calcul des places : capacité − options actives − réservées
  (`:106-117`) — un invariant simple, bien nommé.
- La double clé de réservation : `X-Team-Key` + `X-Approval-Key`
  humaine (`:97-100`) avec identité du valideur (`:199-201`).
- Les sessions dashboard expirantes (30 min, `:60-90`).

## Front — 7 fichiers

### 9. `web/src/App.tsx` (143 lignes) — le routage

**Quoi regarder** : toutes les routes au même endroit ; les gardes
inline (`:87-101`, `:104-112`, `:128-137`) ; le fallback silencieux de
`/api/config` avec valeurs par défaut en dur (`:40-43`) — que
contient-il ? ; le prop drilling qui suit depuis `useSession`
(`hooks/useSession.ts`).

### 10. `web/src/lib/api.ts` (163 lignes) — la seule frontière HTTP

**Quoi regarder** :

- `request<T>()` (`:15-29`) : `credentials: "include"`, `JSON.parse`
  non gardé (`:23` — un 200 non-JSON jette un `SyntaxError` brut),
  `return {} as T` (`:22`) : le mensonge du cast.
- ~30 endpoints (`:31-163`) : comparez avec la table des routes du
  `README.md:63-95` — chaque endpoint du front doit exister côté
  Python.

### 11. `web/src/components/conseiller/workspace/ProposalReview.tsx` (472 lignes)

**Quoi regarder** : 4 composants dans un fichier (`ProposalReview`
`:67`, `EditForm` `:238`, `ChangeLine` `:329`, `History` `:442`) ;
les décisions keep/replace/drop par prestation ; `aria-pressed`
(`:198`, `:390`). Débat : faut-il éclater le fichier ?

### 12. `web/src/components/conseiller/workspace/RequestFile.tsx` (383 lignes)

**Quoi regarder** : l'orchestration `Promise.all` (`:35-44`) ; la
discriminated union `PendingChange` (`:22-24`) ; les 4
sous-composants ; `role="alert"` sur les erreurs (`:114-171`). C'est
le mieux placé pour raconter le flux « l'agent prépare, le conseiller
décide ».

### 13. `web/src/components/landing/TravelRequestForm.tsx` (360 lignes)

**Quoi regarder** : la modale — `role="dialog" aria-modal="true"`
(`:93-95`) **sans piège de focus ni fermeture Escape** (`:91-101`) :
le meilleur cas d'école accessibilité du projet ; les 12 `useState`
(`:34-44`) ; la machine d'état locale (`:6`).

### 14. `web/src/hooks/useChat.ts` (148 lignes) + `ChatWidget.tsx` (54) + `ChatPage.tsx` (103)

**Quoi regarder** : la même logique de conversation dans deux surfaces
(widget flottant, page dédiée) sans duplication ; le point faible
`window.location.pathname` hors React (`ChatWidget.tsx:23-24`) au lieu
de `useLocation()` ; la restauration de la requête en attente après
rechargement (`useChat.ts:64-83`).

### 15. `web/src/lib/verification.ts` (91 lignes) + `components/traveler/PriceVerification.tsx` (228 lignes)

**Quoi regarder** : `etatTarifVoyageur` (`verification.ts:55-86`)
décide si un prix peut être affiché — jamais sans date de lecture
valide ; les 5 états rendus en phrases datées (« Prix vérifié ce
matin à 9 h 40 ») ; la même machine partagée avec l'espace conseiller.
Exemple remarquable de **règle métier explicite et testable**.

## Bonus (si le temps le permet)

- `conseiller/traces.py` (96 lignes) — l'expurgation des secrets des
  traces d'agent (`:15-41`), et son test `tests/test_traces.py`.
- `conseiller/llm.py` (260 lignes) — l'adapter OpenAI ↔ Anthropic
  (`:122-214`) : deux fournisseurs, un seul appel.
- `web/src/lib/markdown.tsx` (166 lignes) — le markdown rendu en nœuds
  React, zéro `dangerouslySetInnerHTML` (liens `http(s)` uniquement,
  `:41-56`).
- `conseiller/tests/test_guardrails_chat.py` — montrer qu'un
  invariant (pas de décision via le chat) se teste.