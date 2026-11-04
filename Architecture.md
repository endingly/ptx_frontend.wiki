# Architecture

PTX Frontend keeps source representation, name binding, resolved values, and
target validation separate. Choose the lowest layer that answers your question;
do not reconstruct source formatting from a semantic representation.

## The pipeline

| Layer | Main responsibility | Deliberately not its job |
| --- | --- | --- |
| Lexer | Classify spellings and track source ranges | Enumerate every instruction or validate modifier combinations |
| CST | Preserve tokens, punctuation, trivia, and recoverable source structure | Assign symbol identities or instruction semantics |
| Syntax AST | Retain typed grammar shapes and useful source spellings | Select instruction variants or infer target availability |
| Binding | Build lexical scopes and associate references with declarations | Allocate registers/memory or resolve external definitions |
| Declaration semantics | Check declaration shapes, constants, redeclarations, and signatures | Perform opcode-specific checking or link modules |
| Resolved IR | Record selected variants, typed operands, identities, and owned metadata | Become CFG, SSA, or backend IR |
| Checker | Apply descriptor rules and modelled target requirements | Prove arbitrary runtime or cross-thread behavior |

`PtxSyntaxParser` is the convenience source-to-AST facade. For source fidelity,
use `PtxCstParser`, keep its CST, and call `lowerSyntaxModule()` or
`lowerSyntaxInstruction()` explicitly.

`PtxSyntaxParser` produces syntax; module resolution integrates binding and
declaration semantics. `resolveModuleOnly()` stops before final checking;
`resolveAndValidateModule()` requires complete source context;
`resolveModule()` retains available-context compatibility behavior. Final
validation checks the modeled rules, including target-independent constraints.
See [entry point contracts](Resolved-IR-and-Checking).

## Ownership and lifetime

| Object | Ownership contract |
| --- | --- |
| `PtxLexer` | Copies input into its scanner buffer; returned tokens own their text |
| `syntax_cst::CstFile` | Owns the token buffer; CST token IDs and ranges refer to that file |
| Syntax AST | Copies the spellings it needs and does not borrow CST token IDs |
| `binding::SymbolTable` | Owns symbol/reference strings independently of the AST |
| `ResolvedModule` | Owns its symbol table, functions, instructions, and storage metadata |
| `ResolvedFunction::parameter_declarations` | Owns normalized parameter values and identities |

After resolution, owned module metadata remains inspectable after the source
text and AST are destroyed. `validateModule(module)` rechecks owned source regions and declaration/operand
identities without an AST. Its source-directed overload and the compatibility
`checkModuleAvailability(ast, module)` wrapper require the matching AST.
Do not pair a resolved module with an unrelated or reordered AST.

Generated descriptors use static storage. Some explicit checker inputs, such
as capability and family-feature spans, are views rather than owning vectors;
keep custom backing storage alive during checks. Built-in target profiles use
static catalog data.

Public IR records are mutable. Revalidation checks the current owned records;
it cannot authenticate source history that has been erased. Supplying an AST
adds a correspondence check against that exact source structure. Keep the
chosen validation policy explicit when a tool constructs or edits IR.

## Source locations and diagnostics

`SourceRange` is a half-open range with one-based line and column positions.
Columns count bytes. It currently does not provide a file identity or byte
offsets, so multi-file tools need their own source association.

Parser and lowering entry points return `ResultWithDiagnostics<T, D>`: an
optional value and ordered diagnostics. A recovered module can have **both**
a value and diagnostics. Check both before treating it as valid input.

Instruction fragments remain fail-fast. Module parsing can recover at bounded
structural anchors and preserve useful neighboring syntax. Binding and
declaration checks accumulate diagnostics; resolution reports those together
with instruction-resolution errors.

`ResolveDiagnostic` represents an unsupported or invalid source form.
`ResolveException` denotes an internal descriptor/generator inconsistency,
such as ambiguous generated layouts; it is not an ordinary user syntax error.
Checker failures have their own diagnostic collection.

## Handwritten and generated code

The frontend's lexical and syntax foundations, binding, declaration semantics,
and common resolution/checking machinery are handwritten. Instruction-specific
structures and descriptors are generated from normalized PTX specification
data.

```text
PTX YAML -> normalized Python model
                |             |              |
         syntax descriptor  resolved model  checker descriptor
                \             |              /
                  generated C++ in resolved_ir
```

An aggregate public header and narrow per-opcode model headers expose exact
final instruction classes. The generated catalogue owns named enum identities.
Out-of-line implementation shards compile into the library; no outer
`ResolvedInstruction` opcode union exists in the current public API.
Consumers should not edit generated files or depend on private build paths.

The Python model is described in [Python model and code generation](Python-Model-and-Code-Generation).

## Architectural boundaries to preserve

- Source-preserving transformations operate on CST/token data, not reconstructed
  AST or IR strings. Mutating a CST node is not itself a token-edit/pretty-print API.
- A symbol's spelling or a register number is not a substitute for bound identity.
- A target is not just an integer SM number: exact identity, family features,
  and capabilities are independent inputs.
- Instruction-local validation and module-local call/declaration rules belong
  at their respective boundaries; neither proves dynamic synchronization protocols.
- Public metadata supplies facts to consumers. It does not select a simulator
  memory layout, link symbols, or execute instructions.

Continue with [lexing and syntax](Lexing-and-Syntax) or
[Resolved IR and checking](Resolved-IR-and-Checking).

## Source-maintained reference

- [English: resolved ir design](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/resolved_ir_design.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/resolved_ir_design.md)
- [English: symbol binding design](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/symbol_binding_design.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/symbol_binding_design.md)

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the sole maintained authority for current
syntax, operation/type/target restrictions and retained limitations, for both
English and Chinese readers. These design references explain APIs, ownership,
algorithms and evidence. Public APIs remain pre-1.0; historical evidence keeps
its original revision and scope.
