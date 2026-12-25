<div align="center">

  <img src="assets/logo.png" alt="Anime Akashic Records Logo" width="120" height="120">

  # Anime Akashic Records (AAR)

  **Commercial-Grade Semantic Discovery & Timestamped Lore Retrieval Platform for Anime, Manga, Manhwa, Manhua, Light Novels, and Visual Novels.**

  [![Status](https://img.shields.io/badge/Status-Live%20Service-10B981?style=flat-square)](https://aarecords.tech)
  [![Official Website](https://img.shields.io/badge/Official%20Website-aarecords.tech-3D6B48?style=flat-square)](https://aarecords.tech)
  [![API Gateway](https://img.shields.io/badge/API%20Gateway-api.aarecords.tech-2E5A88?style=flat-square)](https://api.aarecords.tech/docs)
  [![OpenAPI Spec](https://img.shields.io/badge/OpenAPI%203.1-v1.3.0-387b97?style=flat-square)](https://api.aarecords.tech/docs)
  [![MCP Server](https://img.shields.io/badge/MCP%20Server-mcp.aarecords.tech%2Fsse-6B4C9A?style=flat-square)](https://mcp.aarecords.tech/sse)
  [![Indexed Works](https://img.shields.io/badge/Indexed%20Works-221%2C258-2E5A88?style=flat-square)](https://aarecords.tech)
  [![Timestamped Scenes](https://img.shields.io/badge/Timestamped%20Scenes-834K%2B-D97706?style=flat-square)](https://api.aarecords.tech/docs)
  [![Agent Context](https://img.shields.io/badge/LLM%20Context-llms.txt-4F46E5?style=flat-square)](https://aarecords.tech/llms.txt)
  [![PyPI](https://img.shields.io/badge/PyPI-aarecords%20v0.1.0-3775A9?style=flat-square)](https://pypi.org/project/aarecords/)
  [![npm](https://img.shields.io/badge/npm-aarecords%20v0.1.0-CB3837?style=flat-square)](https://www.npmjs.com/package/aarecords)
  [![crates.io](https://img.shields.io/badge/crates.io-aarecords%20v0.1.0-DEA584?style=flat-square)](https://crates.io/crates/aarecords)

</div>

---

## 📦 Official SDKs (`aarecords` v0.1.0)

Lightweight, typed clients published directly on **PyPI**, **npm**, and **crates.io** — full API control in 3 lines of code with typed errors (`X-AAR-Error-Code`, `Retry-After`, `X-RateLimit-*`).

| Language | Package | Install | Extras / Notes |
| :--- | :--- | :--- | :--- |
| **Python** | [`aarecords`](https://pypi.org/project/aarecords/) | `pip install aarecords` | Zero-dep sync client; optional `[async]`, `[local]`, `[local-reid]`, `[local-onnx]` |
| **JavaScript / TypeScript** | [`aarecords`](https://www.npmjs.com/package/aarecords) | `npm install aarecords` | Zero-dep native `fetch` (Node 18+, Bun, Deno, Workers, browser); ESM + CJS + `.d.ts` |
| **Rust** | [`aarecords`](https://crates.io/crates/aarecords) | `cargo add aarecords` | Async `reqwest` + `rustls-tls` + typed `AARError` |

```python
# Python (3 lines)
from aarecords import AARClient
client = AARClient(api_key="aar_live_...")
res = client.search("time travel psychological thriller", limit=5)

# Optional: run AAR open-weight Hugging Face models locally (pip install "aarecords[local,local-onnx]")
from aarecords.models import AnimeEmbed, AnimeRerank, AnimeReID
vec = AnimeEmbed(size="0.6b", precision="fp16").encode("mecha pilot dies after battle", dim=512)
ranked = AnimeRerank(size="4b", precision="fp8").rerank("lazy magic teacher", ["doc A", "doc B"])
char_vec = AnimeReID(precision="fp16", backend="onnx").encode("character.png")
```

```js
// JavaScript / TypeScript
import { AARClient } from "aarecords";
const client = new AARClient({ apiKey: "aar_live_..." });
const res = await client.search("time travel psychological thriller", { limit: 5 });
```

```rust
// Rust
use aarecords::AARClient;
let client = AARClient::new("aar_live_...")?;
let res = client.search("time travel psychological thriller", 5).await?;
```

**Open-Weight Model Guides (via `aarecords.models`):** [All Models](./models/README.md) · [AAR-AnimeEmbed](./models/AAR-AnimeEmbed.md) (`0.6b`/`4b`, `fp16`/`fp8`) · [AAR-AnimeRerank](./models/AAR-AnimeRerank.md) (`0.6b`/`4b`, `fp16`/`fp8`) · [AAR-AnimeReID](./models/AAR-AnimeReID.md) (`torch`/`onnx`, `fp16`/`fp8`)

---

## 🌟 Overview & System Architecture

> **"Find the work you can't remember. Discover the work you didn't know you wanted."**

Traditional anime and manga APIs (**Jikan / MyAnimeList**, **AniList**, **Kitsu**, **TMDB**, **VNDB**) excel at structured metadata, airing schedules, episode release countdowns, and user watchlists. However, traditional keyword searches fall short when users, media platforms, or AI agents search by **forgotten scenes, specific plot tropes, character dynamics, narrative vibes, or exact episode timestamps**.

**Anime Akashic Records (AAR)** is a commercial-grade **intelligence and semantic discovery layer** designed to pair seamlessly with your existing infrastructure and traditional metadata APIs:
- **Traditional APIs** (or our free **[Jikan-AAR mirror](https://github.com/Meaha2000/jikan-aar)**) handle user watchlists, airing schedules, and visual assets.
- **AAR** serves as the intelligence engine for natural-language plot & vibe discovery, second-exact anime & manga lore retrieval, story arc exploration, multi-seed watchlist recommendations, grounded AI context (RAG), and cross-database entity resolution.

---

## 📊 Catalog & Scale (Verified Live Metrics)

| Dimension | Scope & Verified Count |
| :--- | :--- |
| **Canonical Works** | **221,258 works** across Anime (`35,702`), Manga (`104,908`), Manhwa (`19,083`), Manhua (`8,788`), Novels & Light Novels (`19,212`), One-Shots (`3,845`), Visual Novels (`19,429`), OEL (`1,340`), and Other (`8,951`), with **381,170** indexed work & character context vectors. |
| **Timestamped Anime & Manga Lore** | **834,198 timestamped scenes** (exact `HH:MM:SS` start/end citations) and **10,546 structured story arcs** across **113,189 episodes** and **10,363 anime series**, plus **81,721 indexed manga/manhwa/manhua chapter lore entries**. |
| **Character & Entity Graph** | **358,897 character links**, **103,121 character profiles**, **158,805 staff credits** (`46,755` people), and **66,057 work relations**. *(Experimental beta character appearance/image search is also available via `/character/search` with limited DB coverage.)* |
| **Latency Profile** | **~150ms – 500ms** sub-second responses (`~100ms – 250ms` with `rerank=false`; **~1ms** for `/health` and `/lore/arc-index`). |

---

## ⚡ Core Capabilities

### 1. Semantic Plot & Vibe Discovery (`GET` / `POST /v2/search`, `/search`)
Resolve vague memories, tropes, character dynamics, or complex story setups into ranked canonical works without knowing the title:
- *"A swordsman who cannot die wanders Japan protecting a girl who hired him for revenge"* &rarr; **Blade of the Immortal**
- *"A high school student accidentally builds a time machine using a microwave and cell phone"* &rarr; **Steins;Gate**
- *"A lonely immortal traveler wandering from town to town with slow, contemplative pacing"* &rarr; **Kino's Journey / Frieren**
- **Hybrid Retrieval Pipeline:** Blends semantic retrieval, lexical matching, character synergy aggregation, and neural reranking.
- **Strict Metadata Filtering:** Combine semantic queries with 25+ categorical filters: `types`, `statuses`, release `year` / `min_year` / `max_year`, `genres`, `tags`, `themes`, `studios`, episode/chapter limits, `catalog` opt-in (`"all_sfw"` default), and `required_ids`.

### 2. Advanced Anime & Manga Lore Engine (`/advanced_search`, `/lore_ask`, `/lore/arc-index/{work_id}`)
Search directly inside series timelines and chapter lore:
- **Timestamped Scene Retrieval:** Find specific scenes, battles, and dramatic moments across **834,198 scenes** down to the exact episode number and `HH:MM:SS` timestamp, plus **81,721 chapter lore entries**.
- **Story Arc Indexing (`/lore/arc-index/{work_id}`):** Inspect complete canonical story arcs (**10,546 arcs**) with start/end episode boundaries and plot progression summaries.
- **Grounded Lore Q&A (`/lore_ask`):** Ask deep questions about narrative chronology, character power progressions, or world lore with verified scene and timestamp citations.

### 3. Multi-Seed Watchlist Recommendations & Profile Import (`/v2/recommend`, `/recommend`, `/utility/import-list`)
Generate thematic and stylistic recommendations grounded in narrative substance rather than shallow genre overlap:
- **Multi-Seed Blending:** Combine multiple positive seeds with `negative_seeds` and `exclude_franchise: true` across **221,258 works** to discover genuinely fresh titles.
- **Granular Discovery (`/advanced_recommend`):** Discover related works at the scene, episode, or arc level.
- **MAL / AniList Profile Import (`GET /utility/import-list`):** Convert any public MyAnimeList or AniList user list into `positive_seeds`, `negative_seeds`, `watched_ids`, and `plan_to_watch_ids`.

### 4. Universal Cross-Platform Entity & ID Bridge (`/v2/resolve`, `/resolve`)
AAR acts as a cross-platform entity resolution bridge across major anime, manga, visual novel, and streaming platforms:
- **AAR Native Unified ID (`aar_id`)**
- **AniList (`anilist_id`)** — `106,665` works mapped
- **MyAnimeList (`mal_id`)** — `88,292` works mapped
- **Anime-Planet (`anime_planet_slug`)** — `68,922` works mapped
- **Kitsu (`kitsu_id`)** — `67,888` works mapped
- **MangaUpdates (`manga_updates_id`)** — `66,646` works mapped
- **aniSearch (`anisearch_id`)** — `18,715` works mapped
- **AniDB (`anidb_id`)** — `16,087` works mapped
- **TMDB / TheTVDB / IMDb (`tmdb_id`, `tvdb_id`, `imdb_id`)** — `10,425` / `10,363` / `9,357` works mapped
- **VNDB (`vndb_id`)** — `19,429` works mapped

**Developer & AI Agent Integration Advantages:**
1. **Direct Input Queries:** Recommendation, resolution, and lore endpoints accept partner ID prefixes out of the box (`mal:9253`, `al:9253`, `vndb:v17`, `tmdb:42509`) with zero manual ID conversion.
2. **Instant Reverse Pairing:** Search and recommendation payloads return mapped partner identifiers so developers can pair AAR directly with Jikan, AniList, or Kitsu without extra lookups.

### 5. Grounded RAG & Question Answering (`POST /v2/ask`, `/ask`)
Synthesizes factual, cited explanations directly from verified plot chunks and character profiles with zero conversational fluff.

---

## 🤖 Built for AI Agents & Model Context Protocol (MCP)

AAR operates a production **Model Context Protocol (MCP)** server for autonomous AI agents, LLM tool-calling, and IDE assistants (Claude Desktop, Cursor, Antigravity, Cline, Windsurf).

- **SSE Endpoint:** `https://mcp.aarecords.tech/sse`
- **Protocol Spec:** `2025-11-25`
- **Agent Specification Guide:** [https://aarecords.tech/llms.txt](https://aarecords.tech/llms.txt)

```json
{
  "mcpServers": {
    "aar": {
      "url": "https://mcp.aarecords.tech/sse",
      "headers": {
        "X-API-Key": "<YOUR_API_KEY>"
      }
    }
  }
}
```

---

## 🔑 Authentication & API Access

Anime Akashic Records is a commercial developer API service.

- **Get Your API Key:** Create an account and manage your keys directly from the official console at **[aarecords.tech](https://aarecords.tech)**.
- **Base URL:** `https://api.aarecords.tech`
- **Authentication Header:**
  ```http
  x-api-key: <YOUR_API_KEY>
  ```
  *(or `Authorization: Bearer <YOUR_API_KEY>`)*

---

## 💻 Code Examples & Quickstart

### 1. cURL

#### Semantic Plot Search (Filtered to Anime & requiring AniList ID)
```bash
curl -s -X POST "https://api.aarecords.tech/v2/search"   -H "Content-Type: application/json"   -H "x-api-key: $AAR_API_KEY"   -d '{
    "question": "A brilliant detective investigates an enigmatic serial killer who can kill with a supernatural notebook",
    "limit": 5,
    "scope": {
      "types": ["ANIME"],
      "required_ids": ["al", "mal"]
    }
  }'
```

#### Recommendation Using an External MyAnimeList ID
```bash
curl -s "https://api.aarecords.tech/v2/recommend/mal:9253?limit=5&exclude_franchise=true&required_ids=al"   -H "x-api-key: $AAR_API_KEY"
```

---

### 2. Python (`requests` / `httpx`)

```python
import os
import requests

BASE_URL = "https://api.aarecords.tech"
HEADERS = {"x-api-key": os.environ["AAR_API_KEY"]}

payload = {
    "seeds": ["mal:9253", "mal:19"],
    "negative_seeds": ["mal:31240"],
    "limit": 5,
    "exclude_franchise": True,
    "scope": {
        "types": ["ANIME"],
        "required_ids": ["mal", "al"]
    }
}

response = requests.post(f"{BASE_URL}/v2/recommend", json=payload, headers=HEADERS, timeout=10)
response.raise_for_status()

for item in response.json().get("results", []):
    ext = item.get("external_ids", {})
    print(f"{item['title']} ({item.get('release_year')}) -> MAL: {ext.get('mal_id')} | AniList: {ext.get('anilist_id')}")
```

---

### 3. JavaScript / TypeScript (Node.js, Next.js & Serverless)

```typescript
const AAR_BASE = "https://api.aarecords.tech";
const AAR_KEY = process.env.AAR_API_KEY!;

interface SearchOptions {
  question: string;
  types?: string[];
  requiredIds?: string[];
  limit?: number;
}

async function searchAnimeByPlot(options: SearchOptions) {
  const response = await fetch(`${AAR_BASE}/v2/search`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": AAR_KEY,
    },
    body: JSON.stringify({
      question: options.question,
      limit: options.limit || 5,
      scope: {
        types: options.types || ["ANIME"],
        required_ids: options.requiredIds || ["mal", "al"],
      },
    }),
  });

  if (!response.ok) {
    throw new Error(`AAR API error: ${response.status}`);
  }

  const data = await response.json();
  return data.results;
}

searchAnimeByPlot({
  question: "cyberpunk detective mystery with androids and dystopian rain",
  limit: 3,
}).then((results) => {
  console.log("Top Matches:", results.map((r: any) => `${r.title} (${r.release_year})`));
});
```

---

### 4. Dart / Flutter

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<List<dynamic>> getAnimeRecommendations(String apiKey, int malId) async {
  final url = Uri.parse(
    'https://api.aarecords.tech/v2/recommend/mal:$malId?limit=5&exclude_franchise=true&required_ids=al',
  );

  final response = await http.get(
    url,
    headers: {'x-api-key': apiKey},
  );

  if (response.statusCode == 200) {
    final data = jsonDecode(response.body);
    return data['results'] as List<dynamic>;
  } else {
    throw Exception('Failed to load recommendations: ${response.statusCode}');
  }
}
```

---

## 📌 Primary Endpoints Reference

| Endpoint | Method | Core Function |
| :--- | :--- | :--- |
| **`/v2/search`** *(also `/search`)* | `GET`, `POST` | Hybrid semantic plot & vibe discovery across **221,258** works with 25+ metadata filters. |
| **`/v2/recommend/{work_id}`** *(also `/recommend/{work_id}`)* | `GET` | Single-seed recommendations using any AAR or partner ID (`mal:id`, `al:id`, `vndb:id`). |
| **`/v2/recommend`** *(also `/recommend`)* | `POST` | Multi-seed recommendations supporting `negative_seeds` and franchise filtering. |
| **`/v2/ask`** *(also `/ask`)* | `GET`, `POST` | Grounded RAG Q&A over work profiles and character lore with verified citations. |
| **`/v2/resolve`** *(also `/resolve`)* | `GET`, `POST` | Cross-platform entity resolution across partner IDs or titles into unified AAR entities. |
| **`/v2/stats`** *(also `/stats`)* | `GET` | Live real-time catalog counts (`221,258` works, formats, and entity graph metrics). |
| **`/advanced_search`** *(also `/advanced-search`)* | `GET`, `POST` | Search **834,198** timestamped anime scenes, **113,189** episodes, **10,546** arcs, and **81,721** chapter lore entries. |
| **`/advanced_recommend`** *(also `/advanced-recommend`)* | `GET`, `POST` | Deep scene-level, episode-level, and arc-level similarity recommendations. |
| **`/lore_ask`** *(also `/lore-ask`)* | `GET`, `POST` | Grounded narrative timeline Q&A with exact episode and `HH:MM:SS` scene citations. |
| **`/lore/arc-index/{work_id}`** | `GET` | Fast (~1ms) lookup of canon story arcs and episode bounds for any series. |
| **`/autocomplete`** | `GET` | Sub-millisecond work & title autocomplete. |
| **`/utility/import-list`** | `GET` | Import a public MyAnimeList or AniList user list into AAR positive/negative seeds. |
| **`/character/search`** *(Beta)* | `GET`, `POST` | Experimental character appearance / image lookup feature (limited DB coverage). |
| **`/health`** | `GET` | Quota-free API gateway and service health probe. |

---

## 🌐 Official Links & Developer Resources

- **Official Website & Console:** [https://aarecords.tech](https://aarecords.tech)
- **About & Technical Architecture:** [https://aarecords.tech/about](https://aarecords.tech/about)
- **Interactive OpenAPI Docs (Swagger UI):** [https://api.aarecords.tech/docs](https://api.aarecords.tech/docs)
- **ReDoc Developer Reference:** [https://api.aarecords.tech/redoc](https://api.aarecords.tech/redoc)
- **Free Jikan v4 Mirror:** [https://jikan.aarecords.tech](https://jikan.aarecords.tech) ([GitHub](https://github.com/Meaha2000/jikan-aar))
- **LLM Agent Specification Guide (`llms.txt`):** [https://aarecords.tech/llms.txt](https://aarecords.tech/llms.txt)
- **Commercial & Enterprise Inquiries:** [contact@aarecords.tech](mailto:contact@aarecords.tech)

---

<div align="center">
  <sub>Anime Akashic Records (AAR) — Commercial-grade Semantic Discovery & Timestamped Lore Retrieval Platform.</sub>
</div>
