# `AAR-AnimeReID` via `aarecords` SDK

- **Hugging Face:** https://huggingface.co/AARecords/AAR-AnimeReID
- **License:** Apache-2.0
- **Task:** Open-set anime character re-identification (`1024-d` L2-normalized cosine embeddings).

## Install

```bash
# PyTorch backend
pip install "aarecords[local-reid]"

# ONNX Runtime backend (no PyTorch needed!)
pip install "aarecords[local-onnx]"
```

## Available Variants & Backends

| `backend` | `precision` | Downloaded Files | Notes |
| :--- | :--- | :--- | :--- |
| `"torch"` | `"fp16"` | `fp16/backbone/*`, `fp16/reid_head.pt` | Recommended PyTorch variant |
| `"torch"` | `"root"` | `backbone/*`, `reid_head.pt` | Root full checkpoint |
| `"onnx"` | `"fp16"` | `fp16/model_fp16.onnx` | Lightweight ONNX Runtime (no PyTorch) |
| `"onnx"` | `"fp8"` | `fp8/model_fp8_qdq.onnx` | Quantized FP8 QDQ ONNX graph |

## Quickstart

```python
from aarecords.models import AnimeReID

# ONNX Runtime (no PyTorch required)
reid = AnimeReID(precision="fp16", backend="onnx")
vec = reid.encode("character.png")  # shape: (1024,), L2-normalized

# Batch encoding with PyTorch
reid_pt = AnimeReID(precision="fp16", backend="torch", device="auto")
vecs = reid_pt.encode(["char_a.png", "char_b.jpg"])
```

## All Constructor Options

```python
AnimeReID(
    precision="fp16",     # "fp16" | "fp8" (onnx only) | "root" (torch only)
    backend="torch",      # "torch" | "onnx"
    device="auto",        # "auto" | "cuda" | "cpu" (torch backend)
    onnx_providers=None,  # e.g. ["CUDAExecutionProvider", "CPUExecutionProvider"]
    cache_dir=None,
    local_dir=None,
    revision="main",
    token=None,
)
```

← [All Models](./README.md)
