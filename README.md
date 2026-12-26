# Master Big Peg

How large a square must a simple polygon inscribe if it encloses a unit disk? **There is no positive lower bound.** A polygon with just 16 vertices can enclose that disk and inscribe exactly one square, with side length as small as desired. This disproves the polygonal Big Peg conjecture.

An inscribed square has all four vertices on the boundary. Its edges need not lie inside the polygon.

## Papers

[The size of inscribed squares and crosspolytopes](papers/inscribed-squares-and-crosspolytopes.pdf) gives the counterexample in §2. After rescaling, the polygon encloses a unit disk and its unique square has side $160\sqrt{2}/T$ for $T \ge 100$. Doubling $T$ halves the side length. The paper also treats real analytic curves, grid polygons and regular crosspolytopes in higher dimensions.

[Inscribed square multiplicities by side length and cyclic order](papers/realization-of-inscribed-square-multiplicities.pdf) classifies the possible counts of inscribed squares on a smooth Jordan curve by side length and by the order in which the curve meets their vertices. Theorem 1.1 treats all three cyclic orders simultaneously. For example, a curve can enclose an arbitrarily large disk and inscribe exactly three squares, all of side 1, one of each type.

## Polygon constructions

| Family | What the certificate shows |
| --- | --- |
| [10 vertices](constructions/10-vertices/) · [ZIP](archives/Big_Peg_10_Vertices.zip) | Two vertices recede to infinity as $t$ tends to zero. The polygon encloses a disk of radius $8/5$ while its only square shrinks. The interval check covers $0 < t \le 1/1000$. |
| [12 vertices](constructions/12-vertices/) · [ZIP](archives/Big_Peg_12_Vertices.zip) | All three lobes stay bounded. For sufficiently small positive $t$, the same disk fits inside and the unique square again shrinks to zero. |
| [16-vertex windmill](constructions/near_convex_windmill_certificate.py) | In this separate construction, the four junctions form the only square. Its side is $60\sqrt{2}\,\delta^8$ in unscaled coordinates, and the polygon encloses a unit disk for $0 < \delta \le 1/1000$. |

## Verification

Run from the repository root with Python 3 and assertions enabled. All four scripts use only the standard library.

```sh
python3 constructions/10-vertices/certificates/tl1_escape10_certificate.py
python3 constructions/10-vertices/certificates/tl1_escape_explicit_interval.py
python3 constructions/12-vertices/certificates/big_peg_12_certificate.py
python3 constructions/near_convex_windmill_certificate.py
```

The windmill script reports 16 assignments for one square. Each junction belongs to two edges, so the same four vertices appear in $2^4$ edge assignments.
