Core code bundle for a research prototype on KV-cache quantization for large
language models.

## What is included

- `src/kv_rd/`: main implementation
- `scripts/`: pipeline, evaluation, and table-generation entrypoints
- `configs/`: example runtime configs

## What is not included

- model weights
- datasets
- experiment outputs
- paper assets
- local environment files

## Quick start

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the synthetic/local pipeline:

```bash
python scripts/run_pipeline.py --config configs/base.yaml
```

