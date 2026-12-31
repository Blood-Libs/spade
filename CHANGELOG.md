# Changelog

## v0.1.0 (2026-12-31)

- Initial pure Blood (`v0.0.26`) port of `spade 2.15.1`.
- Implemented exact adaptive-precision Shewchuk `orient2d` and `incircle` predicates with stack-only zero-allocation expansion arithmetic.
- Implemented flat-arena DCEL half-edge mesh with compact `u32` handles and Euler invariant verification (`V - E + F = 2`).
- Implemented `DelaunayTriangulation` (incremental insert, Hilbert-sorted `bulk_load`, exact `locate`, `nearest_neighbor`, `convex_hull`, vertex removal).
- Implemented `ConstrainedDelaunayTriangulation` (constraint insertion, conflict resolution, intersection splitting, constraint removal, constrained Lawson legalization).
- Implemented Voronoi dual extraction (circumcenters, Voronoi edges/cells, shoelace cell areas, Sutherland-Hodgman box clipping).
- Implemented zero-allocation barycentric interpolation and Sibson natural-neighbor interpolation with gradient estimation.
- Added full unit test suite, `@budget(max_heap_allocs: 0)` hot-path proofs, and `std.Tape` property tests.
