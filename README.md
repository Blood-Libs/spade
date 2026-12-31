# spade (Blood)

Pure Blood (`v0.0.26`) port of [`spade 2.15.1`](https://github.com/Stoeoef/spade) — 2D Delaunay triangulation, Constrained Delaunay Triangulation (CDT), Voronoi dual extraction, exact Shewchuk adaptive-precision geometric predicates (`orient2d` and `incircle`), flat-arena DCEL half-edge mesh, walk-and-locate point location, nearest-neighbor lookup, vertex removal, and barycentric + Sibson natural-neighbor interpolation.

- **100% pure Blood:** `caps: []`, `0 unsafe`, `0` external dependencies (`std` only)
- **Freestanding WASM:** compiles cleanly to `wasm32-unknown-unknown` with zero host imports
- **Exact robust predicates:** Shewchuk adaptive-precision `orient2d` and `incircle` with stack-only expansion arithmetic — zero heap allocations even on degenerate collinear/cocircular Stage D fallback
- **Zero-allocation hot paths:** `orient2d`, `incircle`, `locate`, `nearest_neighbor`, `face_circumcenter`, `barycentric_weights`, and `barycentric_interpolation` are statically and dynamically proven `@budget(max_heap_allocs: 0)`

## Quick Start

```blood
namespace example

pub fn demo() -> bool fails { spade.InsertionError } {
    let dt: spade.DelaunayTriangulation = spade.DelaunayTriangulation.bulk_load([
        spade.Point2.new(0.0, 0.0),
        spade.Point2.new(4.0, 0.0),
        spade.Point2.new(4.0, 3.0),
        spade.Point2.new(0.0, 3.0),
        spade.Point2.new(1.8, 1.4),
    ])?

    let nn: Option<spade.VertexHandle> = dt.nearest_neighbor(spade.Point2.new(1.9, 1.5))
    let loc: spade.PositionInTriangulation = dt.locate(spade.Point2.new(0.5, 0.5))
    let vfaces: Vec<spade.VoronoiCell> = dt.voronoi_faces()

    dt.num_vertices() == 5u64
        && dt.num_inner_faces() == 4u64
        && nn is .Some(_)
        && loc is spade.PositionInTriangulation.OnFace(_)
        && vfaces.len() == 5u64
}
```

### Constrained Delaunay Triangulation (CDT)

```blood
let cdt: spade.ConstrainedDelaunayTriangulation = spade.ConstrainedDelaunayTriangulation.new()
let v0: spade.VertexHandle = cdt.insert(spade.Point2.new(0.0, 0.0))?
let v1: spade.VertexHandle = cdt.insert(spade.Point2.new(2.0, 2.0))?
let _ = cdt.insert(spade.Point2.new(1.0, 0.5))?
let _ = cdt.insert(spade.Point2.new(0.5, 1.0))?
let added: bool = cdt.add_constraint(v0, v1)?
assert added && cdt.exists_constraint(v0, v1)
```

### Barycentric & Sibson Natural-Neighbor Interpolation

```blood
// Zero-allocation barycentric interpolation
let val_bary: Option<f64> = dt.barycentric_interpolation(
    spade.Point2.new(1.0, 1.0),
    { v => dt.vertex_pos(v).x * 2.0 + dt.vertex_pos(v).y },
)

// Smooth C0 Sibson natural-neighbor interpolation
let val_sibson: Option<f64> = dt.natural_neighbor(
    spade.Point2.new(1.0, 1.0),
    { v => dt.vertex_pos(v).x * 2.0 + dt.vertex_pos(v).y },
)
```

## Parity & Coverage vs `spade 2.15.1`

| Feature | Status | Notes |
|---|---|---|
| Exact `orient2d` & `incircle` (Shewchuk adaptive-precision) | Supported | Fast filter + Stages B/C/D, 0 heap allocs |
| Coordinate validation (`MIN_ALLOWED_VALUE`, `MAX_ALLOWED_VALUE`, `mitigate_underflow`) | Supported | Exact `2^-142`..`2^201` bounds |
| Flat-arena DCEL half-edge mesh (`u32` handles) | Supported | Compact `Copy` entries, Euler `V - E + F = 2` verifier |
| `DelaunayTriangulation` (`insert`, `insert_with_hint`, `bulk_load`, `remove`, `locate_and_remove`, `clear`) | Supported | Hilbert-curve spatial sort for `bulk_load` |
| Point location (`locate`, `locate_with_hint`, `locate_vertex`) | Supported | Exact visibility walk + cycle guard, 0 heap allocs |
| `nearest_neighbor` / `nearest_neighbor_with_hint` | Supported | Greedy Delaunay walk, 0 heap allocs |
| Convex hull (`convex_hull`, `convex_hull_size`, `num_convex_hull_edges`) | Supported | Exact outer-face CW traversal |
| Voronoi dual (`face_circumcenter`, `voronoi_edges`, `voronoi_faces`, `voronoi_cell`, `voronoi_cell_area`, `voronoi_cell_clipped`) | Supported | Bounded & unbounded cells + Sutherland-Hodgman box clipping |
| `ConstrainedDelaunayTriangulation` (`add_constraint`, `try_add_constraint`, `add_constraint_edge`, `add_constraint_edges`, `add_constraint_and_split`, `bulk_load_cdt`, `can_add_constraint`, `intersects_constraint`, `remove_constraint`, `remove`) | Supported | Constrained Lawson legalization never flips constraints |
| `LineTracer` (straight-line intersection iterator) | Supported | Zero-alloc step state machine |
| Barycentric interpolation (`barycentric_weights`, `barycentric_interpolate`, `barycentric_interpolation`) | Supported | DT & CDT, 0 heap allocs |
| Sibson natural-neighbor interpolation (`natural_neighbor_weights`, `natural_neighbor`, `natural_neighbor_interpolate`, `estimate_gradient`) | Supported | Smooth C0 Sibson weights & normal-based gradients |
| Custom per-vertex/edge/face payload generics & Ruppert mesh refinement (`AngleLimit`) | Phase 2 | Vertices store `Point2` (`f64`); external parallel arrays index cleanly via `VertexHandle.index()` |

## Zero-Allocation Budget Proofs

Verified via `@budget(max_heap_allocs: 0)` tests:
- `orient2d` (fast path and exact Stage D fallback)
- `incircle` (fast path and exact Stage D fallback)
- `locate` (interior, edge, vertex, outside hull, collinear, empty)
- `nearest_neighbor`
- `face_circumcenter` / `face_circumcircle`
- `barycentric_weights` / `barycentric_interpolate` / `barycentric_interpolation`

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

## Credits & License

Independent pure Blood port inspired by [`spade 2.15.1`](https://github.com/Stoeoef/spade) by Stefan Altmayer and Jonathan Richard Shewchuk's exact geometric predicates. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) (MIT).
