# ASCII Result File Parsing Reference

## Upload and Parse

```http
POST /documents/{document_id}/upload-result
Content-Type: multipart/form-data
X-API-Key: <key>
file: <result file binary>
```

Returns parsed summary with key physical quantities + CSV file paths.

## Manual Parse (for already uploaded files)

```http
POST /documents/{document_id}/results/{filename}/parse
```

## Query Result Summary

```http
GET /documents/{document_id}/result-summary
```

Returns:
```json
{
  "available_results": ["glstat", "nodout", "rcforc"],
  "summaries": {
    "glstat": {"max_kinetic_energy": 8002490, "max_internal_energy": 7788030, "final_energy_ratio": 0.999988, "min_timestep": 6.28e-07},
    "nodout": {"max_displacement": {"magnitude": 16.8, "node_id": 16303, "x": 0.1, "y": -0.3, "z": -16.7, "time": 0.0045}},
    "rcforc": {"max_contact_force": {"magnitude": 597365, "contact": "3_master", "fx": -12000, "fy": 0, "fz": -597200, "time": 0.00315}}
  }
}
```

## Download CSV

```http
GET /documents/{document_id}/results/csv/{csv_filename}
```

Returns the CSV file directly (Content-Type: text/csv).

## Supported File Types

| File | Data Extracted | Key Physical Quantities |
|------|---------------|------------------------|
| **glstat** | Global energy balance | max KE, max IE, energy ratio, min timestep |
| **nodout** | Node displacement/velocity/acceleration | max displacement (magnitude, node_id, time) |
| **rcforc** | Contact forces per interface | max contact force (magnitude, contact, time) |
| **matsum** | Per-part energy/mass | max internal energy per part |
| **sleout** | Sliding interface energy | slave/master/frictional energy |
| **rbdout** | Rigid body motion | max rigid body displacement |
| **elout** | Element stress/strain | (time steps detected, full extraction pending) |

## CSV Naming Convention

```
{filetype}_{entity_type}{id}_{name}_{side}.csv
```

Examples:
- `glstat_global_energy.csv`
- `rcforc_contact1_set_to_spt1_slave.csv`
- `nodout_node16303.csv`
- `matsum_mat1_concrete.csv`
- `rbdout_rigidbody5.csv`

## Not Supported

- d3plot / binout (binary formats)
- ncforc (too large for full parsing)
- spcforc, bndout (minimal content)
