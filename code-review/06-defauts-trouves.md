# 06 — Les défauts trouvés

Trente constats, classés par famille et gravité. Chacun a des
références précises — une review sans référence est une opinion. La
gravité est notée pour **ce projet de cours** : plusieurs points seraient
bloquants en production mais sont des choix pédagogiques assumés ici.

## Famille A — Bugs réels à corriger (bloquants en review)

### F-01 — `OpenRouterError` définie deux fois — `conseiller/agent.py:92` et `:250`

```python
class OpenRouterError(LLMError):        # l.92 — « Backward-compatible alias »
    ...
class OpenRouterError(Exception):      # l.250 — écrase la première définition
    def __init__(self, message, status=502):
```

La seconde définition écrase la première silencieusement : l'alias
documenté de `llm.py` est mort. Le code fonctionne par accident (les
attributs coïncident), mais la hiérarchie d'exceptions est mensongère.
**Correction** : supprimer la classe de `:250` et utiliser `LLMError`
(ou laisser l'alias seul).

### F-02 — Coquille `conseiler_trace` — `conseiller/agent.py:581`

```python
ctrace = trace.get("conseiler_trace") or trace.get("conseiller_trace") or {}
```

La clé lue en premier n'existe pas ; le fallback sauve le comportement.
Un `or` de rattrapage masque un typo au lieu de le corriger. C'est le
type même du bug que les tests n'attrapent que par chance — ici ils ne
l'attrapent pas. **Correction** : supprimer la première lecture.

### F-03 — `conseiller/db.py` est du code mort, avec schéma SQL dupliqué

`db.py` (6 782 octets) n'est importé nulle part (vérifié : aucun
`import db`). Son schéma SQL est copié à l'identique dans
`sqlite_repository.py:14-49` (vs `db.py:23-58`) : deux copies du même
`CREATE TABLE` qui vont dériver à la prochaine migration.
**Correction** : supprimer `db.py`. Cas d'école : « ne gardez pas
l'ancienne couche après une refactorisation ».

### F-04 — `fix2.py` à la racine du dépôt

Script one-shot de patch de test, avec chemin Windows en dur
(`C:\Users\HP ZBOOK\DETOUR\...`, `fix2.py:2`). N'a rien à faire
versionné. **Correction** : supprimer (et le `fix.mjs` voisin mérite
la même question).

## Famille B — Duplication qui dérive (les deux `httpd/`)

`server/httpd/` et `conseiller/httpd/` sont des copies qui ont divergé.

### F-05 — `Content-Length` invalide : 400 d'un côté, 500 de l'autre

`server/httpd/handler.py:83-86` répond **400** si `Content-Length` est
invalide ; `conseiller/httpd/handler.py:109` fait `int(...)` sans garde
→ `ValueError` → 500 + traceback dans les logs. Même cause, deux effets.

### F-06 — Les sessions existent en deux implémentations

`conseiller/httpd/sessions.py` (token opaque + Lock) contre
`server/state.py:60-90` (sessions dashboard expirantes 30 min) : deux
solutions différentes au même problème, sans croisement des
apprises.

### F-07 — Bornes JSON incohérentes : 50 Ko contre 10 Ko

`conseiller/httpd/handler.py:110` (50 Ko) contre
`server/httpd/handler.py:87` (10 Ko), sans justification documentée.

**Leçon B** : copier du code pour démarrer un second service est
raisonnable ; ne pas consigner ce qui doit rester identique ne l'est
pas. Une review doit demander : « qu'est-ce qui est partagé par
accident, et qu'est-ce qui est partagé volontairement ? »

## Famille C — Sécurité : assumé pour un cours, à corriger en prod

### F-08 — Sessions en mémoire, sans TTL

`conseiller/httpd/sessions.py:20-33` : un redémarrage du portail
déconnecte tout le monde ; aucune session n'expire d'elle-même.
Acceptable en cours, disqualifiant avec plusieurs instances en prod.

### F-09 — Éviction des sessions par `clear()` : un DoS applicatif trivial

```python
if len(self._sessions) > SESSION_MAX:     # sessions.py:30 (60 000)
    self._sessions.clear()
```

Un attaquant qui crée 60 001 sessions déconnecte **tous** les
utilisateurs connectés. Une éviction LRU ou par âge serait moins
brutale. Bon exercice : quel test prouverait ce défaut ?

### F-10 — États OAuth sans expiration

`conseiller/routes/auth.py:29` stocke un `ts` dans l'état mais ne le
vérifie jamais ; `EtatsOAuth.pop` (`:32-34`) ne purge rien. Les états
s'accumulent et restent rejouables tant qu'ils ne sont pas consommés.
(Le PKCE lui-même est correct — voir
[05-points-forts.md](05-points-forts.md).)

### F-11 — Aucun rate-limiting sur les logins

`/api/login` (`routes/auth.py:56-67`) et `/api/login-conseiller`
(`:82-95`) ne limitent pas les tentatives : brute force possible.
PBKDF2 à 260 000 itérations protège le stockage, pas l'endpoint.

### F-12 — Mots de passe à 6 caractères minimum

`conseiller/users.py:57-59`. Faible ; à 8+ avec vérification de
classe de caractères en prod.

### F-13 — `email_verified` non contrôlé, liaison automatique sur e-mail

Le callback OAuth (`routes/auth.py:158-162`) ne vérifie pas que
Google a validé l'e-mail, et `creer_ou_lier_google` (`users.py:112-129`)
lie automatiquement un compte local existant sur simple correspondance
d'e-mail. Résultat possible : takeover de compte par e-mail non
vérifié. **C'est le point sécurité le plus sérieux du projet** —
mais il suppose un Google malveillant ou compromis, et le projet de
cours n'a pas d'utilisateurs réels.

### F-14 — Cookie de session sans `Secure` côté portail

`conseiller/httpd/handler.py:122-124` : assumé en HTTP local, mais
incohérent avec `server/httpd/handler.py:106` qui l'ajoute sur TLS.

### F-15 — Token `/metrics` accepté en query string

`routes/meta.py:55` : le token peut passer en paramètre d'URL — il
fuit alors dans les journaux d'accès et les referers. Le Bearer est
prévu (`:56-59`) ; l'URL devrait être refusée. Et si `METRICS_TOKEN`
est vide, `/metrics` est public (`:53-54`) — documenté
(`README.md:95`) mais à confirmer comme intentionnel.

### F-16 — Une route API inconnue renvoie 401, pas 404

Le middleware (`handler.py:143-146`) tourne **avant** la résolution
de route : une route `/api/…` inexistante échoue d'abord sur
l'autorisation. Comportement défendable (ne pas confirmer l'existence
des routes), mais il devrait être **tranché et documenté**, pas subi.

## Famille D — Dette d'architecture backend (à débattre, pas urgent)

### F-17 — Les gardes dupliquent la logique de propriété

`gardes.py:16` importe `propositions` (la plomberie importe le métier)
et réimplémente `_proprietaire` / `_proprietaire_proposition`
(`:27-39`) déjà présentes dans les stores (`store.py:504-524`,
`propositions.py:333-340`). Deux versions de « appartient-il au
voyageur ? » qui peuvent diverger — la pire des duplications, celle
des invariants.

### F-18 — Le double contrôle de rôle est appliqué inégalement

La convention « chaque handler revalide »
(`httpd/request.py:45-62`) est respectée dans
`routes/demandes.py:23, 71, 85, 101`... sauf `GET /api/demandes/{id}`
(`routes/demandes.py:34-38`) qui n'a que le middleware ; et
`routes/propositions.py:28-38` a sa propre logique à trois branches.
Trois styles pour un invariant.

### F-19 — Write amplification : `save()` réécrit tout à chaque mutation

`store.py:435-438` et `propositions.py:291-294` réécrivent
l'intégralité des données à chaque changement, alors que le
Repository a un `save_demande` par enregistrement
(`sqlite_repository.py:83-93`). Correct pour un TP, prohibitif à
l'échelle.

### F-20 — Persistance éclatée : JSON contre SQLite

Les utilisateurs sont en JSON (`users.json`, `app.py:104`) alors que
demandes et propositions sont en SQLite (`app.py:111-114`) : deux
fichiers d'état, deux formats, deux écritures atomiques différentes.

## Famille E — Front

### F-21 — Composants surdimensionnés, plusieurs composants par fichier

`ProposalReview.tsx` (472 lignes, 4 composants), `RequestFile.tsx`
(383 lignes, 4), `TravelRequestForm.tsx` (360 lignes, **12
`useState`** `:34-44`), `ParametresCompte.tsx` (**15 `useState`**
`:13-26`), `AdvisorChatFrame.tsx` (**16 props** `:9-26`). Débat :
le multi-composants par fichier est-il du pragmatisme ou de la dette ?

### F-22 — Libellés de statut triplés, et divergents

`STATUTS` recréé dans `MesDemandes.tsx:7-14` **et**
`DemandeDetail.tsx:7-14` alors que `lib/format.ts:3-11` expose déjà
`STATUT_LABELS` — et les valeurs divergent (« propose » =
« Proposition en préparation » contre « Proposée »). Trois sources
de vérité, dont deux fausses. **Le meilleur exercice de review du
front** : quel diff corrige ça, et comment empêcher la récidive ?

### F-23 — Dépendance et composants morts

`recharts` (`web/package.json:28`) n'est importé **nulle part** dans
`web/src` (vérifié) ; `DataTable.tsx` et `StatusBadge.tsx` non plus.
Le `README.md:59` mentionne encore « Header, Sidebar, StatsCard,
DataTable » qui n'existent pas. **Correction** : retirer la
dépendance, supprimer ou brancher les composants, corriger la doc.

### F-24 — Couleurs hex hors design tokens

`CompteLayout.tsx:20-42`, `MesDemandes.tsx:46-124`,
`DemandeDetail.tsx:45-128`, `ParametresCompte.tsx:106-249`,
`PropositionCard.tsx:67-72` : des hex bruts (`#f7fafd`, `#0b2447`,
`#38bdb8`...) contournent la palette `@theme` (`index.css:8-17`) —
pourtant testée par `brandGuard.test.tsx:37-39`. Incohérence interne
du projet avec sa propre charte.

### F-25 — IDs DOM codés en dur dans des composants réutilisables

`AdvisorChatFrame.tsx:117-127` (`id="chat-input"`, `id="chat-error"`),
`TravelRequestForm.tsx:95`, `Login.tsx:67, 152-246` : risque de
collision d'ID. Le projet utilise déjà `useId()` ailleurs
(`ReasonForm.tsx:27`, `ProposalReview.tsx:247`) — appliquer partout.

### F-26 — Modale sans piège de focus ni fermeture Escape

`TravelRequestForm.tsx:91-101` : `role="dialog" aria-modal="true"`
mais focus non piégé, pas d'Escape, focus initial non déplacé.
Le meilleur cas d'école accessibilité du dépôt (voir
[03-fichiers-cles.md](03-fichiers-cles.md) §13).

### F-27 — Le pattern fetch copié-collé ~10 fois, aucun ErrorBoundary

Le trio `loading` + `error` + flag `cancelled` est réécrit dans
`MesDemandes.tsx:21-37`, `DemandeDetail.tsx:22-39`,
`MesPropositions.tsx:12-28`, `PropositionDetail.tsx:45-69`,
`EspaceConseiller.tsx:42-60`, `ParametresCompte.tsx:28-48`,
`AdvisorAvailability.tsx:15-28`, `RequestFile.tsx:57-77`,
`useSession.ts:24-35` — candidat évident à un hook `useApi`. Et aucun
`ErrorBoundary` ni `React.lazy` dans `src/` : une erreur de rendu
plante tout le SPA, tout le front tient dans un seul bundle.

### F-28 — Fragilités du client HTTP front

`api.ts:23` : `JSON.parse` sans garde (un 200 non-JSON jette un
`SyntaxError` brut) ; `:22` : `return {} as T` (le cast ment) ;
`:70, 92, 102, 112` : corps POST en `Record<string, unknown>` — le
typage du domaine s'arrête à la frontière d'écriture.

### F-29 — `window.location.pathname` hors cycle React

`ChatWidget.tsx:23-24` au lieu de `useLocation()` : non réactif au
changement de route. Les tests contournent déjà le problème
(`ChatWidget.test.tsx:92`).

## Famille F — Documentation

### F-30 — La documentation a dérivé du code

`README.md:101` et `AGENT.md:50` annoncent **485** tests côté
`conseiller/`, il y en a **608** (+ `README.md:59-60` liste des
composants fictifs — cf. F-23). Les chiffres de test ne devraient pas
vivre dans un README sans moyen de les régénérer. (C'est exactement le
genre de drift que ce dossier a vérifié avant de publier ses propres
chiffres — voir [02-metriques.md](02-metriques.md).)

## Comment prioriser

| Si le projet... | Corriger en premier |
|---|---|
| reste un projet de cours | F-01 à F-04 (bugs), F-22, F-23 (sources de vérité), F-30 (doc) |
| part en production interne | + F-09, F-10, F-11, F-13, F-15 (sécurité), F-19, F-20 (persistance) |
| sert de référence pédagogique | tout F, mais en commençant la séance par F-05-F-07 (la duplication qui dérive est la leçon la plus transférable) |

La conclusion honnête : **aucun défaut de la famille A n'était un
bug d'exécution** — le projet marche. Ce sont des défauts de
*maintenabilité* et de *véracité* (code mort, docs fausses, alias
écrasés). C'est le cas de la plupart des défauts trouvés dans les
reviews réelles, et c'est pour ça qu'une review vaut de l'argent :
elle trouve ce que les tests ne peuvent pas voir.