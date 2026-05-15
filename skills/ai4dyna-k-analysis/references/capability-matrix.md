# AI4dyna Capability Matrix (v2.0)

## Server: 104 API Endpoints | 16 Agent Tools | 4 Manual Volumes | 9822 RAG Chunks

## Authentication

ALL endpoints require `X-API-Key` header except:
- `GET /health`
- `POST /auth/register` (can be disabled by admin)
- `POST /auth/register-admin` (first admin only, then requires ADMIN_SECRET)

## Quick Reference

| Intent | Endpoint | Method | Auth |
|--------|----------|--------|------|
| Server status | `/health` | GET | No |
| Register user | `/auth/register` | POST | No |
| Upload K file | `/upload/kfile` | POST | Yes |
| Load from path | `/documents/load` | POST | Yes |
| Model summary | `/documents/{id}/summary` | GET | Yes |
| List parts | `/documents/{id}/parts` | GET | Yes |
| List contacts | `/documents/{id}/contacts` | GET | Yes |
| Contact graph | `/documents/{id}/contacts/graph` | GET | Yes |
| Reference graph | `/documents/{id}/references` | GET | Yes |
| Diagnostics | `/documents/{id}/diagnostics` | GET | Yes |
| Geometry overview | `/documents/{id}/geometry/overview` | POST | Yes |
| Surface extract | `/documents/{id}/surfaces/extract` | POST | Yes |
| Node query | `/documents/{id}/nodes/{node_id}` | GET | Yes |
| Spatial query | `/documents/{id}/nodes/spatial-query` | POST | Yes |
| Part adjacency | `/documents/{id}/parts/adjacency` | GET | Yes |
| Element quality | `/documents/{id}/elements/quality` | GET | Yes |
| Upload result | `/documents/{id}/upload-result` | POST | Yes |
| Parse result | `/documents/{id}/results/{name}/parse` | POST | Yes |
| Result summary | `/documents/{id}/result-summary` | GET | Yes |
| Download CSV | `/documents/{id}/results/csv/{name}` | GET | Yes |
| Manual lookup | `/manual/lookup?keyword=*MAT_024` | GET | Yes |
| Manual RAG | `/manual/rag/query` | POST | Yes |
| AI QA | `/documents/{id}/qa` | POST | Yes |
| Agent tools | `/agent/tools` | GET | Yes |

## Agent Tools (16)

| Tool | Description |
|------|-------------|
| `load_document` | Load K file from server path |
| `get_summary` | Document summary (nodes, elements, parts, contacts, bbox) |
| `list_parts` | List parts with pid, title, mid, secid, element_count |
| `list_contacts` | List contact definitions |
| `contact_graph` | Contact relationship graph |
| `query_nodes` | Query node coordinates by ID list or spatial range |
| `extract_surface` | Extract surface mesh for specified parts |
| `part_adjacency` | Part adjacency graph (shared nodes) |
| `geometry_overview` | Fast topology overview (class, narrative, part info) |
| `diagnostics` | Rule-based model diagnostics |
| `element_quality` | Element quality metrics |
| `keyword_inventory` | Keyword type counts |
| `manual_rag_query` | RAG search over LS-DYNA R16 manuals |
| `manual_lookup` | Exact keyword lookup |
| `query_results` | Query uploaded result summaries (max displacement, force, energy) |
| `parse_pdf_with_mineru` | PDF parsing via MinerU |

## Admin Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/admin/settings` | GET | View system settings |
| `/admin/settings` | PUT | Update settings (registration, upload, agent toggles) |
| `/admin/users` | GET | List all users |
| `/admin/user/{id}/detail` | GET | User detail (API key, permissions, configs) |
| `/admin/user/{id}/projects` | GET | User's projects |
| `/admin/all-projects` | GET | All projects across all users |
| `/admin/users/{id}/permissions` | PUT | Change user permissions |
| `/admin/create-user` | POST | Create user (optionally admin) |
| `/admin/users/{id}` | DELETE | Delete user |
| `/admin/system-info` | GET | System stats |

## System Settings (Admin controlled)

```json
{
  "allow_registration": "true|false",
  "allow_upload": "true|false",
  "allow_agent": "true|false",
  "max_projects_per_user": "20"
}
```

## Response Formats

### Summary
```json
{"document_id": "doc_xxx", "counts": {"nodes": 58642, "elements": 45540, "parts": 5, "contacts": 4}, "node_bbox": {"xmin": -85, "xmax": 85, ...}, "keyword_counts": {"*PART": 5, ...}}
```

### Parts
```json
{"total": 5, "limit": 50, "items": [{"pid": 1, "title": "concrete", "mid": 1, "secid": 1, "node_count": 42000, "element_count": 36300}]}
```

### Contacts
```json
[{"block_id": "blk_23", "keyword": "*CONTACT_AUTOMATIC_SURFACE_TO_SURFACE_ID", "slave_type": "part_set", "slave_id": 1, "master_type": "part", "master_id": 3}]
```

### Geometry Overview
```json
{"topology_class": "multi_body_assembly", "narrative_brief": "模型包含 5 个部件...", "parts": [...], "region_summary": {"part_count": 5, "element_count": 45540}}
```

### Result Summary
```json
{"available_results": ["glstat", "nodout", "rcforc"], "summaries": {"nodout": {"max_displacement": {"magnitude": 16.8, "node_id": 16303, "time": 0.0045}}}}
```

## Performance Notes

| Model Size | Geometry Overview | Surface Extract | Full Analyze |
|------------|------------------|-----------------|--------------|
| < 10K elem | < 0.1s | < 1s | < 5s |
| 10-30K elem | < 0.1s | 1-3s | 5-30s |
| 30-100K elem | < 0.1s | 1-5s (auto-limited) | fast_mode forced |
| > 100K elem | < 0.1s | specify part_ids | not recommended |

## Document ID

Document IDs are **stable** (hash-based): same file always gets the same ID (format: `doc_xxxxxxxxxxxx`). Result files and references persist across server restarts.
