# Resolved IR and checking

Resolved IR is a typed, generated representation of supported instructions
and an owned representation of module declarations. It removes many spelling
choices while retaining source locations for diagnostics. It is not SSA,
a control-flow graph, an execution model, or a backend instruction stream.

## Module entry point

Include `<ptx_frontend/resolved_ir/ptx_resolved_ir.hpp>` and call
`ptx_frontend::resolved_ir::resolveModule(ast)` after parsing. Success returns
a `ResolvedModule`; failure returns module-resolution diagnostics with source
ranges and messages. Binding and declaration errors prevent a successful result.

The module contains symbols, functions, a source range, and
`storage_declarations`. Each resolved function has its symbol identity, name,
entry/prototype flags, instruction `body`, `label_positions`, source range,
and `parameter_declarations`.

Nested syntax blocks are flattened into a function's instruction sequence.
Labels identify boundaries from zero through `body.size()`, so a label after
the last instruction is meaningful. There is no retained `ResolvedBlock`
hierarchy and no implied CFG construction. Symbol identities and scope
metadata retain distinctions that spelling alone cannot express.

## Generated instruction types

The outer `ResolvedInstruction` variant selects an opcode-level type. An opcode
may itself have generated alternatives for semantically distinct forms.
Fixed properties can be represented by static members; dynamic properties are
stored as values. Dispatch must respect the active variant, not assume a
single operand shape for every spelling of an opcode.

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

`resolveModule()` already invokes `checkModuleAvailability(ast, module)`.
Do not add a second identical pass merely to reproduce the normal module API.
The public helper remains useful when explicitly rechecking with the matching
syntax context; both its AST and resolved module must still be available.

The helper uses the first parseable `.version` and updates target context from
`.target` directives in module order. It rejects unknown catalog targets.
Without a parseable ISA version, a valid target alone does not enable every
availability check. Source directives therefore matter to what success proves.

The module pass covers generated instruction availability and selected
directive/attribute checks, including supported ABI, resource, cluster,
language, alias, and no-return cases. It is not a complete validator for every
PTX directive or for runtime launch constraints.

Standalone `resolveInstruction` or typed `resolve<T>` does not automatically
apply this module pass. Use `resolved_ir::checker::check` with a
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
