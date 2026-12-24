# `AAR-AnimeRerank` via `aarecords` SDK

- **Hugging Face:** https://huggingface.co/AARecords/AAR-AnimeRerank
- **License:** Apache-2.0
- **Task:** Cross-encoder reranking for anime, manga, visual novels, scenes & episodes.

## Install

```bash
pip install "aarecords[local]"
```

## Available Variants

| `size` | `precision` | HF Subfolder | Notes |
| :--- | :--- | :--- | :--- |
| `"0.6b"` | `"fp16"` | `0.6b/fp16` | Fast, lightweight reranker |
| `"0.6b"` | `"fp8"` | `0.6b/fp8` | Requires NVIDIA GPU with FP8 Tensor Cores (Ada/Hopper) |
| `"4b"` | `"fp16"` | `4b/fp16` | Highest reranking accuracy |
| `"4b"` | `"fp8"` | `4b/fp8` | Best speed/quality tradeoff on Ada/Hopper GPUs |

## Quickstart

```python
from aarecords.models import AnimeRerank

# Downloads ONLY the selected subfolder (e.g. 4b/fp8)
reranker = AnimeRerank(size="4b", precision="fp8", device="auto")

ranked = reranker.rerank(
    "lazy substitute magic teacher is actually an overpowered assassin",
    [
        "A high school slice-of-life club comedy.",
        "A former covert assassin reluctantly takes over as a substitute magic instructor.",
        "A cooking competition set in an academy.",
    ],
)

for item in ranked:
    print(f"index={item['index']} score={item['relevance_score']:.4f}")
```

## All Constructor Options

```python
AnimeRerank(
    size="0.6b",                # "0.6b" | "4b"
    precision="fp16",           # "fp16" | "fp8"
    device="auto",              # "auto" | "cuda" | "cpu"
    attn_implementation="sdpa", # e.g. "sdpa" | "flash_attention_2" | "eager"
    cache_dir=None,
    local_dir=None,
    revision="main",
    token=None,
)
```

← [All Models](./README.md)
