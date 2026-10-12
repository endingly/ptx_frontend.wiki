# Parameters and storage

Declaration metadata answers what an object declares, how much storage its
shape requires when known, and what initializer it has. It does not allocate
memory, assign packed ABI offsets, link modules, or choose runtime addresses.

## Function parameters

`ResolvedFunction::parameter_declarations` is the unified collection for
supported `.param` declarations. Entries appear in return-parameter order,
then input-parameter order, then lexical body-local order (including nested
blocks). The roles are `EntryInput`, `DeviceInput`, `DeviceReturn`, and
`BodyLocal`.

Each entry records symbol and scope identity, role, scalar type, alignment,
whether alignment was explicit, vector width, array extents, optional byte
extent, and optional pointer properties. An absent byte extent means unknown,
not zero. Scalar declarations have no array axes.

This collection does not include `.reg` formals or turn `.callprototype`
metadata into storage declarations. Function/call signatures have their own
representation. The former entry-only parameter API has been removed; callers
that need kernel inputs should filter by `EntryInput` and rebuild.

### Shape, alignment, and availability

Supported scalar declaration types include signed/unsigned 8/16/32/64-bit
integers, `.b8/.b16/.b32/.b64/.b128`, and `.f16/.f32/.f64`. Instruction support
for a type does not automatically make it a valid parameter declaration type:
predicate, opaque, and unsupported packed declaration types are rejected.

Entry parameters support scalar or one-dimensional array shapes, not vector
or multidimensional declarations. Body-local parameters may have multiple
array axes but not vector declarations. A final device input `.param .b8[]`
has a supported unsized form, requiring PTX 6.0 and SM 30; its unknown axis
and byte extent remain explicit. This is not general permission for unsized
parameters elsewhere.

Alignment must be a positive power of two; omitted alignment uses the natural
default. Extent multiplication is checked for overflow. Body-local `.param`
initializers, unsized shapes, and parameterized groups are not supported.
Entry-header parameters require PTX 1.4; device/body `.param` support starts
at PTX 2.0 and SM 20.

Entry-only `.ptr` metadata requires PTX 2.2 and a scalar `.u32` or `.u64`
declaration. Its pointee space can be `.const`, `.global`, `.local`, `.shared`,
or omitted generic space. Pointee alignment defaults to four bytes and is
distinct from the parameter object's storage alignment. These annotations
describe a pointer contract, not a runtime pointer value.

### Entry parameter size limits

When the ISA version and extents are known, validation accounts for alignment
padding between entry parameters and checks the declared block against:

| PTX ISA version | Maximum bytes |
| --- | ---: |
| 1.4 | 256 |
| 1.5 through 8.0 | 4,352 |
| 8.1 and later | 32,764 |

These are checked ISA declaration limits, not a driver allocation API or a
promise to publish packed offsets. Missing version information cannot prove
a version-specific violation.

## Storage declarations

`ResolvedModule::storage_declarations` holds supported `.global`, `.const`,
`.shared`, and `.local` declarators in traversal order. There is one record per
declarator, with lexical scope and optional owning function. Compatible repeated
external declarations may share a symbol identity while retaining separate
declaration occurrences.

Records include element type (scalar or opaque), vector width, array extents,
optional byte extent and alignment, explicit-alignment status, linkage,
declaration kind, dynamic-shared status, parameterized count, managed status,
and unified identity where applicable.

An unknown size or alignment is not replaced with zero. For a parameterized
declaration, byte extent describes one object's shape, not the sum for the
entire group. An external shared declaration with an unsized first axis can
be marked dynamic shared; downstream code supplies its launch-time size.

### Initializers

| State | Meaning |
| --- | --- |
| `Uninitialized` | No defined initializer value, including shared/local storage and opaque cases |
| `Zero` | Implicit zero initialization of applicable global/constant storage |
| `Explicit` | Typed explicit initializer data; omitted sparse positions are zero |
| `External` | Definition and initializer belong elsewhere |

`StorageConstant` stores bits in low/high 64-bit words rather than depending
on host endianness. Relocations retain bound symbol identity, optional group
member, address kind, addend, and extraction mask. Supported byte extraction
is applied after the addend; arithmetic after extraction is rejected.
Function relocations do not acquire generic-address conversion or arbitrary
address arithmetic support.

For `.b128`, integer expressions are evaluated in the supported signed/unsigned
64-bit domain and then widened. Signed values sign-extend; unsigned values
zero-extend, so `-1` and `-1U` need not have the same upper word. This is an
explicit frontend policy, not a claim of GPU execution validation.

Supported floating initializers include `.f32/.f64` literals with signs and
parentheses, not arbitrary compound floating-point constant expressions.
Opaque declarations are restricted to supported module-level scalar `.global`
forms; the frontend does not invent field assignments or a physical byte size.

## Consumer responsibilities

Keep declaration identity separate from spelling and preserve unknown values.
Do not infer per-thread/per-CTA allocation, cross-module linkage, dynamic shared
size, or final layout from a byte extent alone. Use [Binding and
semantics](Binding-and-Semantics) to understand identity and call contracts.

## Source-maintained reference

- [English: parameter declarations](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/parameter_declarations.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/parameter_declarations.md)
- [English: storage declarations](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/storage_declarations.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/storage_declarations.md)

These guides summarize the source contracts. Code and focused reproducible
checks decide discrepancies; public APIs remain pre-1.0 and validation covers
modeled rules. Historical evidence retains its original revision and scope.

Known header/target, storage and ABI validation follow-ups are linked from
[Resolved IR and checking](Resolved-IR-and-Checking). Owned metadata and checked
byte extents do not imply exhaustive ABI validation or allocated runtime layout.
