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

## Memory and modern families

Generic `ld`/`st` coverage includes the supported 8/16/32/64-bit bit and integer
types, `.f32/.f64`, and scalar `.b128` at PTX 8.3 / SM 70. Legacy `.v2/.v4`
forms stay within 128 bits and do not
accept sink operands. Selected 256-bit forms (eight 32-bit or four 64-bit lanes)
require PTX 8.8 and SM 100 with the supported global-space constraints. Partial
sink handling is constrained; it is not permission to discard every lane.
Scalar `.b128` memory support does not imply a general wider-register
implementation or arbitrary vector widths.

Selected modern coverage includes warp/cluster barriers, `match.all`, `redux`,
`elect`, `mapa`, `getctarank`, grid dependency controls, mbarrier initialization,
invalidation, transaction/arrival/wait forms, and async/proxy fences. SM 100
coverage includes selected cluster-launch cancellation and query forms.
Address-space and scope restrictions still apply; for example,
`cp.async.mbarrier.arrive` does not accept arbitrary cluster addressing.

TMA includes caller-known tensor-map queries and cache controls. WGMMA has
dense/sparse data and fence/commit/wait forms. TCGEN05 includes allocation,
data movement, dense/sparse/WS MMA and typed completion. Multimem, Fabric/CFT,
texture, surface, stack and video have their own source contracts. Source
acceptance and conditional known-value reports do not prove live descriptors,
collector history, ordering, allocation, convergence or numerical execution.
For a particular program, validate explicit version/target context and inspect
diagnostics and remaining obligations.

## Target identity and catalog

`base::parse_target_identity` parses a lexical target identity.
`base::find_target_profile` asks whether that identity is in the supported
catalog. A syntactically plausible target can therefore still be unknown.

The current catalog contains 27 identities:

```text
sm_13 sm_20 sm_30 sm_50 sm_52 sm_70 sm_72 sm_75
sm_80 sm_89
sm_90   sm_90a
sm_100  sm_100a  sm_100f
sm_103  sm_103a  sm_103f
sm_110  sm_110a  sm_110f
sm_120  sm_120a  sm_120f
sm_121  sm_121a  sm_121f
```

The catalog is not every historical SM number. In particular, an instruction's
minimum SM requirement does not imply a catalog entry for that exact number.
Architecture and family suffixes are not treated as interchangeable spellings.

| Target profile | Declared family features |
| --- | --- |
| Generic numeric profiles and `sm_90a` | None |
| `sm_100a`, `sm_100f` | `sm_100f` |
| `sm_103a`, `sm_103f` | `sm_100f`, `sm_103f` |
| `sm_110a`, `sm_110f` | `sm_110f` |
| `sm_120a`, `sm_120f` | `sm_120f` |
| `sm_121a`, `sm_121f` | `sm_120f`, `sm_121f` |

Capability sets are also explicit: historical profiles through `sm_75` have none of the catalog's listed
capabilities; `sm_80` and `sm_89` add reserved-shared-memory and graph-execution features;
the SM 90-and-newer catalog profiles also include cluster and aggregate-shared
features. Exact target identity, minimum SM, family features, and capability
requirements are distinct checks. None proves physical-GPU translation
compatibility or runtime protocol correctness.

## Confirmed missing source forms

The PTX 9.3 audit at source revision `2bd78d6` found all 136 reserved roots
plus `fabric` in 14 YAML files (137 roots, 5,275 variants). Inventory presence
does not prove complete forms or validator behavior.
[Issue #280](https://github.com/endingly/ptx_frontend/issues/280) tracks seven
confirmed groups:

- [#281](https://github.com/endingly/ptx_frontend/issues/281): LD/LDNC/ST cache hint without optional final policy.
- [#282](https://github.com/endingly/ptx_frontend/issues/282): multimem ld_reduce/st with explicit scope and omitted/default weak semantics.
- [#283](https://github.com/endingly/ptx_frontend/issues/283): suffix-free tensor-map prefetch on known const/kernel-param; prefetchu on known global or const/local/shared no-op addresses.
- [#284](https://github.com/endingly/ptx_frontend/issues/284): legacy implicit-rounding mad.f32 on sm_1x.
- [#285](https://github.com/endingly/ptx_frontend/issues/285): legacy unsynchronized vote.
- [#286](https://github.com/endingly/ptx_frontend/issues/286): legacy unsynchronized shfl.
- [#287](https://github.com/endingly/ptx_frontend/issues/287): only div.rn.f64/rcp.rn.f64/sqrt.rn.f64 availability on SM10/11/12 with map_f64_to_f32.

TCGEN05 K96 scale-layout role rows retain semantic obligations. Optional
cp.async bounds, WGMMA shape questions and WMMA f64 ambiguities are not
asserted as confirmed missing operations. Historical compiler probes do not
override the fixed manual, and caller-known facts do not prove live values.

## Detailed bilingual references

The following source-maintained references preserve the complete topic index;
use exact family boundaries and tests when assessing a program. Historical
build measurements and eleven-operation simulator audit pins stay historical.

Coverage records are grouped under `converage/`. Their links are pinned to
published documentation revision [`73eebfe`](https://github.com/endingly/ptx_frontend/commit/73eebfe1fb46ae111736726fde287dee960e7708);
the source audit revision above is unchanged.

| Topic | English | 中文 |
| --- | --- | --- |
| Current coverage and evidence boundaries | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/coverage_status.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/coverage_status.md) |
| `abs` and `neg` floating-point coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/abs_neg_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/abs_neg_coverage.md) |
| Floating and mixed `add`/`sub` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/add_sub_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/add_sub_coverage.md) |
| PTX 9.3 `applypriority` and `discard` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/applypriority_discard_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/applypriority_discard_coverage.md) |
| PTX 9.3 atomic and reduction coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/atomic_reduction_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/atomic_reduction_coverage.md) |
| CTA `barrier.sync`, `barrier.arrive`, and `barrier.red` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/barrier_sync_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/barrier_sync_coverage.md) |
| Integer Bit-Operation Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/bit_operations_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/bit_operations_coverage.md) |
| Bitwise constant-expression signedness | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/bitwise_constant_policy.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/bitwise_constant_policy.md) |
| Generated-model build scalability | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/build_scalability.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/build_scalability.md) |
| Non-tensor bulk asynchronous data movement | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/bulk_async_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/bulk_async_coverage.md) |
| Extended-precision integer coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/carry_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/carry_coverage.md) |
| Installed CMake Components | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/cmake_components.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/cmake_components.md) |
| C++ naming and legacy-interface policy | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/code_conventions.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/code_conventions.md) |
| Control-flow Operand Syntax Design | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/control_flow_syntax_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/control_flow_syntax_design.md) |
| Conversion and Address-Query Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/conversion_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/conversion_coverage.md) |
| Core Opcode Completeness Audit | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/core_opcode_completeness_audit.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/core_opcode_completeness_audit.md) |
| PTX 9.3 non-bulk `cp.async` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/cp_async_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/cp_async_coverage.md) |
| PTX 9.3 `createpolicy` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/createpolicy_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/createpolicy_coverage.md) |
| Declaration Semantics Design | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/declaration_semantics_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/declaration_semantics_design.md) |
| Floating `div` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/div_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/div_coverage.md) |
| Fabric/CFT coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/fabric_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/fabric_coverage.md) |
| Ordinary `fence` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/fence_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/fence_coverage.md) |
| FMA Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/fma_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/fma_coverage.md) |
| Integer Arithmetic Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/integer_arithmetic_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/integer_arithmetic_coverage.md) |
| LD Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/ld_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/ld_coverage.md) |
| PTX 9.3 `ldu` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/ldu_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/ldu_coverage.md) |
| PTX Lexer Design | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/lexer_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/lexer_design.md) |
| Logic and Shift Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/logic_shift_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/logic_shift_coverage.md) |
| Floating `mad` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/mad_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/mad_coverage.md) |
| `mbarrier.test_wait` qualifier coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/mbarrier_test_wait_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/mbarrier_test_wait_coverage.md) |
| `mbarrier.try_wait` qualifier coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/mbarrier_try_wait_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/mbarrier_try_wait_coverage.md) |
| `membar` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/membar_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/membar_coverage.md) |
| Floating `min`/`max` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/min_max_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/min_max_coverage.md) |
| PTX 9.3 miscellaneous instruction coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/miscellaneous_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/miscellaneous_coverage.md) |
| MUL Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/mul_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/mul_coverage.md) |
| Multimem frontend coverage (PTX ISA 9.3) | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/multimem_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/multimem_coverage.md) |
| Parameter declarations | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/parameter_declarations.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/parameter_declarations.md) |
| PTX 9.3 `prefetch` and `prefetchu` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/prefetch_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/prefetch_coverage.md) |
| Python Generator Model Design | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/python_generator_model.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/python_generator_model.md) |
| Register declaration compatibility | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/register_type_policy.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/register_type_policy.md) |
| C++ Resolved IR Design | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/resolved_ir_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/resolved_ir_design.md) |
| SELP Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/selp_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/selp_coverage.md) |
| SET Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/set_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/set_coverage.md) |
| SETP Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/setp_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/setp_coverage.md) |
| SLCT Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/slct_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/slct_coverage.md) |
| ST Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/st_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/st_coverage.md) |
| Stack manipulation coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/stack_manipulation_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/stack_manipulation_coverage.md) |
| Resolved storage declarations | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/storage_declarations.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/storage_declarations.md) |
| Surface instruction coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/surface_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/surface_coverage.md) |
| Symbol Binding Design | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/symbol_binding_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/symbol_binding_design.md) |
| CST and Syntax AST design | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/syntax_ast_design.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/syntax_ast_design.md) |
| PTX Syntax Coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/syntax_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/syntax_coverage.md) |
| TCGEN descriptor field and layout coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_descriptor_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_descriptor_coverage.md) |
| Non-WS activation collector and ashift | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_a_collector_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_a_collector_coverage.md) |
| TCGEN dense f16 MMA coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_coverage.md) |
| Dense unscaled f8f6f4 TCGEN MMA coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_f8f6f4_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_f8f6f4_coverage.md) |
| TCGEN MMA frontend family coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_family_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_family_coverage.md) |
| Dense i8 TCGEN MMA coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_i8_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_i8_coverage.md) |
| Dense MX4 block-scaled TCGEN MMA | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_mx4_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_mx4_coverage.md) |
| Dense MX8 TCGEN MMA coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_mx8_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_mx8_coverage.md) |
| MX activation collector | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_mx_a_collector_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_mx_a_collector_coverage.md) |
| Dense MX NV four-bit block-scaled TCGEN MMA | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_mxnv_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_mxnv_coverage.md) |
| Ordinary sparse TCGEN MMA | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_sparse_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_sparse_coverage.md) |
| Sparse block-scaled TCGEN MMA | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_sparse_mx_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_sparse_mx_coverage.md) |
| TCGEN dense tf32 MMA coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_tf32_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_tf32_coverage.md) |
| Dense weight-stationary TCGEN MMA | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_ws_dense_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_ws_dense_coverage.md) |
| Sparse weight-stationary TCGEN MMA | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_mma_ws_sparse_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_mma_ws_sparse_coverage.md) |
| TCGEN specialized synchronization | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tcgen_sync_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tcgen_sync_coverage.md) |
| Tensor-map and TMA frontend closeout matrix | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tensor_async_closeout.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tensor_async_closeout.md) |
| Tiled tensor asynchronous data movement | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tensor_async_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tensor_async_coverage.md) |
| Tensor async cache controls | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/tensor_cache_controls.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/tensor_cache_controls.md) |
| Caller-known tensor-map facts | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/tensor_map_known_facts.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/tensor_map_known_facts.md) |
| Tensor Memory allocation coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tensor_memory_allocation_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tensor_memory_allocation_coverage.md) |
| Tensor Memory copy and shift | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tensor_memory_copy_shift_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tensor_memory_copy_shift_coverage.md) |
| Tensor Memory register transfers | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/tensor_memory_transfer_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/tensor_memory_transfer_coverage.md) |
| `testp` and `copysign` coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/testp_copysign_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/testp_copysign_coverage.md) |
| Texture and opaque resource coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/texture_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/texture_coverage.md) |
| Floating transcendental coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/transcendental_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/transcendental_coverage.md) |
| Floating reciprocal and square-root coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/unary_float_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/unary_float_coverage.md) |
| PTX 9.3 video instruction coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/video_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/video_coverage.md) |
| PTX 9.3 synchronized shuffle and vote coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/warp_sync_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/warp_sync_coverage.md) |
| PTX 9.3 WGMMA coverage | [EN](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/us-en/converage/wgmma_coverage.md) | [中文](https://github.com/endingly/ptx_frontend/blob/73eebfe1fb46ae111736726fde287dee960e7708/docs/zh-han/converage/wgmma_coverage.md) |
| YAML Instruction Spec: Structure and Principles | [EN](https://github.com/endingly/ptx_frontend/blob/main/docs/us-en/yaml_instruction_spec.md) | [中文](https://github.com/endingly/ptx_frontend/blob/main/docs/zh-han/yaml_instruction_spec.md) |
