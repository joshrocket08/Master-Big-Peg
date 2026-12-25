# TL1-10 • 10-vertex Big Peg construction

Choose a positive parameter t. Connect the following vertices in order and close the polygon by joining vertex 10 to vertex 1.

| Vertex | x | y |
|---:|---:|---:|
| 1 | `13t` | `0` |
| 2 | `0` | `4` |
| 3 | `-16/t` | `-26` |
| 4 | `-36t` | `13t` |
| 5 | `-4` | `0` |
| 6 | `-4` | `-4` |
| 7 | `-2t` | `-4` |
| 8 | `0` | `-14t` |
| 9 | `4` | `-32/t + 56 - 14t` |
| 10 | `4` | `0` |

The two vertices numbered 3 and 9 move arbitrarily far away as t approaches zero from above. The table gives the actual vertices A/t + B + t C. The certificate multiplies them by t to obtain the polynomial coordinates A + t B + t² C. The second script checks the range 0 < t ≤ 1/1000.

## Verification

Run these commands from the extracted folder using Python 3 with assertions enabled. Only the standard library is required.

```sh
python3 certificates/tl1_escape10_certificate.py
python3 certificates/tl1_escape_explicit_interval.py
```

The coefficient record in `constructions.json`, the Python scripts and the archived verification output come from the TL collection in Big Peg Complete. The table above expands that record into individual coordinates.
