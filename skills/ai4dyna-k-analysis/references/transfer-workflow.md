# Keyword Transfer Workflow Reference

## Purpose

Transfer keyword definitions (materials, sections, contacts, boundary conditions) from a reference K file to a geometry-only target K file.

## API Endpoints

```http
POST /documents/{target_id}/transfer/preview
X-API-Key: <key>
Body: {"reference_doc_id": "<ref_doc_id>", "confidence_threshold": 0.4, "manual_overrides": {}}
```

```http
POST /documents/{target_id}/transfer/export
X-API-Key: <key>
Body: {"reference_doc_id": "<ref_doc_id>", "output_path": "output.k", "confidence_threshold": 0.4}
```

## Workflow

1. Upload reference K file (complete model) → `ref_doc_id`
2. Upload target K file (geometry only) → `target_doc_id`
3. Preview transfer: `POST /documents/{target_doc_id}/transfer/preview`
4. Review mappings and confidence scores
5. If confidence < 70%, ask user for manual overrides
6. Export: `POST /documents/{target_doc_id}/transfer/export`

## Preview Response

```json
{
  "success": true,
  "mappings": [
    {"target_pid": 1, "ref_pid": 1, "confidence": 0.92, "reasons": ["bbox_overlap", "element_count_similar"]},
    {"target_pid": 2, "ref_pid": 4, "confidence": 0.45, "reasons": ["position_match"]}
  ],
  "warnings": ["Part 3 has low confidence mapping"],
  "stats": {"total_parts": 5, "mapped": 4, "unmapped": 1}
}
```

## Rules

1. Always preview before export
2. If any mapping confidence < 0.7, flag to user
3. CONTROL/DATABASE/CURVE cards are copied verbatim
4. Part ID remapping is automatic based on geometry matching
5. Output path is restricted to `data/exports/` directory (security)

## Limitations

- Requires both files to have compatible geometry (same mesh topology)
- Pure geometry files must have at least `*NODE` and `*ELEMENT_SOLID`
- Cannot transfer between incompatible element types (shell → solid)
