# Development

PTX Frontend 0.8.0 is pre-1.0 and has a bounded static frontend contract.
A useful contribution defines a precise accepted behavior, implements it in the layer that owns it,
and tests both acceptance and nearby rejection cases.

## Choose the owning layer

| Change | Primary layer |
| --- | --- |
| Token spelling or trivia | Lexer |
| Source-preserving structure | CST |
| Typed grammar and recovery | Syntax |
| Scope, declaration identity, name lookup | Binding |
| Declaration shapes, signatures, initializers | Semantic validation |
| Typed instruction payloads and operand bindings | Specification/model, backend mapping, Resolved IR |
| ISA/SM/family restrictions | Availability descriptors and checker |
| Installed resources or consumer usability | CMake/Python packaging and consumer tests |

Reuse existing components before adding abstractions. Do not move CFG/SSA,
execution, backend lowering, or runtime allocation into the parser merely
because the syntax exposes enough information to begin those tasks.

## Define a support contract

Read the [current SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md)
before changing supported behavior. Update that single English authority for
current forms and retained limits; keep the corresponding English/Chinese API
and design references aligned. Wiki guides link the authority instead of
maintaining a second acceptance matrix.

Specify exact opcode/directive forms, modifier combinations, operand roles,
declaration requirements, and ISA/target boundaries. Separate a grammar change
from semantic acceptance. Decide what should remain unknown rather than
guessing provenance, alignment, byte size, or target identity.

When modifying an instruction family, distinguish semantic variants, operand
layouts, and availability tiers. Extend the reusable instruction model only
for semantic facts; place C++ representation choices in the backend mapping.
Regenerate through the build and inspect the resulting behavior.

For declaration work, preserve symbol identity and lexical ownership. Account
for nested scopes, repeated compatible declarations, unknown extents, checked
arithmetic, and the distinction between declaration state space and use-site
address space.

## Verification strategy

Add positive cases for the intended contract, negative cases for adjacent
unsupported forms, and exact boundary checks for ISA/SM requirements. Check
diagnostic ranges as well as messages when location behavior changes.

Use focused tests during implementation. Run the relevant C++ and Python lanes
for model/generator changes, and installed-package acceptance for public headers,
exports, resources, or packaging changes. Once appropriate checks pass, repeat
them only for new changes, failures, or unresolved concerns. Documentation-only
work normally needs diff/link checks and verification of changed examples.

Report observed results precisely: a parser test is not a GPU test, a package
smoke test is not full acceptance, and an unrun configuration has not passed.
Do not derive feature completion from branch names or a review label.

## Code and documentation conventions

Document new C++ functions, classes, and structs with Doxygen comments. Explain
important data members in terms of meaning, ownership/lifetime, units, and
invariants. Use Python docstrings for APIs. Prefer useful contracts over comments
that restate an identifier, and keep planning identifiers out of source comments.

Constrain template parameters with meaningful concepts or `requires` clauses;
prefer overloads for a small fixed supported type set. Preserve source locations
and public failure-result conventions instead of introducing a competing error
mechanism.

Keep corresponding English and Chinese project documentation aligned when
changing public contracts. This Wiki is an English entry point, not a substitute
for reviewing the actual implementation and reproducible tests. Its pages should
remain useful without sending readers to another design-document collection.

## Change hygiene

Preserve unrelated work and staging choices. Keep commits focused, review the
intended diff, and distinguish a local commit from publication. Generated build
outputs should not become hand-maintained canonical sources. Breaking changes
to generated types or public metadata require clear migration guidance and
consumer rebuilds.

## Source-maintained reference

- [English: code conventions](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/code_conventions.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/code_conventions.md)
- [English: yaml instruction spec](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/yaml_instruction_spec.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/yaml_instruction_spec.md)

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the sole maintained authority for current
syntax, operation/type/target restrictions and retained limitations, for both
English and Chinese readers. These design references explain APIs, ownership,
algorithms and evidence. Public APIs remain pre-1.0; historical evidence keeps
its original revision and scope.

Keep README to background, build/install, use and licensing. Maintain detailed
API/design references in matching English/Chinese source documents and link
them from the Wiki. Current support claims belong in `docs/sdk_support.md`. Update only changed facts; do not infer whole-family completion
from issue closure, root counts or a successful example.

## Planning and history

Use [Issues](https://github.com/endingly/ptx_frontend/issues) and
[Milestones](https://github.com/endingly/ptx_frontend/milestones) for published
work tracking. The former project roadmap is archived at
[`docs/deprecated/project_roadmap.v2.md`](https://github.com/endingly/ptx_frontend/blob/main/docs/deprecated/project_roadmap.v2.md).
It and the [retired Wiki plan](PTX-Frontend-—-Development-Plan-&-Progress) are
historical evidence, not active architecture, acceptance or implementation instructions.
