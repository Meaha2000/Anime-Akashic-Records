# AAR Open-Weight Models — Python SDK Guide

Use all three open-weight Apache-2.0 models from [Hugging Face (`AARecords`)](https://huggingface.co/AARecords) directly through the official [`aarecords`](https://pypi.org/project/aarecords/) Python SDK.

The SDK **downloads only the exact variant you select** (`0.6b`/`4b`, `fp16`/`fp8`, or `onnx`) — never the full multi-variant repository — and delegates directly to each repo's official `inference.py`.

## Model Overview

| Model | Task | Sizes | Precisions / Backends | Install Extra | Guide |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[`AAR-AnimeEmbed`](https://huggingface.co/AARecords/AAR-AnimeEmbed)** | Dense text embeddings (Matryoshka) | `0.6b`, `4b` | `fp16`, `fp8` (CUDA) | `pip install "aarecords[local]"` | [AAR-AnimeEmbed.md](./AAR-AnimeEmbed.md) |
| **[`AAR-AnimeRerank`](https://huggingface.co/AARecords/AAR-AnimeRerank)** | Cross-encoder reranker | `0.6b`, `4b` | `fp16`, `fp8` (CUDA) | `pip install "aarecords[local]"` | [AAR-AnimeRerank.md](./AAR-AnimeRerank.md) |
| **[`AAR-AnimeReID`](https://huggingface.co/AARecords/AAR-AnimeReID)** | Character visual ReID (`1024-d`) | single | `fp16`, `root` (`torch`) • `fp16`, `fp8` (`onnx`) | `pip install "aarecords[local-reid]"` or `[local-onnx]` | [AAR-AnimeReID.md](./AAR-AnimeReID.md) |

## List All Available Variants in Code

```python
from aarecords.models import list_variants
import json

print(json.dumps(list_variants(), indent=2))
```

## Need the Full 221k+ Works & 834k+ Scenes Without Self-Hosting?

Use the hosted API with the exact same package:

```python
from aarecords import AARClient

client = AARClient(api_key="aar_live_...")  # or AAR_API_KEY env var
res = client.search("time travel psychological thriller", limit=5)
```

- Website: https://aarecords.tech
- API Docs: https://aarecords.tech/api
- Hugging Face: https://huggingface.co/AARecords
