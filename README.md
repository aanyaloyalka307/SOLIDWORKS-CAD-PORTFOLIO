<img src="images/banner.png" width="100%" alt="CAD Portfolio: SOLIDWORKS part models of a mahogany gramophone, an aluminium ceiling fan with light kit, and a spiral CFL bulb.">

<p align="center">
  <img alt="SOLIDWORKS" src="https://img.shields.io/badge/SOLIDWORKS-part_modelling-DA291C?style=flat-square&logo=dassaultsystemes&logoColor=white">
  <img alt="Formats" src="https://img.shields.io/badge/formats-SLDPRT_·_STEP_·_Parasolid_·_STL-932f4e?style=flat-square">
  <img alt="Models" src="https://img.shields.io/badge/models-3_parts_·_5_variants-c06c8c?style=flat-square">
  <img alt="Modelled" src="https://img.shields.io/badge/modelled-Oct–Nov_2026-1d1620?style=flat-square">
</p>

Three solid models built in SOLIDWORKS. Each one has a real material assigned, a named feature tree, and its mass properties. Each model below has a studio render, the original SOLIDWORKS viewport capture and a feature breakdown. Every model also comes in neutral formats and as an STL that **GitHub displays as an interactive 3D viewer**: click any `View in 3D` link and drag to rotate.

| | Model | Material | Key techniques | |
|:-:|---|---|---|:-:|
| 01 | [**Gramophone**](#01--gramophone) | Mahogany | Revolve, shell, rib, thin-feature revolves | [View in 3D](models/gramophone/gramophone.stl) |
| 02 | [**Ceiling fan with light kit**](#02--ceiling-fan-with-light-kit) | 1060 aluminium alloy | Named features, angled reference plane, circular and linear patterns, **3 configurations** | [View in 3D](models/ceiling-fan/ceiling-fan.stl) |
| 03 | [**Spiral CFL bulb**](#03--spiral-cfl-bulb) | ABS / PC | Helix, composite curve, sweep, loft, shell, cut-revolve | [View in 3D](models/cfl-bulb/cfl-bulb.stl) |

---

## 01 · Gramophone

<table>
<tr>
<td width="62%"><img src="images/gramophone-hero.png" alt="Studio render of the mahogany gramophone"></td>
<td width="38%"><img src="images/gramophone-turntable.gif" alt="Gramophone rotating 360 degrees"><br><img src="images/gramophone-solidworks.png" alt="The gramophone in the SOLIDWORKS viewport with its reference plane"><br><sub>Above: the original SOLIDWORKS viewport, showing <code>Plane2</code>.</sub></td>
</tr>
</table>

A wind-up gramophone: a round plinth and cabinet with a centre spindle, a curved tone arm and a flared horn. The whole body is one part. The body starts as a revolved profile with chamfer and fillet edge breaks. It is shelled hollow and stiffened with a rib. The horn and the curved arm are **thin-feature revolves**, so they come out as hollow, constant-wall shells instead of solid cones. An offset reference plane (`Plane2`) sets where the arm sweeps up to the horn.

| Property | Value |
|---|---|
| Material | Mahogany (SOLIDWORKS library, 600 kg/m³) |
| Overall size | 553 × 426 mm footprint · 530 mm tall |
| Volume | ≈ 5.18 L (0.00518 m³, from the exported B-rep) |
| Mass | ≈ 3.1 kg (volume × material density) |
| Surface area | ≈ 1.01 m² |
| Features | 15 |

<details>
<summary><b>Feature tree</b></summary>

```text
Sketch1 → Revolve1            revolved base profile
Chamfer1, Fillet1             edge breaks
Plane1 → Boss-Extrude1
Shell1                        hollow body
Rib6                          stiffening rib
Revolve3, Boss-Extrude2
Revolve4, Revolve5
Revolve-Thin7                 thin-wall revolve
Plane2 → Revolve-Thin8        thin-wall curved tone arm on its own plane
```
</details>

**Files:** [`gramophone.SLDPRT`](models/gramophone/gramophone.SLDPRT) · [`gramophone.STEP`](models/gramophone/gramophone.STEP) · [`gramophone.x_t`](models/gramophone/gramophone.x_t) · [`gramophone.stl` (View in 3D)](models/gramophone/gramophone.stl)

---

## 02 · Ceiling fan with light kit

<table>
<tr>
<td width="62%"><img src="images/fan-hero.png" alt="Studio render of the aluminium ceiling fan with light kit"></td>
<td width="38%"><img src="images/fan-turntable.gif" alt="Ceiling fan rotating 360 degrees"><br><img src="images/ceiling-fan-solidworks.png" alt="The ceiling fan in the SOLIDWORKS viewport with the 25-degree blade plane"><br><sub>Above: the original SOLIDWORKS viewport, with the 25° blade plane <code>PL_Blade25</code>.</sub></td>
</tr>
</table>

A ceiling fan: a central motor housing with a neck for the downrod, four pitched blades, and a four-arm light kit with bell-shaped shades. The model is built for editing. Every feature has a descriptive name (`LegTube`, `PL_Blade25`, `BladePattern`), so the tree reads like a build plan. A blade is designed once, on a reference plane tilted **25°** for pitch, with a linear pattern of mounting holes. It is then circular-patterned around the hub. The light-kit arms (tube, two revolved bends and a revolved shade) are designed once and patterned the same way. The housing is shelled, then filleted and chamfered.

| Property | Value |
|---|---|
| Material | 1060 aluminium alloy |
| Blade span | 1297 mm (≈ 51 in) · 330 mm tall |
| Mass | 15.55 kg (SOLIDWORKS mass properties) |
| Volume | 0.00576 m³ |
| Surface area | 1.44 m² |
| Units | Modelled in inches |

<details>
<summary><b>Feature tree</b></summary>

```text
SK_Box → Box                  motor housing
Neck                          downrod collar
LegTube                       light-kit arm
LegBend1, LegBend2            revolved S-bends of the arm
Lamp                          revolved bell shade
LegPattern                    circular pattern → four arms
Fillet_R05, Shell_025         rounded, hollowed housing
Chamfer_02                    edge break
AX_BladeTwist                 axis for the blade pitch
PL_Blade25                    reference plane at 25°
Blade                         blade extrusion on the pitched plane
HolePattern                   linear pattern of mounting holes
BladePattern                  circular pattern → four blades
```
</details>

### Three configurations, one part file

The same part is driven into three product variants using **SOLIDWORKS configurations**. Each one changes material, size and blade count, and keeps its own mass properties.

<img src="images/fan-configurations.png" width="100%" alt="The Economy, Default and Large fan configurations side by side at true relative scale">

| Configuration | Material | Blades | Span × height | |
|---|---|:-:|---|:-:|
| **Default** | 1060 aluminium alloy | 4 | 1297 × 330 mm | [View in 3D](models/ceiling-fan/ceiling-fan.stl) |
| **Large** | Brass | 4 | 1609 × 406 mm | [View in 3D](models/ceiling-fan/ceiling-fan-large.stl) |
| **Economy** | PBT (general purpose) | 2 | 984 × 241 mm | [View in 3D](models/ceiling-fan/ceiling-fan-economy.stl) |

**Files:** [`ceiling-fan.SLDPRT`](models/ceiling-fan/ceiling-fan.SLDPRT) (base part) · [`ceiling-fan-configurations.SLDPRT`](models/ceiling-fan/ceiling-fan-configurations.SLDPRT) (all three configurations) · STEP: [Default](models/ceiling-fan/ceiling-fan.STEP), [Large](models/ceiling-fan/ceiling-fan-large.STEP), [Economy](models/ceiling-fan/ceiling-fan-economy.STEP) · Parasolid: [base](models/ceiling-fan/ceiling-fan.x_t), [configured](models/ceiling-fan/ceiling-fan-configurations.x_t)

---

## 03 · Spiral CFL bulb

<table>
<tr>
<td width="62%"><img src="images/bulb-hero.png" alt="Studio render of the spiral CFL bulb"></td>
<td width="38%"><img src="images/bulb-turntable.gif" alt="CFL bulb rotating 360 degrees"><br><img src="images/cfl-bulb-solidworks.png" alt="The CFL bulb in the SOLIDWORKS viewport as a wireframe with its helix and reference planes"><br><sub>Above: the original SOLIDWORKS viewport, with the helix path and reference planes.</sub></td>
</tr>
</table>

A compact fluorescent bulb with a double-spiral tube, a tapered ballast housing and a screw base. This is the most curve-driven of the three models. A **helix/spiral** around a central axis is combined into a **composite curve**, and the tube profile is **swept** along that path. The sweep is then **circular-patterned** to make the second tube, and **shelled** so the glass is hollow. A **loft** between offset planes forms the ballast housing, a **revolve** forms the base, and a **cut-revolve** adds the grooves of the screw base.

| Property | Value |
|---|---|
| Material | ABS / PC |
| Overall size | Ø 82.6 mm · 149 mm tall |
| Mass | 153.4 g (SOLIDWORKS mass properties) |
| Volume | 1.43 × 10⁻⁴ m³ |
| Surface area | 0.077 m² |

<details>
<summary><b>Feature tree</b></summary>

```text
Axis1                         bulb centreline
Helix/Spiral1                 spiral path
Plane1, Plane2                profile and transition planes
CompCurve1                    helix + end transitions as one path
Sweep1                        tube swept along the path
CirPattern1                   second spiral tube
Shell1                        hollow glass
Plane3 → Loft1                tapered ballast housing
Revolve1                      screw base
Cut-Revolve1                  base grooves
```
</details>

<p>
<img src="images/bulb-side.png" width="32%" alt="Second render angle of the CFL bulb">
<img src="images/gramophone-side.png" width="32%" alt="Side render of the gramophone showing the tone arm and horn">
<img src="images/fan-top.png" width="32%" alt="Top view of the ceiling fan showing the four blades and the mounting holes">
</p>

**Files:** [`cfl-bulb.SLDPRT`](models/cfl-bulb/cfl-bulb.SLDPRT) · [`cfl-bulb.x_t`](models/cfl-bulb/cfl-bulb.x_t) · [`cfl-bulb.stl` (View in 3D)](models/cfl-bulb/cfl-bulb.stl)

---

## Repository layout

```text
models/
├── gramophone/     .SLDPRT  .STEP  .x_t  .stl
├── ceiling-fan/    base part + configured part, STEP/STL for each configuration
└── cfl-bulb/       .SLDPRT  .x_t  .stl
images/             renders, turntables and SOLIDWORKS viewport captures
```

**Opening the files**

- **`.SLDPRT`**: the native SOLIDWORKS part, with the full feature tree, materials and configurations.
- **`.STEP` / `.x_t`**: neutral B-rep solids that open in Fusion, Onshape, FreeCAD, Inventor, NX or Creo.
- **`.stl`**: triangle meshes in millimetres. GitHub shows them as interactive 3D, and they work for 3D printing or quick previews.

<sub>Materials, mass properties, configurations and viewport captures are read directly from the saved SOLIDWORKS files. The neutral STEP/Parasolid exports were extracted with <a href="https://github.com/cehaho/OpenSW">OpenSW</a>, and the studio renders were made in Blender Cycles from those exports. The gramophone's mass is computed (volume × density) because the file doesn't store one.</sub>
