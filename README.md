# Exact GCT & Border Apolarity Atlas for 3x3 Matrix Multiplication (`<3,3,3>` at `r = 17`, v1.3.0)

**Author:** Vishnu Kumar Panchal (`vishnu.eibil@gmail.com`)  
**Location:** Kota, Rajasthan, India  
**Version:** `v1.3.0` (Stages 1 – 8.5 Master Archive)  
**Year:** 2026  

[![Exact Arithmetic](https://img.shields.io/badge/Arithmetic-Exact%20%E2%84%A4%20%26%20GF(p)-blue.svg)]()
[![3-Prime Verified](https://img.shields.io/badge/Multi--Prime-1000003%20%7C%201000033%20%7C%201000037-brightgreen.svg)]()
[![Global Atlas](https://img.shields.io/badge/r%3D17%20Global%20Atlas-424%2F424%20(100%25)-orange.svg)]()
[![Formal Core Closure](https://img.shields.io/badge/Higher--Order%20Core-11%2F16%20Formally%20Closed-purple.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **A 19-Stage, 100% Standalone, Exact-Arithmetic Computational Proof Suite for Geometric Complexity Theory (GCT), Matrix Multiplication Border Rank, Border Apolarity, Higher-Order (3rd/4th/6th-Order) Massey Obstructions, Berlekamp–Massey Vector Padé Rational-Curve Closure, and Parametric `P^1[s:t]` Verification.**

All proofs use **exact arbitrary-precision integer arithmetic**, **exact symbolic algebra (SymPy)**, or **exact finite-field linear algebra over `GF(p)`** (`p in {1000003, 1000033, 1000037}`), where `rank_C(M) >= rank_{GF(p)}(M)` guarantees airtight lower bounds over `Q` and `C` with **zero floating-point error**.

---

## Key Verified Achievements (Stages 1 – 8.5)

1. **Exact `<2,2,2>` Border Rank & Rank:** Formally proves `border_rank(<2,2,2>) = rank(<2,2,2>) = 7` via multiplicity-free Border Apolarity + exact Strassen `Z`-identity, alongside rectangular bounds up to `<2,4,4> >= 22` and W-block Koszul flattenings up to `<5,5,5> >= 45`.
2. **Formal Proof of `border_rank(<3,3,3>) >= 17` over `C`:** Eliminates all `r = 14, 15, 16` Borel families (`r = 16`: `13/13` `P^1` curves killed by exact polynomial minor `GCD == 1`, `0/512` surviving `(1,1,1)` triples).
3. **Exhaustive Global `r = 17` Border Apolarity Atlas (`804,357` Triples):** Using canonical RREF dual-nullspace interning across `343` torus weight blocks, scans all `93^3 = 804,357` triples — collapsing the entire `r = 17` frontier to **361 pure discrete `Z_3` orbits** (`53` active ideals) + **63 generic `P^1[1:17]` orbits** (`3` active curves `#193, #205, #207`), with **`424 / 424` (`100.0%`)** global orbit coverage by our 16-ideal core (`13` discrete + `3` `P^1`).
4. **Parametric Symbolic `P^1[s:t]` & 3-Prime Hardening (Stage 7):**
   - Exact 1-variable symbolic minor-GCD over `GF(p)[t]` proves across all `11` full `P^1` curves that rank drops occur **only** at `{[1:0], [0:1]}` and `sat_defect >= 5` everywhere on `P^1`.
   - Ideal `#156` is **16/16 closed** (`1` rigid `O_15`, `4` smooth `C_18`, `8/8` Massey-obstructed singular branches, `3` smooth `14D/14D/11D` unsaturated components).
   - **100% bit-for-bit agreement** across 3 distinct primes `p in {1000003, 1000033, 1000037}`.
5. **Higher-Order Massey Cones, Polynomial Arcs & Padé Rational-Curve Closure (Stages 8 – 8.5):**
   - **`D#20` & `D#55` (`5/5 = 100.0%` Formally Closed):** Exact 32-equation quadratic cone `C_2` decomposes into 5 components: `Q_A` (3rd-order Massey obstructed), `L_2` (deg-1 rigid `17D`), `L_7` (deg-2 rigid `14D`), `Q_B` (deg-4 rigid `17D`), and `Q_C` (exact rational curve with geometric tail `V_6 = 142813 * V_5 mod 1000003` -> rigid `17D` `G_T`-orbit, `sat=(9,3)`, `0` non-Lie).
   - **`D#41` & `D#67` (`2/2 = 100.0%` Formally Closed) + `D#12` & `D#54` (Base-Rigid):** `C_2(D#41)` has 12 linear-factored equations (2 linear components): `L_0` (3rd-order Massey obstructed) and `L_1` (deg-4 arc -> rigid `18D` `G_T`-orbit, `sat=(9,6)`, `0` non-Lie).
   - **`P1g#193` & `P1g#205` (`2/2 = 100.0%` Formally Closed):** `C_2` = `{c4*c6 = 0}`; `L_1` is 3rd-order Massey obstructed; `L_0` sums via exact Berlekamp–Massey Padé denominator `Q(t) = 1 + 875000*t + 675785*t^2` (`s0=2`, `0` residual across all 512 coordinates) to a rigid `16D` `G_T`-orbit (`sat=(7,7)`, `0` non-Lie).
   - **`D#157` & `D#177` (`3/3 = 100.0%` Formally Closed):** `L_0` (deg-4 rigid `15D`), `L_2` (deg-3 rigid `12D`), and `L_1` (exact degree-6 polynomial arc with `V_7 == 0` -> rigid `14D` `G_T`-orbit, `sat=(6,5)`, `0` non-Lie).
   - **Total Higher-Order Formal Core Closure:** **`11 / 16` core ideals** (`9` discrete + `2` `P^1` curves) are now **100.0% formally base-closed**.

---

## Repository Structure

- `README.md` — Project overview, verified theorems, and reproduction guide.
- `CITATION.cff` — Standard GitHub citation metadata for **Vishnu Kumar Panchal**.
- `LICENSE` — MIT License (`Copyright (c) 2026 Vishnu Kumar Panchal`).
- `run_all_gct_stages.py` — One-command sequential runner for all **19 stages** (`Stages 1 – 8.5`).
- `MANIFEST.json` — Exact byte sizes and SHA-256 checksums for integrity verification.
- `provers/` — **19 standalone Python provers** (`gct_lab_stage1.py` through `gct_lab_stage8_5_pade_and_final_closures.py`).
- `certificates/` — **16 pre-generated verified JSON proof certificates** (`Stage 1` through `Stage 8.5`; `Stage 5.2`, `Stage 7`, and `Stage 8.4` were locally verified on PC and regenerate automatically via `run_all_gct_stages.py`).

---

## Summary of All 19 Stages

| Stage | Script | Core Result |
|---|---|---|
| **Stage 1** | `gct_lab_stage1.py` | Grenet `det_{2^n-1} == perm_n` (`n=2,3,4`), Lie stabilizer drop (`det_3: 16` vs `perm_3: 4`), Saxl `k=5` |
| **Stage 2** | `gct_lab_stage2_track_b.py` | Exact Schur plethysm, Foulkes up to `N=15`, `det_3` orbit barrier, integer HWV proofs `<2,2,2> >= 5, 6` |
| **Stage 3** | `gct_lab_stage3_frontier1.py` | W-block Koszul up to `<5,5,5> >= 45`, **`border_rank(<2,2,2>) = rank(<2,2,2>) = 7`**, rectangular bounds |
| **Stage 4** | `gct_lab_stage4_333_frontier.py` | **`border_rank(<3,3,3>) >= 17` over `C`** + `r = 17` witness Ideal `#156` |
| **Stages 5 – 5.4** | `gct_lab_stage5_*.py` | Positive controls, Frozen-5 theorem, Jacobian non-smoothability (`O_15`, `C_18`), `8/8` Massey obstructions |
| **Stage 6** | `gct_lab_stage6_r17_global_map.py` | Exhaustive `804,357`-triple global `(1,1,1)` scan -> `361` discrete + `63` `P^1[1:17]` orbits; `0/361` killed by `(2,1,1)` |
| **Stages 6.2 – 6.5** | `gct_lab_stage6_*.py` | `0/53` discrete & `0/11` `P^1` saturated; `13`-disc + `3`-`P^1` core achieves **`424/424` (`100.0%`)** global coverage |
| **Stage 7** | `gct_lab_stage7_parametric_and_multiprime.py` | Symbolic `P^1[s:t]` closure, `#156` `16/16` Jacobian closure, **3-prime verification** (`1000003, 1000033, 1000037`) |
| **Stage 8** | `gct_lab_stage8_higher_order_massey.py` | Exact `C_2(D#20)` & `C_2(D#55)` (32 eqs, 5 components); `Q_A` 3rd-order obstructed; `L_2, L_7, Q_B` rigid deg-1/2/4 arcs |
| **Stage 8.2** | `gct_lab_stage8_2_qc_rational_closure.py` | Exact rational curve on `Q_C` (`V_6 = 142813*V_5`) -> rigid `17D` orbit, **`D#20` & `D#55` `5/5` (`100%`) closed** |
| **Stage 8.3** | `gct_lab_stage8_3_d41_d67_closure.py` | `C_2(D#41)` & `C_2(D#67)` (12 linear-factored eqs): `L_0` 3rd-order obstructed, `L_1` deg-4 rigid `18D` -> **`2/2` (`100%`) closed** |
| **Stage 8.4** | `gct_lab_stage8_4_final_orbits_and_p1_closure.py` | Complete `C_2` cones & higher-order audit on final 5 classes (`P1g#193`, `P1g#207`, `D#157`, `D#223`, `D#154`) |
| **Stage 8.5** | `gct_lab_stage8_5_pade_and_final_closures.py` | Vector Padé (`Q(t)`) closes **`P1g#193`/`205` (`2/2`)**; deg-6 arc closes **`D#157`/`177` (`3/3`)** -> **`11/16` core closed** |

---

## Quick Reproduction

Requirements: Python 3.10+, `numpy`, `scipy`, `sympy`.

```bash
pip install numpy scipy sympy
python run_all_gct_stages.py
```

All generated JSON certificates are saved to `output_reports/`.

---

## Honest Open Boundaries

- `border_rank(<3,3,3>) >= 17` is formally proven over `C`.
- At `r = 17`, all `424/424` (`100.0%`) surviving orbits are covered by our 16-ideal core, and **`11 / 16` core ideals** (`#156`, `D#20`, `D#55`, `D#41`, `D#67`, `D#12`, `D#54`, `D#157`, `D#177`, `P1g#193`, `P1g#205`) are now **100.0% formally base-closed** via Jacobian rigidity, 3rd-order Massey obstructions, exact polynomial arcs (up to degree 6), and Berlekamp–Massey Padé rational curves.
- Only **3 remaining symmetry classes** (`P1g#207 L_0`, `D#223/D#225 Q_0`, and `D#154/D#167`) retain unresolved formal power-series branches toward a complete formal proof of `border_rank(<3,3,3>) >= 18`.

---

## Citation

If you use this codebase or proof certificates in your research, please cite:

```bibtex
@misc{panchal2026gct333atlas,
  author       = {Vishnu Kumar Panchal},
  title        = {Exact GCT and Border Apolarity Atlas for 3x3 Matrix Multiplication (<3,3,3> at r = 17, v1.3.0)},
  year         = {2026},
  howpublished = {GitHub Repository}
}
```
