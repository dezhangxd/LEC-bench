# LEC-bench

A clean, SHA-256-verified benchmark collection for **Combinational Logic Equivalence Checking (LEC / CEC)**, spanning general-purpose combinational circuits, datapath/multiplier arithmetic circuits, and cross-architecture / re-synthesized arithmetic netlists.

All files are indexed by repo-relative CSV manifests under `benchmark/`, with zero cross-suite duplication.

---

## Overview

| Suite | Directory | Entries | Representation | Expected Labels & Evidence |
|---|---|---:|---|---|
| **General CEC** | `benchmark/general_cec/` | **313** *(295 main + 16 ctrl + 2 trivial)* | `291` pair + miter, `22` miter-only | `217` `EQ` *(9 exhaustive, 197 by-construction, 11 upstream-claimed)*, `76` `NEQ` *(74 witnessed pairs + 2 trivial constant-1 miters)*, `20` `UNKNOWN` |
| **Datapath LEC** | `benchmark/datapath_lec/` | **1,622** | `1,622` single-output AIGER miters | Arithmetic/multiplier & fault-injected (`62` `bug_test`) sets |
| **Arithmetic Generalization** | `benchmark/arith_generalization/` | **414** | `378` single-output miters + `36` multi-output target netlists (`O=128`) | Cross-architecture, dirty resynthesis & structural mutants |
| **Total** | `benchmark/` | **2,349** | `2,313` single-output miters + `36` target netlists | Full-file SHA-256 unique AIGER entries *(zero cross-suite overlap; excludes companion `gold.aig`/`rev.aig`)* |

Open a case folder to find its circuit files. General CEC has 291 pair-and-miter cases and 22 native ICCAD 2015 miter-only cases.

**Direct examples:**
- **Pair + miter case**: [benchmark/general_cec/G1/NEQ__G1__apex1__swap_and_rhs_pol/](benchmark/general_cec/G1/NEQ__G1__apex1__swap_and_rhs_pol/) — contains `gold.aig`, `rev.aig`, `miter.aig`, `interface.json`, and `witness.json`.
- **Native ICCAD 2015 miter-only case**: [benchmark/general_cec/G3-IC15/G3-IC15__iccad2015-1/](benchmark/general_cec/G3-IC15/G3-IC15__iccad2015-1/) — contains `miter.aig` and `interface.json`.

> **Note for solver runners:** `benchmark/arith_generalization/` contains both single-output miters (`378`) and standalone 128-output target netlists (`36`, `*_tgt.aig`). Filter by the `representation` column (`single_output_miter` vs `multi_output_target_netlist`) in `benchmark/arith_generalization/manifest.csv`.

---

## Directory Structure

```text
LEC-bench/
├── README.md
└── benchmark/
    ├── general_cec/                 # 313 general-purpose combinational EC cases (131 design families)
    │   ├── manifest.csv             # Paths, suite, split, expected_truth, truth_evidence, SHA-256
    │   ├── G0-Ctrl/                 # 16 synthetic NEQ controls (v1.0 interface)
    │   ├── G1/                      # 74 classic circuits: ISCAS85 / ITC99 / MCNC
    │   │   └── NEQ__G1__apex1__swap_and_rhs_pol/
    │   │       ├── gold.aig         # Reference combinational AIG
    │   │       ├── rev.aig          # Revised combinational AIG
    │   │       ├── miter.aig        # Single-output canonical miter AIG
    │   │       ├── interface.json   # Explicit PI/PO port mapping and digests
    │   │       └── witness.json     # Verified NEQ counterexample (present on all 74 pair NEQ cases)
    │   ├── G2-Core/                 # 61 EPFL combinational circuits (EQ-L1, EQ-L2, EQ-L3, NEQ)
    │   ├── G3-SoC/                  # 63 OpenABC-D synthesized SoC/RTL netlists
    │   ├── G3-IC15/                 # 22 ICCAD 2015 miter-only cases (20 non-trivial + 2 trivial const-1)
    │   │   └── G3-IC15__iccad2015-1/
    │   │       ├── miter.aig        # Native ICCAD 2015 single-output miter
    │   │       └── interface.json   # miter_only metadata and digest
    │   ├── G4a/                     # 48 HWMCC single-frame combinational slices
    │   └── G4b/                     # 29 HWMCC bounded k-frame unrollings
    ├── datapath_lec/                # 1,622 unique single-output AIGER arithmetic/datapath miters
    │   ├── manifest.csv             # Paths, group, file_type, size_bytes, sha256, aig_header, note
    │   ├── EC-exEasy/               # 137 extended low-index EDA Elite Challenge miters (127 TOP<=6 + 10 test_11/12 exceptions)
    │   ├── EC-easy/                 # 127 EDA Elite Challenge Easy tier miters
    │   ├── EC-med/                  # 120 EDA Elite Challenge Medium tier miters
    │   ├── EC-hard/                 # 121 EDA Elite Challenge Hard tier miters
    │   ├── EC-exHard/               # 485 extended high-index EDA Elite Challenge miters
    │   ├── EC-with_datapath_multiplier/ # 374 datapath-annotated multiplier miters (EDA Elite Challenge)
    │   ├── EC-no_datapath_multiplier/   # 174 non-annotated multiplier miters (EDA Elite Challenge)
    │   ├── EC-pre-test/             # 22 EDA Elite Challenge preliminary/public test miters
    │   └── bug_test/                # 62 fault-injected datapath/multiplier miters
    └── arith_generalization/        # 414 unique AIGER files (378 miters + 36 128-out target netlists)
        ├── manifest.csv             # Paths, subset, representation, size_bytes, sha256, aig_header, PI/PO/AND counts
        ├── hetero_mul/              # 279 64x64 cross-architecture multiplier miters (O=1)
        ├── mixed_clean/             # 45 files: 27 ACEC/Booth/btor miters (O=1) + 18 target netlists (O=128)
        ├── mixed_dirty/             # 54 files: 36 ABC-resynthesized miters (O=1) + 18 target netlists (O=128)
        └── mutants/                 # 36 structural mutation robustness miters (O=1)
```

---

## File Formats

### 1. Circuit Format (Binary AIGER `.aig` / `.aiger`)
All circuits are combinational binary AIGER (`aig M I L O A` with `L = 0`):
- **Single-output miter** (`miter.aig`, `*.aig`, or `*.aiger`, `O = 1`): evaluates to `1` iff the two compared designs disagree on at least one output (**UNSAT (`0`) = `EQ`**, **SAT (`1`) = `NEQ`**).
- **Pair representation** (`gold.aig` + `rev.aig` + `interface.json`, in `benchmark/general_cec/`): two combinational AIGs with **one or more outputs** (`16` single-output pairs and `275` multi-output pairs) aligned via explicit port mapping.
- **Multi-output target netlist** (`*_tgt.aig`, `O = 128`, `36` files in `benchmark/arith_generalization/`): standalone 128-input / 128-output re-synthesized multiplier target circuits (`representation = multi_output_target_netlist`), not miters.

### 2. Interface Specification (`interface.json`, in `benchmark/general_cec/`)
Every case in `benchmark/general_cec/` includes an `interface.json` recording `schema_version`, `case_id`, `suite`, `mode`, and repo-relative `artifacts` paths and SHA-256 digests:
- **`pair_and_miter` (`291` cases)**:
  - `275` `schema_version = "1.1"` main cases (`G1`, `G2-Core`, `G3-SoC`, `G4a`, `G4b`) provide `perm_convention = "gold_index_to_rev_index"` with top-level `rev_pi_perm` / `rev_po_perm` arrays plus per-port `inputs` / `outputs` entries (including polarities).
  - `16` `schema_version = "1.0"` `G0-Ctrl` cases encode the port mapping directly in `inputs[].rev_index` and `outputs[].rev_index` (with per-port polarities) without top-level `rev_*_perm` arrays.
- **`miter_only` (`22` `G3-IC15` cases)**: `schema_version = "1.1"`, points to the local `miter.aig`, and omits pair port maps because the native ICCAD 2015 format only supplies a single-output miter.

### 3. Counterexample Witness (`witness.json`, all `74` pair `NEQ` cases in `benchmark/general_cec/`)
Each pair-based `NEQ` case includes a verified `witness.json`:
- Identifier field: `case_id` in the `16` `G0-Ctrl` cases, and `candidate_id` in the `58` main `NEQ` cases.
- `pi_bits`: 0/1 primary-input assignment vector in `gold.aig` PI order.
- `replay`: independent original-AIG evaluation confirming `status = "WITNESSED_NEQ"`, `first_mismatch_po_index`, `gold_val`, and `rev_val` (and `miter.aig = 1`).
- *(The 2 trivial constant-1 `G3-IC15` miters have `0` AND gates and output literal `1`, so any PI vector evaluates to `1` without a pair `witness.json`.)*

### 4. Suite Manifests (`manifest.csv`)
- `benchmark/general_cec/manifest.csv`: `case_id`, `suite`, `denominator_group` (`Main` / `G0-Ctrl` / `Trivial`), `split` (`Dev` 216 / `Held-out` 79 / `Control` 16 / `Trivial` 2, disjoint by `design_family_id`), `variant`, `interface_mode`, `expected_truth`, `truth_evidence`, PI/PO/AND counts, repo-relative paths, and SHA-256 digests.
- `benchmark/datapath_lec/manifest.csv`: `path`, `group`, `file_type` (`aiger`), `size_bytes`, `sha256`, `aig_header` (populated for all 1,622 files), `note`.
- `benchmark/arith_generalization/manifest.csv`: `path`, `subset`, `representation` (`single_output_miter` / `multi_output_target_netlist`), `size_bytes`, `sha256`, `aig_header`, `pi_count`, `po_count`, `and_count`.

---

## Sources & Construction

### 1. `benchmark/general_cec/` (313 cases, 131 design families)

| Group | Cases | Families | Source | Construction Recipe | Split (Dev / Held-out / Other) |
|---|---:|---:|---|---|---|
| `G1` | 74 | 27 | ISCAS85 (10), ITC99 comb slices (11), MCNC (6) | `EQ-L1` (27), `EQ-L2` (27), `NEQ` (20) | 60 / 14 / — |
| `G2-Core` | 61 | 19 | EPFL Combinational Benchmark Suite | `EQ-L1` (17), `EQ-L2` (19), `EQ-L3` (12), `NEQ` (13) | 38 / 23 / — |
| `G3-SoC` | 63 | 27 | OpenABC-D synthesized SoC/RTL netlists | `EQ-L1` (26), `EQ-L2` (27), `NEQ` (10) | 39 / 24 / — |
| `G3-IC15` | 22 | 22 | ICCAD 2015 Contest (`iccad2015-1..23`, `#6` absent) | Native `miter_only`: 20 non-trivial (`UNKNOWN`) + 2 trivial const-1 (`-4`, `-8`) | 15 / 5 / 2 Trivial |
| `G4a` | 48 | 20 | HWMCC sequential models | Single-frame AIGER 1.9 comb extraction (`L1`/`L2`/`NEQ`) | 38 / 10 / — |
| `G4b` | 29 | 11 *(subset of G4a)* | HWMCC sequential models | Bounded k-frame unrolling with fixed init state (`L1`/`L2`/`NEQ`) | 26 / 3 / — |
| `G0-Ctrl` | 16 | 16 | Synthetic negative controls | Constants, inversions, multi-PO flip/swap, `AND-3..18` vs `0` | — / — / 16 Control |

**Synthesis, Mutation & Evidence Basis**:
- **`EQ-L1`** (light optimization): `rev.aig` synthesized from `gold.aig` with Berkeley ABC `balance; rewrite`.
- **`EQ-L2`** (heavy optimization): `rev.aig` synthesized with a frozen ABC `dc2` + 6-LUT resynthesis sequence.
- **`EQ-L3`** (EPFL champions): `rev.aig` pairs the base EPFL circuit with official EPFL best-known area (`size`), `depth`, or dual designs.
- **Label evidence (`truth_evidence`)**: among the `217` `EQ` cases, `9` are exhaustively verified (`EXHAUSTIVE`), `197` are expected by equivalence-preserving synthesis construction (`SYNTH_CONSTRUCTED_UNVERIFIED`), and `11` rely on upstream EPFL equivalence claims (`UPSTREAM_CLAIMED_UNVERIFIED`). All `74` pair `NEQ` cases are independently replayed (`WITNESSED_NEQ`). In `G3-IC15`, `20` non-trivial native miters are labeled `UNKNOWN` (`UNVERIFIED`), while the `2` trivial miters (`G3-IC15__iccad2015-4`, `G3-IC15__iccad2015-8`) have `0` AND gates and constant root literal `1` (`NEQ` / `TRIVIAL_CONST1_MITER`, `split = Trivial`).
- **`NEQ` & miter construction**: structural gate/fanin/polarity mutations on `rev.aig` screened via `CaDiCaL 3.0.1` and admitted only after independent simulation replay confirms a real PO mismatch (`witness.json`). Each `pair_and_miter` case builds `miter.aig = OR_k (gold_po[k] XOR rev_po[map(k)])` honoring all port permutations and polarities in `interface.json`.

### 2. `benchmark/datapath_lec/` (1,622 unique AIGER miters)
The `EC-*` subsets originate from the datapath equivalence checking (EC) track of the **Integrated Circuit EDA Elite Challenge** (https://eda.icisc.cn/; [problem description](https://eda.nctieda.com/file/cacheFile/1d77d60f971648c198a28f60c937b6c9.pdf)), derived from real-world datapath designs and **authorized for public release**. All files are SHA-256 deduplicated single-output AIGER miters:
- **Bit-index difficulty tiers (`990` miters, `test_<N>_TOP<M>.aiger`)**:
  - **Core 368-circuit suite**: `EC-easy/` (`127`), `EC-med/` (`120`), and `EC-hard/` (`121`).
  - **Extended tiers (`622`)**: `EC-exEasy/` (`137`: `127` instances with `TOP<=6` plus `10` published exceptions `test_11_TOP8..12` and `test_12_TOP8..12` with `8<=TOP<=12`) and `EC-exHard/` (`485`: higher indices above the core upper bound, 3 index-range gaps, and `test_11/12` with `TOP>=13`).
- **`EC-with_datapath_multiplier/` (`374`)** & **`EC-no_datapath_multiplier/` (`174`)**: EDA Elite Challenge multiplier miters with and without explicit datapath annotations.
- **`EC-pre-test/` (`22`)**: EDA Elite Challenge preliminary/public test miters.
- **`bug_test/` (`62`)**: fault-injected datapath/multiplier miters.

### 3. `benchmark/arith_generalization/` (414 unique AIGER files: 378 miters + 36 target netlists)
Built from AOKI, GenMul, MultGen / Multiplier-Benchmark, and ACEC to evaluate cross-architecture and aggressive re-synthesis robustness:
- **`hetero_mul/` (`279` miters, `O=1`)**: 64x64 full 128-bit cross-architecture multiplier miters across AOKI (`signed` 41, `unsigned` 41), GenMul (`signed` 26, `unsigned` 27), and MultGen Booth-radix `bp2/4/8/16` (`signed` 72, `unsigned` 72).
- **`mixed_clean/` (`45` files)**: `27` single-output 64/128-bit ACEC/Booth/btor miters (`dc2`/`res3`, `_full` and MSB `_b63`/`_b127`) plus `18` standalone 128-in/128-out re-synthesized target netlists (`*_tgt.aig`, `representation = multi_output_target_netlist`).
- **`mixed_dirty/` (`54` files)**: `36` single-output cross-architecture multiplier miters re-synthesized with ABC `light`, `resyn2`, and `dc2` (`_full` and `_b63`) plus `18` matching 128-in/128-out target netlists (`*_tgt.aig`). The 18 same-named target pairs across `mixed_clean/` and `mixed_dirty/` share identical binary circuit payloads while carrying distinct full-file SHA-256 digests.
- **`mutants/` (`36` miters, `O=1`)**: structural mutation robustness miters (4-cut, XOR3, NOR, and mid-cone perturbations on ACEC/GenMul/AOKI circuits).

---

## Quick SHA-256 Verification

```bash
# Verify every path, SHA-256, and arith representation across all three manifests
python3 - <<'EOF'
import csv, hashlib

for m in [
    "benchmark/general_cec/manifest.csv",
    "benchmark/datapath_lec/manifest.csv",
    "benchmark/arith_generalization/manifest.csv",
]:
    rows = list(csv.DictReader(open(m)))
    for r in rows:
        pairs = [
            ("gold_path", "gold_sha256"),
            ("rev_path", "rev_sha256"),
            ("miter_path", "miter_sha256"),
            ("interface_path", "interface_sha256"),
            ("witness_path", "witness_sha256"),
        ] if "case_id" in r else [("path", "sha256")]
        for pc, sc in pairs:
            if r.get(pc):
                h = hashlib.sha256(open(r[pc], "rb").read()).hexdigest()
                assert h == r[sc], f"Mismatch: {r[pc]}"
        if "representation" in r:
            expected_rep = "single_output_miter" if r["po_count"] == "1" else "multi_output_target_netlist"
            assert r["representation"] == expected_rep
    print(f"OK: {m} ({len(rows)} rows)")
EOF
```

---

## Upstream Attribution

Original circuits and construction tools are grouped by suite:

- **General CEC (`benchmark/general_cec/`)**: ISCAS85, ITC99, MCNC, EPFL Combinational Benchmark Suite (EPFL LSILS), OpenABC-D, ICCAD 2015 Contest, and HWMCC.
- **Datapath LEC (`benchmark/datapath_lec/`)**: Integrated Circuit EDA Elite Challenge (https://eda.icisc.cn/; [problem description](https://eda.nctieda.com/file/cacheFile/1d77d60f971648c198a28f60c937b6c9.pdf)) datapath EC track, authorized for public release.
- **Arithmetic Generalization (`benchmark/arith_generalization/`)**: AOKI / MultGen multiplier benchmarks, GenMul, and ACEC multiplier benchmarks.
- **Synthesis & Screening Tools**: Berkeley ABC (synthesis, resynthesis, and miter construction) and CaDiCaL 3.0.1 (NEQ witness screening).

---

## References

- Xindi Zhang, Furong Ye, Zhihan Chen, and Shaowei Cai. *FastLEC: Parallel Datapath Equivalence Checking with Hybrid Engines*. arXiv:2512.06627, 2025. https://arxiv.org/abs/2512.06627
