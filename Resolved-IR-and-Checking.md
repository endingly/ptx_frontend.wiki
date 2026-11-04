# Resolved IR and checking

Resolved IR is a typed, generated representation of supported instructions
and an owned representation of module declarations. It removes many spelling
choices while retaining source locations for diagnostics. It is not SSA,
a control-flow graph, an execution model, or a backend instruction stream.

## Module entry points

Include `<ptx_frontend/resolved_ir/ptx_resolved_ir_resolution.hpp>` for
module resolution and `<ptx_frontend/resolved_ir/ptx_resolved_ir.hpp>` for the
aggregate generated instruction model. Success returns
a `ResolvedModule`; failure returns module-resolution diagnostics with source
ranges and messages. Binding and declaration errors prevent a successful result.

| Entry point | Success contract for modeled forms |
| --- | --- |
| `resolveModuleOnly(ast)` | Binding, declarations, operand resolution and call ABI/staging pass; final instruction checks are not run. |
| `resolveAndValidateModule(ast)` | Resolution and final validation pass with complete recognized version/target context for each region. |
| `resolveModule(ast)` | Compatibility policy: resolution plus final checks where context is available; targetless fragments may succeed. |
| `validateModule(ast, module, policy)` | Checks source correspondence and final rules; default policy requires complete context. |
| `validateModule(module, policy)` | Rechecks owned declarations, identities, headers, operands, calls and source-region rules without an AST. Use after public IR mutation. |
| `checkModuleAvailability(ast, module)` | Compatibility validation using available context; the historical name includes more than availability. |

The module owns symbols, functions, ordered source-configuration regions,
function/control contracts, consumed call tables, a source range, and
`storage_declarations`. Each resolved function has its symbol identity, name,
entry/prototype flags, instruction `body`, `label_positions`, source range,
and `parameter_declarations`.

Nested syntax blocks are flattened into a function's instruction sequence.
Labels identify boundaries from zero through `body.size()`, so a label after
the last instruction is meaningful. There is no retained `ResolvedBlock`
hierarchy and no implied CFG construction. Symbol identities and scope
metadata retain distinctions that spelling alone cannot express.

## Generated instruction types

`ResolvedFunction::body` owns `std::unique_ptr<Instruction>` objects. Each
semantic form is an exact final class with immutable `kind` and typed fields;
there is no outer opcode variant or opcode owner wrapper. Use virtual
instruction operations or `dynamic_cast` to the required final class. Copying
a function clones instructions and owned metadata; moved functions retain
instruction borrows until the object is destroyed or replaced.

Narrow generated model headers are installed under `model/<category>/`.
Include `ptx_instruction_catalogue.gen.hpp` when spelling the full named
`Opcode`/`InstructionKind` enumerators. Their numeric values and generated
layouts are not a stable binary ABI.

`WithLocs<T>` pairs a value with source ranges. A default or fixed value can
have no written source location. An empty location list does not mean that
resolution failed, and consumers must not invent a token range for it.

Three descriptor views have different jobs:

| View | Responsibility |
| --- | --- |
| Syntax matching | Match opcode, modifiers, and operand layouts |
| Resolved bindings | Map matched values into typed generated fields |
| Checker descriptors | Apply availability and operand constraints |

Semantic variants, operand layouts, and availability tiers are separate axes.
In particular, `Flat`, `Call`, and `IndirectCall` layouts describe operand
organization, not three interchangeable semantic variants.

## Operand identity and ownership

Module resolution can attach symbol identity, register-group member index,
and declared type to a register reference. Register spelling alone does not
establish its declaration or address space. Standalone instruction resolution
does not provide the same bound-module information.

Special registers use a stable registry identity and, where applicable, a
component. Predicate guards are checked against predicate declarations during
module resolution. Labels, functions, and storage references are not ordinary
register references simply because they appear in an operand position.

A resolved symbol reference distinguishes the declaration's state space from
the effective address space of a particular use. For example, obtaining an
address for a device-function formal `.param` can use `.local` addressing;
this does not rewrite its declaration into a local-storage declaration.
Body-local `.param` declarations support their modelled load/store uses but
are not made addressable by `mov`.

Known memory space and alignment are evidence used by checkers. Missing
provenance stays unknown; it is not inferred from a register's name.

## Availability checking

Source configuration is stored in ordered, owned regions, including version,
exact target/options, address width and explicit/defaulted provenance. An omitted
address size retains PTX's 32-bit default. A new unknown target clears the prior
recognized context. Complete-context validation rejects missing context;
compatibility validation defers checks that need absent facts while still
rejecting independently known malformed facts. Unknown explicit profiles are
diagnosed as `UnknownTarget`. Owned validation does
not require a live AST; source-directed validation additionally checks that its
AST matches the resolved module.

Resolution-only still checks declaration availability when source context is
present. The final checker also owns target-independent instruction relationships,
so resolution-only success is weaker than full modeled validation. Validation
remains a bounded static contract. See [validation and missing context](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#validation-and-context)
and [retained limitations](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#retained-limitations) for the current boundary.

Standalone `resolveInstruction` does not automatically
apply this module pass. Use the instruction's virtual `check` operation with a
`checker::Context` carrying the intended ISA, SM, target-family information,
and source range when checking a standalone resolved instruction.

## Diagnostics and downstream use

Treat parse, binding, declaration, resolution, and checking diagnostics as
different evidence about different stages. Successful parsing is weaker than
successful module resolution; successful resolution with incomplete context
is weaker than validation for an explicitly named supported target.

Public failure results are the normal way to handle invalid user input.
Internal `ResolveException` machinery is not the consumer-facing error API.
Preserve source ranges when presenting diagnostics, and rebuild generated-type
consumers when updating this pre-1.0 library.

See [Parameters and storage](Parameters-and-Storage) for declaration metadata
and [Instruction coverage and targets](Instruction-Coverage-and-Targets) for
the limits of checker coverage.

## Detailed contracts

The maintained [English Resolved IR reference](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/resolved_ir_design.md)
and [中文参考](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/resolved_ir_design.md)
cover named/component vectors, scalar-element named-array indexing, call tables,
owned revalidation, diagnostic boundaries, borrowed matrix views and tensor facts.
These records describe static frontend checks; caller-supplied descriptor words
do not prove live register values, protocol history, or GPU results.

For current scalar, packed and vector source permissions, use the
[source-producer guide](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#current-source-producers). Register carrier,
logical type, numeric conversion and exact-word preservation are distinct;
a valid current IR payload does not itself admit a source spelling.
