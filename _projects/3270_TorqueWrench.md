---
layout: project
title: Torque Wrench Design and FEA
description: Comparing a baseline torque wrench design to an optomized design through FEA
technologies: Autodesk Fusion and ANSYS Mechanical
image: assets/images/3270_torque_wrench_img.png
---

## 1. The Baseline Design
The FEM of the baseline wrench (M42 steel, L = 16 in, h = 0.45 in, b = 0.5 in, T = 600 in-lbf, F = T/L = 37.5 lbf) deflects 11% more than the hand calculation and shows a peak normal stress 2.7 times the beam-theory value.

| Quantity | Hand Calc | FEM | FEM/hand calc |
|---|---:|---:|---:|
| Max normal stress (anywhere) | 35.56 ksi | 96.16 ksi | 2.70 |
| Load-point deflection | 0.421 in | 0.4667 in | 1.11 |

![Baseline hand calc]({{ '/assets/images/3270_torquewrench_basehandcalc.jpeg' | relative_url }})
*Figure 1: Baseline hand calculation giving 35.56 ksi and 0.421 in.*

![Baseline stress result]({{ '/assets/images/basestress.png' | relative_url }})
*Figure 2: Baseline normal stress (Z), 96.2 ksi at the drive and handle corner, 2.7× the hand value.*

![Baseline deformation result]({{ '/assets/images/basedef.png' | relative_url }})
*Figure 3: Baseline total deformation, 0.467 in vs 0.421 in by hand.*

### 1.2. Questions
#### 1. How do the FEM and hand-calculated maximum normal stresses compare?
They differ a lot: the FEM maximum (96.2 ksi) is 2.7 times the beam-theory value (35.6 ksi). Beam theory gives the nominal bending stress Mc/I of a straight, prismatic handle and has no way to represent the stress concentration at the drive and handle corner.
#### 2. How do the FEM and hand-calculated displacements compare?
They agree to about 11% (0.467 in against 0.421 in), with the FEM more flexible. Beam theory assumes the handle is rigidly clamped at one cross-section at the drive axis. In the FEM the handle is fixed at the drive head faces, so deformation also occurs locally around the connection.

## 2. My Design
The design is a uniform 4340 steel bar, 0.70 in wide and 0.125 in thick, with a 3/8 in square drive on a filleted base. It deflects 1.10 in at 600 in-lbf in the FEM, and the hand calculation meets every deflection requirement.

### 2.1 Results
#### 1. CAD Model
Key dimensions:

| Feature | Dimension |
|---|---:|
| Lever arm, drive axis to load point (L) | 24 in |
| Handle overall length | 24.35 in (0.35 in behind the drive axis) |
| Handle width in bending (h) | 0.70 in |
| Handle thickness along the drive axis (b) | 0.125 in |
| Drive, square section | 0.375 in x 0.375 in |
| Drive, clamped length | 0.4 in |
| Fillet at drive base | radius 0.1 in, 0.575 in x 0.575 in footprint |

The handle has a constant rectangular cross-section, which is the beam the hand calculation models. The CAD has three bodies (Handle, Drive_Fillet, Drive_Head) so that the mesh is conforming where the geometry changes.

![Dimensioned CAD model]({{ '/assets/images/3270_torquewrench_dimensionedcad-22.jpg' | relative_url }})
*Figure 4: Dimensioned CAD model, 4340 205°C, with the key dimensions.*

#### 2. Material
4340 low-alloy steel, oil quenched and tempered at 205 C (Granta). Properties are in the material section below: E = 30.3 Msi, yield 218 ksi (lower bound), K_IC = 50 ksi sqrt(in) (middle of the Granta range).

#### 3. Loads and boundary conditions
The torque of 600 in-lbf is applied as a lateral force F = T/L = 600 / 24 = 25 lbf in the +X direction on the end face of the handle, 24 in from the drive axis. The four side faces of the drive head are fixed.
Mesh: quadratic hexahedral elements, 0.05 in element size on the whole model, 21,427 elements and 111,561 nodes (about two to three elements through the 0.125 in thickness).

![Load and boundary condition diagram]({{ '/assets/images/forcedispimg.png' | relative_url }})
*Figure 5: Load and BCs: 25 lbf in +X at 24 in, drive head faces fixed.*

#### 4. Contour plot of maximum normal stress
The stress is highest at the root, where the handle meets the fillet and drive, and falls in a straight line to zero at the tip, as beam theory predicts.

![Normal stress (Z) contour plot]({{ '/assets/images/normalstress.png' | relative_url }})
*Figure 6: Normal stress (Z) contour, 82.0 ksi peak at the fillet and drive junction.*

#### 5. FEM results compared with the hand calculation

| Quantity | Hand calculation | FEM |
|--- |---:|---:|
| Load-point deflection | 1.064 in | 1.097 in (X direction) |
| Max normal stress (anywhere) | 58.8 ksi | 82.0 ksi (compression -82.0 ksi) |

The deflection agrees within 3% and exceeds the 1 in requirement. The FEM peak stress is 40% above the beam value because of the stress concentration at the fillet and drive junction. Along the handle, the normal stress follows beam theory more closely.

![Directional deformation (X)]({{ '/assets/images/nymdef.png' | relative_url }})
*Figure 7: X deformation, 1.097 in vs 1.064 in by hand.*

Against the safety factors, using the FEM peak stress: yield 218 / 82.0 = 2.66 (needs 2), crack growth 1.54 (needs 2) and fatigue 1.22 (needs 1.5). Because the peak is a local concentration, the nominal stress in the rectangular handle is below the peak.

### Material Selection and Rationale

I chose 4340 low-alloy steel, oil quenched and tempered at 205 C, because it is the only candidate that allowed a strong, thin handle to pass all three strength limits and still deflect 1 in.
#### Method
The handle is a cantilever, so deflection is delta = 2 sigma L^2 / (3 E h) for a rectangular section of depth h. For a fixed length and depth, the deflection target forces the working stress to be no lower than the target deflection requires.
-yield: sigma_y / 2
-crack growth: K_IC / (2 x 1.12 x sqrt(pi x 0.04))
-fatigue: S_f(1e5) / 1.5

So the material index is allowable stress divided by modulus, sigma_allow / E. The larger it is, the more a handle of a given length and depth can bend before it reaches any limit. The moduli differ by less than a factor of 2, while fracture toughness and fatigue limits differ substantially.

![Material comparison table]({{ '/assets/images/material_table.png' | relative_url }})
*Figure 8: Four candidate materials on the same bar. Only 4340 (205 C temper) meets the deflection and all three safety-factor requirements.*

M42 is the stiffest-looking choice, but its low fracture toughness cuts the crack-limited allowable stress to 18.9 ksi, so the handle cannot be made thin enough to bend 1 in. 4340 at the 205 C temper provides the best combination of strength, toughness and fatigue resistance.

The 205 C temper keeps yield at 218 ksi with K_IC in the 40 to 60 ksi sqrt(in) range. A 315 C temper lowers the yield and, by Granta's estimate, the toughness, so I did not use it. The annealed and normalized alternatives have lower yield strength and are not stiff enough for the safety-factor targets.

Property Choices I made
-E = 30.3 Msi, middle of the Granta range of 29.7 to 30.9.
-sigma_y = 218 ksi, the low end of Granta's 218 to 268 range, so the design is conservative.
-K_IC = 50.05 ksi sqrt(in), the middle of the Granta range of 40 to 60.1. At the low end of 40 the crack safety factor would fall to 1.71, which would not meet the 2 requirement, so this choice matters.
-S_f(1e5) = 100 ksi, my estimate from the fatigue band at 1e5 cycles, not a tabulated value.

![My design hand calc]({{ '/assets/images/3270_torquewrench_handcalc-21.jpg' | relative_url }})
*Figure 9: Hand calculation of the final design.*

### Weight, cost, recyclability, machinability, corrosion
The wrench weighs about 0.6 lb and its raw material costs under a dollar. 4340 is recyclable, moderately hard to machine, and needs a protective finish.

| Criterion | Result | Basis |
|---|---:|---:|
| Weight | 0.595 lb for the 24 in handle by hand calculation; 0.625 lbm for the full CAD model including the drive and fillet | density 0.2835 lb/in^3 x volume (24 x 0.70 x 0.125 = 2.1 in^3 for the handle) |
| Material Cost | about $0.45 | 0.595 lb x $0.76/lb (Granta range $0.63 to $0.889/lb) |
| Recyclability | Recyclable, about 40% recycled content | Granta |
| Machinability | Rated 27 sfm (Granta), so slow cutting speeds and sharp, rigid tooling are needed; it is easiest to machine before final heat treatment | Granta |
| Corrosion | Acceptable in fresh water; poor in salt water; susceptible to stress corrosion cracking | Granta |

Notes:
-Weight. The bar cannot go thinner without losing the 1 in deflection margin; titanium is lighter but needs a deeper handle.
-Cost. Raw stock only; machining, heat treatment and finishing would dominate the real cost. M42, titanium and 7075 were $3 to $12 for the same bar.
-Recyclability. Plating or coatings would need to be considered at recycling.
-Machinability. The fillet at the drive base needs careful machining and a smooth finish, because the stress peaks there.
-Corrosion. Needs a protective coating (black oxide, zinc or nickel plating, or oil); plating risks hydrogen embrittlement, so parts need baking after plating.

### 2.2 Reflection

#### 1. What other environmental, economic, safety or aesthetic factors would you consider, and how might they affect the design?
Environmental: the whole life cycle, not just the Granta recyclability rating. Heat treating, plating and machining 4340 use energy, and the plating and coating chemicals add waste. A longer-lived tool could reduce replacement impacts.
Economic: raw material is under a dollar, so machining time, heat treatment, finishing, inspection and calibration would set the real price. A thin bar this long needs straightening and controlled heat treatment to avoid distortion.
Safety: the wrench is meant to be loaded to 600 in-lbf, so the failure mode matters. A brittle fracture of a 218 ksi part could throw a fragment or drop the user's hand into the work. I would want guards, proof testing and clear torque marking.
Aesthetic and ergonomic: the 0.125 in thickness is a thin edge to hold, so the handle would need a grip with a comfortable cross-section and a visible, easy-to-read scale. The fillet and surface finish should also feel smooth and look uniform.

#### 2. What additional information, knowledge or skills would you need to design, cost and manufacture this?
Materials and design: actual test data for the heat-treated 4340 (the K_IC range of 40 to 60 ksi sqrt(in) is wide, and at its low end the crack safety factor drops to 1.71), real fatigue data at R = -1, and a detailed corrosion study.
Analysis: a mesh refinement study (I used a single 0.05 in mesh on the whole model, and the fillet region would need local refinement to confirm the peak stress), a nonlinear large-deflection analysis and an analysis of the grip and drive interface.
Manufacturing and cost: heat treatment and quenching practice for long thin parts, grinding and finishing, plating and hydrogen-embrittlement baking, calibration procedures and standards for torque tools.

#### 3. Beyond Google or AI, how would you acquire this knowledge, and where would you go for it?
People: the course instructors and TAs, a machinist or manufacturing engineer who makes and heat treats parts, and engineers at a torque-tool or metals company. Cornell Baja SAE members who have machine and test experience could also help.
Primary references: Dowling's Mechanical Behavior of Materials for fatigue and fracture, Beer and Johnston for stress and deflection, Ashby for selection, the ASM Handbook for heat treatment and properties, and applicable torque-tool standards.
Hands-on: testing real specimens (for example in the course lab), making and breaking a prototype, visiting a machine shop, and using Cornell library and Granta/CES databases for data. Prototyping would validate both the hand calculation and FEM.

#### 4. Why is lifelong learning essential for an engineer, and how will you approach it?
Materials, software, standards and manufacturing methods keep changing, and every project brings problems the degree did not cover. This design alone used fracture mechanics, finite elements and material selection.
My approach: keep checking computer results against simple hand models, work from primary sources and data instead of a single quoted number, learn from people with shop and industry experience, and keep a record of assumptions and test results.
