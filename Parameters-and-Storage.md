# Parameters and storage

Declaration metadata answers what an object declares, how much storage its
shape requires when known, and what initializer it has. It does not allocate
memory, assign packed ABI offsets, link modules, or choose runtime addresses.

## Function parameters

`ResolvedFunction::parameter_declarations` is the unified collection for
supported `.param` declarations. Entries appear in return-parameter order,
then input-parameter order, then lexical body-local order (including nested
blocks). The roles are `EntryInput`, `DeviceInput`, `DeviceReturn`, and
`BodyLocal`, plus `LegacyEntryInput` for historical PTX 1.0–1.3 entry-body
inputs. Lexical order does not assign launch slots.

Each entry records symbol and scope identity, role, scalar type, alignment,
whether alignment was explicit, vector width, array extents, optional byte
extent, and optional pointer properties. An absent byte extent means unknown,
not zero. Scalar declarations have no array axes.

This collection does not include `.reg` formals or turn `.callprototype`
metadata into storage declarations. Function/call signatures have their own
representation. The former entry-only parameter API has been removed; callers
that need header kernel inputs should filter by `EntryInput`; historical body
inputs use `LegacyEntryInput`. Rebuild callers when updating the public model.

Opaque entry inputs are separate `ResolvedFunction::opaque_entry_parameters`
records. They retain name identity, kind, explicit alignment and axes without
inventing scalar ABI bytes. Their positions remain part of the full function
input signature. Owned validation rejoins signature formals with declaration
records and binding identities after source/AST release.

### Shape, alignment, and availability

Keep scalar type, vector width, array axes, parameter role and pointer metadata
separate. Unknown extents remain unknown, and pointee alignment is distinct
from object alignment. Checked logical byte extents do not publish packed
physical ABI offsets.

Use [parameter declarations](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#parameter-declarations) for exact admitted
types/shapes, pointer conditions, historical entry-body inputs, version/target
windows and logical size limits. The [retained boundaries](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#parameter-declarations--retained-boundaries-and-normative-classification)
distinguish these checks from physical launch packing. Instruction type support
alone does not grant the same parameter declaration type.

<a id="entry-parameter-size-limits"></a>

Logical size limits and historical windows are listed in the canonical
[parameter contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#parameter-declarations--alignment-pointers-and-size).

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

Floating initializers retain the supported binary64 expression evaluation,
including restricted compound arithmetic and conditional expressions. See the
[initializer contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#storage-declarations--initializers)
for exact operations and conversion boundaries.

Opaque storage records preserve supported array shapes and typed named-member
initialization without assigning a physical byte size. See the
[texture and opaque-resource contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#texture-coverage)
for exact declaration and initializer forms.

## Consumer responsibilities

Keep declaration identity separate from spelling and preserve unknown values.
Do not infer per-thread/per-CTA allocation, cross-module linkage, dynamic shared
size, or final layout from a byte extent alone. Use [Binding and
semantics](Binding-and-Semantics) to understand identity and call contracts.

## Source-maintained reference

- [English: parameter declarations](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/parameter_declarations.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/parameter_declarations.md)
- [English: storage declarations](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/storage_declarations.md) · [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/storage_declarations.md)

The [SDK support contract](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md) is the sole maintained authority for current
syntax, operation/type/target restrictions and retained limitations, for both
English and Chinese readers. These design references explain APIs, ownership,
algorithms and evidence. Public APIs remain pre-1.0; historical evidence keeps
its original revision and scope.

Exact initializer forms, relocations and storage restrictions are maintained in
[resolved storage declarations](https://github.com/endingly/ptx_frontend/blob/main/docs/sdk_support.md#storage-declarations). Absolute fixed
variable placement retains an adopted reference gap; no determinate production
or allocator is claimed. Owned metadata does not assign runtime layout.
