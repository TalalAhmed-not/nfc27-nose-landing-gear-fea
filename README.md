# Neues Fliegen 2027 — Retractable Nose Landing Gear (A-Frame Yoke & Warren Truss FEA)

![Aerospace Structures](https://img.shields.io/badge/Domain-Aerospace%20Structures-0EA5E9?style=for-the-badge)
![ANSYS Mechanical](https://img.shields.io/badge/FEA-ANSYS%20Mechanical%202026%20R1-FFB71B?style=for-the-badge)
![TopOpt Mass Saved](https://img.shields.io/badge/Yoke%20TopOpt--56.7%25%20(170.6g%20%E2%86%92%2073.8g)-10B981?style=for-the-badge)
![Equilibrium Error](https://img.shields.io/badge/Static%20Equilibrium-0.0000%25%20Error-3FB950?style=for-the-badge)

> **Executive Summary** — As **Structures Lead** for [**Neues Fliegen e.V.**](https://neuesfliegen.de/) (NFC AC 27, `18 kg` MTOW), I engineered and structurally validated the **retractable Nose Landing Gear (`Concept A1 V2`)** across two coupled **3.5g hard-landing + spin-up** FEA campaigns (`693.18 N` axle load, `0.0000%` equilibrium error):
> 1. **A-Frame Yoke (5-Material Sweep + SIMP Topology Optimization):** Cut mass by **`-56.7%`** (`170.64 g → 73.83 g` in `Al 7075-T6` TopOpt Iter 28) and identified `Markforged CCF+Onyx` (`80.16 g`, `SF = 2.37`) as the top additive composite alternative.
> 2. **Warren Truss Cassette & UAV Fuselage Ribs (Balsa vs. 3-Ply Birch):** Caught a critical **Balsa perpendicular crushing failure (`SF = 0.21`)** at the keel-to-former notch and specified a hybrid **3-Ply Birch Plywood keel + Balsa former** architecture saving **`~195 g`** with **`SF ≥ 2.10`**.

---

## Final Prototype Stage — Nose Landing Gear Assembly (`Concept A1 V2`)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/01_Final_NLG_Cutaway_Render.png" alt="Final NLG Cutaway Render" /><br/>
      <sub><b>Final Prototype Render</b> — Wooden fuselage ribs, Warren truss bay, A-frame yoke &amp; dual wheels.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/03_Physical_Prototype_GF30PP_Cassette.jpg" alt="Physical Prototype GF30-PP Cassette" /><br/>
      <sub><b>Physical Prototype</b> — <code>GF30-PP</code> Warren truss cassette, 3D-printed A-frame yoke &amp; wooden fuselage ribs.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/00_Final_Landing_Gear_Prototype.png" alt="Final Nose Landing Gear Prototype Assembly" width="85%" /><br/>
  <sub><b>Final Landing Gear Assembly (<code>Step05_idx262</code>)</b> — Retractable Nose Landing Gear integrating the sculpted A-frame yoke, Warren truss cassette, slide-in rails, and fuselage keel interface.</sub>
</p>

---

## CAD Build-Up, Actuation & Retraction Kinematics

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/02_Final_NLG_Kinematics_CAD.png" alt="Final NLG Kinematics CAD" /><br/>
      <sub><b>CAD Retraction Kinematics</b> — Trunnion axis, drag-brace geometry &amp; fuselage envelope.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/12_CAD_Retraction_Envelope_Sketch.png" alt="Retraction Envelope Sketch" /><br/>
      <sub><b>Retraction Sweep Envelope</b> — Side-profile arc clearance relative to nose fuselage formers &amp; keel.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/04_CAD_Retracted_Side_Elevation.png" alt="Retracted Side Elevation" /><br/>
      <sub><b>Retracted Side Elevation</b> — Fully stowed wheel &amp; yoke envelope inside the Warren truss cassette.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/05_CAD_Retracted_Underside_Closed.png" alt="Retracted Underside Closed Doors" /><br/>
      <sub><b>Retracted Bay Doors Closed</b> — Aerodynamic belly contour integration.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/06_CAD_Retracted_Underside_Open.png" alt="Retracted Underside Open Doors" /><br/>
      <sub><b>Retracted Bay Doors Open</b> — Dual-wheel clearance and door hinge kinematics.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/07_CAD_Retracted_Top_Actuation.png" alt="Top Actuation View" /><br/>
      <sub><b>Top Actuation &amp; Steering Layout</b> — Retraction actuator, steering servo cradle &amp; drag brace.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/08_CAD_WarrenTruss_Side_Iso.png" alt="Warren Truss Cassette Side Isometric" /><br/>
      <sub><b>Warren Truss Cassette Detail</b> — Slide-in rail engagement and triangulated load path.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/09_CAD_Deployed_Front_Yoke.png" alt="Deployed Front Yoke" /><br/>
      <sub><b>Deployed A-Frame Yoke (Front)</b> — Twin-strut load split into the steering collar &amp; clevis.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/10_CAD_Deployed_Underside_Doors.png" alt="Deployed Underside Doors" /><br/>
      <sub><b>Deployed Underside View</b> — Articulated gear doors and trunnion clearance.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/11_CAD_Deployed_Clevis_DragBrace.png" alt="Deployed Clevis and Drag Brace" /><br/>
      <sub><b>Drag-Brace Clevis Junction</b> — Governing FEA hotspot at the aft clevis root into the collar.</sub>
    </td>
  </tr>
</table>

---

## 1. A-Frame Yoke — 5-Material 3.5g FEA & SIMP Topology Optimization

- **Load Case:** `3.5g` Hard Landing + Wheel Spin-Up (`Fx = -310.0 N`, `Fy = 0.0 N`, `Fz = +620.0 N`, `‖F‖ = 693.18 N`) applied via Rigid Remote Point at wheel axle `(-140.5, 0.0, -205.7) mm`.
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

## 2. Warren Truss Cassette & UAV Fuselage Ribs — Balsa vs. 3-Ply Birch Ply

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

## 3. Recommended Production Architecture (`v3`)

- **A-Frame Yoke:** Rebuild to the Topology-Optimized twin-strut profile (**`73.83 g`** Al 7075-T6 or **`80.16 g`** Markforged CCF+Onyx), add an `R4 mm` clevis root blend fillet, and decouple the steering servo cradle into a clip-on `4 g` PAHT-CF bracket.
- **Hybrid Fuselage Ribs:** Pocketed **3-Ply Aircraft Birch Plywood** for `UAV_Keel_PORT/STBD` (`~135 g`) paired with lightweight **Balsa** aft formers & bulkheads (`59.8 g`) — saves **`~195 g`** vs. all-plywood ribs with `SF ≥ 2.15` everywhere.
- **Warren Truss Cassette:** Print in **`Bambu PPA-CF`** (`SF = 2.10`) or add a `+2.0 mm` triangular gusset rib at the upper drag-brace clevis lug for lighter `PAHT-CF`.

---

<p align="center">
  <a href="https://github.com/TalalAhmed-not">← Back to Talal Ahmed's Engineering Portfolio</a> ·
  <a href="https://www.linkedin.com/in/talal-ahmed3135/">LinkedIn</a>
</p>
