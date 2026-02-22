# plm_cluster Wiki

**`plm_cluster`** is a reproducible, annotation-independent, fusion-safe protein clustering pipeline for large-scale datasets.

It combines:
- **MMseqs2** subfamily clustering
- **HH-suite** profile construction and multithreaded HMM-HMM comparisons
- **ESM-2** protein language model embeddings on subfamily representatives
- **Leiden** graph clustering (strict + functional modes)
- **MMseqs search**–based segment mapping for fusion-aware protein-to-family assignment

---

## Core Concepts

| Term | Definition |
|------|-----------|
| **Subfamily** | MMseqs2 cluster of highly similar proteins |
| **Strict Family (Mode A)** | Core-domain identity group from high-confidence HMM-HMM edges |
| **Functional Family (Mode B)** | Broader neighborhood using relaxed HMM + embedding evidence |
| **Architecture** | Ordered family-segment composition of a full-length protein (e.g. `famS_000001\|famS_000005`) |

This two-level model prevents fusion proteins from falsely merging unrelated core-domain families.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Pipeline-Overview]] | High-level overview of each pipeline stage |
| [[Algorithm-Background]] | Scientific rationale and design decisions |
| [[Installation]] | Conda, pip, container, and HPC setup |
| [[Configuration-Reference]] | All YAML config keys with defaults and descriptions |
| [[CLI-Workflow]] | Step-by-step CLI commands for `run-all` and individual steps |
| [[Output-Schemas]] | Description of every output file and directory |
| [[Troubleshooting]] | Common issues and fixes |

---

## Quick Start

```bash
# 1. Create the conda environment
conda env create -f envs/plm_cluster.yaml

# 2. Install into the env (HPC-safe)
bash scripts/install_in_conda_env.sh plm_cluster . test,embed

# 3. Run the full pipeline
plm_cluster run-all \
  --proteins_fasta example_data/toy_proteins.faa \
  --weights_path /path/to/esm2_t33_650M_UR50D.pt \
  --config docs/config.template.yaml \
  --results_root results
```
