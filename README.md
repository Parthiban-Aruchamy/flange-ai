# flange-ai: automated flange sizing + ML surrogate

A small learning project showing how AI/ML fits into mechanical design:

1. **Rule-based design engine**: given design pressure, bore and service
   environment, size a bolted ring flange (bolts, thickness, OD) and pick the
   cheapest feasible material / bolt layout.
2. **Synthetic dataset**: run the engine on 3,000 random inputs.
3. **ML surrogate**: train models that predict thickness, cost, material and
   feasibility in milliseconds, and measure how well they match the engine.

> **Status: learning project. NOT code-compliant. Do not use for real design.**
> It follows the *structure* of ASME VIII-1 Appendix 2 but simplifies heavily.

## Quick start
```bash
pip install -r requirements.txt
python -m pytest -q                         # 5 tests
python -m scripts.run_example 20 100 seawater   # 20 MPa, 100 mm bore, seawater
python -m scripts.generate_dataset          # -> data/flange_dataset.csv
python -m scripts.train_surrogate           # -> outputs/*.png + metrics
```

## What was built
| File | Purpose |
|---|---|
| `flange_ai/materials.py` | Material, bolt, gasket inputs and the service -> allowed-materials rule table |
| `flange_ai/design.py` | Bolt load -> bolt count/size -> flange moment -> thickness -> weight/cost; enumerates all combinations and picks the cheapest feasible |
| `scripts/generate_dataset.py` | Builds the training CSV by sampling inputs and calling the engine |
| `scripts/train_surrogate.py` | Random-forest surrogates, metrics, plots |
| `tests/test_design.py` | Sanity tests (monotonic trends, rejection of undersized bolting) |

### Engineering logic (design.py)
1. Gasket mean dia `G = bore + 2*offset`
2. Hydrostatic end force `H = pi/4 * G^2 * P`; gasket load `Hp = 2*pi*G*b*m*P`
3. Operating bolt load `Wm1 = H + Hp`; seating load `Wm2 = pi*G*b*y`
4. Required bolt area `Am = max(Wm1, Wm2) / Sb`; reject layouts with `n*As < Am`
5. Bolt circle sized for gasket + edge distance **and** minimum pitch (2.3d)
6. Flange moment `M = W * (C - G)/2`; thickness `t = sqrt(M*Y / (Sf*B))` + corrosion allowance
7. Reject if `t` > 120 mm (needs hubbed design) or bolt pitch > `2d + 6t/(m+0.5)`
8. Cost = weight x material cost/kg + machining (holes, diameter, machinability)

## Where the data comes from
**There is no external dataset.** Everything is generated:

| Data | Source | Quality |
|---|---|---|
| Training rows (`data/flange_dataset.csv`) | Produced by `design.py` on random inputs (seed 42): P 1-70 MPa, bore 25-300 mm, random service | Synthetic; the ML can never be better than the formulas |
| Material strengths, bolt areas, B7 allowable | Typed from typical handbook values (ASTM A105/A182/A193, ASME II-D level) | **Unverified: replace from the actual spec/code** |
| Material cost, machinability | Invented relative numbers | **Indicative only; replace with supplier quotes** |
| Service -> allowed material table | Illustrative rules | **Must be replaced by NACE MR0175 / ISO 15156 and project corrosion study** |

Real data to use next: your own past designs and FEA results, supplier
quotes, test reports. Public references to verify against: ASME VIII-1 App. 2,
ASME B16.5, API 6A, ASME II-D.

## Results (this run)
| Model | Metric |
|---|---|
| Thickness surrogate | R2 = 0.990, MAPE = 1.9% |
| Cost surrogate | R2 = 0.883, MAPE = 6.7% |
| Cheapest-material classifier | 96.7% accuracy |
| Feasible / infeasible classifier | 98.3% accuracy |
| Dataset feasibility | 55.4% feasible; A105 1001, F22 549, F51 111 |

Plots: `outputs/surrogate_parity.png`, `outputs/material_map.png`.

Note the cost model is weaker than the thickness model: cost jumps
discontinuously when the best material switches. The errors concentrate
near those switching boundaries, exactly where the design decision is hardest.

### Honest caveat about the ML
Here the "truth" is a closed-form calculation that runs in microseconds, so a
surrogate adds no speed. The project is a pipeline template: replace
`evaluate()` with **FEA results** (hours per run) and the same
generate -> train -> validate flow becomes genuinely useful.

## What can fail and what a human must decide
**Model / calculation risks**
- Simplified flange theory: no hub, no `hD/hT` lever arms, no external loads
  (bending, tension), no thermal gradient, no fatigue, no pressure test case.
- The `Y` factor formula was typed from memory of ASME VIII-1 App. 2: **verify against Fig. 2-7.1 / the code text**; the tests only check its trend.
- Fixed gasket (spiral wound) and B7 bolts at ambient temperature only.
- Bolt preload scatter, relaxation, and tightening method are ignored.
- Room-temperature strengths: no derating for operating temperature.

**Data / ML risks**
- Surrogate is only valid inside the sampled range (extrapolation fails silently).
- Near material-switch and feasibility boundaries the classifier can pick the wrong side.
- Synthetic data means a good test score does not prove physical correctness.

**Decisions that MUST be made manually**
1. **Governing code and design basis** (ASME VIII-1, B16.5, API 6A, project spec) and design factors.
2. **Material for the service**: sour (NACE MR0175), seawater/CP, hydrogen embrittlement, temperature range. The rule table here is only a placeholder.
3. **Design pressure, temperature, test pressure, external loads, cycles.**
4. **Gasket type and seating stress** from the gasket supplier data.
5. **Hubbed vs ring flange** whenever the thickness limit trips.
6. **Bolt grade, coating, tightening method, preload.**
7. **Final verification**: FEA and/or code calculation by a qualified engineer, plus material certs, NDT, and customer approval.
8. **Whether the ML result may be trusted at all** in a safety-critical context.
