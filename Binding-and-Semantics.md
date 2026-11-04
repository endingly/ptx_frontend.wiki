# Binding and semantics

Binding gives names identities; declaration semantics determines whether the
supported declarations and interfaces are consistent. Both run automatically
inside `resolved_ir::resolveModule()`.

For tools that need the intermediate result, the public operations are:

```cpp
auto bound = ptx_frontend::binding::bindSymbols(ast_module);
auto diagnostics = ptx_frontend::declaration_semantics::checkDeclarations(
    ast_module, bound.table);
```

This fragment assumes an already parsed `syntax_ast::AstModule`. Include
`<ptx_frontend/binding/ptx_symbol_table.hpp>` and
`<ptx_frontend/semantic/ptx_declaration_semantics.hpp>`. Inspect binding
diagnostics as well as declaration diagnostics; the second call does not
replace the first pass's errors.

## Scopes and identities

A module has a root scope. Each entry/function item has a function scope;
nested blocks have child scopes identified by source range. A prototype and
its matching definition still have separate lexical scopes. The shared
function symbol prefers the definition's scope through `owned_scope`.

Lookup checks exact names, then parameterized names, then parent scopes.
Inner declarations can shadow outer declarations, but sibling blocks cannot
see one another's locals. Labels and control-flow metadata belong to the
enclosing function even when written inside a nested block.

`SymbolId` and `ScopeId` are strong index types. Identity survives independently
of source spelling and is the correct key for downstream use. The table and
its diagnostics own their required strings; they do not borrow AST text.

### Parameterized names

`.reg .u32 %r<3>;` denotes `%r0`, `%r1`, and `%r2`. The table stores a base
and count rather than materializing all members. A lookup returns the
declaration identity plus a `parameterized_index`.

Member spelling is canonical decimal: `%r02` does not mean `%r2`. The bare base
name is not one of the generated members. Overlapping represented name sets
produce duplicate diagnostics with the previous declaration range.

The general syntax is not restricted to registers. Parameterized names retain
a compact group identity and member count; they cannot also be arrays or carry
initializers. Body-local parameter records describe each member's logical
extent without multiplying it into a launch slot or allocation offset. Exact
role and group restrictions are in the [parameter contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#parameter-declarations).

## References and special registers

References are classified as `DeclaredSymbol`, `ExternalSymbol`,
`SpecialRegister`, or `Unresolved`. An `.extern` reference still needs an
explicit declaration and has a normal symbol identity; `.extern` does not
make undeclared names legal.

Special registers use a semantic registry with exact identities, element
types, vector widths, and intrinsic availability. An arbitrary `%` prefix is
not enough. Bounded families are range-checked, and `%tid.x` binds its `%tid`
base plus a component. `WARP_SZ` is an immediate, not a symbol lookup.

Debug file indices and `.debug_str` labels use a separate metadata namespace.
Ordinary name lookup skips those identities. Repeated file indices are
idempotent; `.loc` file and function-name references must resolve. This does
not decode or authenticate DWARF payloads. Resolved module debug metadata owns
its modeled values and referenced function-name bytes; target-debug absence
checking is distinct from recognizing actual DWARF.

## Declaration validation

Array dimensions must evaluate to positive integer constants. Integer
expressions preserve PTX `.s64`/`.u64` signedness and 64-bit bit patterns,
including negative intermediate values, casts, unary/binary/conditional
operators, and `WARP_SZ`. A symbol address is not an array extent.

Only the first array dimension can be omitted. An initializer may infer it
from the outermost list; an external storage declaration can leave it unknown.
Initializer brace nesting must match array rank. Vectors add an innermost
aggregate extent. Short lists are allowed with zero-filled remainder;
overfull lists are diagnosed.

Initializer leaves distinguish integer, floating, and symbol-address
expressions. The typed storage normalizer can impose a narrower representable
domain after declaration checking; accepted syntax does not guarantee a
normalizable initializer. See [parameters and storage](Parameters-and-Storage).

### Redeclarations

Same-name module items initially share a stable symbol identity. Semantics
then checks linkage, state space, alignment, types/shapes, function kind,
return/input interfaces, and definition count.

Matching external variable declarations can repeat, and compatible device
prototypes can share at most one definition. Conflicting kinds, signatures,
linkage, or multiple definitions are diagnosed with related locations. An
external device function must be a prototype, not a body definition. This is
not a cross-module linker.

## Calls and control metadata

Binding requires direct callees to be functions and indirect targets to be
register function pointers. Branch labels must belong to the current
function. Target metadata must have the corresponding declaration kind.

Declaration semantics validates:

- `.calltargets`: prior device-function members, no duplicates, and a common
  canonical `FunctionSignature`.
- `.branchtargets`: labels in the current function, including forward labels;
  compact entries are checked without generating new symbols.
- `.callprototype`: supported formal types/shapes and a consistent return
  interface; `.noreturn` cannot coexist with return parameters.

Module resolution then checks direct and metadata-backed indirect calls
against a canonical signature: arity and order, register/parameter types,
declared scalar/vector/array shapes, alignment, and pointer properties.
Input literals are typed against their formal parameter. Standalone
instruction resolution has no signature context and leaves call literals
untyped.

A final indirect-call `flist` can also identify a supported function-array
storage declaration. `ResolvedCallTableRef` points to that real variable;
`ResolvedModule::call_tables` owns consumed tables, sparse initialized slots,
byte offsets, bound/canonical target identities and their common signature.
Owned validation rejoins declarations and relocations without the AST. This
checks the supported static table contract, not loaded-pointer membership or
mutable runtime contents; see the [call-table reference](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/control_flow_syntax_design.md).

### Body-local parameter staging

Only body-local `.param` variables are staging objects. Their input stores
must be unpredicated and contiguous immediately before the call; result loads
must be unpredicated and contiguous immediately after the returning call.
The call must use the same objects. Labels, declarations, and unrelated
instructions break adjacency, and staging is confined to a lexical block.
The call itself may be predicated.

`.param::entry` addresses entry formal inputs; `.param::func` addresses device
formals or body-local call parameters. Formal `.param` objects are not direct
call actuals: load them into registers or stage them through body-local objects.
`.uni` remains a programmer assertion, not a proven uniformity property.

## Directive checks and limits

Supported declaration checks include entry resource conflicts such as
`.maxntid` with `.reqntid`, and `.reqnctapercluster` with `.maxclusterrank`.
The source-directed [module checker](Resolved-IR-and-Checking) adds modelled
version, target, and capability checks for selected directives.

This does not prove register-resource feasibility, launch dimensions on a
particular device, arbitrary ABI preservation, or dynamic synchronization
correctness. Opcode-specific checks remain the instruction checker's job.

## Source-maintained reference

- [English: symbol binding design](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/symbol_binding_design.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/symbol_binding_design.md)
- [English: declaration semantics design](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/declaration_semantics_design.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/declaration_semantics_design.md)
- [English: control flow syntax design](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/control_flow_syntax_design.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/control_flow_syntax_design.md)

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the sole maintained authority for current
syntax, operation/type/target restrictions and retained limitations, for both
English and Chinese readers. These design references explain APIs, ownership,
algorithms and evidence. Public APIs remain pre-1.0; historical evidence keeps
its original revision and scope.
