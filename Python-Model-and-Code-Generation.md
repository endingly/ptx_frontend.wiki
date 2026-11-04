# Python model and code generation

Python serves two audiences: consumers of a reusable PTX specification model,
and maintainers generating this frontend's C++ implementation. The public
model API and the source-only generator are intentionally different contracts.

## Install and read the model

Use Python 3.14 or newer. Install the published `0.8.0` wheel in a virtual environment:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install \
  https://github.com/endingly/ptx_frontend/releases/download/v0.8.0/ptx_frontend-0.8.0-py3-none-any.whl
```

For a `v0.8.0` source checkout, `.venv/bin/python -m pip install ./python`
installs the same project version. The release asset is the documented binary
Python distribution; this guide does not assume a PyPI publication.

The package declares PyYAML, jsonschema, jsonschema-rs and Jinja2 dependencies.
Schemas, instruction/backend YAML and Jinja templates ship as package resources.
Use the installed
package namespace, `ptx_frontend`, rather than assuming the source directory
layout is its import layout.

```python
from ptx_frontend.spec.database import load_packaged_spec_database

database = load_packaged_spec_database()
print("instruction records:", len(database.instructions))
```

The database module provides `CodegenDatabase`, `discover_spec_files`,
`load_spec_database`, and `load_packaged_spec_database`; `InstructionSpec` and
`VariantSpec` are in `ptx_frontend.spec.model`. To load an external instruction directory:

```python
from pathlib import Path
from ptx_frontend.spec.database import load_spec_database

database = load_spec_database(spec_dir=Path("/path/to/ptx_spec"))
```

`database.instructions` is a tuple of normalized instruction records. A record
count is not a supported-ISA percentage: instructions have different numbers
of variants, layouts, and constraints. Loading data does not execute PTX or
validate a PTX source module.

## Frontend generation

For source builds, CMake invokes `python -m ptx_frontend.code_gen`. Configuration
enumerates generated outputs; build rules generate them in the build tree.
The generator combines the normalized instruction model with the frontend's
C++ backend mapping. Jinja2 package templates render projected artifact models;
Python owns semantic projection, artifact planning and deterministic ordering.
Resource lookup does not depend on the caller's working directory.

Outputs include aggregate and narrow final-class model headers, catalogue
identities, value-domain support, dispatch, sharded implementations, syntax/resolved
descriptors and checker descriptors. These outputs must agree on tags, field types,
semantic identities, and operand interpretation.

Use the CMake build to regenerate and compile the affected outputs. Do not
hand-edit build-tree generated files or add them as a second source of truth.
A model that loads successfully can still expose a generator or C++ compilation
failure, which is why both Python and C++ verification matter.

## Public versus source-only interfaces

The installed Python API is the reusable model and its resources. The wheel also packages deterministic generator implementation modules
(`cli`, `context`, `plan`, `emit`), but excludes private `_frontend` and
repository corpus tools. Their availability is not a stable downstream generator
contract. The source build uses `PTX_FRONTEND_CODEGEN_JOBS` (default 6) for
artifact emission; parallel execution preserves deterministic output bytes.
CMake discovers outputs with `--describe-build` and performs aggregate
incremental generation in one process. Its internal invocation takes
`--spec-dir`, `--backend-spec` and `--output`; use CMake rather than copying old
CLI flags or importing implementation helpers in downstream applications.

There is no supported installed generator CLI, CMake `codegen` component, or
`ptx_frontend_generate()` helper. Build this frontend from its source tree when
changing generated C++. Use the data-only `ptx_spec` component or Python model
when you only need the reusable specification.

## Testing changes

Python tests exercise model loading, normalization, resources, generation, and
related contracts. C++ tests exercise the generated results through parsing,
resolution, and checking. Installed-package tests check that consumers use
shipped headers, libraries, data, and dependencies rather than accidentally
depending on source/build-tree paths.

For the maintained commands and their different scopes, see [Build, install,
and CI](Build-Install-and-CI).

## Source-maintained reference

- [English: python generator model](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/python_generator_model.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/python_generator_model.md)
- [English: cmake components](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/cmake_components.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/cmake_components.md)

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the sole maintained authority for current
syntax, operation/type/target restrictions and retained limitations, for both
English and Chinese readers. These design references explain APIs, ownership,
algorithms and evidence. Public APIs remain pre-1.0; historical evidence keeps
its original revision and scope.
