# Getting started

This walkthrough parses a PTX module, rejects syntax diagnostics, and obtains
owned Resolved IR. It does not execute PTX or produce GPU machine code.

## Build prerequisites

Use CMake 3.28 or newer, Ninja, a compiler and standard library supporting
C++23 (including `std::expected`), Python 3.14 or newer with pip, Flex (clang-format is needed for formatting checks).
The GCC preset used below selects `/usr/bin/gcc` and `/usr/bin/g++` and uses
the vcpkg toolchain from `VCPKG_ROOT`. The manifest supplies C++ dependencies,
including fmt, magic_enum, and GoogleTest for tests.

For the published C++ source, start from the `v0.8.0` tag in a new checkout.
Initialize vcpkg separately and replace its path below:

```sh
git clone --branch v0.8.0 https://github.com/endingly/ptx_frontend.git
cd ptx_frontend
export VCPKG_ROOT=/path/to/vcpkg
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
source .venv/bin/activate
cmake --preset ci-linux-gcc-debug
cmake --build --preset ci-linux-gcc-debug
ctest --preset ci-linux-gcc-debug --output-on-failure
cmake --install out/build/ci-linux-gcc-debug
```

The preset installs into `out/install/ci-linux-gcc-debug`. Run Python tests
separately; the installed public API consumer runs in a separate Clang Debug
Linux CI step. See [Build, install, and CI](Build-Install-and-CI).
A CUDA toolkit is not required to parse the example. C++ consumers build the
SDK from source; the release wheel is the Python specification-model package.
See [Python model and code generation](Python-Model-and-Code-Generation) for
installing that wheel.

## Create a consumer

Put the following in `CMakeLists.txt` in a separate directory:

```cmake
cmake_minimum_required(VERSION 3.28)
project(ptx_example LANGUAGES CXX)
find_package(ptx_frontend 0.8.0 CONFIG REQUIRED COMPONENTS resolved_ir)
add_executable(example main.cpp)
target_compile_features(example PRIVATE cxx_std_23)
target_link_libraries(example PRIVATE ptx_frontend::resolved_ir)
```

Put this in `main.cpp`:

```cpp
#include <iostream>
#include <string_view>
#include <ptx_frontend/resolved_ir/ptx_resolved_ir.hpp>
#include <ptx_frontend/resolved_ir/ptx_resolved_ir_resolution.hpp>
#include <ptx_frontend/syntax/ptx_syntax_parser.hpp>

/** Parse and resolve one module, reporting frontend diagnostics. */
int main() {
  constexpr std::string_view source = R"ptx(
.version 8.0
.target sm_80
.address_size 64
.entry kernel() {
  .reg .u32 %r<2>;
  add.u32 %r0, %r1, 1;
}
)ptx";

  ptx_frontend::PtxSyntaxParser parser(source);
  auto ast = parser.parseModule();
  if (!ast || !ast.diagnostics.empty()) {
    for (const auto& diagnostic : ast.diagnostics)
      std::cerr << diagnostic.message << '\n';
    return 1;
  }

  auto module = ptx_frontend::resolved_ir::resolveAndValidateModule(*ast);
  if (!module) {
    for (const auto& diagnostic : module.error())
      std::cerr << diagnostic.message << '\n';
    return 1;
  }
  std::cout << "resolved functions: " << module->functions.size() << '\n';
}
```

Configure the consumer with the installed prefix and a toolchain that can
locate fmt and magic_enum. Replace `/absolute/path/to/ptx_frontend` below:

```sh
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_PREFIX_PATH=/absolute/path/to/ptx_frontend/out/install/ci-linux-gcc-debug \
  -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build
./build/example
```

Expected output is `resolved functions: 1`. The register read in the example
illustrates resolution, not dataflow validation or an executable kernel design.

## Understand the result

`parseModule()` may return a recovered AST together with diagnostics. The
example deliberately rejects either a missing AST or any syntax diagnostic.
`resolveAndValidateModule()` runs binding, declaration checks, instruction resolution,
metadata construction, and final modeled validation with required source context.

The `.version` and `.target` directives provide the availability context.
Omitting that context is not a way to certify a module for a GPU: checks that
need it cannot all run. Standalone instruction resolution has a different
contract; see [Resolved IR and checking](Resolved-IR-and-Checking).

The AST owns its required spellings independently of the CST. Resolved module
metadata also owns its values; it is not a collection of borrowed AST nodes.
Use `validateModule(module)` for owned revalidation after source/AST release;
the source-directed overload additionally requires the matching AST.

The example's `.version 8.0` is its PTX source ISA, distinct from SDK version
`0.8.0`. Exact source/target conditions and retained limitations are maintained
in the [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#validation-and-context).
