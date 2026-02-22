# Algorithm Background and Design Rationale

## Why Annotation-Independent?

Traditional protein family databases (Pfam, TIGRFAM) rely on curated models. `plm_cluster` provides **de novo** family definitions from a user's own dataset, making it suitable for:
- Metagenomic datasets with novel protein families
- Non-model organisms where curated databases are sparse
- Large-scale comparative genomics where automation is required

---

## Why a Two-Level Model?

A single clustering over full-length proteins conflates two distinct biological signals:

1. **Core homology signal** — shared evolutionary domain identity
2. **Architecture signal** — domain combinations in multi-domain / fusion proteins

Fusion proteins can bridge unrelated core groups if architecture is used directly in clustering. To prevent this, `plm_cluster` separates:

| Level | Description | Identifier |
|-------|------------|-----------|
| Subfamily | Fine-grained MMseqs2 sequence cluster | `subfam_000000` |
| Strict Family | HMM-HMM core-domain similarity cluster | `famS_000000` |
| Functional Family | Broader HMM + embedding cluster | `famF_000000` |
| Architecture | Ordered family segments per protein | `famS_000001\|famS_000005` |

---

## Stage-by-Stage Method Background

### 1. MMseqs2 Subfamilies

MMseqs2 provides fast approximate clustering over all input proteins. This stage:
- Groups proteins at a configurable sequence identity threshold (default 60%)
- Selects a representative per subfamily
- Reduces downstream compute by operating on representatives only

### 2. Profile Construction (MAFFT + HH-suite)

For each subfamily:
- Build a multiple sequence alignment (`.a3m`) with MAFFT
- Build a profile HMM (`.hhm`) with `hhmake`

**Why profiles?** Profile-profile comparison is much more sensitive than pairwise sequence comparison for detecting remote homologs.

**Performance**: This step uses multithreaded execution (`ThreadPoolExecutor`) to parallelize the per-subfamily MAFFT + hhmake calls.

### 3. Candidate-Gated HMM-HMM Edges

Naive all-vs-all profile comparisons scale as O(N²) for N subfamilies. The pipeline uses embedding-derived **KNN candidate pairs** to limit comparisons, then runs `hhalign` on those pairs only.

Raw edges include:
- `prob` — HHalign probability
- `evalue` — E-value
- `aln_len` — aligned columns
- `qcov` / `tcov` — query and target coverage

Two edge sets are derived from the raw data:

| Edge Tier | Coverage Gate | Probability Gate | Alignment Length |
|-----------|-------------|-----------------|-----------------|
| **Core** (strict) | ≥ 0.70 | ≥ 90.0 (or evalue ≤ 1e-5) | ≥ 120 |
| **Relaxed** (functional) | ≥ 0.60 | ≥ 80.0 (or evalue ≤ 1e-3) | ≥ 80 |

Edge weight formula:
```
edge_weight = (prob / 100) × min(qcov, tcov)
```

**Performance**: HMM-HMM alignments are parallelized with `ThreadPoolExecutor`.

### 4. ESM-2 Embeddings on Representatives

Embeddings are computed on subfamily representatives (not all proteins) for scalability:
- **Model**: ESM-2 (650M parameter model by default)
- **Pooling**: Per-residue mean pooling
- **Long sequences**: Configurable truncation policy
- **Offline**: Requires explicit local weights path (no silent downloads)
- **Batching**: Configurable batch size with automatic GPU memory management

These embeddings supply both:
1. High-recall **candidate neighbors** for gating HMM-HMM comparisons
2. Optional **functional graph edges** for broader family neighborhoods

### 5. Graph Merge and Clustering

Two graph modes are produced:

| Graph | Edges Included | Resolution |
|-------|---------------|-----------|
| **Strict** | Core HMM edges only | 0.7 (default) |
| **Functional** | Relaxed HMM + embedding edges | 1.0 (default) |

Edge weight policies for the functional graph:
- `strict` — ignore embedding edges entirely
- `union` — take max of HMM and embedding weights
- `gated` — require weak HMM support for embedding edges
- `downweight_embeddings` — weighted sum: `w_hmm × hmm + w_emb × emb` (default)

**Leiden clustering** is applied separately to each graph, producing `famS_*` and `famF_*` families.

### 6. Fusion-Safe Protein Mapping

Family definition occurs at the subfamily/core level. Full-length proteins are then mapped back using `mmseqs easy-search` against subfamily representatives:

1. Align all proteins against subfamily representatives
2. Filter hits by coverage (`profile_cov_min`) and E-value (`max_evalue`)
3. Sort by E-value (best first) per protein
4. Greedily accept non-overlapping segments (configurable `max_overlap_aa`)
5. Assign each segment to its corresponding strict/functional family

This allows a single protein to belong to **multiple families** when it carries distinct domain segments, and produces:
- Per-hit coordinate rows
- Family segments per protein
- Architecture strings (e.g., `famS_000001|famS_000005`)
- Fusion flags (`is_fusion = 1` when multiple segments exist)

---

## Strict vs Functional Interpretation

| Mode | Best For |
|------|---------|
| **Strict families** | Evolutionary core-domain identity; conservative homology groups |
| **Functional families** | Neighborhood analyses; broad function transfer hypotheses; exploratory graph mining |
