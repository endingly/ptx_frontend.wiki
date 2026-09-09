# Instruction coverage and targets

The specification baseline is PTX ISA 9.3. That is a reference version, not a
claim that this frontend implements the entire ISA. Coverage is form-specific:
opcode, modifiers, operand layout, declared operand types, ISA version, target
identity, and target capabilities can all affect the result.

## Reading a support claim

Distinguish token recognition, syntax acceptance, instruction resolution,
bound-module validation, and availability checking. A generic syntax node can
preserve a spelling for which no resolved form exists. Likewise, one supported
form does not imply every form of the instruction family is supported.

The tests include a deterministic 60-form common-instruction corpus across
`sm_80`, `sm_90a`, and `sm_100`, plus separately recorded natural PTX evidence
from CUDA compilation. These are regression evidence, not exhaustive ISA
coverage or GPU execution tests.

## Fused multiply-add

FMA has an explicit 16-variant model and 70 tested modifier combinations.
Grouped below, its contract is deliberately more precise than an opcode count.
All listed rounding modes must be written explicitly.

| Form | Minimum PTX / SM | Modifiers and operands |
| --- | --- | --- |
| `.f32` | 2.0 / 20 | `.rn/.rz/.rm/.rp`; optional `.ftz` and `.sat`; floating register-or-immediate sources, same-width bit registers accepted |
| `.f64` | 1.4 / 13 | All four rounding modes; no flags; floating register-or-immediate sources, same-width bit registers accepted |
| `.f32x2` | 8.6 / 100 | All four rounding modes; optional `.ftz`; exact `.b64` registers |
| `.f16`, `.f16x2` | 4.2 / 53 | `.rn`; optional `.ftz` and `.sat`; register-only scalar half/bit or packed half/bit operands |
| Half with `.relu` | 7.0 / 80 | `.rn.relu`; optional `.ftz`; register-only |
| Half with `.oob` | 8.1 / 90 | `.rn.oob`; optional `.sat` or required `.relu` form; no `.ftz`, no `.sat.relu` combination |
| `.bf16`, `.bf16x2` | 7.0 / 80 | `.rn`; optional `.relu`; exact `.b16`/`.b32` registers, no `.ftz` or `.sat` |
| Bfloat with `.oob` | 8.1 / 90 | `.rn.oob`; optional `.relu`; same register restrictions |
| Mixed `.f32.f16`, `.f32.bf16` | 8.6 / 100 | All four rounding modes; optional `.sat`; narrow register multiplicands, `.f32/.b32` destination and accumulator, floating immediate accumulator allowed |

The half `.oob.sat` case is a deliberate ptxas-compatible extension; it does
not extend `.sat` to bfloat forms. These declarations describe acceptance and
checking, not a software implementation of FMA arithmetic.

Floating literal materialization is separate from instruction rounding and
flush-to-zero flags. Decimal literals are interpreted through binary64 and
narrowed with ties-to-even where needed. Same-width bit-pattern literals retain
their payload; cross-width NaN conversion follows an explicit quieting policy.

## Memory and selected modern forms

Generic `ld`/`st` coverage includes the supported 8/16/32/64-bit bit and integer
types and `.f32/.f64`. Legacy `.v2/.v4` forms stay within 128 bits and do not
accept sink operands. Selected 256-bit forms (eight 32-bit or four 64-bit lanes)
require PTX 8.8 and SM 100 with the supported global-space constraints. Partial
sink handling is constrained; it is not permission to discard every lane.
`.b128` storage declaration support does not imply a `.b128` memory instruction
or a general wider-register implementation.

Selected modern coverage includes warp/cluster barriers, `match.all`, `redux`,
`elect`, `mapa`, `getctarank`, grid dependency controls, mbarrier initialization,
invalidation, transaction/arrival/wait forms, and async/proxy fences. SM 100
coverage includes selected cluster-launch cancellation and query forms.
Address-space and scope restrictions still apply; for example,
`cp.async.mbarrier.arrive` does not accept arbitrary cluster addressing.

This is not a claim of complete TMA, WGMMA, or `tcgen05` support. For a particular
program, use explicit version/target directives and inspect its diagnostics.

## Target identity and catalog

`base::parse_target_identity` parses a lexical target identity.
`base::find_target_profile` asks whether that identity is in the supported
catalog. A syntactically plausible target can therefore still be unknown.

The current catalog contains 16 identities:

```text
sm_30
sm_80
sm_90   sm_90a
sm_100  sm_100a  sm_100f
sm_103  sm_103a  sm_103f
sm_110  sm_110a  sm_110f
sm_120  sm_120a  sm_120f
```

The catalog is not every historical SM number. In particular, an instruction's
minimum SM requirement does not imply a catalog entry for that exact number.
Architecture and family suffixes are not treated as interchangeable spellings.

| Target profile | Declared family features |
| --- | --- |
| Generic numeric profiles and `sm_90a` | None |
| `sm_100a`, `sm_100f` | `100f` |
| `sm_103a`, `sm_103f` | `100f`, `103f` |
| `sm_110a`, `sm_110f` | `110f` |
| `sm_120a`, `sm_120f` | `120f` |

Capability sets are also explicit: `sm_30` has none of the catalog's listed
capabilities; `sm_80` adds reserved-shared-memory and graph-execution features;
the SM 90-and-newer catalog profiles also include cluster and aggregate-shared
features. Exact target identity, minimum SM, family features, and capability
requirements are distinct checks. None proves physical-GPU translation
compatibility or runtime protocol correctness.
