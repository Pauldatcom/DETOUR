# 04 — Zoom sur les fonctions les plus complexes

Cinq fonctions concentrent la complexité du projet. Pour chacune :
ce qu'elle fait, pourquoi elle est si complexe, si c'est justifié, et
ce qu'on proposerait en review. Les extraits sont courts — ouvrez les
fichiers.

## 1. `verifier_acces` — `conseiller/httpd/gardes.py:42` (cplx ≈ 52)

**Ce qu'elle fait** : unique point d'autorisation de tout `/api/*`.
Reçoit la méthode HTTP, le chemin, la session ; décide
public/voyageur/conseiller/propriétaire/404/401.

**Pourquoi 52** : c'est un **arbre de décision plat** — une dizaine
de `if path == ...` et de regex dans une seule fonction. Pas de
boucle infernale : une énumération de règles.

**Est-ce justifié ?** En partie. Centraliser l'autorisation est une
excellente idée (un seul endroit à auditer). Mais :

- La logique de **propriété** (`_proprietaire`, `:27-39`) duplique les
  stores (`store.py:504-524`) → risque de dérive.
- Les règles par méthode + regex + rôles se lisent mal : la complexité
  est de la **complexité d'expression**, pas d'algorithme.

**Ce qu'on proposerait en review** (discutable, à débattre) : une
table de règles déclaratives — liste `(méthode, regex, rôle, propriétaire?)`
— parcourue par une boucle unique. La complexité resterait, mais
passerait de « cachée dans des if imbriqués » à « visible dans des
données ». Chaque règle serait testable nommément. (Attention : c'est
une réécriture — coût réel, à réserver à un moment calme du projet.)

## 2. `chat_conseiller` — `conseiller/agent.py:500` (cplx ≈ 32, 101 lignes)

**Ce qu'elle fait** : la boucle de chat de l'**assistant conseiller** :
envoie l'historique au modèle, exécute ses tool calls (recherche en
lecture seule), trace, gère les erreurs fournisseur, forme la réponse.

**Pourquoi 32** : trois dimensions entrelacées :

1. La boucle d'outils (bornée à `MAX_TOOL_ITERATIONS`, `utils.py:20`) ;
2. La traduction des erreurs fournisseur en messages pour le modèle
   (`agent.py:20-44` : 401/403 ≠ 404 ≠ 409 ≠ injoignable) ;
3. Le remplissage de la trace (`conseiller_trace`, `search_performed`,
   `data_returned`...).

**Est-ce justifié ?** Oui pour les dimensions 1 et 2 (c'est le cœur du
contrat « le modèle propose, le programme valide »). La dimension 3
(trace) est un candidat à l'extraction : une fonction
`_enricher_trace(trace, outcome)` isolée retirerait un bloc entier de
branches de `chat_conseiller`.

**Point de vigilance trouvé par la review** : à `agent.py:581`, la clé
de trace est lue avec une coquille (`conseiler_trace`) rattrapée par
un fallback. Le comportement est correct de chance, pas de conception
— détail dans [08-atelier.md](08-atelier.md), exercice 2.

## 3. `_normaliser_champ` — `conseiller/store.py:188` (cplx ≈ 32, 51 lignes)

**Ce qu'elle fait** : normalise UNE paire (clé, valeur) envoyée par le
voyageur : casse, espaces, dates, budgets, enums... avant validation.

**Pourquoi 32** : un `if` par type de champ (dates, budget, ville,
dates flexibles...), avec les variantes de formats acceptées en
entrée (famille de formats, espaces insécables, majuscules...).

**Est-ce justifié ?** Totalement. C'est de la **normalisation
d'entrées utilisateur** : le code doit être tolérant en entrée (le
voyageur écrit « lyon », « LYON », « Lyon ») et strict en sortie.
La complexité est proportionnelle au nombre de formats acceptés —
c'est le métier.

**Ce qu'on regarde en review** : la cohérence avec
`valider_demande` (`store.py:307`) — normaliser puis valider, dans
cet ordre, une seule fois ; et le test qui couvre chaque variante
(`tests/test_conseiller.py`).

## 4. `construire_donnees_v2` — `conseiller/versions.py:68` (cplx ≈ 30, 75 lignes)

**Ce qu'elle fait** : construit la vue « v2 » d'une demande/proposition
depuis les données v1 — le format canonique que lisent le front et les
tests.

**Pourquoi 30** : autant de champs que de transformations, avec des
défauts, des nullable, et des champs optionnels conditionnels.

**Est-ce justifié ?** Oui, avec une réserve. Le projet assume une
version v2 de ses données (structure « published » du contrat) ; la
complexité de `construire_donnees_v2` est la carte de ce contrat. La
réserve : ce genre de fonction « vue dérivée » mériterait un **test de
propriété** (round-trip v1 → v2) plutôt qu'un test par champ.

## 5. `valider_demande` — `conseiller/store.py:307` (cplx ≈ 29, 100 lignes)

**Ce qu'elle fait** : valide les données d'une demande de voyage au
moment de la création : présence, formats, plages, cohérence des
dates, budget, enum du type de voyage.

**Pourquoi 29** : une validation par champ, chaque règle renvoyant
son message d'erreur utilisateur en français — d'où le volume.

**Est-ce justifié ?** Oui — c'est la fonction qui défend l'invariant
« une demande enregistrée est exploitable par un conseiller ». En
review, trois questions à se poser devant ce type de fonction :

1. **Couverture** : chaque règle a-t-elle son test négatif ? (Oui côté
   projet : `tests/test_conseiller.py` couvre champ par champ.)
2. **Fuites de message** : les messages d'erreur révèlent-ils des
   données sensibles ? (Non : ils citent le champ fautif, pas le
   contenu.)
3. **Double emploi** : la validation back est-elle doublée côté front ?
   (`TravelRequestForm.tsx` valide les dates `:54-58` — mais le front
   est contournable, la seule qui compte est ici.)

## Bilan : que faire de ces fonctions ?

| Fonction | Verdict review | Action |
|---|---|---|
| `verifier_acces` (52) | Complexe par **expression** | Discuter d'une réécriture en table de règles — pas urgent, coût réel |
| `chat_conseiller` (32) | Complexe par **responsabilités entrelacées** | Extraire la gestion de trace ; garder la boucle et la traduction d'erreurs |
| `_normaliser_champ` (32) | Complexité **nécessaire** (tolérance d'entrée) | Rien — vérifier la couverture de tests |
| `construire_donnees_v2` (30) | Complexité **cartographique** (contrat v2) | Envie d'un test de propriété round-trip |
| `valider_demande` (29) | Complexité **défensive** (invariant) | Rien — modèle du genre |

Leçons à retenir pour vos propres reviews :

1. **La complexité cyclomatique ne dit pas si le code est mauvais.**
   Elle dit où regarder. `_normaliser_champ` à 32 est sain ;
   `verifier_acces` à 52 est une dette d'expression.
2. **Cherchez ce que la complexité protège.** Ici, elle protège des
   invariants (validation, autorisation, garde-fous d'agent) — c'est
   de la bonne complexité, dense mais localisée, testée.
3. **Exigez des fonctions complexes des tests nommés.** Le projet les a
   (`test_conseiller.py`, `test_horaires.py`) : c'est ce qui rend
   ces 30+ acceptables. Une fonction complexe sans test dédié serait
   un refus de review.