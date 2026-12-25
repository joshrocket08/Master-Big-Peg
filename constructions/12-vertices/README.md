# TL1 • 12-vertex Big Peg construction

Choose a positive parameter t. Connect the following vertices in order and close the polygon by joining vertex 12 to vertex 1.

| Vertex | x | y |
|---:|---:|---:|
| 1 | `13t` | `0` |
| 2 | `0` | `4` |
| 3 | `-8` | `4 - 15t` |
| 4 | `-8 - 8t` | `0` |
| 5 | `-36t` | `13t` |
| 6 | `-4` | `0` |
| 7 | `-4` | `-4` |
| 8 | `-2t` | `-4` |
| 9 | `0` | `-14t` |
| 10 | `t` | `-8` |
| 11 | `4` | `-8` |
| 12 | `4` | `0` |

The three lobes remain bounded as t approaches zero from above. The vertices are A + t B. The certificate applies for all sufficiently small positive t.

## Verification

Run these commands from the extracted folder using Python 3 with assertions enabled. Only the standard library is required.

```sh
python3 certificates/big_peg_12_certificate.py
```

The coefficient record in `constructions.json`, the Python scripts and the archived verification output come from the TL collection in Big Peg Complete. The table above expands that record into individual coordinates.
