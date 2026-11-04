# Instruction coverage and targets

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the **single maintained authority** for
current syntax, operations, type/target restrictions and retained limitations.
Both English and Chinese reference trees defer to it. This page helps navigate
those exact contracts.

The fixed baseline is the archived [CUDA 13.3 / PTX ISA 9.3 manual](https://docs.nvidia.com/cuda/archive/13.3.0/parallel-thread-execution/index.html)
and default PTX ABI, together with the contract's explicit reference
interpretations. SDK version `0.8.0` is distinct from a source `.version` value.

## Reading a support claim

Token recognition, syntax acceptance, resolution and final validation answer
different questions. A YAML root, parsed generic node, inventory count or passing
fixture cannot admit every modifier/operand/type/target combination. Start with
[validation APIs and missing context](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#validation-and-context), then locate
the exact production or family. Use recognized source version/target context for
strict module validation, and revalidate mutated public IR before consumption.

The [evidence section](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#evidence) records reproducible checks with their
stated inputs. It does not certify arbitrary malformed public objects, GPU
execution or all combinations of forms.

## Fused multiply-add

Use [FMA coverage](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#fma-coverage) for exact variants, rounding, flags,
source members and availability. [Current source producers](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#current-source-producers)
separates numeric literals, exact packed words and register carriers. Older
register-only summaries are not the current BF16 source contract.

## Memory and modern families

The [instruction-family index](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#operation-families) links the accepted forms,
exclusions and target/type/shape restrictions for scalar and packed arithmetic,
memory, atomics, barriers, async movement, matrix/TCGEN, multimem, Fabric/CFT,
texture, surface, stack, video and control flow. Follow the individual section
for the exact program you want to check.

Caller facts and reports establish only their documented static predicates.
They do not authenticate live descriptor bytes or prove allocation, convergence,
collector history, dynamic protocol completion or numerical results. See
[caller-known tensor-map facts](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#tensor-map-known-facts) and the
[retained reference interpretations](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#retained-limitations).

## Target identity and catalog

`base::parse_target_identity` recognizes a lexical identity;
`base::find_target_profile` checks membership in the exact catalog. Unknown
numeric targets or suffix flavors are not inferred from SM ordering.

The [exact profile catalog](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#target-profiles) lists **43 profiles**: the original
40, including legacy profiles, plus the historical `101`, `101a`, `101f` trio.
Each listed suffix accepts `sm_` and `compute_` source prefixes. Use that table
for exact introductions and historical windows rather than a copied Wiki list.

Exact identity, architecture number, family features, capabilities and
instruction floors are separate. The historical 101 source identities retain
architecture 101 while using their explicit validation-feature correspondence;
they are not renamed 110 source profiles. These facts do not certify a physical
GPU or external nondefault translator mode.

## Confirmed missing source forms

This heading is retained for old bookmarks. The former missing-operation issue
list described an older revision. For current exclusions and reference gaps,
use [retained limitations](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#retained-limitations) and the exact family sections.

In particular, ambiguous scalar numeric construction of native F16x2 remains
reference-qualified; admitted whole-word sources do not settle scalar-to-pair
packing. Absolute fixed variable placement has no determinate adopted source
production. Optional MC-FACT17–21 tensor-map whole relations remain conservatively
`Unresolved` after local checks even with supported facts known. Matrix/manual
interpretations retain their stated obligations. These examples guide readers
to the canonical details, rather than replacing them.

Runtime register/memory values, physical addresses/ABI packing, launch feasibility,
cross-object linking and GPU execution are outside the static frontend contract.

## Detailed bilingual references

Use the same [current English SDK authority](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) for support claims from either
language. The following references explain representation, ownership, algorithms
and reproducible evidence:

| Topic | English | 中文 |
| --- | --- | --- |
| Lexer and syntax | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/lexer_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/lexer_design.md) |
| CST and Syntax AST | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/syntax_ast_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/syntax_ast_design.md) |
| Binding | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/symbol_binding_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/symbol_binding_design.md) |
| Declarations | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/declaration_semantics_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/declaration_semantics_design.md) |
| Parameters | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/parameter_declarations.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/parameter_declarations.md) |
| Storage | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/storage_declarations.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/storage_declarations.md) |
| Control flow | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/control_flow_syntax_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/control_flow_syntax_design.md) |
| Register compatibility | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/register_type_policy.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/register_type_policy.md) |
| Resolved IR | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/resolved_ir_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/resolved_ir_design.md) |
| Tensor-map caller facts | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/tensor_map_known_facts.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/tensor_map_known_facts.md) |
| Tensor cache controls | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/tensor_cache_controls.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/tensor_cache_controls.md) |
| YAML specification | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/yaml_instruction_spec.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/yaml_instruction_spec.md) |
| Python generator model | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/python_generator_model.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/python_generator_model.md) |
| CMake components | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/cmake_components.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/cmake_components.md) |

Historical family documents, audits and measurements keep their pinned revision
and scope. They are evidence, not a second current support ledger or an active
plan. See [Development](Development#planning-and-history) for planning links.
