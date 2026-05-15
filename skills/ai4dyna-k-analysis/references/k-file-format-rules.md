# K File Format Rules

## I10 Fixed-Width Format (Mandatory for Integer Data Cards)

When generating or modifying integer-list data cards, the AI **MUST** follow these rules:

### Rule 1: Default to I10 fixed-width format

Each integer occupies exactly 10 characters, right-aligned. Maximum 8 fields per line (80 columns total).

```
Correct (I10):
     16303     16304     16305     16306     16307     16308     16309     16310
```

### Rule 2: Never use free-form for integer lists

Even if the source file uses free-form (space/comma-separated), normalize to I10 on output.

```
WRONG (free-form):
16303 16304 16305 16306

WRONG (comma-separated):
16303, 16304, 16305, 16306

CORRECT (I10):
     16303     16304     16305     16306
```

### Rule 3: Validate after every modification

Before submitting to the solver, verify:
- Each integer field is exactly 10 characters wide
- No more than 8 integers per line
- No trailing spaces beyond column 80

### Rule 4: Overflow wraps to next line

If more than 8 integers exist, continue on the next line in the same I10 format:

```
     16303     16304     16305     16306     16307     16308     16309     16310
     16311     16312     16313     16314
```

### Rule 5: Padding with zeros for incomplete lines

If the last line has fewer than 8 entries, pad remaining fields with zeros:

```
     16303     16304     16305         0         0         0         0         0
```

## Applies to these keywords:

- `*SET_NODE_LIST` / `*SET_NODE_LIST_TITLE`
- `*SET_PART_LIST` / `*SET_PART_LIST_TITLE`
- `*SET_SHELL_LIST` / `*SET_SHELL_LIST_TITLE`
- `*SET_SEGMENT`
- `*DATABASE_HISTORY_NODE`
- `*DATABASE_HISTORY_SOLID`
- `*DATABASE_HISTORY_SHELL`
- `*DATABASE_HISTORY_BEAM`

## Real-value cards (E10.0 or E16.0)

For floating-point data cards (node coordinates, material parameters), use:
- Standard: 10-character fields (E10.0 format)
- Long: 16-character or 20-character fields for high precision

The solver auto-detects based on card width. When in doubt, match the source file's format.
