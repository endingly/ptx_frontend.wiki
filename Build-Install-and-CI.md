# Build, install, and CI

Source builds generate C++ from the normalized specification model before
compiling seven library components. See [Getting started](Getting-Started)
for CMake 3.28+, Python 3.14+, Ninja, Flex and a C++23 toolchain.

## Presets and tests

The four configure/build/test/workflow presets are `ci-linux-gcc-debug`,
`ci-linux-gcc-release`, `ci-linux-clang-debug` and `ci-linux-clang-release`.
All configure presets enable testing and use the vcpkg manifest through
`VCPKG_ROOT`. Clang presets select Clang 21, llvm-ar/ranlib-21; Linux Clang
configuration also requires LLD (CI installs lld-21).

```sh
cmake --workflow --preset ci-linux-clang-debug
```

Each workflow configures, builds and runs its CTest preset. The example selects
Debug. Test presets
exclude `python_test`. Linux CI separately builds/runs the installed public API
consumer after CTest for the Clang Debug preset. Run Python tests separately after installing requirements:

```sh
.venv/bin/python -m unittest_parallel \
  -s python/tests -t python -p 'test_*.py' --level=module --jobs 4 -v
```

For a focused C++ check in an existing build:

```sh
cmake --build --preset ci-linux-clang-debug
ctest --preset ci-linux-clang-debug -R 'resolved_ir' --output-on-failure
```

A filtered run is not the full suite. Builds sharing a directory must run
serially. There are no `ci-python-and-package-consumer` or
`ci-integration-smoke` CMake workflow presets.

## Components and installation

| Component | Purpose |
| --- | --- |
| `ptx_frontend` | Interface umbrella linking resolved IR |
| `common` | Interface utilities |
| `base`, `lexer`, `cst`, `syntax` | Vocabulary/targets, tokens, lossless structure, typed syntax |
| `binding`, `semantic` | Identities and declaration/call checks |
| `resolved_ir` | Generated final instruction classes, module resolution/checking |
| `ptx_spec` | Data-only instruction YAML, backend mapping and their schemas |

The C++ package and Python wheel versions are `0.8.0`; installed CMake package
selection uses `SameMinorVersion`. The release ships a Python wheel; build the
C++ SDK from the tagged source as shown in [Getting started](Getting-Started).

C++ target names are `ptx_frontend::<component>` in installed and embedded
builds. `fmt` and `magic_enum` must be discoverable by downstream CMake.
There is no installed codegen component or `ptx_frontend_generate()` helper.

```cmake
find_package(ptx_frontend 0.8.0 CONFIG REQUIRED COMPONENTS resolved_ir ptx_spec)
target_link_libraries(your_target PRIVATE ptx_frontend::resolved_ir)
message(STATUS "PTX specs: ${ptx_frontend_PTX_SPEC_DIR}")
message(STATUS "Backend: ${ptx_frontend_PTX_CPP_BACKEND_SPEC}")
```

For embedded builds use `add_subdirectory(path/to/ptx_frontend)`, then link
the same public target. Set configuration options before that call.

`BUILD_SHARED_LIBS` defaults to `OFF`. Setting it to `ON` builds the seven
compiled components as shared libraries; common and the umbrella stay interfaces.
Use separate build/install directories for static and shared modes. Static
dependencies in shared libraries need position-independent code. Linux installs
sibling-component `$ORIGIN` runtime paths; deployed third-party shared dependencies
still require normal loader configuration. Platform support and retained
limitations are recorded in the
[source component guide](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/cmake_components.md#static-and-shared-libraries).
The SDK remains pre-1.0, with unfrozen public/generated layouts and binary ABI;
rebuild consumers with matching headers, libraries and toolchain.

## Hosted validation

[Linux CI](https://github.com/endingly/ptx_frontend/blob/main/.github/workflows/linux-ci.yml)
uses Clang 21 Debug and Release. The separately named
[Python workflow](https://github.com/endingly/ptx_frontend/blob/main/.github/workflows/python-and-package-consumer.yml)
runs formatting and Python unit tests; its filename is not a CMake preset or a
promise of a separate C++ package lane. Installed consumer verification is a separate step in Linux CI. Consult workflow YAML for triggers and cache
behavior rather than inferring validation from a cache hit.

ccache is optional. Benchmarks and Clang lexer/CST fuzzing are opt-in; their
presence does not establish a sanitizer or fuzzing CI matrix.

## Detailed reference

The [English component guide](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/cmake_components.md)
and [中文组件指南](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/cmake_components.md)
describe resource relocation, dependencies and generator boundaries.
[Build measurements](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/build_scalability.md)
are historical experiments with named inputs, not current performance guarantees.
