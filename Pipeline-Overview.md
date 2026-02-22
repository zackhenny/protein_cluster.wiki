# Pipeline Overview

`plm_cluster` executes eight modular stages. Each stage can be run independently or as part of the `run-all` pipeline.

---

## Pipeline Flowchart

```
proteins.faa
     │
     ▼
┌────────────────────┐
│ 1. MMseqs2 Cluster │   ──▶  01_mmseqs/
│    (mmseqs-cluster) │        subfamily_map.tsv
│                    │        subfamily_reps.faa
└────────┬───────────┘
         │
    ┌────┴─────┐
    ▼          ▼
┌─────────┐ ┌────────────┐
│ 2.Build │ │ 3. Embed   │
│ Profiles│ │   (ESM-2)  │
│ (mafft  │ │            │
│ +hhmake)│ └─────┬──────┘
└────┬────┘       │
     │       ┌────┴─────┐
     │       │ 4. KNN   │
     │       └────┬─────┘
     │            │
     ▼            ▼
┌─────────────────────────┐
│ 5. HMM-HMM Edges       │   ──▶  03_hmm_hmm_edges/
│    (candidate-gated     │        core + relaxed edges
│     hhalign)            │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 6. Merge Graphs         │   ──▶  06_family_clustering/
│    (strict + functional)│        merged_edges_*.tsv
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 7. Cluster Families     │   ──▶  06_family_clustering/
│    (Leiden)              │        subfamily_to_family_*.tsv
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 8. Map Proteins →       │   ──▶  05_domain_hits/
│    Families (mmseqs     │        protein_family_segments.tsv
│    easy-search +        │        protein_architectures.tsv
│    greedy overlap)      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 9. Write Matrices       │   ──▶  07_membership_matrices/
│    (sparse + dense +    │        *.tsv, *.mtx
│     Matrix Market)      │
└─────────────────────────┘
```

---

## Stage Descriptions

### Stage 1: MMseqs2 Subfamily Clustering

Clusters all input proteins into **subfamilies** using MMseqs2. Produces:
- `subfamily_map.tsv` — protein → subfamily assignment
- `subfamily_reps.faa` — representative sequence per subfamily
- `subfamily_stats.tsv` — cluster sizes and representative lengths

**Config section:** `mmseqs`

### Stage 2: Profile Construction

For each subfamily, builds a multiple sequence alignment (MSA) with **MAFFT** and an HMM profile with **hhmake**. This stage is **multithreaded** using `concurrent.futures.ThreadPoolExecutor`.

Produces:
- Per-subfamily `.a3m` (MSA) and `.hhm` (profile) files
- `subfamily_profile_index.tsv` — index of all profiles

**Config section:** `profiles`

### Stage 3: ESM-2 Embedding

Computes ESM-2 protein language model embeddings for subfamily representatives. Processes sequences in configurable batches with automatic GPU memory management.

Produces:
- `embeddings.npy` — embedding matrix
- `ids.txt`, `lengths.tsv`, `metadata.json`

**Config section:** `embed`

### Stage 4: KNN Candidate Edges

Computes K-nearest-neighbor edges from embeddings using cosine similarity (FAISS if available, scikit-learn fallback). Filters by minimum cosine and length ratio.

Produces:
- `embedding_knn_edges.tsv`

**Config section:** `knn`

### Stage 5: Candidate-Gated HMM-HMM Edges

Runs **hhalign** on candidate pairs identified by KNN, producing profile-profile alignments. This stage is **multithreaded**. Two edge tiers are derived:
- **Core edges** — stringent thresholds for strict families
- **Relaxed edges** — broader thresholds for functional families

**Config section:** `hmm_hmm`

### Stage 6: Graph Merge

Merges HMM-HMM edges with embedding edges into two graph modes:
- **Strict graph** — core HMM edges only
- **Functional graph** — relaxed HMM + embedding edges, combined by configurable policy

**Config section:** `graph`

### Stage 7: Family Clustering (Leiden)

Applies Leiden community detection separately to each graph, yielding:
- `famS_*` — strict families
- `famF_*` — functional families

**Config section:** `graph.leiden_resolution_*`

### Stage 8: Protein-to-Family Mapping

Aligns all input proteins against subfamily representatives using `mmseqs easy-search`. Hits are filtered by coverage and e-value, then greedily accepted with overlap control (`max_overlap_aa`). This enables **fusion-safe** mapping: one protein can belong to multiple families if it carries distinct domain segments.

Produces:
- `protein_vs_profile_hits.tsv` — all accepted hits
- `protein_family_segments.tsv` — per-segment family assignments
- `protein_architectures.tsv` — ordered architecture strings and fusion flags

**Config section:** `mapping`

### Stage 9: Membership Matrices

Writes sparse and optionally dense membership matrices and Matrix Market files.

**Config section:** `outputs`
