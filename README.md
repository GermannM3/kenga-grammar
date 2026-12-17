# Kenga TextMate grammar

`scopeName`: `source.kenga`  
File type: `.kenga`  
License: MIT

This is the TextMate grammar for the [Kenga](https://github.com/GermannM3/kenga-lang) programming language. GitHub Linguist loads grammars from a dedicated repo (`script/add-grammar`), not from a compiler monorepo.

```
script/add-grammar https://github.com/GermannM3/kenga-grammar
```

Editor highlighting already ships as VS Marketplace **Kenga Language 3.13.0**. That does not make github.com color `.kenga` files. Linguist will, after a language PR **and** a Linguist release.

Do not open that language PR until GitHub code search shows enough in-the-wild `.kenga` (their bar: ~2000 public files in a year, not one author). The grammar URL is ready; the usage count is not.

## Grammar coverage (2026-12)

Updated for the current language surface used by `kenga-lang` examples and self-host sources:

- keywords: `fn let if else while for in step return break continue struct enum match import on true false`
- operators: `+= -= *= /= => -> << >> == != <= >= && || ..` plus `& | ^ ~ + - * / % < > = ! ? :`
- literals: decimal/float, `0x` hex, `0b` binary; double-quoted strings with escapes
  and `${...}` interpolation highlight
- types: `i64 f64 bool str list Tensor Memory void` and common integer widths
- builtins: print/assert/io/tensors/autograd/Prophet/memory/quant + new
  `qdot_i8_packed qdot_packed qdot_batch_packed pack_i8`,
  `slice index_of starts_with split`, `map_*`, `json_*`, `append_file`, timers
- `fn` definitions: function name + parameter/type scopes

Known current limits of Kenga targets (not grammar limits):
- the WebAssembly MVP backend (`kenga emit-wasm`, pure-Kenga emitter, no C) supports
  i64/f64/str (concat/eq/slice/index_of/starts_with/split/ord/to_str), functions/control flow,
  homogeneous/nested/mixed lists with for-in-list, Map and JSON runtime
  (map_new/set/get/has, json_parse/json_encode/json_field/json_at/json_has/json_len/
  json_i64/json_f64/json_str/json_eq/json_set_at) in WASM, native lite and more-VM;
  agent_json.kenga, json_tree.kenga, agent_runtime.kenga, living_agent.kenga, living_agent_smoke.kenga, living_agent_v2.kenga, living_agent_v2_smoke.kenga, general_agent.kenga, general_agent_smoke.kenga, general_agent_v2.kenga, general_agent_v2_smoke.kenga, general_agent_v3.kenga, general_agent_v3_smoke.kenga, general_agent_v4.kenga and general_agent_v4_smoke.kenga run unchanged on all three with identical canonical JSON output (raw bytes may differ only by CRLF/LF); Stage 3 agent_runtime adds versioned memory, state machine, tool runtime, local Neural Core (neural.score) and host capability interface; Stage 4 living_agent adds a fully local fixed-point i64 MLP living experiment (5 seeds x 4 controls, replay, plateau/growth with rollback, checksummed versioned JSON snapshot); Stage 4.1 living_agent_v2 preserves Stage 4 separately and fixes methodology with A_guard acceptance vs closed A_test, fresh seeds 201-205, and explicit raw/normalized/canonical byte reporting; Stage 5 general_agent adds Transfer (2D geometry, 1D tabular, logic XOR/AND/composite, new feature combination, binary Iris, zero-shot/fine-tune/partial-freeze/cross-domain/from-scratch), Continual A->B->C->A' with 5 controls and save/restore equivalence, deterministic V-policy Self-Improvement with 5 ablations, and a portable Prophet-compatible JSON layer; general_agent_smoke is the compact CI apparatus smoke; general_prophet_bridge.kenga and living_prophet_bridge.kenga use native Prophet Memory builtins on lite/more only; WASM emitter memory for the full Stage 5 experiment is 512 MiB (bump allocator, chunked hex buffers for fast emit); Stage 5.5 general_agent_v2 preserves historical Stage 4/4.1/5 artifacts and adds related transfer tasks + validation-only detector with frozen thresholds and probe cost, separate 3-class Iris softmax-MLP, five matched continual variants (H=2/4/6/8/adaptive, equal step budget, per-phase save/restore), pilot-only 36-combination Self-Improvement grid with normalized V and signed actual gain/retention deltas, max-quality and min-cost strategies, four independent parity fields per environment (raw/normalized/canonical/SHA-256), transparent 2-seed sharding under unchanged 512 MiB baseline, separate hardware validation (existing OpenCL GEMM probe only; old Acer manual pending), and no memory optimization claimed; Stage 5.6 general_agent_v3 adds Experience Intelligence: 5 phases geom_v->logic_xor->tabular_1d->geom_v_shift->logic_ctx_or, equal 120-step budget and 8192B memory cap, 8 Memory Value conditions (episodic/facts/replay/procedural separately + no-memory/irrelevant/all/oracle), 5 Experience Selection policies (save/merge/forget/retrieve), 4 Capacity Efficiency cells H2/H4/H8 with/without memory; pilot 501-503 validation split5 only, extended 501-520 closed split3 sharded 2 seeds under unchanged 512 MiB baseline, four-field parity; honest results: episodic/replay positive, all/oracle/irrelevant negative, no selection policy beats keep_everything, small H2+memory does not catch H8 without memory; separate hardware (OpenCL GEMM probe only, Acer manual pending);
  struct support in WASM/lite/more (WASM fields i64/f64/str/dyn/map, lite i64 only); portable
  struct <-> JSON via helper functions; direct json_encode(struct) is not portable;
  list params, direct nested dyn indexing, dyn arithmetic without scalar operand, enum/match
  in WASM and GC remain future work; more-VM JSON confirms \uXXXX only for printable ASCII + \n/\r/\t;
- native build (`kenga build`) still uses a C99 bootstrap host + C backend;
  `kenga emit-c` / `lower_kv` are the native C path.

Language definition: [kenga-lang docs/SPEC.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/SPEC.md).
Recent notes:
- [docs/WASM.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/WASM.md) — Kenga → WebAssembly without a C compiler
- [docs/AGENT_RUNTIME.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/AGENT_RUNTIME.md) — Kenga Agent Runtime (Stage 3)
- [docs/LIVING_AGENT.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/LIVING_AGENT.md) — Kenga Living Intelligence (Stage 4, historical fixed-point i64 MLP, replay, adaptive growth, versioned snapshot, Prophet bridge, host benchmark)
- [docs/LIVING_AGENT_V2.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/LIVING_AGENT_V2.md) — Stage 4.1 methodology correction (A_guard acceptance vs closed A_test, seeds 201-205, raw/normalized/canonical bytes)
- [docs/GENERAL_AGENT.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/GENERAL_AGENT.md) — Stage 5 General Agent (Transfer, Continual A->B->C->A', Self-Improvement policy/ablations, portable Prophet-compatible layer, separate hardware validation)
- [docs/GENERAL_AGENT_V2.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/GENERAL_AGENT_V2.md) — Stage 5.5 General Agent V2 (related transfer tasks + validation-only detector, separate 3-class Iris, matched continual variants, 36-grid Self-Improvement, four-field parity, memory breakdown, separate hardware; honest results)
- [docs/GENERAL_AGENT_V3.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/GENERAL_AGENT_V3.md) — Stage 5.6 Experience Intelligence (Memory Value, Experience Selection, Capacity Efficiency; honest negative results for small model with memory; four-field parity; separate hardware)
- [docs/EXPERIENCE_INTELLIGENCE_PROTOCOL.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/EXPERIENCE_INTELLIGENCE_PROTOCOL.md) — Stage 5.6 pre-code protocol
- [docs/KENGA_LANGUAGE_MODEL_M0_M1_PROTOCOL.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/KENGA_LANGUAGE_MODEL_M0_M1_PROTOCOL.md) — Native Model M0/M1 protocol (Kenga-native, CPU-first, own tokenizer/corpus, 1-5M params)
- [Stage 5.9 Memory Economics](https://github.com/GermannM3/kenga-lang/blob/main/docs/GENERAL_AGENT_V6.md) (main: equal state 600/1200/2400 B, equal params, retrieval caps 0/1/2/4, raw/prototypes/compact skill; extended gate 5.9 NOT met: no-memory 862.20 vs proto 810.05 transfer; honest compression/cost results)
- [Stage 5.8 Experience Transfer](https://github.com/GermannM3/kenga-lang/blob/main/docs/GENERAL_AGENT_V5.md) (branch main, `examples/general_agent_v5.kenga`: Prophet-compatible memory, useful/irrelevant/conflicting, H4+memory vs H8 no-memory; hard gate NOT met: transfer 860.2 vs 874.8‰, memory footprint 3331.6 vs 600 B; cold restart true)
- [docs/GENERAL_AGENT_V4.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/GENERAL_AGENT_V4.md) — Stage 5.7 Memory-Driven Learning (2x2 storage x retrieval, fixed H2/H4 with organized episodic memory vs H8 no-memory; new tasks; honest results; four-field parity)
- [docs/MEMORY_DRIVEN_LEARNING_PROTOCOL.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/MEMORY_DRIVEN_LEARNING_PROTOCOL.md) — Stage 5.7 pre-registered protocol
- [Kenga Native Model M3-B Repair Loop](https://github.com/GermannM3/kenga-lang/blob/lm-poc-m3b/docs/KENGA_LM_M3B.md) (branch lm-poc-m3b, separate from 5.9: 5849-param token LM trained on train-only repair traces; real execution loop feedback A vs resample B same seeds/k=3; honest negative: A 0/20, B 1/20, gate not met)
- [Kenga Native Model M3-A Functional Learning](https://github.com/GermannM3/kenga-lang/blob/lm-poc-m3/docs/KENGA_LM_M3A.md) (branch `lm-poc-m3`, separate from Stage 5.8/M2: closed Kenga mini-DSL, 25-token LM 3311 params, clean greedy generation no grammar mask, real executed held-out programs pass@1=0.10 (2/20), T5/T6 0/8, lite/more consistency)
- [Kenga Native Model M2 PoC](https://github.com/GermannM3/kenga-lang/blob/lm-poc-m2/docs/KENGA_LM_M2.md) (branch `lm-poc-m2`, separate from Stage 5.6/5.7: own byte-level BPE raw UTF-8 corpus v2, 3 compact architectures equal budget, real executed Kenga/Python code tasks with honest pass@1=0/exact=0, lite/more checkpoint consistency)
- [Kenga Native Model M1 PoC](https://github.com/GermannM3/kenga-lang/blob/lm-poc-m0-m1/docs/KENGA_LM_POC_M1.md) (branch `lm-poc-m0-m1`, separate from Stage 5.6: own byte/char tokenizer, sparse hashed-context softmax LM, 2.1M capacity / 23k active params, own MIT corpus manifest, lite CPU training + lite/more checkpoint inference; honest tiny-budget results, no external ML frameworks)
- [docs/KENGA_LANGUAGE_MODEL.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/KENGA_LANGUAGE_MODEL.md) — design-only Kenga Language Model plan (design-only; no code yet)
- [docs/BENCH.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/BENCH.md) — live/small NN benchmarks vs Python/NumPy/PyTorch/C (honest wins/losses)
- [docs/LANGUAGE.md](https://github.com/GermannM3/kenga-lang/blob/main/docs/LANGUAGE.md) — language reference

## Example

```kenga
fn fib(n: i64) -> i64 {
    if n < 2 { return n; }
    return fib(n - 1) + fib(n - 2);
}

fn main() -> i64 {
    let xs: list = [1, 2, 3];
    for i in 0..3 {
        println("fib(${i}) = ${fib(i)}");
    }
    return 0;
}
```
