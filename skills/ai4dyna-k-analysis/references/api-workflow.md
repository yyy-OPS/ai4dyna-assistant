# AI4dyna API Workflow

## Base URL

```
https://ai4dyna.yangy.cn
```

## Authentication

ALL endpoints require `X-API-Key` header except `/health` and `/auth/register`.

## Core Workflow

```
1. POST /auth/register → api_key (first time only)
2. POST /upload/kfile → document_id
3. GET /documents/{id}/summary → model overview
4. GET /documents/{id}/parts → part list
5. GET /documents/{id}/contacts → contact definitions
6. GET /documents/{id}/references → dependency graph
7. GET /documents/{id}/diagnostics → quality issues
8. POST /documents/{id}/geometry/overview → topology class
```

## Geometry Workflow

```
1. POST /documents/{id}/geometry/overview → fast (< 0.1s)
2. GET /documents/{id}/parts/adjacency → which parts touch
3. POST /documents/{id}/surfaces/extract → surface mesh (specify part_ids!)
4. POST /documents/{id}/geometry/analyze → deep analysis (large models: fast_mode=true)
```

### surfaces/extract parameters

```json
{
  "part_ids": [1, 2],
  "selection_mode": "strict_part",
  "include_visualization": false,
  "limit_vertices": 10000,
  "limit_faces": 10000
}
```

- `strict_part`: exact part surface only
- `expanded_context`: includes neighboring parts (slower)
- Always specify `part_ids` for models > 30K elements

### Performance

| Model Size | geometry/overview | surfaces/extract | geometry/analyze |
|------------|------------------|-----------------|-----------------|
| < 10K | < 0.1s | < 1s | < 5s |
| 10-30K | < 0.1s | 1-3s | 5-30s |
| 30-100K | < 0.1s | 1-5s (auto-limited) | fast_mode forced |
| > 100K | < 0.1s | specify part_ids | not recommended |

## Node Query Workflow

```
GET /documents/{id}/nodes/{node_id} → single node coordinates
POST /documents/{id}/nodes/query → batch query by ID list
POST /documents/{id}/nodes/spatial-query → query by center+radius or bbox
```

## Manual / RAG Workflow

```
1. GET /manual/lookup?keyword=*MAT_024 → exact keyword entry
2. POST /manual/rag/query {"query": "...", "top_k": 5} → semantic search
3. GET /documents/{id}/manual/coverage → which keywords have manual entries
4. POST /documents/{id}/qa {"question": "..."} → AI-powered QA
```

## Result File Workflow

```
1. POST /documents/{id}/upload-result (file: glstat) → auto-parse + summary
2. GET /documents/{id}/results → list uploaded files
3. POST /documents/{id}/results/{filename}/parse → manual parse trigger
4. GET /documents/{id}/result-summary → physical quantities (max displacement, force, energy)
5. GET /documents/{id}/results/csv/{name} → download CSV
```

## Admin Workflow

```
1. POST /auth/register-admin → create first admin (no secret needed)
2. GET /admin/settings → view system settings
3. PUT /admin/settings {"allow_registration": "false"} → lock down
4. GET /admin/users → list all users
5. GET /admin/user/{id}/detail → user detail with API key
6. PUT /admin/users/{id}/permissions → change permissions
```

## WebSocket Agent

```
WS /ws/agent/{session_id}
Send: {"type": "chat", "content": "...", "document_id": "doc_xxx", "api_key": "ak_xxx"}
Receive: plan → tool_start → tool_result → text_delta(s) → done
```

## Key Notes

- `document_id` is stable (hash-based, same file = same ID)
- Result files stored per document, persist across restarts
- Large models auto-degrade: fast_mode, limited faces/vertices
- Agent has 16 tools matching the API capabilities
- All data persists in SQLite + filesystem
