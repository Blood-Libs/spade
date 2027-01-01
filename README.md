# spade (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/spade/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/spade/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/spade@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/spade/](https://blood-libs.github.io/spade/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.671 ms | 0.749 ms | Rust 2.23× faster |
| WASM32 `Oz` gz | 20.5 KiB | 49.7 KiB | -59% |
| Native ELF / RSS | 213.0 KiB / 2172 KiB | 470.1 KiB / 2436 KiB | -55% ELF |
| LLVM Tests | 19/19 passed (2.33s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `spade` 2.15.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`16922519182804840173`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Workload — `335-spade` (Blood `spade` vs Rust `spade = "=2.15.1"`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.671 ms/call | 0.749 ms/call | Rust 2.23× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2172 KiB | 2436 KiB | -11% |
| **Native ELF binary** (stripped release) | 213.0 KiB | 470.1 KiB | -55% |
| **Release build time** (cold) | 2.4s | 6.2s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.839 ms/call | 0.946 ms/call | Rust 1.94× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 74.0 KiB / **28.0 KiB** | 166.5 KiB / 55.9 KiB | -50% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 42.5 KiB / **20.5 KiB** | 123.8 KiB / 49.7 KiB | -59% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=19 executed=19 passed=19 failed=0 skipped=0 refused=0` (2.33s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **2.23×** natively (`1.671 ms` vs `0.749 ms`) and Rust leads **1.94×** in WASM32 (-59% `Oz` gz), with `0 unsafe`, `caps: []`, -55% native ELF, and -11% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Independent pure Blood port inspired by [`spade 2.15.1`](https://github.com/Stoeoef/spade) by Stefan Altmayer and Jonathan Richard Shewchuk's exact geometric predicates. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) (MIT).
