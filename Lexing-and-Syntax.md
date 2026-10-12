# Lexing and syntax

The lexer, concrete syntax tree (CST), and Syntax AST answer different questions:
what tokens were written, how the source was structured, and which grammar
shapes later passes should consume.

## Lexer

`PtxLexer` wraps a reentrant Flex scanner. Each instance owns its input buffer
and scanner state; it is neither copyable nor movable. Independent instances
can be used independently, but one instance is not intended for concurrent use.

Returned tokens contain `kind`, owned `text`, and `range`. The caller's input
buffer may be destroyed after lexer construction, and returned token text
remains valid after the lexer advances or is destroyed.

Use either `next()` iteration or `peek()`/`consume()` consistently. `peek()`
caches one token; `consume()` consumes that cached token. A direct `next()`
call bypasses the lookahead cache.

### Classification

Ordinary instruction names, register names, labels, and target spellings are
generic identifiers. Most suffixes are generic dot identifiers:

```text
add.sat.s32  -> Ident("add"), DotIdent(".sat"), DotIdent(".s32")
```

Compound forms such as `.shared::cluster` and numeric-leading shapes are
supported. A small set of structurally important directives has dedicated
tokens. Dedicated spellings keep their token kind in every context; for
example, `.global` is not guaranteed to arrive as a generic `DotIdent`.

Integer, decimal floating, PTX floating-bit-pattern, string, and `WARP_SZ`
spellings are retained rather than decoded. Signs are separate tokens.
Whitespace and comments advance positions but are skipped by the raw lexer.
The CST's source/token representation preserves that trivia separately.

Unknown input produces error tokens. An unterminated block comment produces
an error at EOF; block comments do not nest. Identifiers are ASCII, source
columns count bytes, and string escapes are not decoded by lexing.

CRLF inside block comments is coalesced into one logical newline, including
at scanner-rule boundaries. Extremely large lexer
inputs also need care because Flex's input length uses `int`.

## Lossless CST

`syntax_cst::CstFile` owns the token buffer. Nodes refer to it with `TokenId`
and half-open token ranges rather than duplicating tokens. The root is either
an instruction fragment or a module.

```cpp
ptx_frontend::PtxCstParser parser(source);
auto parsed = parser.parseModule();
if (parsed && parsed.diagnostics.empty()) {
  const std::string original = parsed->sourceText();
  // For an unmodified CST, original is byte-for-byte equal to source.
}
```

This is a usage fragment; `source` is the caller's PTX text. Include the public
CST parser header, `<ptx_frontend/cst/ptx_cst_parser.hpp>`.

`sourceText()` serializes the token buffer, not a traversal of edited nodes.
It preserves comments, whitespace, punctuation, and final trivia. It is not a
pretty printer and does not imply a public token-edit API.

## Syntax AST

`lowerSyntaxInstruction()` and `lowerSyntaxModule()` are explicit CST-to-AST
boundaries. `PtxSyntaxParser` performs parsing and lowering together for callers
that do not need to retain the CST.

The AST owns required leaf spellings and source ranges. It keeps predicate
negation, modifier order, address structure, vectors, declarations, constant
expressions, and structured control-flow operands. It drops trivia and
punctuation that are unnecessary for semantic matching.

An AST identifier is not yet classified as a register, symbol, function, or
label. The AST also does not select an instruction variant or enforce target
availability.

## Supported module structure

| Construct | Representation and current boundary |
| --- | --- |
| `.version`, `.target`, `.address_size` | Typed module syntax; target checking is a later operation |
| `.entry`, `.func` | Definitions, device prototypes, supported qualifiers, structured formals, and supported header suffixes |
| Variables | State space, linkage, alignment, vector/base type, parameterized names, arrays, and supported initializers |
| Nested blocks | Ordered body items and source ranges; later binding introduces lexical scopes |
| `.file`, `.loc` | Structured debug fields and a separate debug-identity binding path |
| `.section` | Matched braces and raw DWARF payload; full payload typing is not implemented |
| `.pragma` | Nonempty string lists at supported module/header/body positions; no backend interpretation |
| Entry resources | `.maxnreg`, `.maxntid`, `.reqntid`, `.minnctapersm`, `.reqnctapercluster`, `.explicitcluster`, `.maxclusterrank` |
| Control metadata | Function-local `.callprototype`, `.calltargets`, `.branchtargets` |

Supported newer syntax includes entry `.blocksareclusters`, `.language`,
same-module `.alias`, `.func` ABI suffixes, and narrowly modelled
`.attribute(.managed/.unified)` forms. These are not blanket support for all
backend/linker directive semantics. `.common`, `.maxnctapersm`, `.sreg`, and
`.tex` remain explicitly unsupported parser forms.

## Calls and branches are structured operands

```ptx
call function;
call function, (arguments);
call (result), function, (arguments);
bra label;
brx.idx index, target_list;
```

The names above illustrate operand positions. A call return group contains
one identifier; an input group can be empty and contains supported identifiers
or immediates. Parenthesized call groups are not vector packs.

Indirect calls add a final prototype/target-set operand and use dedicated
layouts. `.calltargets` keeps a nonempty ordered function list;
`.branchtargets` keeps labels and compact entries such as `N<5>` without
expanding them. See [binding and semantics](Binding-and-Semantics) for what
those names must denote.

## Recovery is not validation

`parseModule()` can return a recovered CST with ordered diagnostics and
`Inserted`, `Skipped`, or `Error` recovery nodes. Missing punctuation can be
represented by zero-width markers; real discarded tokens retain their spans.
No synthetic source token is needed, so original text still round-trips.

Recovery markers stay CST-only. Lowering keeps valid neighboring nodes and
returns the original parser diagnostics once, in source order. A missing
closing brace can leave a partial block with its valid body intact.

`parseInstruction()` instead accepts exactly one complete fragment and remains
fail-fast. Never equate a nonempty recovered AST with a valid module, and never
equate a tokenized opcode with [Resolved IR support](Instruction-Coverage-and-Targets).

## Source-maintained reference

The coverage reference below is grouped under `converage/` and pinned to
published documentation revision [`73eebfe`](https://github.com/endingly/ptx_frontend/commit/73eebfe1fb46ae111736726fde287dee960e7708).

- [English: lexer design](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/lexer_design.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/lexer_design.md)
- [English: syntax ast design](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/syntax_ast_design.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/syntax_ast_design.md)
- [English: syntax coverage](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/syntax_coverage.md) · [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/syntax_coverage.md)

These guides summarize the source contracts. Code and focused reproducible
checks decide discrepancies; public APIs remain pre-1.0 and validation covers
modeled rules. Historical evidence retains its original revision and scope.
