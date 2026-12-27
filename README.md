# Neues Fliegen 2027 — Retractable Nose Landing Gear (`Concept A1 V2`)

![Aerospace Structures](https://img.shields.io/badge/Domain-Aerospace%20Structures-0EA5E9?style=for-the-badge)
![ANSYS Mechanical](https://img.shields.io/badge/FEA-ANSYS%20Mechanical%202026%20R1-FFB71B?style=for-the-badge)
![TopOpt Mass Saved](https://img.shields.io/badge/Yoke%20TopOpt--56.7%25%20(170.6g%20%E2%86%92%2073.8g)-10B981?style=for-the-badge)
![Equilibrium Error](https://img.shields.io/badge/Static%20Equilibrium-0.0000%25%20Error-3FB950?style=for-the-badge)

> **Executive Summary** — As **Structures Lead** for [**Neues Fliegen e.V.**](https://neuesfliegen.de/) (`NFC AC 27`, `18 kg` MTOW / `~8 kg` dry target), I designed and structurally validated the **retractable Nose Landing Gear (`Concept A1 V2`)** — achieving a **`650.2 g`** total assembly mass (under the `750 g` max budget), **`-56.7%`** A-Frame Yoke mass reduction via SIMP Topology Optimization (`170.64 g → 73.83 g`), and a hybrid **3-Ply Birch Plywood keel + Balsa former** architecture clearing **`SF ≥ 2.10`** with **`0.0000%`** static equilibrium error.

---

## 1. Design Philosophy & CAD Architecture (`Concept A1 V2`)

| Design Decision | Engineering Justification | Direct Link to UAV & FEA Findings |
| :--- | :--- | :--- |
| **Drop-In Warren-Truss Cassette** | Diagonal `45°–55°` webs transfer `620 N` vertical & `310 N` aft spin-up loads directly into keels while cutting **`46%` mass** vs. a solid box. | ANSYS `3.5g` FEA showed rear 75% carried `< 22 MPa`. Slide-in rails with `Ø3.0 mm` M3 screws/birch dowels allow instant removal. |
| **Hybrid PAHT-CF + PPA-CF + Steel Core** | `Bambu PAHT-CF` (`22.8 kJ/m²` impact, `1.06 g/cm³`) for truss/doors + `Bambu PPA-CF` (`11.8 GPa`, `168 MPa`) for yoke/drag-brace + embedded `Ø6 mm` steel trunnion & `Ø10 mm` steel piston. | Solves unreinforced `PA12-CF30` failure (`SF = 0.31`) while achieving **`650.2 g`** total assembly mass (`40%` gyroid FDM). |
| **Split Local-Tangent Curved-Door Hinges** | All 4 doors trimmed from `UAV_Skin_Shell_Center`; each rotates on 2 short local `Ø2.0 mm` straight pins aligned strictly to its own curved belly tangent. | Eliminates straight-rod-on-curved-skin binding; **`0.000 mm³`** door/truss interference across `0°–90°`. |
| **Zero-Floating Hardware** | Physical double-shear clevises, press-fit **DU bushings (`6×8×8 mm`)**, **ISO 7379 `Ø4` shoulder bolts**, molded servo cradles, and ball-link pushrods. | Ready for FDM printing and accurate nonlinear contact FEA. |

### Final Landing Gear CAD Assembly

<p align="center">
  <img src="assets/00_Final_Landing_Gear_Prototype.png" alt="Final Nose Landing Gear CAD Assembly" width="75%" /><br/>
  <sub><b>Nose Landing Gear Assembly (<code>Step05_idx262</code>)</b> — Fusion 360 CAD build-up.</sub>
</p>

---

## 2. Servo, Actuator & Isolated HV Power Sizing (`7.4V`)

| Function | Exact COTS Model | Dimensions & Mass | Required Torque (`2.5× SF`) | Connection in `Concept A1 V2` |
| :--- | :--- | :--- | :--- | :--- |
| **Retract (`1×`)** | **Savöx SV-1270TG+** (`40 kg·cm`) | `40.3 × 20.2 × 37.2 mm` (`64 g`) | `41.3 kg·cm` (1:1) / `27.5` (1.5:1) | `4× M3` starboard cradle; `M3` ball-link pushrod to drag-brace |
| **Steering (`1×`)** | **KST A12-T V8.0** (`18.4 kg·cm`) | `30.0 × 12.0 × 35.5 mm` (`32 g`) | `11.2–13.5 kg·cm` (`2× SF`) | Forward yoke shelf; `±35°` steering tiller arm |
| **Belly Doors (`2×`)** | **2× KST X08 Plus V6.0** (`4.84 kg·cm`) | `23.5 × 8.0 × 16.8 mm` (`9 g` ea) | `4.74 kg·cm` (4× Aft 1:1) | Forward/aft upper truss arches; `0°–90°` L-1011 door sequence |
| **Isolated BEC** | **Castle CC BEC 2.0** (`14 A` peak) | `21 g` | All-stall: `11.35–13.05 A` (`96.6 W`) | Isolated gear rail (never shared with flight controller) |

---

## 3. FEA Study A & B — A-Frame Yoke (5-Material Sweep & Topology Optimization)

- **Load Case:** `3.5g` Hard Landing + Wheel Spin-Up (`Fx = -310.0 N`, `Fy = 0.0 N`, `Fz = +620.0 N`, `‖F‖ = 693.18 N`) at wheel axle `(-140.5, 0.0, -205.7) mm`.
- **Mesh & Solver:** Quadratic `SOLID187` (`52,043` nodes / `32,548` elements, `4.0 mm` + `22°` curvature capture) in ANSYS Student 2026 R1 (`v261`). Equilibrium error: **`0.0000%`**.
- **Governing Hotspot:** `77.64–77.90 MPa` at the aft drag-brace clevis root junction into the steering collar (`1,618 N` bearing reaction).

| Material / Optimization Case | Allowable (MPa) | Mass (g) | Max Def (mm) | Peak VM (MPa) | Safety Factor | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Bambu_PAHT_CF` (PA12-CF15) | 65.0 | 64.37 | 0.425 | 76.97 | 0.84 | FAIL (needs steel core) |
| `Bambu_PPA_CF` (XY / Z=50 MPa) | 115.0 | 75.91 | 0.160 | 77.37 | 1.49 | BORDERLINE (Z fails) |
| **`Exp_Markforged_CCF_Onyx` (QI)** | **185.0** | **80.16** | **0.085** | **77.90** | **2.37** | **PASS (Best AM Composite)** |
| `Exp_AZ31B_Magnesium` (Extruded) | 130.0 | 107.49 | 0.030 | 77.37 | 1.68 | PASS (`-37%` wt, isotropic) |
| `Al_7075_T6` (Solid Baseline) | 503.0 | 170.64 | 0.019 | 77.64 | 6.48 | PASS (Heavy baseline) |
| **`Al_7075_T6` TopOpt (Iter 28, 43.3%)** | **503.0** | **73.83** | `—` | `—` | `> 3.0 est.` | **WINNER (`-56.7%` / `-96.81 g` saved)** |

---

## 4. FEA Study C — Warren Truss Cassette & UAV Fuselage Ribs (Balsa vs. 3-Ply Birch Ply)

- **Assembly:** `9` watertight solids (`NLG_WarrenTruss_Cassette`, `SlideIn_Rail_PORT/STBD`, `UAV_Bulkhead_Fwd/Aft`, `UAV_Keel_PORT/STBD`, `UAV_Former_Aft_PORT/STBD`) with `8` bonded adhesive contacts.
- **Mesh & Solver:** Quadratic `SOLID187` (`93,257` nodes / `50,734` elements, `72.9%` of Student 128k limit). Equilibrium error: **`0.0000%`** in both Case C1 and Case C2.

| Body / Sub-Assembly | Case C1 VM (MPa) | Case C1 SF (`PAHT-CF` / `Balsa`) | Case C2 VM (MPa) | Case C2 SF (`PPA-CF` / `3-Ply Birch`) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`NLG_WarrenTruss_Cassette`** | 53.85 | 1.21 (Warn) | 54.75 | **2.10** | **PASS in PPA-CF** |
| `SlideIn_Rail_PORT / STBD` | 11.34 / 11.32 | 5.73 / 5.74 | 11.58 / 11.25 | **9.93 / 10.22** | PASS (Both) |
| **`UAV_Keel_STBD / PORT`** | 5.62 / 5.10 | **0.21 / 0.24 crush** | 5.59 / 4.99 | **2.15 / 2.40 shear** | **Balsa FAIL → Birch Ply PASS** |
| `UAV_Bulkhead_Aft` | 2.61 | 3.07 | 2.73 | **9.16** | PASS (Balsa w/ gusset) |
| `UAV_Former_Aft_PORT / STBD` | 2.25 / 2.20 | 3.56 / 3.64 | 2.32 / 2.27 | **10.78 / 11.01** | PASS (Safe in Balsa) |

---

## 5. Recommended Production Architecture (`v3`)

- **A-Frame Yoke:** Rebuild to the Topology-Optimized twin-strut profile (**`73.83 g`** Al 7075-T6 or **`80.16 g`** Markforged CCF+Onyx), add an `R4 mm` clevis root blend fillet, and decouple the steering servo cradle into a clip-on `4 g` PAHT-CF bracket.
- **Hybrid Fuselage Ribs:** Pocketed **3-Ply Aircraft Birch Plywood** for `UAV_Keel_PORT/STBD` (`~135 g`) paired with lightweight **Balsa** aft formers & bulkheads (`59.8 g`) — saves **`~195 g`** vs. all-plywood ribs with `SF ≥ 2.15` everywhere.
- **Warren Truss Cassette:** Print in **`Bambu PPA-CF`** (`SF = 2.10`) or add a `+2.0 mm` triangular gusset rib at the upper drag-brace clevis lug for lighter `PAHT-CF`.

---

<p align="center">
  <a href="https://github.com/TalalAhmed-not">← Back to Talal Ahmed's Engineering Portfolio</a> ·
  <a href="https://www.linkedin.com/in/talal-ahmed3135/">LinkedIn</a>
</p>