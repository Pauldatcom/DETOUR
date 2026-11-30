# 07 — La méthode : comment conduire une code review

Ce document décrit la méthode qui a produit les documents 01 à 06 —
et que vous pouvez réutiliser sur n'importe quel projet. Une review
n'est pas une lecture : c'est une enquête avec un protocole.

## Les trois temporalités d'une review

1. **Review de projet** (ce dossier) : comprendre un codebase entier.
   Outils : métriques, cartographie, lecture de fichiers clés.
2. **Review de diff** (la review quotidienne) : juger un changement.
   Outils : lecture du patch, du contexte, des tests associés.
3. **Review d'audit** : chercher une classe de défauts précise
   (sécurité, perfs). Outils : checklists spécialisées.

Le projet DÉTOUR illustre surtout la 1, mais la 2 est la compétence
quotidienne — les deux partagent les mêmes réflexes.

## Protocole de la review de projet (ce qui a été fait ici)

### Étape 1 — Poser le décor avant de lire

Lire `README.md`, `AGENT.md`, `CONTRIBUTING.md`, la CI. Questions :
le projet est-il celui qu'il prétend être ? (Ici : stdlib only
— vérifié, aucune dépendance Python. Deux apps jumelles — vérifié,
avec divergence.)

### Étape 2 — Mesurer avant d'opiner

Tailles de fichiers, fonctions les plus longues, complexité
cyclomatique approximative, nombre de tests. Les métriques ne
trouvent pas les bugs : elles **ordonnent la lecture**.
(`store.py` et `agent.py` en tête → ce sont eux qu'on ouvre d'abord.
Voir [02-metriques.md](02-metriques.md).)

Règle : **toute affirmation chiffrée d'une review doit être
reproductible** — donner la commande qui la produit.

### Étape 3 — Suivre un flux de bout en bout

Prendre un cas d'usage réel et le suivre de l'entrée à la sortie :
ici, `PATCH /api/demandes/{id}/statut` — du navigateur au `UPDATE`
SQLite (flux détaillé dans
[01-architecture.md](01-architecture.md)). On lit du code vivant,
pas du code inventorié.

### Étape 4 — Chercher les invariants, puis leurs gardiens

Un invariant est une propriété qui doit toujours être vraie. Ici :
« l'agent ne décide jamais », « un prix affiché est sourcé », « une
demande enregistrée est exploitable ». Pour chacun : **qui le
défend, et est-il testé ?** Les fonctions complexes sont presque
toujours des gardiens d'invariants — c'est pour ça que la complexité
de `valider_demande` est acceptable (voir
[04-zoom-complexite.md](04-zoom-complexite.md)).

### Étape 5 — Chasser les défauts par famille

Duplication (F-05 à F-07), dead code (F-03, F-23), dérive de
documentation (F-30), sécurité (F-08 à F-16). On ne « lit en
cherchant tout » : on fait des passes.

### Étape 6 — Écrire avec des références

Chaque constat : fichier + ligne + gravité + correction proposée.
Une review sans référence est une opinion.

## Protocole de la review de diff (la review quotidienne)

1. **Lire le titre et l'issue d'abord.** Le diff répond-il à la
   question posée ? (`feat(agent): LLM provider abstraction…` —
   dans ce dépôt, chaque commit référence son issue.)
2. **Passer en revue les tests du diff en premier.** Les tests
   décrivent l'intention ; le code est-il fidèle à cette intention ?
3. **Lire le diff deux fois** : une fois pour comprendre, une fois
   pour juger.
4. **Ouvrir le contexte autour du diff** — jamais de review dans la
   fenêtre du patch seul : les 30 lignes au-dessus et le fichier
   entier si besoin. (C'est comme ça qu'on repère un `db.py` mort ou
   une classe écrasée — F-03, F-01.)
5. **Se demander : que ferait ce code avec des entrées hostiles ?**
   Un id d'un autre voyageur, un JSON malformé, un `Content-Length`
   menteur (F-05), une session expirée (F-08).
6. **Formuler chaque retour** : constat, référence, risque, correction
   proposée — et **le niveau de gravité** (bloquant / à débattre /
   nit). « Renomme `conseiler_trace` » est un bloquant ;
   « 12 `useState`, as-tu considéré un reducer ? » est un à-débattre ;
   « cette phrase manque une virgule » est un nit.
7. **Approuver signifie : je serais prêt à débugger ce code à 3 h du
   matin.**

## La checklist (version imprimable)

### Sécurité
- [ ] Entrées validées côté serveur, même si le front valide aussi ?
- [ ] Ids et permissions vérifiés côté serveur (jamais pris au client) ?
- [ ] Secrets dans les variables d'environnement, jamais dans le code,
      les logs, les traces ?
- [ ] Comparaisons de secrets en temps constant ?
- [ ] Messages d'erreur sans fuite d'information interne ?

### Invariants et états
- [ ] Les transitions d'état passent-elles par la machine déclarée ?
- [ ] L'invariant métier a-t-il un test dédié ?
- [ ] L'agent/le modèle peut-il faire ce que le code interdit ?

### Erreurs
- [ ] Le chemin d'échec est-il défini (et pas juste « ça n'arrivera
      pas ») ?
- [ ] La ressource est-elle fermée/nettoyée en cas d'erreur ?
- [ ] « Ne jamais simuler un succès » : l'erreur remonte-t-elle ?

### Lisibilité et dette
- [ ] Duplication : copié où, avec quelle intention de divergence ?
- [ ] Code mort : ce qui n'est plus importé, est-il supprimé ?
- [ ] Documentation : les chiffres énoncés sont-ils encore vrais ?
- [ ] Convention du projet respectée (ici : français UI, anglais
      code, stdlib only) ?

### Tests
- [ ] Chaque règle du diff a-t-elle son test (y compris négatif) ?
- [ ] Les tests sont-ils déterministes (pas de réseau, pas de flake) ?

## Les pièges de la review

1. **Le style avant la substance.** La virgule mal placée est un
   nit ; la session déconnectée en masse est un bloquant. Traiter
   les nits en dernier, en vrac.
2. **L'autorité du ton.** « Pourquoi pas un reducer ici ? » vaut
   mieux que « il faut un reducer ». Le ou la commiteuse a du
   contexte que vous n'avez pas.
3. **La review sans exécution.** Lancer les tests, faire tourner le
   serveur : ici, `python3 -m unittest discover -s conseiller/tests`
   prend une minute — une review qui ne les lance pas n'a pas fini
   son travail. (La CI du projet les lance aussi —
   `.github/workflows/test.yml`.)
4. **Le bikeshed.** Le débat sur le nom d'une variable ne doit pas
   consommer plus d'énergie que le débat sur un invariant.
5. **Approuver pour être sympa.** Une approval est une signature.
   Sur `main` protégée (le cas de ce dépôt), elle engage la branche.

## Ce que la review de ce dossier a vérifié avant de publier

Transparence sur la méthode appliquée à elle-même :

- Chaque chiffre repris par script (`grep`/`wc`) sur le dépôt réel.
- Chaque référence `fichier:ligne` citée relue dans l'éditeur —
  y compris celles reprises de rapports d'exploration automatiques,
  car un agent qui hallucine une ligne est un agent de plus à
  reviewer.
- Les défauts majeurs (F-01, F-02, F-03, F-23) re-vérifiés par
  `grep` : la double définition, la coquille, l'absence d'import de
  `db`, l'absence d'import de `recharts`.

C'est ça, faire une review : vérifier, citer, prioriser — et
 appliquer la même exigence à ses propres conclusions.