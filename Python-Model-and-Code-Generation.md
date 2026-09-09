# Python model and code generation

Python serves two audiences: consumers of a reusable PTX specification model,
and maintainers generating this frontend's C++ implementation. The public
model API and the source-only generator are intentionally different contracts.

## Install and read the model

From a source checkout, install into a virtual environment:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install ./python
```

The package declares PyYAML and jsonschema dependencies. Use the installed
package namespace, `ptx_frontend`, rather than assuming the source directory
layout is its import layout.

```python
from ptx_frontend.spec import load_packaged_spec_database

database = load_packaged_spec_database()
print("instruction records:", len(database.instructions))
```

The public exports include `PtxSpecDatabase`, `InstructionSpec`, `VariantSpec`,
`discover_spec_files`, `load_spec_database`, and
`load_packaged_spec_database`. To load an external instruction directory:

```python
from pathlib import Path
from ptx_frontend.spec import load_spec_database

database = load_spec_database(spec_dir=Path("/path/to/ptx_spec"))
```

`database.instructions` is a tuple of normalized instruction records. A record
count is not a supported-ISA percentage: instructions have different numbers
of variants, layouts, and constraints. Loading data does not execute PTX or
validate a PTX source module.

## Frontend generation

For source builds, CMake invokes `python/scripts/gen_all.py`. Configuration
enumerates generated outputs; build rules generate them in the build tree.
The generator combines the normalized instruction model with the frontend's
C++ backend mapping.

Outputs include the public Resolved IR header, value-domain support, runtime
lookup tables, dispatch, category implementations, syntax/resolved descriptors,
and checker descriptors. These outputs must agree on tags, field types,
variant ordering, and operand interpretation.

Use the CMake build to regenerate and compile the affected outputs. Do not
hand-edit build-tree generated files or add them as a second source of truth.
A model that loads successfully can still expose a generator or C++ compilation
failure, which is why both Python and C++ verification matter.

## Public versus source-only interfaces

The installed Python API is the reusable model and its resources. Some
`ptx_frontend.code_gen` modules remain implementation or compatibility pieces;
their presence does not turn the private `_frontend` generators into a stable
installed interface.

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
