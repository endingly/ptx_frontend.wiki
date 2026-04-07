## Overview

`ptx_frontend` is a C++20 library designed to fully parse NVIDIA PTX assembly
and transform it into an IR (Intermediate Representation) suitable for
downstream processing. The design uses strongly-typed generics; IR nodes are
parameterized by `Op` to distinguish operand representations at different
pipeline stages.

---

## Overall Architecture

```
PTX source text (.ptx)
        │
        ▼
┌──────────────────┐
│   Phase 1        │  Lexing + Parsing
│   Parser         │  Produces Module<ParsedOp>
└────────┬─────────┘
         │ Module<ParsedOp>    (Ident = string_view)
         ▼
┌──────────────────┐
│   Phase 2        │  Name → numeric Id
│   Symbol         │  Produces Module<ResolvedOp>
│   Resolution     │
└────────┬─────────┘
         │ Module<ResolvedOp>  (Ident = uint32_t)
         ▼
┌──────────────────┐
│   Phase 3        │  Operand type & state_space validation
│   Type Check /   │
│   Semantic Valid │
└────────┬─────────┘
         │ Validated Module<ResolvedOp>
         ▼
┌──────────────────┐
│   Phase 4        │  Code generation / translation / optimization
│   Backend        │  (LLVM IR / SPIR-V / custom ISA)
└──────────────────┘
```

---

## Completed: IR Layer & Visitor Framework

### 1. IR Data Structures (`include/ptx_ir.hpp`)

C++ structs for all PTX instructions — approximately 70 in total:

| Category | Instructions |
|----------|-------------|
| Integer arithmetic | `Add` `Sub` `Mul` `Mul24` `Mad` `MadExtended` `AddExtended` `SubExtended` `Div` `Rem` `Abs` `Neg` `Sad` |
| Floating-point arithmetic | `Fma` `Rcp` `Sqrt` `Rsqrt` `Sin` `Cos` `Lg2` `Ex2` `Tanh` |
| Bit manipulation | `And` `Or` `Xor` `Not` `Shl` `Shr` `Shf` `Brev` `Clz` `Popc` `Bfe` `Bfi` `Bmsk` `Prmt` |
| Comparison / predicate | `Setp` `SetpBool` `Set` `SetBool` `Selp` |
| Data movement | `Mov` `Ld` `St` `LdMatrix` `CpAsync` `CpAsyncCommitGroup` `CpAsyncWaitGroup` `CpAsyncWaitAll` `Prefetch` |
| Atomic | `Atom` `AtomCas` `ReduxSync` |
| Type conversion | `Cvt` `CvtPack` `Cvta` `Copysign` |
| Control flow | `Bra` `Call` `Ret` `Trap` |
| Synchronization / barriers | `Bar` `BarWarp` `BarRed` `Membar` `Nanosleep` `ShflSync` |
| Matrix operations | `Mma` `Dp4a` `Dp2a` |
| Special | `Activemask` `Vote` `CreatePolicyFractional` `GridDepControl` |

Every instruction is templated as `InstrXxx<Op>` and collected into:

```cpp
template <OperandLike Op>
using Instruction = std::variant<InstrAbs<Op>, InstrAdd<Op>, ...>;  // ~70 types
```

The core operand type `ParsedOperand<Id>` supports five forms:

- Register `%r0`, register+offset `%r0+4`, immediate `0x1234`
- Vector member `%r0.x`, vector pack `{%r0, %r1, %r2, %r3}`

### 2. Visitor Interface (`include/ptx_visit.hpp`)

```cpp
// Read-only traversal
template <OperandLike Op, typename Err>
struct Visitor { virtual expected<void, Err> visit(...) = 0; };

// Consuming mapping (From → To)
template <OperandLike From, OperandLike To, typename Err>
struct VisitorMap { virtual expected<To, Err> visit(...) = 0; };
```

Convenience factory functions:

```cpp
auto v  = make_visitor<ParsedOp, Err>(lambda);
auto vm = make_visitor_map<ParsedOp, ParsedOp, Err>(lambda);
```

### 3. Dispatch Layer (`include/ptx_visit_dispatch.hpp`)

Two overloads per instruction:

```cpp
// Traverse operands (read-only)
template <OperandLike Op, typename Err>
expected<void, Err> visit_instr(const InstrAdd<Op>&, Visitor<Op, Err>&);

// Map operands (From → To)
template <OperandLike From, OperandLike To, typename Err>
expected<InstrAdd<To>, Err> map_instr(InstrAdd<From>, VisitorMap<From, To, Err>&);
```

Plus two unified variant entry points:

```cpp
template <OperandLike Op, typename Err>
expected<void, Err>
visit_instruction(const Instruction<Op>&, Visitor<Op, Err>&);

template <OperandLike From, OperandLike To, typename Err>
expected<Instruction<To>, Err>
map_instruction(Instruction<From>, VisitorMap<From, To, Err>&);
```

Each `visit_instr`/`map_instr` carries the correct
`VisitTypeSpace{type, state_space}` context per operand, for example:

- `InstrLd`: dst uses `StateSpace::Reg`, src uses `data.state_space`
- `InstrSetp`: dst1/dst2 use `Pred`, src1/src2 use `data.type_`
- `InstrMma`: dst/src1/src2/src3 use `dtype()`/`atype()`/`btype()`/`ctype()` respectively

### 4. Unit Tests (`test/test_ptx_visit_dispatch.cpp`)

All ~70 instructions have **VisitXxx** and **MapXxx** GTest cases, plus:

- `VisitInstruction`: calls unified `visit_instruction` via `Instruction<ParsedOp>` variant
- `MapInstruction`: calls unified `map_instruction`, verifies result with `std::holds_alternative`

---

## Known Issues

| Location | Issue | Priority |
|----------|-------|----------|
| `ptx_visit_dispatch.hpp:718` | `map_instr(InstrCpAsync)` return type is incorrectly `InstrCos<To>`; should be `InstrCpAsync<To>` | P0 (compile error) |

---

## Next Phase: Phase 1 — Parser

### Goal

Implement:

```cpp
expected<Module, std::string> parse_ptx(std::string_view src);
```

Producing a fully populated `Module` containing `directives`, `Function`
objects, and `Statement<ParsedOp>` lists.

### Sub-tasks

#### 1.1 Lexer

Tokenize PTX source text. Token categories include:

| Category | Examples |
|----------|---------|
| Keywords | `.reg` `.global` `.entry` `.func` `.visible` |
| Type modifiers | `.f32` `.s32` `.b128` `.v4` |
| Instruction mnemonics | `add` `ld` `setp` `mma` |
| Instruction modifiers | `.sat` `.approx` `.rn` `.acquired` |
| Identifiers | `%r0` `%p1` `kernel_name` |
| Immediates | `0x1234` `3.14f` `-42` |
| Punctuation | `{` `}` `[` `]` `+` `,` `;` `@` `!` `<` `>` |

#### 1.2 Parser

PTX instruction syntax is a modifier chain:

```
add.sat.s32         %r0, %r1, %r2;
ld.global.v4.f32    {%f0,%f1,%f2,%f3}, [%r5];
setp.lt.f32         %p0|%p1, %f0, %f1;
mma.sync.aligned.m16n8k16.row.col.f32.f16.f16.f32  ...
```

Strategy: identify the mnemonic first, then consume modifiers in order and
populate the corresponding data struct fields (e.g. `ArithInteger::saturate`,
`LdDetails::state_space`, `CvtDetails::mode`).

```cpp
// Example: parsing "add.sat.s32"
// 1. Mnemonic "add"   → target InstrAdd
// 2. Modifier "sat"   → ArithInteger::saturate = true
// 3. Modifier "s32"   → ArithInteger::type_ = ScalarType::S32
// 4. Parse operands   → dst, src1, src2
```

#### 1.3 Module-level Structure

```
.version 8.5
.target sm_90
.address_size 64

.visible .entry kernel(.param .u64 p) { ... }
.func (.reg .f32 %ret) _helper(...) { ... }
.global .u32 g_const;
```

Populates `Module`, `Directive`, `Function`, and `MethodDeclaration`.

#### 1.4 Testing Strategy

- Round-trip tests per instruction: parse PTX fragment → visit operands → compare against expected values
- Modifier combination edge cases (e.g. 13 `cvt` modes)
- Error path tests: malformed PTX → `unexpected<string>`

---

## Roadmap Summary

| Phase | Status | Output |
|-------|--------|--------|
| **IR data structures** | ✅ Done | `ptx_ir.hpp` — all instruction structs |
| **Visitor interface** | ✅ Done | `ptx_visit.hpp` — generic traversal/mapping |
| **Dispatch layer** | ✅ Done (1 bug) | `ptx_visit_dispatch.hpp` — full visit/map |
| **Unit tests** | ✅ Done | 140+ GTest cases |
| **Parser** | 🔲 Not started | `parse_ptx()` — text → `Module<ParsedOp>` |
| **Symbol Resolution** | 🔲 Not started | `resolve()` — `ParsedOp` → `ResolvedOp` |
| **Type Check** | 🔲 Not started | Semantic validation pass |
| **Backend / Code Gen** | 🔲 TBD | Depends on downstream target |

---

## Coding Conventions

- **C++20**: heavy use of concepts, `if constexpr`, designated initializers
- **`tl::expected<T,E>`**: unified error propagation for all fallible operations; bare `unexpected()` is **forbidden** (resolves to `std::unexpected` from `<exception>`, not `tl::unexpected`)
- **No ternary for `expected`**: `return cond ? T{} : tl::unexpected<E>(e)` **does not compile** (type deduction failure); always use `if/return` branches
- **`map_id` calls**: must provide explicit template arguments: `.template map_id<NewId, Err>(fn)`
- **Test naming**: `VisitInstrXxx` / `MapInstrXxx` / `VisitInstruction` / `MapInstruction`