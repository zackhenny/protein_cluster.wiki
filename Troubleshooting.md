# Troubleshooting

## Common Issues

---

### `ModuleNotFoundError: No module named 'yaml'`

**Cause**: PyYAML is not installed in the active Python environment.

**Fix**:
```bash
conda activate plm_cluster
pip install PyYAML
```

---

### `RuntimeError: Required executable 'mmseqs' not found in PATH`

**Cause**: The external tool is not installed or not on `$PATH`.

**Fix**: Either install the tool into your conda environment:
```bash
conda install -c bioconda mmseqs2
```
Or set the explicit path in your config YAML:
```yaml
tools:
  mmseqs_path: /path/to/mmseqs
```

---

### `RuntimeError: weights_path does not exist`

**Cause**: The ESM-2 weights file was not found at the specified path.

**Fix**: Download the weights from the [ESM GitHub](https://github.com/facebookresearch/esm) and provide the correct path:
```bash
plm_cluster embed --weights_path /correct/path/to/esm2_t33_650M_UR50D.pt ...
```

---

### `RuntimeError: Embedding requires PyTorch + fair-esm`

**Cause**: The `embed` optional dependencies are not installed.

**Fix**:
```bash
pip install plm-cluster[embed]
# or
pip install torch fair-esm
```

---

### MMseqs2 rejects `-s` flag with `linclust`

**Cause**: Some MMseqs2 builds do not accept the sensitivity flag (`-s`) when using `linclust` mode.

**Resolution**: The pipeline automatically skips `-s` when `mmseqs.mode` is set to `linclust`. If you still see errors, ensure your config uses `mode: linclust` (not `mode: cluster`).

---

### `esm-extract` not found after installing `fair-esm`

**Cause**: Some `fair-esm` versions do not install the `esm-extract` console script.

**Resolution**: `plm_cluster` provides its own `esm-extract` wrapper. After installing `plm_cluster`, verify:
```bash
which esm-extract
```

---

### pip installs into home directory on HPC

**Cause**: The system `pip` targets `~/.local/` instead of the conda environment.

**Fix**: Use the provided install script:
```bash
bash scripts/install_in_conda_env.sh plm_cluster . test,embed
```
Or manually:
```bash
conda activate plm_cluster
python -m pip install --no-build-isolation --no-user .
```

---

### `subfamily_reps.faa not found` during mapping step

**Cause**: The `map-proteins-to-families` step expects `01_mmseqs/subfamily_reps.faa` to exist relative to the output directory.

**Fix**: Ensure `mmseqs-cluster` has completed successfully before running the mapping step. When using `run-all`, this is handled automatically.

---

### Tests fail with `ModuleNotFoundError: iniconfig`

**Cause**: Missing pytest dependencies on HPC images.

**Fix**: The install script now installs `iniconfig` and `pygments` automatically. Or install manually:
```bash
pip install iniconfig pygments
```

---

### Out of GPU memory during embedding

**Cause**: Batch size is too large for your GPU.

**Fix**: Reduce `embed.batch_size` in your config:
```yaml
embed:
  batch_size: 1
```
The pipeline automatically clears GPU cache between batches.

---

### Empty `protein_family_segments.tsv`

**Cause**: No hits passed the mapping thresholds.

**Fix**: Check your mapping thresholds in the config:
```yaml
mapping:
  profile_cov_min: 0.70    # try lowering to 0.50
  max_evalue: 1e-5          # try raising to 1e-3
```

---

## Getting Help

- Check the log files in `results/logs/` for detailed error messages
- Review the manifest at `results/manifests/run_manifest.json` for exact parameters and tool versions used
- File issues on the GitHub repository
