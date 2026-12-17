# Indexation — cheatsheet

## Concept

Sans index, retrouver un élément parcourt tous les éléments (coût proportionnel à N). Un index est une structure annexe qui réduit la fraction parcourue, au prix d'espace mémoire ou disque et d'un coût à l'écriture.

## Cinq classes

| Classe | Structure | Requêtes servies | Coût de recherche | Exemples |
|---|---|---|---|---|
| B-tree | arbre trié | `=`, `<`, `BETWEEN`, `ORDER BY` | environ log(N) : 1 000 000 de lignes en une vingtaine de comparaisons | index par défaut de PostgreSQL |
| Hash | table de hachage | `=` uniquement | quasi constant | PostgreSQL `USING hash` |
| Inverted index | terme → liste des documents qui le contiennent | plein texte, tableaux, JSON | proportionnel à la taille des listes des termes demandés | GIN (PostgreSQL), Lucene, Elasticsearch |
| Spatial | rectangles englobants imbriqués | contenu dans une zone, voisins géographiques | environ log(N) | R-tree, GiST |
| Vector (ANN) | clusters ou graphe de voisins | plus proches voisins en grande dimension, approximatif | sous-linéaire, rappel < 100 % | IVFFlat, HNSW (pgvector) |

## Index vectoriels

Trois modes dans pgvector :

- **Exact (sans index)** : la requête est comparée à tous les vecteurs. Résultat exact, coût proportionnel à N. Acceptable jusqu'à quelques dizaines de milliers de vecteurs.
- **IVFFlat** : k-means en `lists` clusters ; une requête compare aux centroïdes, retient les `probes` plus proches, puis parcourt leurs vecteurs. Exemple : 1 000 000 de vecteurs, `lists` = 1000, `probes` = 10 → 1000 + environ 10 000 = 11 000 distances au lieu de 1 000 000.
- **HNSW** : graphe multicouche de voisins (`m` voisins par nœud). La requête descend des couches clairsemées vers la couche 0, puis explore `ef_search` candidats.

| | IVFFlat | HNSW |
|---|---|---|
| Construction | rapide, après chargement de données représentatives | plus lente |
| Mémoire | légère | plus élevée (arêtes du graphe) |
| Ajouts | centroïdes fixés : l'index se dégrade si la distribution change | insertion dans le graphe sans réentraînement |
| Réglage rappel / latence | `probes` | `ef_search` |

## Compléments

- **LSM-tree** : écritures regroupées en mémoire puis fusionnées sur disque. Adapté aux écritures massives (Cassandra, RocksDB).
- **Quantization** (PQ, scalar, binary) : compression des vecteurs, combinée à IVF ou HNSW. Nécessaire quand les vecteurs ne tiennent plus en RAM : 100 millions de vecteurs de dimension 1024 en float32 pèsent environ 400 Go.
- **Recherche hybride** : inverted index (BM25, mots exacts) plus index vectoriel (sens), scores fusionnés par RRF (Reciprocal Rank Fusion). Le vectoriel seul rate les identifiants, noms propres et références.

## Choisir

| Critère | Orientation |
|---|---|
| Petit volume, rappel exact exigé | exact, sans index |
| Égalité ou intervalle sur colonne scalaire | B-tree (hash si égalité seule) |
| Recherche par mots | inverted index |
| Vecteurs, RAM disponible, ajouts fréquents | HNSW |
| Vecteurs, RAM limitée, données chargées en bloc | IVFFlat |
| Vecteurs ne tenant pas en RAM | quantization |
| Requêtes mêlant mots exacts et sens | hybride |
