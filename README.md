# Minimum Spanning Tree Blitz — fastest solver

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) [![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/syarifuddin14okt-svg/make-fun-mst-blitz-01/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard) [![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/syarifuddin14okt-svg/make-fun-mst-blitz-01/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

`main.py` (Python 3.13, standard library only) reads the one graph in
`/input/<id>.in` — first line `n m`, then `m` lines `u v w` with 0-based
vertices and `0 <= w < 2^62` — and writes the total weight of a minimum
spanning tree, or `-1` if the graph is disconnected, to `/output/<id>.out`.
Loops and repeated edges are handled, a single vertex answers `0`, and the
total is an exact Python integer, so answers past 2^63 print in full.

## Approach

Kruskal's algorithm, with the constant factors squeezed for CPython:

- **Parsing**: the file's space/LF separators are turned into commas and the
  whole integer list is parsed by the C JSON scanner (`_json.make_scanner`)
  from the standard library. Importing `_json` alone costs well under a
  millisecond, unlike the full `json` package (~13 ms). A
  `map(int, data.split())` fallback covers a missing `_json`.
- **Columns**: the flat number list is split into `u`/`v`/`w` columns with
  C-level slicing (`nums[2::3]` etc.).
- **Ordering (normal case)**: edge *indices* are sorted by weight with
  `sorted(range(m), key=ws.__getitem__)`, so key extraction and the decorated
  sort run in C — faster than sorting `(w, u, v)` tuples or building
  packed-integer keys in a Python comprehension.
- **Ordering (dense case, `m > 30*n`)**: each edge is packed into one int
  (`w<<32 | u<<16 | v`; `n <= 50,000 < 2^16`), heapified in C, and popped in
  weight order. Heapify is O(m); this won big on a near-complete graph but
  lost on sparse ones, hence the ratio switch.
- **Union-find**: negative-size encoding (`parent[root] = -size`), union by
  size, iterative path halving inlined in both Kruskal loops — no recursion
  (a long chain is safe) and no separate size list.
- **Early exits** from the first line alone: `n == 1` → `0`, `m < n-1` → `-1`.

### Revision history

- v1: plain Kruskal — `map(int, split)` parse, sort `(w, u, v)` tuples,
  parent+size union-find. Correct, slowest in every benchmark.
- v2 (round 1): index sort by weight + negative-size union-find.
- v3 (round 2): `_json` C-scanner parsing + heap-packed dense path.
  Bucket-by-weight for tiny weights and a same-parent fast path in find were
  tried and dropped — both measured slower overall.

## Benchmarks

Measured locally (Python 3.12 on a slow shared VM, `time.process_time`,
min of 9 interleaved runs; the grader runs Python 3.13 on faster hardware,
so read these as relative, not absolute). Solver core only, excluding
parsing and interpreter start, on synthetic graphs shaped like the hidden
tests described in the rules:

| shape | n | m | v1 tuple Kruskal | v3 (this entry) |
|---|---|---|---|---|
| practice (real kit file) | 17,600 | 50,600 | 81 ms | 52 ms |
| dense near-complete | 390 | 77,855 | 113 ms | 37 ms |
| repeated weights 1–3 | 27,720 | 87,120 | 152 ms | 61 ms |
| long chain + heavy extras | 49,800 | 59,000 | 113 ms | 74 ms |
| star + heavy extras | 39,600 | 58,080 | 88 ms | 57 ms |
| disconnected, two halves | 49,800 | 59,000 | 109 ms | 61 ms |

Parsing alone, `map(int, data.split())` → `_json` scanner (min of 15):
practice 28.5 → 19.2 ms, repeated-weights 39.8 → 24.3 ms,
dense 40.3 → 29.0 ms.

## Run / test

The grader mounts one case at `/input/<id>.in` and reads `/output/<id>.out`:

```sh
python3 main.py
```

Verified locally against all 7 kit examples (answers 6, -1, 7, 0,
13844065254536904701, -1, and the 17,600-vertex practice test
16852277187083699135348) and against a reference Kruskal on 337 generated
cases covering single vertex, no edges, loops only, zero weights, equal
weights, repeated edges, weights at 2^62-1 with totals past 2^63,
disconnected graphs, and dense graphs exercising the heap path.

## License

MIT — see [LICENSE](LICENSE).
