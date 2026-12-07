# FAISS Semantic Search – Theory Answers

## Q1. Difference between `IndexFlatL2` and `IndexFlatIP`

- **`IndexFlatL2`** performs exact search using squared Euclidean (L2) distance. A smaller distance means vectors are closer.
- **`IndexFlatIP`** performs exact search using inner product. A larger score means a stronger match.

Use `IndexFlatL2` when Euclidean distance is appropriate. Use `IndexFlatIP` when inner product is appropriate. If vectors are L2-normalized, inner product equals cosine similarity, so `IndexFlatIP` is commonly used for cosine-similarity search.

This assignment uses normalized vectors with `IndexFlatL2`. Its squared L2 distance gives the same ranking as cosine similarity: lower distance corresponds to higher cosine similarity.

## Q2. Why normalize embeddings for cosine similarity?

Cosine similarity measures the angle between vectors, not their magnitude:

`cosine_similarity(A, B) = (A · B) / (||A|| × ||B||)`

L2 normalization makes each non-zero vector have length 1. Then:
- The inner product equals cosine similarity.
- Squared L2 distance equals `2 - 2 × cosine_similarity`.
- Ranking by smallest normalized L2 distance is equivalent to ranking by largest cosine similarity.

Both stored embeddings and the query embedding must be normalized consistently.

## Q3. What does approximate nearest-neighbour (ANN) mean, and why is it acceptable?

**Clarification:** FAISS supports both exact and approximate search. The `IndexFlatL2` index used in this assignment performs **exact** search by comparing the query with every stored vector. It is not an ANN index.

Other FAISS index types, including IVF and graph-based indexes, can perform approximate nearest-neighbour search. Approximate means they aim to find very close neighbours without guaranteeing that every returned result is the mathematically exact nearest neighbour.

This can be acceptable for very large datasets because it can reduce search time and resource use. The trade-off is a small possibility of missing the exact nearest result in exchange for faster retrieval. This trade-off can be measured using recall and latency.

