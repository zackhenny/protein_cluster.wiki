# CLI Workflow

## End-to-End Execution

The simplest way to run the full pipeline:

```bash
plm_cluster run-all \
  --proteins_fasta proteins.faa \
  --weights_path /path/to/esm2_t33_650M_UR50D.pt \
  --config my_config.yaml \
  --results_root results
```

This executes all eight stages sequentially and writes results to the `results/` directory.

---

## Stepwise Execution

Each stage can also be run independently for debugging, resuming from a checkpoint, or running on different compute resources (e.g., GPU for embedding, CPU for everything else).

### 1. Subfamily Clustering

```bash
plm_cluster mmseqs-cluster \
  --proteins_fasta proteins.faa \
  --outdir results/01_mmseqs \
  --config my_config.yaml
```

### 2. Build Subfamily Profiles

```bash
plm_cluster build-profiles \
  --proteins_fasta proteins.faa \
  --subfamily_map results/01_mmseqs/subfamily_map.tsv \
  --outdir results/02_profiles \
  --config my_config.yaml
```

### 3. Embed Subfamily Representatives

```bash
plm_cluster embed \
  --reps_fasta results/01_mmseqs/subfamily_reps.faa \
  --weights_path /path/to/esm2.pt \
  --outdir results/04_embeddings \
  --config my_config.yaml
```

### 4. Compute KNN Candidate Edges

```bash
plm_cluster knn \
  --embeddings results/04_embeddings/embeddings.npy \
  --ids results/04_embeddings/ids.txt \
  --lengths results/04_embeddings/lengths.tsv \
  --out_tsv results/04_embeddings/embedding_knn_edges.tsv \
  --config my_config.yaml
```

### 5. Compute HMM-HMM Edges

```bash
plm_cluster hmm-hmm-edges \
  --profile_index results/02_profiles/subfamily_profile_index.tsv \
  --candidate_edges results/04_embeddings/embedding_knn_edges.tsv \
  --outdir results/03_hmm_hmm_edges \
  --config my_config.yaml
```

### 6. Merge Graphs

```bash
plm_cluster merge-graph \
  --hmm_core results/03_hmm_hmm_edges/hmm_hmm_edges_core.tsv \
  --hmm_relaxed results/03_hmm_hmm_edges/hmm_hmm_edges_relaxed.tsv \
  --embedding_edges results/04_embeddings/embedding_knn_edges.tsv \
  --outdir results/06_family_clustering \
  --config my_config.yaml
```

### 7. Cluster Families

```bash
plm_cluster cluster-families \
  --merged_edges_strict results/06_family_clustering/merged_edges_strict.tsv \
  --merged_edges_functional results/06_family_clustering/merged_edges_functional.tsv \
  --subfamily_map results/01_mmseqs/subfamily_map.tsv \
  --outdir results/06_family_clustering \
  --config my_config.yaml
```

### 8. Map Proteins to Families

```bash
plm_cluster map-proteins-to-families \
  --proteins_fasta proteins.faa \
  --subfamily_to_family_strict results/06_family_clustering/subfamily_to_family_strict.tsv \
  --subfamily_to_family_functional results/06_family_clustering/subfamily_to_family_functional.tsv \
  --subfamily_map results/01_mmseqs/subfamily_map.tsv \
  --outdir results/05_domain_hits \
  --config my_config.yaml
```

### 9. Write Membership Matrices

```bash
plm_cluster write-matrices \
  --subfamily_map results/01_mmseqs/subfamily_map.tsv \
  --protein_family_segments results/05_domain_hits/protein_family_segments.tsv \
  --outdir results/07_membership_matrices \
  --config my_config.yaml
```

---

## Common Arguments

| Argument | Description |
|----------|-------------|
| `--config` | Path to YAML config file (optional; uses built-in defaults if omitted) |
| `--results_root` | Root directory for all outputs (default: `results`) |
| `--proteins_fasta` | Input protein FASTA file |
| `--weights_path` | Path to local ESM-2 model weights |

---

## Backward-Compatible Aliases

| Alias | Resolves To |
|-------|------------|
| `plm_cluster cluster` | `cluster-families` |
| `plm_cluster map-proteins` | `map-proteins-to-families` |

---

## SLURM Examples

Example SLURM submission scripts are provided in `scripts/slurm/`:

```bash
ls scripts/slurm/
```

These provide templates for:
- CPU-only stages (clustering, profiling, graph work)
- GPU stages (embedding)
- Multi-node workflows
