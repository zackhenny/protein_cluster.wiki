# Configuration Reference

All pipeline behavior is controlled via a YAML configuration file. Any key not specified in the user config falls back to built-in defaults.

Pass the config file with `--config`:
```bash
plm_cluster run-all --config my_config.yaml ...
```

---

## `tools` — External Binary Paths

Leave empty to auto-detect from `$PATH`.

| Key | Default | Description |
|-----|---------|-------------|
| `mmseqs_path` | `""` | Path to `mmseqs` binary |
| `hhmake_path` | `""` | Path to `hhmake` binary |
| `hhsearch_path` | `""` | Path to `hhsearch` binary |
| `hhalign_path` | `""` | Path to `hhalign` binary |
| `mafft_path` | `""` | Path to `mafft` binary |
| `mcl_path` | `""` | Path to `mcl` binary (optional) |

---

## `mmseqs` — Subfamily Clustering

| Key | Default | Description |
|-----|---------|-------------|
| `mode` | `linclust` | Clustering mode (`linclust`, `cluster`, `easy-cluster`) |
| `min_seq_id` | `0.6` | Minimum sequence identity for clustering |
| `coverage` | `0.8` | Minimum alignment coverage |
| `cov_mode` | `1` | Coverage mode (0=bidirectional, 1=target, 2=query) |
| `evalue` | `1e-3` | E-value threshold |
| `sensitivity` | `7.5` | Sensitivity (only for non-linclust modes; some builds reject `-s` for linclust) |
| `threads` | `8` | Number of threads (also used for profile building and HMM edge parallelization) |
| `tmpdir` | `tmp/mmseqs` | Temporary directory for MMseqs2 |

---

## `profiles` — Profile Construction

| Key | Default | Description |
|-----|---------|-------------|
| `max_members_per_subfamily` | `256` | Maximum sequences per subfamily MSA |

---

## `hmm_hmm` — HMM-HMM Edge Thresholds

| Key | Default | Description |
|-----|---------|-------------|
| `topN` | `200` | Max candidate edges per subfamily from KNN |
| **Core (strict) thresholds** | | |
| `mincov_core` | `0.70` | Minimum bidirectional coverage |
| `min_prob_core` | `90.0` | Minimum HHalign probability |
| `max_evalue_core` | `1e-5` | Maximum E-value |
| `min_aln_len_core` | `120` | Minimum aligned columns |
| **Relaxed (functional) thresholds** | | |
| `mincov_relaxed` | `0.60` | Minimum bidirectional coverage |
| `min_prob_relaxed` | `80.0` | Minimum HHalign probability |
| `max_evalue_relaxed` | `1e-3` | Maximum E-value |
| `min_aln_len_relaxed` | `80` | Minimum aligned columns |

---

## `embed` — ESM-2 Embedding

| Key | Default | Description |
|-----|---------|-------------|
| `esm_model_name` | `esm2_t33_650M_UR50D` | ESM model identifier (for metadata only) |
| `pooling` | `mean` | Pooling strategy (per-residue mean) |
| `long_seq_policy` | `truncate` | What to do with sequences exceeding `max_len` |
| `max_len` | `2048` | Maximum sequence length before truncation |
| `batch_size` | `4` | Sequences per GPU batch |

---

## `knn` — K-Nearest-Neighbor Edges

| Key | Default | Description |
|-----|---------|-------------|
| `k` | `100` | Number of nearest neighbors |
| `min_cosine` | `0.35` | Minimum cosine similarity to retain an edge |
| `min_len_ratio` | `0.5` | Minimum query/target length ratio |
| `max_len_ratio` | `2.0` | Maximum query/target length ratio |

---

## `graph` — Graph Merge and Clustering

| Key | Default | Description |
|-----|---------|-------------|
| `edge_weight_policy` | `downweight_embeddings` | How to combine HMM and embedding edges. Options: `strict`, `union`, `gated`, `downweight_embeddings` |
| `w_hmm` | `1.0` | Weight for HMM edges (used with `downweight_embeddings`) |
| `w_emb` | `0.35` | Weight for embedding edges (used with `downweight_embeddings`) |
| `weak_hmm_threshold` | `0.2` | Minimum HMM weight required for `gated` policy |
| `leiden_resolution_strict` | `0.7` | Leiden resolution for strict families |
| `leiden_resolution_functional` | `1.0` | Leiden resolution for functional families |
| `seed` | `42` | Random seed for Leiden |

---

## `mapping` — Protein-to-Family Assignment

| Key | Default | Description |
|-----|---------|-------------|
| `search_mode` | `family_reps` | Search strategy |
| `profile_cov_min` | `0.70` | Minimum profile coverage to retain a hit |
| `min_prob` | `90.0` | Minimum probability (reserved for future HH-based mapping) |
| `max_evalue` | `1e-5` | Maximum E-value for mmseqs search hits |
| `min_segment_len` | `120` | Minimum segment length |
| `max_overlap_aa` | `30` | Maximum allowed overlap (aa) between accepted segments |

---

## `outputs` — Output Options

| Key | Default | Description |
|-----|---------|-------------|
| `write_dense_threshold` | `2000000` | Maximum matrix cells before skipping dense output |
| `write_matrix_market` | `true` | Whether to write Matrix Market (`.mtx`) files |

---

## Example Config File

```yaml
seed: 42
tools:
  mmseqs_path: ""
  hhmake_path: ""
  hhalign_path: ""
  mafft_path: ""

mmseqs:
  mode: linclust
  min_seq_id: 0.6
  coverage: 0.8
  threads: 16
  tmpdir: tmp/mmseqs

embed:
  batch_size: 4
  max_len: 2048

graph:
  edge_weight_policy: downweight_embeddings
  leiden_resolution_strict: 0.7
  leiden_resolution_functional: 1.0
```
