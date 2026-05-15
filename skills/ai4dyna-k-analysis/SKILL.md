---
name: ai4dyna-k-analysis
description: Use this skill when the user wants to analyze LS-DYNA K files (.k/.key/.dyn). Connects to a remote AI4dyna server to parse model structure, run diagnostics, analyze geometry, query the LS-DYNA manual, and interpret simulation results. Requires an API key.
---

# AI4dyna K-File Analysis

## When to Use

- User has a `.k` / `.key` / `.dyn` file and wants analysis
- User asks about parts, materials, contacts, boundary conditions
- User asks about LS-DYNA keywords (e.g. `*MAT_024`, `*CONTACT`)
- User wants model diagnostics or quality checks
- User wants to query simulation results (displacement, force, energy)
- User needs LS-DYNA manual/keyword reference
- User wants node coordinates or spatial queries

## Server

```
BASE_URL = https://ai4dyna.yangy.cn
```

All requests require: `X-API-Key: <key>` (except /health and /auth/register)

## Get API Key

```http
POST {BASE_URL}/auth/register
Content-Type: application/json
{"name": "YourName"}
→ {"api_key": "ak_...", "user_id": "user_..."}
```

Note: Registration can be disabled by admin. If you get 403, contact the admin.

## Workflow

### 1. Upload K File

```http
POST {BASE_URL}/upload/kfile
Content-Type: multipart/form-data
X-API-Key: <key>
file: <K file binary>
→ {"document_id": "doc_xxx"}
```

### 2. Get Summary

```http
GET {BASE_URL}/documents/{document_id}/summary
→ {"counts": {"nodes": 58642, "elements": 45540, "parts": 5, "contacts": 4}, "node_bbox": {...}, "keyword_counts": {...}}
```

### 3. Analyze (pick based on question)

| Question | Call | Speed |
|----------|------|-------|
| Parts/materials? | `GET /documents/{id}/parts?limit=50` | Fast |
| Contacts? | `GET /documents/{id}/contacts` | Fast |
| Issues? | `GET /documents/{id}/diagnostics` | Fast |
| Model shape? | `POST /documents/{id}/geometry/overview` body: `{}` | Fast |
| References? | `GET /documents/{id}/references` | Fast |
| Adjacent parts? | `GET /documents/{id}/parts/adjacency` | Fast |
| Node coordinates? | `GET /documents/{id}/nodes/{node_id}` | Fast |
| Spatial query? | `POST /documents/{id}/nodes/spatial-query` body: `{"center":[x,y,z],"radius":r}` | Fast |
| Surface mesh? | `POST /documents/{id}/surfaces/extract` body: `{"part_ids":[1],"selection_mode":"strict_part"}` | Medium |
| Manual keyword? | `GET /manual/lookup?keyword=*MAT_024` | Fast |
| Manual search? | `POST /manual/rag/query` body: `{"query":"...","top_k":5}` | Fast |
| AI answer? | `POST /documents/{id}/qa` body: `{"question":"..."}` | Medium |
| Max deflection? | `GET /documents/{id}/result-summary` | Fast |

### 4. Result Files

```http
POST {BASE_URL}/documents/{id}/upload-result
file: <glstat/nodout/rcforc binary>
→ {"file_type": "nodout", "summary": {"max_displacement": {"magnitude": 16.8, "node_id": 16303}}}

GET {BASE_URL}/documents/{id}/result-summary
→ {"available_results": ["glstat","nodout"], "summaries": {...}}
```

## Agent Tools (16)

| Tool | Description |
|------|-------------|
| `load_document` | Load K file from server path |
| `get_summary` | Model summary (nodes, elements, parts, contacts, bbox) |
| `list_parts` | List parts with pid, title, mid, secid, element_count |
| `list_contacts` | List contact definitions |
| `contact_graph` | Contact relationship graph |
| `query_nodes` | Query node coordinates by ID or spatial range |
| `extract_surface` | Surface mesh extraction for specified parts |
| `part_adjacency` | Part adjacency graph (shared nodes) |
| `geometry_overview` | Fast topology overview |
| `diagnostics` | Rule-based model diagnostics |
| `element_quality` | Element quality metrics |
| `keyword_inventory` | Keyword type counts |
| `manual_rag_query` | RAG search over LS-DYNA R16 manuals (9822 chunks) |
| `manual_lookup` | Exact keyword lookup (1863 keywords) |
| `query_results` | Query uploaded result data (max displacement, force, energy) |
| `parse_pdf_with_mineru` | PDF parsing via MinerU |

## Authentication & Admin

- All endpoints require `X-API-Key` header
- Admin can disable registration: `PUT /admin/settings {"allow_registration": "false"}`
- Admin can disable uploads: `PUT /admin/settings {"allow_upload": "false"}`
- Permissions: `read`, `write`, `agent`, `admin`
- Document IDs are stable (hash-based, same file = same ID)
- Result files persist across server restarts

## Response Formats

- `GET /parts` → `{"total": N, "items": [{"pid": 1, "title": "concrete", "mid": 1, "element_count": 36300}]}`
- `GET /contacts` → `[{"block_id": "blk_23", "keyword": "...", "slave_type": "part_set", "master_type": "part"}]`
- `GET /diagnostics` → `{"status": "ok", "total": 0, "items": []}`
- `POST /geometry/overview` → `{"topology_class": "multi_body_assembly", "narrative_brief": "...", "parts": [...]}`
- `GET /references` → `{"total_edges": 19, "relation_counts": [{"relation": "uses_material", "count": 5}]}`
- `GET /parts/adjacency` → `{"edges": [{"part_id_a": 1, "part_id_b": 2, "shared_node_count": 1200}]}`
- `GET /result-summary` → `{"summaries": {"nodout": {"max_displacement": {"magnitude": 16.8, "node_id": 16303}}}}`

## LLM Configuration Note

When using an OpenAI-compatible proxy (like sub2api0.zeabur.app) to access Claude models:
- Provider must be set to **"openai"** (not "anthropic")
- Base URL: the proxy address (e.g. `https://sub2api0.zeabur.app`)
- Model: the Claude model name (e.g. `claude-sonnet-4-6`)

## Error Codes

- 401: Missing or invalid API key
- 403: Permission denied (registration/upload disabled, or insufficient permissions)
- 404: Document not found (upload the K file first)
- 400: Invalid request (wrong file type, parse error)

## Limitations

- Binary results (d3plot, binout) not supported — ASCII only
- Models >100K elements: use geometry/overview, avoid full analyze
- Pure BEAM models have no surface to extract
- Material parameter physical validation not available
