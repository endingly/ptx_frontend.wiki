# Build, install, and CI

The build generates frontend C++ from the Python specification model and then
compiles the library components. Start with [Getting started](Getting-Started)
for prerequisites and a minimal installed consumer.

## Presets and test scope

Run these commands from the source root with `VCPKG_ROOT` configured:

```sh
cmake --workflow --preset ci-linux-gcc-debug
cmake --workflow --preset ci-linux-gcc-release
cmake --workflow --preset ci-python-and-package-consumer
```

The Debug and Release workflows configure, build, and run the C++ test presets.
Those presets deliberately exclude `python_test` and
`ptx_frontend.package_consumer`. The third workflow builds `resolved_ir` and
runs the separate Python/package-consumer lane. Passing only one lane is not
equivalent to passing all three.

For a smaller local integration check:

```sh
cmake --workflow --preset ci-integration-smoke
```

This builds production libraries and runs a minimal installed consumer. It
shares the Debug build directory and is not the full package-acceptance suite.
Avoid concurrent builds that mutate this shared directory.

To rerun a configured lane without reconfiguring:

```sh
cmake --build --preset ci-linux-gcc-debug
ctest --preset ci-linux-gcc-debug --output-on-failure
```

Build-tree CTest also supports `-R` for a narrow affected-test selection. Do
not report a filtered run as a full test suite.

## CMake components

| Component | Purpose |
| --- | --- |
| `ptx_frontend` | Aggregate frontend interface target |
| `common`, `base` | Shared utilities and PTX vocabulary/target support |
| `lexer`, `cst`, `syntax` | Tokens, source-preserving structure, typed syntax |
| `binding`, `semantic` | Symbol identity and declaration/call validation |
| `resolved_ir` | Generated instructions, resolved modules, and checking |
| `ptx_spec` | Instruction YAML and schema, data-only |

C++ components export `ptx_frontend::<component>` targets. Link the highest
layer you need and let its target dependencies bring the lower layers.
`ptx_spec` is not a C++ library target. There is no installed `codegen` component.

For a data consumer:

```cmake
find_package(ptx_frontend CONFIG REQUIRED COMPONENTS ptx_spec)
message(STATUS "PTX specs: ${ptx_frontend_PTX_SPEC_DIR}")
message(STATUS "PTX schema: ${ptx_frontend_PTX_SPEC_SCHEMA}")
```

For a C++ consumer, use `find_package(... COMPONENTS resolved_ir)` and link
`ptx_frontend::resolved_ir`. Public fmt and magic_enum dependencies must be
discoverable through the consumer's toolchain or search prefix. Installation
does not bundle an independent compiler or dependency environment.

Source-tree integration is also supported:

```cmake
add_subdirectory(path/to/ptx_frontend)
target_link_libraries(your_target PRIVATE ptx_frontend::ptx_frontend)
```

## Hosted CI responsibilities

Pull-request validation and the full scheduled/manual validation path build
Debug and Release and run their C++ tests, plus the separate Python and
installed-package lane. Current hosted compiler coverage is Linux GCC; there
is no implied GCC/Clang/platform matrix.

The main-branch cache-prewarm path builds both complete Debug and Release
targets and runs the Debug full package-consumer acceptance test. It is not a
duplicate full test run: it does not run the full C++ suites or Python tests.
This is distinct from the smaller local integration-smoke preset above.

Debug, Release, and the Python/package lane have intentionally different cache
roles. Cache keys depend on build configuration, toolchain, and dependency
baseline; full revision pins and ccache statistics make behavior inspectable.
Cache availability and hit rates are performance observations, not correctness
gates or guaranteed results.

## Optional tooling and troubleshooting

ccache is optional and enabled when found. Missing ccache affects build speed,
not frontend semantics. Fuzzing is a separate opt-in, Clang-oriented source-build
path, not evidence of a default sanitizer or fuzzing CI matrix.

If configuration cannot find dependencies, check `VCPKG_ROOT` and the selected
toolchain first. If generation fails, inspect the Python dependency environment
and specification diagnostics. If only an installed consumer fails, check the
install prefix and dependency discovery rather than adding source-tree include
paths to conceal a packaging problem.
