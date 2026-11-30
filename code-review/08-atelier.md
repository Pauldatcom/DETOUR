# 08 — Atelier : trouve le bug

Huit exercices, par difficulté croissante, **tous basés sur de vrais
défauts du projet** (références dans
[06-defauts-trouves.md](06-defauts-trouves.md)). Format : 10 à 20
minutes par exercice en binôme, restitution en commun.

Mode d'emploi : les corrigés sont en fin de document — ne les
distribuez qu'après la recherche. Les extraits sont courts : les
participants doivent ouvrir les fichiers.

## Exercice 1 — La classe fantôme (niveau : découverte)

Ouvrez `conseiller/agent.py` et cherchez `class OpenRouterError`.

**Questions** :

1. Combien de définitions de cette classe existent dans le fichier ?
2. Laquelle gagne à l'import, et pourquoi ne produit-ce pas d'erreur ?
3. Le docstring de la première dit « Backward-compatible alias for
   LLMError » — l'alias tient-il sa promesse ?
4. Quel test écrire pour empêcher une récidive ? (Difficile : quel
   outil détecte une classe écrasée ? Un linter — `ruff F811` par
   exemple — mais le projet est stdlib only : que recommander ?)

## Exercice 2 — Le `or` de trop (niveau : découverte)

Dans `conseiller/agent.py:581` :

```python
ctrace = trace.get("conseiler_trace") or trace.get("conseiller_trace") or {}
```

**Questions** :

1. Laquelle des deux clés est la bonne ? (Cherchez qui écrit la trace
   — grep `conseiller_trace` dans le dépôt.)
2. Pourquoi le bug est-il invisible dans les tests ? Que faudrait-il
   qu'il arrive pour le révéler ?
3. Règle générale : un `or` en fallback est-il un rattrapage sain
   (tolérance d'entrée) ou un masque de bug (véracité) ? Donnez un
   exemple de chaque dans ce projet. (Indice : comparez avec
   `_normaliser_champ` de `store.py:188`.)

## Exercice 3 — Le mort et son double (niveau : découverte)

**Questions** :

1. Ouvrez `conseiller/db.py`. Qui l'importe ? (Commande :
   `grep -rn "import db\|from db" --include="*.py" server conseiller | grep -v tests`.)
2. Comparez `db.py:23-58` et `conseiller/sqlite_repository.py:14-49`.
   Que s'est-il passé historiquement, selon vous ?
3. La règle « jamais deux sources de vérité » s'applique-t-elle au
   code mort ? Que dit `AGENT.md` de la contribution qui aurait dû
   supprimer ce fichier ?

## Exercice 4 — La dépendance qui pèse (niveau : intermédiaire)

**Questions** :

1. `web/package.json:28` liste `recharts`. Comptez ses imports dans
   `web/src` (grep `recharts web/src`) puis dans le lockfile. Que
   coûte une dépendance non utilisée — installation, CI, audit
   sécurité (`pnpm audit`), image Docker ?
2. Même question pour `web/src/components/DataTable.tsx` et
   `StatusBadge.tsx` : qui les importe ? (Le README du dépôt les
   mentionne encore — pourquoi la doc ment-elle ?)
3. Écrivez le diff de correction : que supprime-t-on, que met-on à
   jour en plus du code (README, AGENT.md, lockfile) ?

## Exercice 5 — Trois libellés divergent (niveau : intermédiaire)

Le statut `propose` d'une demande est libellé différemment selon
l'endroit du front.

1. Trouvez les trois endroits : grep `Propos` dans `web/src`
   (piste : `lib/format.ts:3-11`, `pages/MesDemandes.tsx:7-14`,
   `pages/DemandeDetail.tsx:7-14`).
2. Décrivez la divergence exacte de libellé.
3. Proposez le diff : une seule source de vérité. Où doit-elle
   vivre, et comment empêcher la récidive (test ? lint ? revue de
   code ?) ?

## Exercice 6 — 60 000 sessions et puis s'en va (niveau : intermédiaire, sécurité)

`conseiller/httpd/sessions.py:28-33` :

```python
def creer(self, role, user_id="", email="", nom=""):
    token = secrets.token_hex(24)
    with self._lock:
        if len(self._sessions) > SESSION_MAX:
            self._sessions.clear()
        self._sessions[token] = {...}
    return token
```

**Questions** :

1. Que se passe-t-il côté utilisateurs légitimes quand
   `len(self._sessions)` dépasse `SESSION_MAX` (valeur : `utils.py`,
   cherchez) ?
2. Décrivez l'attaque : combien de requêtes, quel effet, quel
   prérequis ?
3. Écrivez le test qui échouerait sur l'implémentation actuelle
   (indication : remplir `SessionManager._sessions` au-delà de la
   limite, vérifier qu'une session valide reste utilisable).
4. Proposez une éviction moins destructive (par âge ? LRU ?) et
   discutez de son coût. C'est un projet de cours : quelle gravité
   pour ce contexte ?

## Exercice 7 — Deux serveurs, deux vérités (niveau : confirmé)

Envoyez un `Content-Length: abc` avec un corps JSON aux deux
serveurs.

1. Que répond `server/` (regardez `server/httpd/handler.py:83-86`) ?
2. Que répond `conseiller/` (regardez
   `conseiller/httpd/handler.py:105-118`) ? Vérifiez en exécutant :
   `curl -X POST http://127.0.0.1:8766/api/login -H "Content-Length: abc"` —
   que voie-t-on dans les logs ?
3. Où sont les autres divergences entre les deux `httpd/` ?
   (Indice : bornes JSON, sessions — la liste est dans
   [06-defauts-trouves.md](06-defauts-trouves.md), famille B.)
4. Débat de fond : quelle stratégie pour du code partagé entre deux
   services — package commun, copie documentée, ou refonte ? Dans
   ce projet (stdlib only, deux apps), que recommandez-vous ?

## Exercice 8 — La modale qui laisse filer le focus (niveau : confirmé, accessibilité)

Ouvrez `web/src/components/landing/TravelRequestForm.tsx:91-101`.

1. Listez ce que la modale déclare (`role="dialog"`,
   `aria-modal="true"`) et ce qu'elle ne fait PAS (piège de focus ?
   Escape ? focus initial ? ordre de tabulation ?). Testez en
   exécutant l'app.
2. Qui est pénalisé, concrètement, et dans quel scénario d'usage ?
   (Clavier seul, lecteur d'écran, navigation depuis la modale
   arrière-plan...)
3. Écrivez la correction minimale : quelles ~15 lignes manquent ?
   (Indications : `useRef` sur le conteneur, écouteur `keydown`
   Escape, déplacer le focus au montage, le rendre à la fermeture.)
4. Vérifiez l'existant : que dit `web/src/pages/Login.tsx:71-73`
   (`skip to main`) sur l'attention du projet à l'accessibilité ?
   Pourquoi la modale a-t-elle été laissée de côté, à votre avis ?

## Corrigés

### Exercice 1 — F-01 : `OpenRouterError` ×2

Deux définitions : `agent.py:92` (`LLMError`, alias documenté) et
`agent.py:250` (`Exception` + `status=502`). La **seconde écrase la
première** : Python exécute les `class` dans l'ordre, sans avertissement.
L'alias ne tient pas sa promesse : ce n'est pas une sous-classe de
`LLMError`. Le code marche parce que les attributs utilisés
(`message`, `status`) coïcident. Correction : supprimer `:250-253`,
utiliser `LLMError` ou l'alias seul. Prévention : un linter (F811
« redefinition of unused name ») le détecte ; en stdlib only, une
habitude de revue suffit — c'est exactement l'exercice que vous
venez de faire.

### Exercice 2 — F-02 : coquille `conseiler_trace`

La clé écrite par les producteurs de la trace est
`conseiller_trace` (l.581 lit la coquille `conseiler_trace` en
premier — le commentire de la ligne même dit `# Track search
lifecycle in conseiller_trace`). Le fallback `or` rend le
comportement correct : la coquille ne lit que `None`... **sauf** si
un jour une trace porte réellement la clé fautive — alors deux
sources divergent sans erreur. Le bug est invisible dans les tests
parce que le fallback masque le symptôme : les tests vérifient le
comportement (trace remplie), pas le chemin. Distinction utile : le
fallback de `_normaliser_champ` est sain (tolérer des formats
d'entrée valides), celui-ci est un masque (une seule écriture
existe). Correction : une seule lecture.

### Exercice 3 — F-03 : `db.py` mort

Personne n'importe `db.py` (la commande ne retourne que des bruits
de page). Le schéma SQL est dupliqué à l'identique entre
`db.py:23-58` et `sqlite_repository.py:14-49` : la couche a été
refactorée en pattern Repository (interface `repository.py` + impl
`sqlite_repository.py`), l'ancienne couche est restée. Toute
migration future des tables doit être écrite deux fois — ou pire,
une seule fois, dans la mauvaise copie. Correction : `git rm
conseiller/db.py`. Leçon : la refactorisation n'est pas finie
quand le nouveau code marche, elle est finie quand l'ancien est
supprimé.

### Exercice 4 — F-23 : `recharts` et composants morts

`recharts` : zéro import dans `web/src`, une entrée de
`package.json` et ~1800 lignes de lockfile (avec une branche 2.x
dépréciée). Coût réel : installation CI, `pnpm audit` qui audite du
vide, sécurité, temps de build. `DataTable.tsx` / `StatusBadge.tsx`
: auto-références seuls. La doc les mentionne (`README.md:59`)
parce qu'elle décrit le projet d'avant. Diff de correction :
retirer la ligne du `package.json` + `pnpm install` (lockfile),
supprimer les deux composants, corriger README + AGENT.md. Leçon :
une review vérifie aussi ce que le projet **prétend** être.

### Exercice 5 — F-22 : libellés divergents

Trois sources : `format.ts:3-11` (`STATUT_LABELS`), réimplémenté dans
`MesDemandes.tsx:7-14` et `DemandeDetail.tsx:7-14`. La divergence :
le statut `propose` est libellé « Proposition en préparation » d'un
côté, « Proposée » de l'autre — l'utilisateur voit deux vocabulaires
pour le même état. Correction : importer `STATUT_LABELS` partout,
supprimer les copies. Anti-récidive : difficile par test (les
libellés sont éparpillés) ; ici la revue de code + un grep dans la
CI (« libellés de statut uniquement dans format.ts ») est la
réponse pragmatique.

### Exercice 6 — F-09 : éviction par `clear()`

`SESSION_MAX = 60_000` (`utils.py`, importé ligne 8 de
`sessions.py`). Au-delà, `clear()` détruit **toutes** les sessions
d'un coup, y compris celles des utilisateurs légitimes connectés.
L'attaque : 60 001 créations de session (une requête = un token —
pas de limite de rate), et tout le monde est déconnecté : DoS
applicatif trivial. Test qui échoue : remplir `_sessions` au-delà de
60 000, appeler `creer`, vérifier qu'une session créée avant reste
valide — échoue aujourd'hui. Correction : itérer sur les sessions
les plus anciennes (le dictionnaire Python conserve l'ordre
d'insertion), en supprimer un lot. Gravité en contexte de cours :
faible (pas d'utilisateurs réels) — mais c'est **le** défaut à
montrer pour enseigner qu'une « simple garde mémoire » peut être un
outil d'attaque.

### Exercice 7 — F-05, F-07 : deux serveurs, deux comportements

Côté `server/` : `Content-Length` non numérique → **400 Bad Request**
(`server/httpd/handler.py:83-86`). Côté `conseiller/` :
`int(content_length)` nu (`conseiller/httpd/handler.py:109`) →
`ValueError` → **500** + traceback complet dans les logs. Les deux
autres divergences : bornes JSON (50 Ko contre 10 Ko, F-07) et
sessions (`httpd/sessions.py` contre `server/state.py:60-90`, F-06).
Débat : en stdlib only, un paquet partagé n'est pas simple (pas de
setup interne d'import) ; la copie documentée avec un test de parité
(des lignes qui doivent rester identiques) est une position
défendable — à condition de l'écrire quelque part, ce qui n'est pas
fait. C'est la conclusion de la famille B : **le problème n'est pas
la duplication, c'est la duplication non documentée**.

### Exercice 8 — F-26 : la modale incomplète

La modale déclare `role="dialog"` `aria-modal="true"` mais : pas de
piège de focus (Tab sort de la modale vers la page arrière-plan),
pas d'Escape, focus non déplacé à l'ouverture, non restitué à la
fermeture. Pénalisés : utilisateur clavier (focus perdu dans du
contenu caché), lecteur d'écran (`aria-modal` annonce une
interaction qui n'est pas réelle), tout utilisateur pressé (Esc est
le réflexe). Correction minimale : `ref` sur le panneau, `useEffect`
au montage → `ref.current.focus()`, écouteur `keydown` sur Escape →
fermeture, restitution du focus au déclencheur. Le projet a par
ailleurs une vraie culture accessibilité (skip-links
`Login.tsx:71-73`, `role="alert"` partout, `prefers-reduced-motion`)
— la modale est le reste, pas la règle : typique du défaut qui
survit parce que « ça marche à la souris ».

## Grille de restitution (animateur)

| Exercice | Défaut | Compétence visée |
|---|---|---|
| 1 | F-01 | lire un fichier entier, pas un extrait |
| 2 | F-02 | distinguer tolérance saine et masque de bug |
| 3 | F-03 | repérer le dead code et la refactor inachevée |
| 4 | F-23 | auditer dépendances et documentation |
| 5 | F-22 | traquer la source de vérité dupliquée |
| 6 | F-09 | penser l'implémentation comme surface d'attaque |
| 7 | F-05/F-07 | détecter la duplication qui dérive |
| 8 | F-26 | review accessibilité au-delà du « ça marche » |

Si un binôme finit en avance : demandez-lui d'écrire la review du
correctif de son exercice — un diff de correction se reviewe
exactement comme un diff de fonctionnalité.