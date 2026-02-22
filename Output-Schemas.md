# Output Schemas

All outputs are organized under the `--results_root` directory (default: `results/`).

---

## Directory Layout

```
results/
├── 01_mmseqs/
├── 02_profiles/
├── 03_hmm_hmm_edges/
├── 04_embeddings/
├── 05_domain_hits/
├── 06_family_clustering/
├── 07_membership_matrices/
├── manifests/
└── logs/
```

---

## `01_mmseqs/` — Subfamily Clustering

| File | Description |
|------|-------------|
| `subfamily_map.tsv` | Protein → subfamily assignment. Columns: `protein_id`, `subfamily_id`, `is_rep` |
| `subfamily_reps.faa` | FASTA of subfamily representatives (renamed to `subfam_NNNNNN`) |
| `subfamily_stats.tsv` | Per-subfamily statistics. Columns: `subfamily_id`, `n_members`, `rep_protein_id`, `rep_length_aa` |
| `clusters.tsv` | Raw MMseqs2 cluster TSV |
| `subfamily_reps_raw.faa` | Raw representative FASTA (original IDs) |

---

## `02_profiles/` — HMM Profiles

| File | Description |
|------|-------------|
| `subfamily_profile_index.tsv` | Index of all built profiles. Columns: `subfamily_id`, `hhm_path`, `msa_path`, `n_members_used`, `build_tool`, `build_params_json` |
| `subfam_NNNNNN.faa` | Input FASTA for each subfamily |
| `subfam_NNNNNN.a3m` | MAFFT alignment |
| `subfam_NNNNNN.hhm` | HHmake profile |

---

## `03_hmm_hmm_edges/` — Profile-Profile Comparisons

| File | Description |
|------|-------------|
| `hmm_hmm_edges_raw.tsv` | All raw HHalign results. Columns: `q_subfamily_id`, `t_subfamily_id`, `prob`, `evalue`, `bits`, `qcov`, `tcov`, `aln_len`, `pident`, `tool`, `run_id` |
| `hmm_hmm_edges_core.tsv` | Filtered core (strict) edges with `edge_weight` and `source` |
| `hmm_hmm_edges_relaxed.tsv` | Filtered relaxed (functional) edges |
| `subfam_X__subfam_Y.hhr` | Individual HHalign result files |

---

## `04_embeddings/` — ESM-2 Embeddings

| File | Description |
|------|-------------|
| `embeddings.npy` | NumPy matrix of shape `(n_subfamilies, embedding_dim)` |
| `ids.txt` | Subfamily IDs in row order |
| `lengths.tsv` | Representative lengths. Columns: `subfamily_id`, `rep_length_aa` |
| `metadata.json` | Model name, weights path, pooling, dimensions |
| `embedding_knn_edges.tsv` | KNN edges. Columns: `q_subfamily_id`, `t_subfamily_id`, `cosine`, `q_len`, `t_len`, `len_ratio`, `pass_len_ratio` |

---

## `05_domain_hits/` — Protein-to-Family Mapping

| File | Description |
|------|-------------|
| `protein_vs_profile_hits.tsv` | All accepted profile hits with coordinates. Columns: `protein_id`, `profile_id`, `subfamily_id`, `family_id`, `start_aa`, `end_aa`, `prob`, `evalue`, `profile_cov`, `protein_cov`, `aln_len`, `tool`, `hit_rank`, `run_id` |
| `protein_family_segments.tsv` | Per-segment family assignments. Columns: `protein_id`, `family_id`, `family_mode`, `segment_start_aa`, `segment_end_aa`, `best_subfamily_id`, `support_score`, `support_tool`, `profile_cov`, `segment_len` |
| `protein_architectures.tsv` | Architecture strings. Columns: `protein_id`, `architecture`, `n_segments`, `total_covered_aa`, `coverage_fraction`, `is_fusion` |
| `mmseqs_search/` | Intermediate `mmseqs easy-search` files |

---

## `06_family_clustering/` — Family Definitions

| File | Description |
|------|-------------|
| `merged_edges_strict.tsv` | Strict graph edges. Columns: `qid`, `tid`, `weight`, `source` |
| `merged_edges_functional.tsv` | Functional graph edges. Columns: `qid`, `tid`, `weight`, `source`, `hmm_weight`, `emb_weight` |
| `subfamily_to_family_strict.tsv` | Subfamily → strict family. Columns: `subfamily_id`, `family_id`, `method`, `method_params_json`, `notes` |
| `subfamily_to_family_functional.tsv` | Subfamily → functional family |
| `subfamily_to_family.tsv` | Backward-compatible alias (copy of strict) |
| `family_stats_strict.tsv` | Per-family statistics (strict) |
| `family_stats_functional.tsv` | Per-family statistics (functional) |

---

## `07_membership_matrices/` — Membership Matrices

| File | Description |
|------|-------------|
| `subfamily_x_protein_sparse.tsv` | Sparse subfamily × protein matrix |
| `family_strict_x_protein_sparse.tsv` | Sparse strict-family × protein matrix |
| `family_functional_x_protein_sparse.tsv` | Sparse functional-family × protein matrix |
| `*_dense.tsv` | Dense versions (written if below `write_dense_threshold`) |
| `*.mtx` | Matrix Market format files |
| `*_rows.txt` / `*_cols.txt` | Row and column labels for `.mtx` files |

---

## `manifests/` — Reproducibility

| File | Description |
|------|-------------|
| `run_manifest.json` | Full provenance record: parameters, tool paths/versions, git commit, input SHA256 checksums, Python library versions |

---

## `logs/` — Pipeline Logs

| File | Description |
|------|-------------|
| `<command>.log` | Timestamped log of all commands and outputs for the executed CLI command |
