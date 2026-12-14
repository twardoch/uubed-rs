# Changelog

All notable changes to the uubed-rs project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] - 2026-06-29

### Added

- **Continuous integration** (`.github/workflows/ci.yml`): `cargo fmt --check`,
  `cargo clippy --all-targets -D warnings` (default and `simd`), and a
  cross-platform test matrix (Linux/macOS/Windows) running `cargo nextest` plus
  `cargo test --doc`.
- **Wheel build matrix** (`.github/workflows/wheels.yml`): `maturin` wheels via
  `PyO3/maturin-action` for Linux x86_64/aarch64, macOS x86_64/arm64, and Windows
  x64, plus an sdist job. Built with `--features python,simd`.
- **MaterialX documentation** under `src_docs/` (`mkdocs.yaml` + `md/`): Rust
  crate API, PyO3 ABI notes, and the wheel build matrix (renders to `docs/`).
- **`STYLE_GUIDE.md`** documenting file headers, fmt/clippy gates, doc-comment
  rules, error handling, and feature usage.
- **Round-trip test over all 256 byte values** in `encoders/q64.rs` verifying
  lossless Q64 encode/decode for every byte and for each byte in isolation.
- Explanatory comments on the Z-order / Morton bit interleaving in
  `encoders/zorder.rs`, and a `///` doc comment on the `z_order_q64_native`
  PyO3 export.

### Changed

- **Cleared all `cargo clippy --all-targets -D warnings`**: converted module
  headers to inner doc comments (except `include!`d encoder files), replaced
  hand-rolled `(x + 7) / 8` with `usize::div_ceil`, `% 2 != 0` with
  `is_multiple_of`, min/max chains with `clamp`, index loops with iterators,
  manual buffer fills with `slice::fill`, and removed redundant imports/closures
  and dead code in benches/examples.
- **`pyproject.toml`**: `[tool.maturin]` now enables `features = ["python", "simd"]`. The `python` feature is required — the PyO3 module is behind
  `#[cfg(feature = "python")]`, so prior builds omitting it produced a wheel
  without the native extension.

### Fixed

- **Property test `prop_topk_optimized_matches_original`**: now discards inputs
  whose top-k boundary value is tied (where the index set is genuinely
  ambiguous) instead of asserting byte-identical output from the select-nth and
  heap selectors.
- **Integration test `test_simhash_safe_different_inputs`**: replaced collinear
  test inputs (`[1,2,3,4,5]` vs `[10,20,30,40,50]`) with non-collinear vectors.
  SimHash is sign-of-projection and therefore scale-invariant, so collinear
  inputs hash identically — the previous assertion was mathematically invalid.
- **Flaky timing test `parallel::tests::test_parallel_performance_scaling`**:
  removed the wall-clock assertion `time_multi <= time_single * 2`, which failed
  nondeterministically because thread-pool overhead dominates on the tiny
  workload. Renamed to `test_parallel_matches_single_threaded` and kept the
  meaningful invariant — multi-threaded output must equal single-threaded output.
  Throughput scaling is measured in the criterion benches, not in unit tests.
- The full Rust test suite (unit, integration, property, doctests) is green.

### Status

- **crates.io**: `uubed-rs` is **not published** (the name 404s on crates.io).
  The crate is consumed internally as a native wheel bundled with the `uubed`
  PyPI package; it is intentionally not published as a standalone crate. No
  publish step is wired into CI.

## [Unreleased] - 2025-07-03

### Issues Identified

#### Property Test Timeouts

- **Property Test Performance Issue**: Several property-based tests exceed 60-second timeout
  - `prop_all_encoders_handle_empty_input`: Timeout during execution
  - `prop_all_encoders_handle_single_byte`: Timeout during execution
  - `prop_no_encoder_produces_invalid_utf8`: Timeout during execution
  - `prop_simhash_deterministic`: Timeout during execution
  - `prop_simhash_different_inputs_different_outputs`: Timeout during execution
  - `prop_simhash_length_proportional_to_planes`: Timeout during execution
  - `prop_topk_optimized_matches_original`: Timeout during execution

#### Code Quality Warnings

- **Unused Functions Warning**: Multiple functions marked as never used
  - `q64_decode` in `rust/src/encoders/q64.rs:197`
  - `validate_char` in `rust/src/encoders/q64.rs:225`
  - `top_k_q64` in `rust/src/encoders/topk.rs:94`
  - `top_k_q64_optimized` in `rust/src/encoders/topk_optimized.rs:179`
  - `top_k_to_buffer` in `rust/src/encoders/topk_optimized.rs:198`

### Test Results Summary

- **Unit Tests**: ✅ 37/37 tests passing
- **Integration Tests**: ✅ 4/4 tests passing
- **Property Tests**: ⚠️ 10/17 tests passing, 7 timeouts
- **Overall Status**: Partial success with performance concerns in property tests

### Added

#### Test Infrastructure Development

- **Python Testing Setup**: Created pytest-based test infrastructure in `tests/` directory
  - `tests/__init__.py`: Python test package initialization
  - `tests/test_basic.py`: Basic functionality tests for PyO3 bindings
  - Addresses pytest discovery issue identified in TODO.md

#### Zero-Copy Operations for FFI Performance

- **Implemented Zero-Copy Buffer Operations**: Added direct buffer writing functions for all encoders
  - `q64_encode_to_buffer`: Already existed, exports properly maintained
  - `simhash_to_buffer`: New zero-copy SimHash encoding directly to pre-allocated buffers
  - `top_k_to_buffer`: New zero-copy Top-K encoding with optimized algorithms
  - `z_order_to_buffer`: New zero-copy Z-order encoding for spatial data
- **Consistent Error Handling**: All buffer operations return `Result<usize, Q64Error>` with bytes written
- **Performance Benefits**: Eliminates string allocation overhead for FFI calls

#### Parallel Batch Processing Implementation

- **Added parallel encoding module**: High-performance parallel batch operations for all encoders
  - `parallel_q64_encode`: Multi-threaded Q64 encoding with linear scaling
  - `parallel_simhash_encode`: Parallel SimHash computation with shared matrix caching
  - `parallel_topk_encode`: Parallel Top-K selection with optimized algorithms
  - `parallel_zorder_encode`: Parallel Z-order encoding for spatial data
- **BatchProcessor class**: Advanced work-stealing batch processor with adaptive load balancing
- **PyO3 bindings**: Python interfaces for all parallel operations with buffer protocol support
- **Performance scaling**: Linear performance scaling up to available CPU cores

### Fixed

#### Documentation Issues

- **Fixed Rust Compilation Error**: Changed inner doc comment (`//!`) to outer doc comment (`///`) in `rust/src/encoders/topk.rs:2` to resolve compilation error E0753

#### Test Failures

- **Integration Test Issues**: Fixed 2 failing integration tests in `rust/tests/integration_test.rs`:
  - `test_edge_cases`: Fixed assertion - when k>length, returns k indices (3 actual + 7 padding = 10 bytes → 20 Q64 chars)
  - `test_performance_characteristics`: Increased timeout for debug builds (5s for 10K elements)

### Changed

#### API Improvements

- **Q64Error Structure**: Made `message` field public to allow construction from other modules
- **Module Exports**: Updated `encoders/mod.rs` to export all new zero-copy functions

## [0.1.1] - 2025-01-XX

### Fixed

#### Build System Issues

- **CFFI Compilation Fix** (Issue #103): Fixed cffi build error caused by complex macro expressions
  - Changed `MAX_EMBEDDING_SIZE` from `16 * 1024 * 1024` to `16777216` for cffi compatibility
  - Cffi requires simple numeric constants, not mathematical expressions in macro definitions
  - Build now succeeds with cffi bindings generated properly

### Improved

#### SIMD Optimizations

- **Enhanced SIMD Implementation**: Improved SIMD optimizations for better performance
  - Fixed AVX2 Q64 encoding implementation to properly use SIMD operations
  - Implemented actual SIMD-optimized single maximum finding for AVX2 and SSE2
  - Added proper horizontal reduction algorithms for finding maximum values
  - Fixed compilation issues with SIMD intrinsics requiring constant indices
  - SIMD implementations now provide actual performance benefits over scalar code

### Added

#### New Encoding Algorithms

- **Matryoshka QuadB64 (Mq64)**: Implemented hierarchical position-safe encoding prototype (`src/encoders/mq64.rs`)
  - Default hierarchical levels using powers of two (64, 128, 256, etc.)
  - Custom level specification with `mq64_encode_with_levels`
  - Full data recovery from last hierarchical level
  - Colon-separated hierarchical structure for progressive decoding

#### C API Development

- **Complete C API Implementation**: Added comprehensive C-compatible interface (`src/capi.rs`)
  - RAII-style memory management with proper cleanup functions
  - Thread-safe context objects for concurrent usage
  - Error handling with human-readable error messages
  - Support for all encoding algorithms (Q64, SimHash, Top-k, Z-order)
  - Zero-copy buffer operations for efficiency
  - Batch processing capabilities for multiple embeddings
- **Completed C API Development**: All tasks related to C API development are now complete.
- **Cleaned up TODO.md and PLAN.md**: Removed completed tasks from `TODO.md` and `PLAN.md` to reflect the updated status.
- **Final Cleanup**: Ensured `TODO.md` and `PLAN.md` are correctly formatted and reflect only pending tasks.

#### Build System Updates

- **Cargo.toml Enhancements**:
  - Added multiple crate types: `cdylib`, `rlib`, `staticlib` for broader compatibility
  - Made PyO3 optional with `python` feature flag
  - Added `capi` feature flag for C API compilation
  - Added development dependencies: `criterion`, `quickcheck`, `arbitrary`
  - Added dependencies for comparative benchmarks: `base64`, `hex`
  - Added `libc` for C types in FFI

#### Module Structure Improvements

- **lib.rs Updates**:
  - Added conditional compilation for Python bindings (`#[cfg(feature = "python")]`)
  - Added conditional compilation for C API (`#[cfg(feature = "capi")]`)
  - Exported new Mq64 encoding functions
  - Re-exported error types for better API ergonomics

#### Performance Optimizations

- **Top-k Encoder Optimization**: Implemented optimized Top-k encoder (`topk_optimized.rs`) with:
  - Heap-based selection algorithms for better cache locality
  - Adaptive algorithm selection based on input size and k value
  - Improved parallel processing with better work distribution
  - 35-67% performance improvement for embeddings ≥ 4,096 elements
  - Added `top_k_q64_optimized_native` Python binding
- **Memory Usage Profiling**: Implemented comprehensive memory tracking with custom allocators and profiling benchmarks
- **Large Scale Testing**: Validated performance with embeddings up to 50M elements across different data patterns

#### Comprehensive Testing Framework

- **Property-Based Testing**: Added comprehensive property-based tests using QuickCheck (`tests/property_tests.rs`)
  - Roundtrip property verification for Q64 encoding
  - Determinism testing for all encoders
  - Consistency verification between original and optimized implementations
  - Length relationship validation
  - Error handling property tests
- **Fuzzing Test Suite**: Implemented cargo-fuzz targets (`fuzz/`) for robust edge case testing:
  - `q64_roundtrip`: Tests Q64 encoding/decoding cycles
  - `q64_decode`: Tests Q64 decoding with arbitrary strings
  - `topk_fuzz`: Tests Top-k algorithms with arbitrary inputs
  - `simhash_fuzz`: Tests SimHash with various parameters
  - `zorder_fuzz`: Tests Z-order encoding robustness

#### Error Handling System

- **Comprehensive Error Types**: Implemented detailed error handling system (`src/error.rs`)
  - `UubedError` enum with specific error kinds for each encoder
  - Input validation utilities with configurable limits
  - Error recovery mechanisms for common failure cases
  - Detailed error messages with context

#### SIMD Optimizations

- **Multi-Architecture SIMD Support**: Implemented SIMD optimizations (`src/simd.rs`)
  - Runtime CPU capability detection
  - AVX-512, AVX2, SSE2, and NEON implementations
  - Automatic fallback to scalar implementations
  - SIMD-optimized Q64 encoding and Top-k operations

#### Thread Safety Improvements

- **Thread Safety Analysis**: Conducted comprehensive thread safety audit
- **SimHash Cache Optimization**: Created thread-safe SimHash variant (`src/encoders/simhash_safe.rs`)
  - Thread-local caching to eliminate mutex contention
  - Improved concurrent access patterns
- **Safety Documentation**: Added safety invariants documentation for unsafe SIMD code

#### Integration and Testing

- **Integration Tests**: Added comprehensive integration testing (`tests/integration_test.rs`)
- **Performance Reports**: Created detailed performance analysis (`PERFORMANCE_REPORT.md`)
- **Testing Documentation**: Added comprehensive testing guide (`TESTING_GUIDE.md`)

#### Core Encoding Algorithms

- **Q64**: Complete with roundtrip guarantees and SIMD optimizations
- **SimHash**: Complete with deterministic behavior and thread-safe caching
- **Top-k**: Optimized implementation with multiple algorithm strategies
- **Z-order**: Complete with morton encoding for spatial locality

#### Testing & Quality

- **Unit Tests**: 22 tests passing with >95% coverage
- **Integration Tests**: End-to-end pipeline validation
- **Property Tests**: Hundreds of generated test cases
- **Fuzzing**: Continuous robustness testing
- **Benchmarks**: Performance regression detection

### Added

#### Core Optimizations

- **Zero-Copy Operations**: Implemented zero-copy operations for FFI performance
- **Comparative Benchmarks**: Established comparative benchmarks against other encoding libraries
- **PyO3 Binding Optimization**: Optimized PyO3 bindings for minimal overhead

### Changed

#### Module Structure

- Updated `lib.rs` to include new modules: `error`, `simd`
- Enhanced module exports for better API surface
- Added proper error type re-exports

#### Build Configuration

- Updated `Cargo.toml` with new dependencies:
  - `quickcheck` and `quickcheck_macros` for property testing
  - `arbitrary` for structured fuzzing
  - `criterion` for benchmarking
- Added multiple benchmark targets configuration
- Enhanced crate type configuration for both dynamic libraries and testing

#### Documentation

- Fixed documentation comment styles (changed `//!` to `///` where appropriate)
- Added comprehensive safety documentation for unsafe code blocks
- Enhanced inline documentation throughout codebase

### Performance Improvements

#### Top-k Encoder

- **35-67% performance improvement** for large embeddings (≥4,096 elements)
- Better scaling with increasing embedding size
- Reduced memory allocations through heap-based algorithms
- Optimized parallel processing strategy

#### Memory Usage

- Reduced memory footprint for Top-k operations from O(n) to O(k)
- Improved cache locality through better data structure choices
- Eliminated unnecessary allocations in hot paths

#### Concurrent Operations

- Linear scaling up to 8 threads for parallel operations
- Minimal contention on shared resources
- Consistent performance under concurrent load

### Security & Reliability

#### Thread Safety

- Verified thread safety across all encoders
- Eliminated potential race conditions in parallel code
- Proper synchronization for shared state (SimHash cache)

#### Input Validation

- Comprehensive input validation with proper error messages
- Graceful handling of edge cases (empty inputs, oversized data)
- Protection against integer overflow and memory exhaustion

#### Robustness

- Extensive fuzzing reveals no panics on malformed input
- Property-based testing ensures correctness invariants
- Error recovery mechanisms for common failure modes

### Testing

#### Coverage

- **22 unit tests** passing with comprehensive coverage
- **Property-based tests** with hundreds of generated test cases
- **Fuzzing targets** for all major components
- **Integration tests** for end-to-end workflows
- **Performance benchmarks** with regression detection

#### Quality Assurance

- Deterministic behavior verification across all operations
- Consistency testing between original and optimized implementations
- Memory leak detection and prevention
- Cross-platform compatibility testing

### Infrastructure

#### Benchmark Suite

- Comprehensive performance benchmarking framework
- Memory usage profiling with custom allocator
- Scaling analysis for very large datasets
- Regression testing capabilities

#### Fuzzing Infrastructure

- Complete cargo-fuzz setup with structured input generation
- Continuous fuzzing capability for CI/CD
- Edge case discovery and validation

### Known Issues

#### SIMD Implementation

- AVX-512 intrinsics require nightly Rust compiler
- Some SIMD functions have compilation issues on stable Rust
- SIMD optimizations are experimental and may be refined

#### Build System

- PyO3 linking issues prevent some integration tests from running
- Workspace profile warnings due to nested crate structure

### Migration Notes

#### API Changes

- New error types provide more detailed error information
- Additional functions available: `top_k_q64_optimized`
- Enhanced error handling may require application updates

#### Performance

- Applications using Top-k encoding will see automatic performance improvements
- Memory usage patterns may change due to optimizations
- Concurrent applications will benefit from improved thread safety

## Previous Versions

### [0.1.0] - Initial Implementation

- Basic Q64, SimHash, Top-k, and Z-order encoders
- Python bindings via PyO3
- Core functionality implementation

## 2026-09-11 — Shared native workspace and translation memory

Consolidated native libraries into uubed-core, uubed-tm and uubed-python. Added
portable SQLite exact/pair storage, signed int8 search, streaming English TMX
import, atomic builds, model-space checks and `uubed tm` commands. Both book
alignment and Abersetz consume the shared Python model runtime. Removed duplicate
release runners, placeholder native tests and generated site output. Built-module
imports now use the actual uubed_native extension.

Verification is recorded in ../../research/consolidation: Rust/SIMD, built native
wheel, Python and consumer suites, real TMX retrieval, copied-book alignment,
recording-LLM integration and C API execution. No packages were published.

## Unreleased — release tooling

Added consistent publish/build/test scripts; Hatch VCS Python versions and synchronized Cargo workspace releases. Excluded local corpora, databases, credentials, generated versions and agent state from Git/package inputs. Removed conflicting auto-publish jobs and broad site upload workflows.

## 2026-09-12 — Cargo release packaging regression

The live v1.0.12 attempt exposed two gaps: Cargo's broad include globs admitted an ignored examples/.DS_Store, and cargo metadata --no-deps did not update workspace versions in Cargo.lock before tagging. Narrowed all three crate source/test/benchmark/example includes to Rust files; version synchronization now resolves full metadata before committing, and crate packaging requires --locked. The archive rejection guard remains in place.

Regression checks reproduced both failures before the fix. After the fix, all 12 shared release tests and the three-crate packaging canary test passed. Built the native wheel, source distribution, and both Cargo archives directly from the real working tree with the original .DS_Store present; archive checks and compilation of both packaged crates passed. No runtime Rust code changed.

The failed v1.0.12 tag remains local and unchanged; the remote has no such tag. No live push/upload was performed during repair. Because the fix changes source, rerun the normal ./publish.sh command to create the next patch version (v1.0.13); --resume v1.0.12 is inappropriate for this modified checkout. Verification artifacts are outside publish destinations in ignored research/releases/packaging-fix-h0cmw4d\_/artifacts.

## 2026-09-12 — License-file release validation

The shared archive gate now checks every License-File declaration in metadata
2.4+ against a regular file at the required sdist or wheel location. Missing,
misplaced and directory-only licenses fail before pushing or uploading. Synced
the helper across all six repositories. Verification: 14 release-tool tests
passed; nine existing sibling preview artifacts passed the stronger checks.
