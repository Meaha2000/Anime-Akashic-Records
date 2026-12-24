# `AAR-AnimeEmbed` via `aarecords` SDK

- **Hugging Face:** https://huggingface.co/AARecords/AAR-AnimeEmbed
- **License:** Apache-2.0
- **Task:** Domain-specialized dense text embeddings for anime, manga, visual novels, characters, scenes & episodes.

## Install

```bash
pip install "aarecords[local]"
```

## Available Variants

| `size` | `precision` | HF Subfolder | Native Dim | Matryoshka Dim | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `"0.6b"` | `"fp16"` | `0.6b/fp16` | `1024` | `512` | Best default for CPU / smaller GPUs |
| `"0.6b"` | `"fp8"` | `0.6b/fp8` | `1024` | `512` | Requires NVIDIA GPU with FP8 Tensor Cores (Ada/Hopper) |
| `"4b"` | `"fp16"` | `4b/fp16` | `2560` | `1024` | Highest retrieval quality |
| `"4b"` | `"fp8"` | `4b/fp8` | `2560` | `1024` | Fastest 4B on FP8-capable NVIDIA GPUs |

*(Passing `precision="bf16"` maps to the `fp16` checkpoint subfolder automatically.)*

## Quickstart

```python
from aarecords.models import AnimeEmbed

# Downloads ONLY the selected subfolder (e.g. 0.6b/fp16)
embedder = AnimeEmbed(size="0.6b", precision="fp16", device="auto")

# Single query -> 1D L2-normalized vector
vec = embedder.encode("mecha pilot dies after every battle", dim=512)

# Batch encoding
vecs = embedder.encode([
    "time travel psychological thriller",
    "lazy substitute magic teacher is actually overpowered",
], dim=512)
```

## All Constructor Options

```python
AnimeEmbed(
    size="0.6b",                # "0.6b" | "4b"
    precision="fp16",           # "fp16" | "fp8"
    device="auto",              # "auto" | "cuda" | "cpu"
    attn_implementation="sdpa", # e.g. "sdpa" | "flash_attention_2" | "eager"
    cache_dir=None,             # custom Hugging Face cache path
    local_dir=None,             # download into a fixed directory
    revision="main",            # optional HF git revision/commit
    token=None,                 # optional HF token
)
```

← [All Models](./README.md)
