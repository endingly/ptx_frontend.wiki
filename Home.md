# PTX Frontend

PTX Frontend **0.8.0** is a pre-1.0 **C++23 library for parsing and analysing
NVIDIA PTX**. It turns source text into a
source-preserving concrete syntax tree, a typed syntax AST, bound declarations,
and generated Resolved IR with target-aware checking.

The [0.8.0 release](https://github.com/endingly/ptx_frontend/releases/tag/v0.8.0)
provides the Python wheel and a source tag for C++ builds. The C++ package and
Python wheel are both version `0.8.0`; CMake uses `SameMinorVersion` compatibility.
Public APIs, generated layouts, enum ordinals and binary ABI remain unfrozen;
rebuild consumers with matching headers, libraries and toolchain.

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the **single maintained authority** for
current supported syntax, operations, type/target restrictions and retained
limitations. The baseline is the archived CUDA 13.3 / PTX ISA 9.3 manual and
default PTX ABI. This Wiki explains use and links that contract.

## Start here

| What you want to do | Page |
| --- | --- |
| Build the library and parse your first module | [Getting started](Getting-Started) |
| Understand the pipeline and ownership boundaries | [Architecture](Architecture) |
| Preserve source text or inspect parsed syntax | [Lexing and syntax](Lexing-and-Syntax) |
| Understand names, scopes, declarations, and calls | [Binding and semantics](Binding-and-Semantics) |
| Work with resolved instructions and diagnostics | [Resolved IR and checking](Resolved-IR-and-Checking) |
| Read kernel parameters and storage declarations | [Parameters and storage](Parameters-and-Storage) |
| Check supported forms and target restrictions | [Instruction coverage and targets](Instruction-Coverage-and-Targets) |
| Understand the declarative instruction database | [PTX specification](PTX-Specification) |
| Reuse the Python model or change generation | [Python model and code generation](Python-Model-and-Code-Generation) |
| Install components, run tests, or understand CI | [Build, install, and CI](Build-Install-and-CI) |
| Contribute a narrowly defined frontend extension | [Development](Development) |

The Wiki is the entry point for technical guides. Detailed API/design references
and reproducible evidence remain in version-controlled [English](https://github.com/endingly/ptx_frontend/tree/main/docs/us-en)
and [中文](https://github.com/endingly/ptx_frontend/tree/main/docs/zh-han) references,
linked from each guide. Source code and reproducible checks decide discrepancies;
Wiki prose and historical measurements do not independently establish support.

## What the frontend provides

- Owned tokens, source ranges, and a lossless CST for source-oriented tools.
- Typed module, function, declaration, expression, and instruction syntax.
- Module/function/block scopes, symbol identities, declaration validation,
  and direct or metadata-backed indirect-call checks.
- Owned parameter and storage metadata, including checked byte extents and
  typed initializer constants or relocations.
- Generated instruction variants, modifier and operand descriptors, and
  target-aware validation for the modelled instruction forms.
- A reusable Python PTX specification model and public specification resources.

```text
PTX source -> lexer -> CST -> Syntax AST
                                  |
                         binding + declarations
                                  |
                             Resolved IR
                                  |
                       target-aware checking
```

<a id="what-it-does-not-promise"></a>

## Interpreting results

Parsing, resolving, and final checking are distinct operations. A successful
static check proves its modeled predicates, not GPU numerical results, runtime
synchronization, physical addresses, launch feasibility, physical ABI packing or
cross-object linking. Owned IR can be revalidated after source/AST release;
mutated public records need validation before consumption.

Use [coverage and targets](Instruction-Coverage-and-Targets) to navigate exact
forms and the retained reference interpretations. An opcode inventory or passing
example cannot enlarge the [support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#reading-this-contract).
CFG/SSA construction, optimization, execution, allocation and backend lowering
remain downstream concerns.

## Project

The source repository is [endingly/ptx_frontend](https://github.com/endingly/ptx_frontend).
The project uses the MIT License. This English Wiki replaces the old
development-plan presentation; previous Wiki revisions remain in Git history.
