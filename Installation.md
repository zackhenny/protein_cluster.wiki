# Installation

## Requirements

### External Binaries (required at runtime)

| Tool | Purpose |
|------|---------|
| `mmseqs` | Subfamily clustering + protein-to-family search |
| `hhmake` | Profile HMM construction |
| `hhalign` | Profile-profile alignment |
| `mafft` | Multiple sequence alignment |

### Optional Binaries

| Tool | Purpose |
|------|---------|
| `mcl` | Alternative clustering method (not yet implemented) |

### Python Stack

| Package | Purpose |
|---------|---------|
| PyTorch + fair-esm | ESM-2 embeddings |
| numpy / scipy / pandas | Data handling |
| scikit-learn | KNN fallback (when FAISS unavailable) |
| python-igraph + leidenalg | Graph clustering |
| PyYAML | Configuration parsing |
| FAISS (optional) | Fast KNN indexing |

---

## Conda Installation

```bash
# Create the environment
conda env create -f envs/plm_cluster.yaml

# HPC-safe install (forces pip into the conda env):
bash scripts/install_in_conda_env.sh plm_cluster . test,embed

# Manual equivalent:
conda activate plm_cluster
python -m pip install --no-build-isolation --no-user .
```

### Why This Avoids Home-Directory Installs

On HPC systems, calling bare `pip` can target `~/.local/` (user site-packages). The install script avoids this by:
- Using `conda run -n <env> python -m pip ...` to bind pip to the target env
- Setting `--no-user` to disable user-site installs
- Setting `PYTHONNOUSERSITE=1` to prevent reading user site packages

Verify the install location:

```bash
conda run -n plm_cluster python -c "import sys; print(sys.executable); print(sys.prefix)"
```

---

## ESM Offline Weights

Embedding runs in **offline mode** — no silent model downloads are performed. You must provide local weights:

```bash
plm_cluster embed \
  --reps_fasta results/01_mmseqs/subfamily_reps.faa \
  --weights_path /path/to/esm2_t33_650M_UR50D.pt
```

Download weights from the [ESM GitHub releases](https://github.com/facebookresearch/esm).

---

## Apptainer / Singularity

Two-container pattern is recommended for HPC:

| Container | Definition File | GPU? |
|-----------|----------------|------|
| CPU graph/profile | `container/container_cpu_graph.def` | No |
| GPU embedder | `container/container_embedder.def` | Yes |

```bash
# Build
apptainer build plm_cpu_graph.sif container/container_cpu_graph.def
apptainer build plm_embedder.sif container/container_embedder.def

# Run
apptainer exec plm_cpu_graph.sif plm_cluster --help
apptainer exec --nv plm_embedder.sif plm_cluster embed --help
```

---

## Docker

```bash
# Build
docker build -t plm-cluster:latest -f container/Dockerfile .

# Run
docker run --rm -it -v $PWD:/work -w /work plm-cluster:latest plm_cluster --help
```

---

## `esm-extract` Wrapper

Some `fair-esm` builds do not install an `esm-extract` CLI binary. This repository provides a compatible wrapper entrypoint automatically when you install `plm_cluster`:

```bash
which esm-extract
esm-extract -h
```

---

## Testing

```bash
pytest -q
```

Includes unit tests and a mocked-tool smoke workflow test. On HPC images that miss `iniconfig` or `pygments`, the installer script installs both before running tests.
