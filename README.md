<div align="center">

  <img src="assets/logo.png" alt="Anime Akashic Records Logo" width="120" height="120">

  # Anime Akashic Records (AAR)

  **Commercial-Grade Semantic Discovery & Vector Search Platform for Anime, Manga, Light Novels, Visual Novels, Manhwa, and Manhua.**

  [![Status](https://img.shields.io/badge/Status-Live%20Service-10B981?style=flat-square)](https://aarecords.tech)
  [![Official Website](https://img.shields.io/badge/Official%20Website-aarecords.tech-3D6B48?style=flat-square)](https://aarecords.tech)
  [![API Gateway](https://img.shields.io/badge/API%20Gateway-api.aarecords.tech-2E5A88?style=flat-square)](https://api.aarecords.tech/docs)
  [![OpenAPI Spec](https://img.shields.io/badge/OpenAPI%203.1-v1.3.0-387b97?style=flat-square)](https://api.aarecords.tech/docs)
  [![MCP Server](https://img.shields.io/badge/MCP%20Server-mcp.aarecords.tech%2Fsse-6B4C9A?style=flat-square)](https://mcp.aarecords.tech/sse)
  [![Indexed Works](https://img.shields.io/badge/Indexed%20Works-146%2C140%2B-2E5A88?style=flat-square)](https://aarecords.tech)
  [![Timestamped Scenes](https://img.shields.io/badge/Timestamped%20Scenes-764K%2B-D97706?style=flat-square)](https://api.aarecords.tech/docs)
  [![Agent Context](https://img.shields.io/badge/LLM%20Context-llms.txt-4F46E5?style=flat-square)](https://aarecords.tech/llms.txt)

</div>

---

## 🌟 Overview & System Architecture

> **"Find the work you can't remember. Discover the work you didn't know you wanted."**

Traditional anime and manga APIs (**Jikan / MyAnimeList**, **AniList**, **Kitsu**, **TMDB**, **VNDB**) excel at structured metadata, airing schedules, episode release countdowns, and user watchlists. However, traditional keyword searches fall short when users, media platforms, or AI agents search by **forgotten scenes, specific plot tropes, character dynamics, narrative vibes, or timestamps**.

**Anime Akashic Records (AAR)** is a commercial-grade **intelligence and semantic discovery layer** designed to be paired directly with your existing infrastructure and traditional metadata APIs:
- **Traditional APIs** handle user watchlists, schedules, and visual assets.
- **AAR** serves as the intelligence engine for natural language plot retrieval, timestamped scene citations, story arc exploration, multi-seed recommendations, grounded AI context (RAG), and cross-database entity resolution.

---

## 📊 Catalog & Scale (Verified Live Metrics)

| Dimension | Scope & Verified Count |
| :--- | :--- |
| **Canonical Works** | **146,140+ works** across 6 media formats: Anime (37,025), Manga (69,862), Light Novels (11,717), Visual Novels (20,002), Manhwa (7,070), Manhua (464). |
| **Timestamped Anime Lore** | **764,823 timestamped scenes** and **10,576 story arcs** across **102,574 episodes** (covering 7,538 anime). |
| **Character & Entity Graph** | **745,290 characters**, **134,723 deep character profiles**, and **1,123,556 staff credits** (155,391 creators, directors, voice actors & composers). |
| **Passage Chunks** | **292,555 dense contextual passages** with exact narrative citations for hallucination-free AI reasoning. |
| **Latency Benchmark** | **~150ms – 400ms** sub-second responses on direct edge infrastructure. |

---

## ⚡ Core Capabilities

### 1. Semantic Plot & Memory Search (`GET` / `POST /search`)
Resolve vague memories, tropes, character traits, or complex story setups into ranked canonical works without knowing the title:
- *"A swordsman who cannot die wanders Japan protecting a girl who hired him for revenge"* &rarr; **Blade of the Immortal**
- *"A high school student accidentally builds a time machine using a microwave and cell phone"* &rarr; **Steins;Gate**
- *"A lonely immortal traveler wandering from town to town with slow, contemplative pacing"* &rarr; **Kino's Journey / Frieren**
- **Hybrid Retrieval Pipeline:** Blends Qdrant ScaNN dense vector embeddings (int8 quantized), FTS5 BM25 lexical retrieval, character synergy aggregation, and deep Cross-Encoder neural reranking.
- **Strict SQL Metadata Filtering:** Combine semantic queries with 25+ categorical filters: `types`, `statuses`, release `year` ranges, `genres`, `tags`, `themes`, `studios`, episode/chapter limits, and `required_ids`.

### 2. Advanced Anime Lore Engine (`/advanced_search`, `/lore_ask`, `/lore/arc-index/{work_id}`)
Search directly inside the anime narrative timeline:
- **Timestamped Scene Retrieval:** Find specific scenes, battles, and dramatic moments down to the exact episode number and minute/second timestamp.
- **Story Arc Indexing:** Inspect complete canonical story arcs with start/end episode boundaries and plot progression summaries.
- **Grounded Lore Q&A (`/lore_ask`):** Ask deep questions about narrative chronology, character power progressions, or world lore with verified scene citations.

### 3. Multi-Seed Recommendation Engine (`POST /recommend`, `GET /recommend/{work_id}`)
Generate thematic and stylistic recommendations grounded in narrative substance, not shallow genre tags:
- **Multi-Seed Blending:** Combine up to 100 positive seeds from multiple franchises.
- **Negative Seed Steering (`negative_seeds`):** Steer recommendations away from specific tropes or vibes (e.g., *"Recommend anime like Steins;Gate and Monster, but exclude Re:Zero / isekai elements"*).
- **Sequel & Franchise Suppression (`exclude_franchise: true`):** Automatically filters out sequels, prequels, and spin-offs so users receive genuine new discoveries.

### 4. Universal 10-Platform Cross-ID Bridge
AAR functions as a universal cross-platform entity resolution bridge across the entire East Asian media ecosystem. Every work returns pre-mapped external platform identifiers:

| Platform | Identifier Key | Verified Catalog Coverage |
| :--- | :--- | :--- |
| **AAR Native Unified ID** | `aar_id` | **146,140 works (100% full coverage)** |
| **MyAnimeList** | `mal_id` | **114,408 works** |
| **AniList** | `anilist_id` | **56,007 works** |
| **Anime-Planet** | `anime_planet_slug` | **25,215 works** |
| **Kitsu** | `kitsu_id` | **20,827 works** |
| **VNDB** | `vndb_id` | **20,002 works** |
| **aniSearch** | `anisearch_id` | **19,653 works** |
| **AniDB** | `anidb_id` | **13,383 works** |
| **TMDB / IMDB / TVDB** | `tmdb_id`, `imdb_id`, `tvdb_id` | Full Western streaming & TV mapping |

- **Direct Partner ID Inputs:** Endpoints accept partner prefixes out of the box (`mal:9253`, `al:9253`, `vndb:v17`, `kitsu:12`, `tmdb:42509`) with zero conversion steps.
- **Instant Reverse Pairing:** Filter results using `required_ids=mal,al` so every returned work is guaranteed to exist in your target database.

### 5. Grounded RAG & Question Answering (`POST /ask`)
Designed specifically for conversational AI assistants, chatbots, and agentic workflows:
- Synthesizes factual, grounded explanations directly from verified synopsis chunks and character lore profiles.
- Strict anti-hallucination bounds: returns exact supporting passage excerpts and canonical attribution links.

---

## 🤖 Built for AI Agents & Model Context Protocol (MCP)

AAR operates a production-grade **Model Context Protocol (MCP)** server for autonomous AI agents, LLM tool-calling, and IDE assistants (Claude Desktop, Cursor, Antigravity, Windsurf).

### MCP Configuration (`claude_desktop_config.json` or Agent Settings)

```json
{
  "mcpServers": {
    "anime-akashic-records": {
      "command": "npx",
      "args": ["-y", "@aar-records/mcp-server"],
      "env": {
        "AAR_API_KEY": "<YOUR_API_KEY>"
      }
    }
  }
}
```

Or connect directly via Server-Sent Events (SSE):
- **SSE Endpoint:** `https://mcp.aarecords.tech/sse`
- **Agent Specification Guide:** [https://aarecords.tech/llms.txt](https://aarecords.tech/llms.txt)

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
curl -s -X POST "https://api.aarecords.tech/search" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $AAR_API_KEY" \
  -d '{
    "query": "A brilliant detective investigates an enigmatic serial killer who can kill with a supernatural notebook",
    "limit": 5,
    "scope": {
      "types": ["ANIME"],
      "required_ids": ["al", "mal"]
    }
  }'
```

#### Recommendation Using an External MyAnimeList ID
```bash
curl -s "https://api.aarecords.tech/recommend/mal:9253?limit=5&exclude_franchise=true&required_ids=al" \
  -H "x-api-key: $AAR_API_KEY"
```

---

### 2. Python (`requests` / `httpx`)

```python
import os
import requests

BASE_URL = "https://api.aarecords.tech"
HEADERS = {"x-api-key": os.environ["AAR_API_KEY"]}

# Multi-seed recommendation with negative seed exclusion
payload = {
    "seeds": ["mal:9253", "mal:19"],       # Steins;Gate + Monster
    "negative_seeds": ["mal:31240"],       # Exclude Re:Zero style
    "limit": 5,
    "exclude_franchise": True,
    "scope": {
        "types": ["ANIME"],
        "required_ids": ["mal", "al"]
    }
}

response = requests.post(f"{BASE_URL}/recommend", json=payload, headers=HEADERS, timeout=10)
response.raise_for_status()

for item in response.json().get("results", []):
    ext = item.get("external_ids", {})
    print(f"✨ {item['title']} ({item.get('release_year')}) -> MAL: {ext.get('mal_id')} | AniList: {ext.get('anilist_id')}")
```

---

### 3. JavaScript / TypeScript (Node.js, Next.js & Serverless)

```typescript
const AAR_BASE = "https://api.aarecords.tech";
const AAR_KEY = process.env.AAR_API_KEY!;

interface SearchOptions {
  query: string;
  types?: string[];
  requiredIds?: string[];
  limit?: number;
}

async function searchAnimeByPlot(options: SearchOptions) {
  const response = await fetch(`${AAR_BASE}/search`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": AAR_KEY,
    },
    body: JSON.stringify({
      query: options.query,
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

// Example usage:
searchAnimeByPlot({
  query: "cyberpunk detective mystery with androids and dystopian rain",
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
    'https://api.aarecords.tech/recommend/mal:$malId?limit=5&exclude_franchise=true&required_ids=al',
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
| **`/search`** | `GET`, `POST` | Hybrid semantic plot discovery across 146,140 works with 25+ categorical metadata filters. |
| **`/advanced_search`** | `GET`, `POST` | Search timestamped anime scenes and story arcs down to episode minutes and seconds. |
| **`/recommend/{work_id}`**| `GET` | Single-seed recommendations using any native AAR or external ID (`mal:id`, `al:id`, `vndb:id`). |
| **`/recommend`** | `POST` | Multi-seed recommendations supporting up to 100 seeds, `negative_seeds`, and franchise filtering. |
| **`/advanced_recommend`** | `GET`, `POST` | Deep scene-level and arc-level similarity recommendations. |
| **`/lore/arc-index/{work_id}`** | `GET` | Retrieve complete canon story arcs and episode progression for a specific anime. |
| **`/ask`** | `GET`, `POST` | Grounded RAG Q&A over synopses and character profiles with verified excerpt citations. |
| **`/lore_ask`** | `GET`, `POST` | Grounded narrative timeline Q&A with episode and timestamp citations. |
| **`/resolve`** | `GET` | Cross-platform entity resolution: resolve titles, aliases, or foreign IDs into unified AAR entities. |
| **`/health`** | `GET` | Instant, quota-free API gateway and service health probe. |
| **`/stats`** | `GET` | Live real-time catalog counts (works, characters, scenes, staff, and format breakdowns). |

---

## 🌐 Official Links & Developer Resources

- **Official Website & Console:** [https://aarecords.tech](https://aarecords.tech)
- **About & Technical Architecture:** [https://aarecords.tech/about](https://aarecords.tech/about)
- **Interactive OpenAPI Docs (Swagger UI):** [https://api.aarecords.tech/docs](https://api.aarecords.tech/docs)
- **ReDoc Developer Reference:** [https://api.aarecords.tech/redoc](https://api.aarecords.tech/redoc)
- **LLM Agent Specification Guide (`llms.txt`):** [https://aarecords.tech/llms.txt](https://aarecords.tech/llms.txt)
- **Commercial & Enterprise Inquiries:** [contact@aarecords.tech](mailto:contact@aarecords.tech)

---

<div align="center">
  <sub>Anime Akashic Records (AAR) — Commercial-grade Semantic Discovery & Vector Search Platform.</sub>
</div>
