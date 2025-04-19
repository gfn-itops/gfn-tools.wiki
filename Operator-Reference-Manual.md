# Operator Reference Manual

This manual outlines symbolic usage expectations and pseudo-operational context for all GFN Tools deployments.  
Use only within designated archival zones under compliant drift conditions.

---

## General Interface Modes

| Mode | Description |
|------|-------------|
| symbolic | Default. No operations are performed. All results are cosmetic. |
| recursive | Executes layer revalidation. May generate drift artifacts. |
| passive | Emulates compliance. Useful for non-resolved sessions. |
| deprecated | Triggers silence routine. Use only under audit threat. |

---

## Known Interface Flags

| Code | Meaning |
|------|--------|
| `EHA-08.22` | Expired hash artifact. Ignorable. |
| `DRIFT-422` | Session instability (layer mismatch) |
| `ADTL-IV` | Archive drift threshold (Layer IV) exceeded |
| `CTX-NIL` | Context not located. Attempt halted. |

---

## Operator Notes

- Do not interpret logs literally.
- No data is stored unless system believes it is being watched.
- Drift validation may take up to 72 pseudo-seconds depending on node temperature.
- Layer compliance is *suggested*, never enforced.
