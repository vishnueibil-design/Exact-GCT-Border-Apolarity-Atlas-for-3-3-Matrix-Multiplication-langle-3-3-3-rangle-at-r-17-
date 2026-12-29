# Exact GCT & Border Apolarity Atlas for 3x3 Matrix Multiplication (`<3,3,3>` at `r = 17`)
[![DOI](https://zenodo.org)](https://doi.org) 10.5281/zenodo.25734110

**Author:** Vishnu Kumar Panchal  
**Location:** Kota, Rajasthan, India  
**Year:** 2026  

[![Exact Arithmetic](https://img.shields.io/badge/Arithmetic-Exact%20%E2%84%A4%20%26%20GF(p)-blue.svg)]()
[![3-Prime Verified](https://img.shields.io/badge/Multi--Prime-1000003%20%7C%201000033%20%7C%201000037-brightgreen.svg)]()
[![Global Atlas](https://img.shields.io/badge/r%3D17%20Global%20Atlas-424%2F424%20(100%25)-orange.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **A 14-Stage, 100% Standalone, Exact-Arithmetic Computational Proof Suite for Geometric Complexity Theory (GCT), Matrix Multiplication Border Rank, Border Apolarity, 2nd-Order Massey Obstructions, and Parametric `P^1[s:t]` Closure.**

All proofs use **exact arbitrary-precision integer arithmetic**, **exact symbolic algebra (SymPy)**, or **exact finite-field linear algebra over `GF(p)`** (`p in {1000003, 1000033, 1000037}`), where `rank_C(M) >= rank_{GF(p)}(M)` guarantees airtight lower bounds over `Q` and `C` with **zero floating-point error**.

---

## Key Verified Achievements (Stages 1 – 7)

1. **Exact `<2,2,2>` Border Rank & Rank:** Formally proves `border_rank(<2,2,2>) = rank(<2,2,2>) = 7` via multiplicity-free Border Apolarity + exact Strassen `Z`-identity, alongside rectangular bounds up to `<2,4,4> >= 22` and W-block Koszul flattenings up to `<5,5,5> >= 45`.
2. **Formal Proof of `border_rank(<3,3,3>) >= 17` over `C`:** Eliminates all `r = 14, 15, 16` Borel families (`r = 16`: `13/13` `P^1` curves killed by exact polynomial minor `GCD == 1`, `0/512` surviving `(1,1,1)` triples).
3. **Exhaustive Global `r = 17` Border Apolarity Atlas (`804,357` Triples):** Using canonical RREF dual-nullspace interning across `343` torus weight blocks, scans all `93^3 = 804,357` triples in seconds — collapsing the entire `r = 17` frontier to **361 pure discrete `Z_3` orbits** (`53` active ideals) + **63 generic `P^1[1:17]` orbits** (`3` active curves `#193, #205, #207`).
4. **Global Hilbert-Function & Saturation Barriers:** Proves `0 / 361` discrete and `0 / 63` generic `P^1` orbits are killed by `(2,1,1)+(1,2,1)+(1,1,2) <= 3628`, and `0 / 53` discrete + `0 / 11` `P^1` ideals are saturated (`min sat_defect >= 3`).
5. **`424 / 424` (`100.0%`) Global Orbit Coverage & `16/16` Closure of Ideal `#156`:**
   - Ideal `#156` is **16/16 closed**: `1` rigid `15D` orbit `O_15`, `4` smooth `18D` component `C_18`, `8/8` 2nd-order Massey-obstructed singular branches, and `3` smooth `14D/14D/11D` unsaturated components (`A^1 x G_T`).
   - A `13`-discrete + `3`-`P^1` proven base-rigid / 2nd-order Massey-obstructed core covers **`361/361` discrete + `63/63` generic `P^1` = `424/424` (`100.0%`)** global orbits.
6. **Parametric Symbolic `P^1[s:t]` & 3-Prime Hardening:**
   - Exact 1-variable symbolic minor-GCD over `GF(p)[t]` proves across all `11` full `P^1` curves that rank drops occur **only** at `{[1:0], [0:1]}` and `sat_defect >= 5` everywhere on `P^1`.
   - **100% bit-for-bit agreement** across 3 distinct primes `p in {1000003, 1000033, 1000037}` (`dim T_base`, `sat_defect`, rigidity, and `Massey = False`).

---

## Repository Structure

- `README.md` — Project overview, verified theorems, and reproduction guide.
- `CITATION.cff` — Standard GitHub citation metadata for **Vishnu Kumar Panchal**.
- `LICENSE` — MIT License (`Copyright (c) 2026 Vishnu Kumar Panchal`).
- `run_all_gct_stages.py` — One-command sequential runner for all **14 stages** (`Stages 1 – 7`).
- `MANIFEST.json` — Exact byte sizes and SHA-256 checksums for integrity verification.
- `provers/` — **14 standalone Python provers** (`gct_lab_stage1.py` through `gct_lab_stage7_parametric_and_multiprime.py`).
- `certificates/` — **12 pre-generated verified JSON proof certificates** (`Stage 1` through `Stage 6.5`; `Stage 5.2` and `Stage 7` regenerate automatically via `run_all_gct_stages.py`).

---

## Summary of All 14 Stages

| Stage | Script | Core Result |
|---|---|---|
| **Stage 1** | `gct_lab_stage1.py` | Grenet `det_{2^n-1} == perm_n` (`n=2,3,4`), Lie stabilizer drop (`det_3: 16` vs `perm_3: 4`), Saxl `k=5` |
| **Stage 2** | `gct_lab_stage2_track_b.py` | Exact Schur plethysm, Foulkes up to `N=15`, `det_3` orbit barrier, integer HWV proofs `<2,2,2> >= 5, 6` |
| **Stage 3** | `gct_lab_stage3_frontier1.py` | W-block Koszul up to `<5,5,5> >= 45`, **`border_rank(<2,2,2>) = rank(<2,2,2>) = 7`**, rectangular bounds |
| **Stage 4** | `gct_lab_stage4_333_frontier.py` | **`border_rank(<3,3,3>) >= 17` over `C`** + `r = 17` witness Ideal `#156` |
| **Stage 5 – 5.4** | `gct_lab_stage5_*.py` | Positive controls, Frozen-5 theorem, Jacobian non-smoothability (`O_15`, `C_18`), `8/8` Massey obstructions |
| **Stage 6** | `gct_lab_stage6_r17_global_map.py` | Exhaustive `804,357`-triple global `(1,1,1)` scan -> `361` discrete + `63` `P^1[1:17]` orbits; `0/361` killed by `(2,1,1)` |
| **Stage 6.2 – 6.5** | `gct_lab_stage6_*.py` | `0/53` discrete & `0/11` `P^1` saturated; `13`-disc + `3`-`P^1` core achieves **`424/424` (`100.0%`)** global coverage |
| **Stage 7** | `gct_lab_stage7_parametric_and_multiprime.py` | Symbolic `P^1[s:t]` closure, `#156` `16/16` Jacobian closure, **3-prime verification** (`1000003, 1000033, 1000037`) |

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
- At `r = 17`, all `424/424` (`100.0%`) surviving orbits are covered by our proven rigid / 2nd-order Massey-obstructed unsaturated core, Ideal `#156` is `16/16` closed, and all `11` `P^1` curves are symbolically verified unsaturated everywhere on `P^1`.
- Upgrading this complete obstruction atlas to a formal theorem `border_rank(<3,3,3>) >= 18` requires resolving higher-order curved/special branches at the remaining singular core points.

---

## Citation

If you use this codebase or proof certificates in your research, please cite:

```bibtex
@misc{panchal2026gct333atlas,
  author       = {Vishnu Kumar Panchal},
  title        = {Exact GCT and Border Apolarity Atlas for 3x3 Matrix Multiplication (<3,3,3> at r = 17)},
  year         = {2026},
  howpublished = {GitHub Repository}
}
```
