# PTX specification

The instruction specification is a declarative database of modelled PTX forms.
It supplies the vocabulary used by the reusable Python model and the frontend's
C++ generator. YAML presence alone does not establish source acceptance;
[the SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) owns the current admitted forms and restrictions.

## Files and responsibilities

The source instruction YAML files live in
`instructions/ptx_spec/`, grouped by instruction category. Their
schema is `ptx-instr-v1.schema.yaml`. The source build's C++-specific mapping is
`instructions/ptx_cpp_backend_spec/ptx_frontend.yaml`, validated by
`ptx-cpp-backend-v2.schema.yaml`. Python resource defaults are under
`python/src/ptx_frontend/spec/resources/`, including the instruction YAML,
backend mapping and both schemas. The tracked `instructions` symlink aliases that resource directory; these
source spellings identify the same files. Installed CMake data and wheel
resources are copies prepared by packaging.

| Layer | Owns |
| --- | --- |
| Instruction YAML | Instruction semantics, forms, modifiers, operands, availability, and declarative constraints |
| Normalized Python model | Validated, reusable representation of those declarations |
| C++ backend mapping | C++ representation and frontend-specific binding decisions |
| Source-tree generator | Generated C++ types, tables, dispatch, and checks |

Keep C++ implementation names out of reusable semantic descriptions when they
belong in the backend mapping. Conversely, a backend choice cannot silently
redefine an instruction's semantic contract.

## Three independent axes

A semantic variant describes a meaningful instruction form. An operand layout
describes how operands are organized; the model includes flat, call, and
indirect-call layouts. An availability tier describes when a supported form
is legal. Adding another ISA or target requirement does not by itself require
copying the whole semantic variant.

Modifiers can be fixed or selected from supported domains. Operand declarations
describe roles and accepted forms, including register/immediate distinctions,
type relationships, vectors, addresses, and structured call operands where
modelled. Optionality and alternatives must be explicit rather than inferred
from an arbitrary example string.

Constraints capture relationships that independent field validation cannot:
for example, permitted combinations, matching widths, or requirements tied to
a chosen modifier or target. A form is only as complete as its model, generated
bindings, checker behavior, and regression evidence together.

## Loading and validation

The loader discovers instruction files, validates their schema and model
relationships, and normalizes them into a database. Use the public Python API
instead of depending on YAML mapping order or reimplementing normalization.
See [Python model and code generation](Python-Model-and-Code-Generation) for
a runnable example.

Schema validation catches malformed declarations; it cannot establish that a
new form accurately implements the ISA. A specification change also needs
semantic review and positive/negative tests at the affected frontend stages.

## Shipping the data

The CMake `ptx_spec` component is data-only. It installs the instruction YAML
and schema under the package's configured data directory, normally
`share/ptx_frontend`. The package exposes
`ptx_frontend_PTX_SPEC_DIR` and `ptx_frontend_PTX_SPEC_SCHEMA` to consumers.
It also installs the backend mapping and v2 schema, exported as
`ptx_frontend_PTX_CPP_BACKEND_SPEC` and `ptx_frontend_PTX_CPP_BACKEND_SCHEMA`.
There is no installed C++ generator component.

The Python wheel ships reusable models and packaged resources. Consumers can
load those resources directly without a source checkout or invoking code
generation. Resource presence is not a promise that source-only generator
entry points are installed public APIs.

## Extending a form safely

Start from the closest supported instruction and identify precisely what
differs: semantics, syntax, operand layout, binding, or availability. Update
only the layers that own those differences. Test valid forms, nearby invalid
combinations, and version/target boundaries. Never edit generated C++ as the
canonical fix; the next build will regenerate it.

## Source-maintained reference

- [English: yaml instruction spec](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/yaml_instruction_spec.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/yaml_instruction_spec.md)
- [English: python generator model](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/python_generator_model.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/python_generator_model.md)

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the sole maintained authority for current
syntax, operation/type/target restrictions and retained limitations, for both
English and Chinese readers. These design references explain APIs, ownership,
algorithms and evidence. Public APIs remain pre-1.0; historical evidence keeps
its original revision and scope.
