---
layout: project
title: Torque Wrench Design and FEA
description: Comparing a baseline torque wrench design to an optomized design through FEA
technologies: Autodesk Fusion and ANSYS Mechanical
image: 
---

## 1. The Baseline Design
The FEM of the baseline wrench (M42 steel, L = 16 in, h = 0.45 in, b = 0.5 in, T = 600 in-lbf, F = T/L = 37.5 lbf) deflects 11% more than the hand calculation and shows a peak normal stress 2.7 times higher.
| Quantity | Hand Calc | FEM | FEM/hand calc |
|---|---:|---:|---:|
| Max normal stress (anywhere) | 35.56 ksi | 96.16 ksi | 2.70 |
| Load-point deflection | 0.421 in | 0.4667 in | 1.11 |

![Baseline hand calc](assets/images/3270_torquewrench_basehandcalc.jpeg)
*Figure 1: Baseline hand calculation giving 35.56 ksi and 0.421 in.*

![Baseline stress result](assets/images/basestress.png)
*Figure 2: Baseline normal stress (Z), 96.2 ksi at the drive and handle corner, 2.7× the hand value.*

![Baseline deformation result](assets/images/basedef.png)
*Figure 3: Baseline total deformation, 0.467 in vs 0.421 in by hand.*

### 1.2. Questions
#### 1. How do the FEM and hand-calculated maximum normal stresses compare? 
They differ a lot: the FEM maximum (96.2 ksi) is 2.7 times the beam-theory value (35.6 ksi). Beam theory gives the nominal bending stress Mc/I of a straight, prismatic handle and has no way to represent the drive. The FEM maximum sits at the corner where the drive meets the handle. That is a sharp re-entrant corner, which concentrates stress, and at a perfectly sharp corner the computed peak keeps rising as the mesh is refined. The hand value is the right measure of the stress in the handle away from the drive; the FEM peak is a local stress concentration. This is why the baseline fails the crack-growth requirement by hand and would also be a concern in the FEM.
#### 2. How do the FEM and hand-calculated displacements compare?
They agree to about 11% (0.467 in against 0.421 in), with the FEM more flexible. Beam theory assumes the handle is rigidly clamped at one cross-section at the drive axis. In the FEM the handle is held through the drive and the clamped region, which has some compliance of its own, and the model also includes 3D effects the beam formula leaves out. The beam formula is therefore a good first estimate of the deflection and slightly underestimates it.

## 2. My Design
The design is a uniform 4340 steel bar, 0.70 in wide and 0.125 in thick, with a 3/8 in square drive on a filleted base. It deflects 1.10 in at 600 in-lbf in the FEM, and the hand calculation meets every requirement.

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

The handle has a constant rectangular cross-section, which is the beam the hand calculation models. The CAD has three bodies (Handle, Drive_Fillet, Drive_Head) so that the mesh is conforming where they meet.

![Dimensioned CAD model](assets/images/3270_torquewrench_dimensionedcad-22.jpg)
*Figure 4: Dimensioned CAD model, 4340 205°C, with the key dimensions.*

#### 2. Material
4340 low-alloy steel, oil quenched and tempered at 205 C (Granta). Properties are in the material section below: E = 30.3 Msi, yield 218 ksi (lower bound), K_IC = 50 ksi sqrt(in) (middle of the Granta range), nu = 0.29, density 0.2835 lb/in^3.

#### 3. Loads and boundary conditions
The torque of 600 in-lbf is applied as a lateral force F = T/L = 600 / 24 = 25 lbf in the +X direction on the end face of the handle, 24 in from the drive axis. The four side faces of the drive head (the upper 0.4 in of the drive) are fixed with zero displacement in all directions, which is the clamped boundary condition the assignment allows. Static structural analysis, 4340 properties on all three bodies.
Mesh: quadratic hexahedral elements, 0.05 in element size on the whole model, 21,427 elements and 111,561 nodes (about two to three elements through the 0.125 in thickness).

![Load and boundary condition diagram](assets/images/forcedispimg.png)
*Figure 5: Load and BCs: 25 lbf in +X at 24 in, drive head faces fixed.*

#### 4. Contour plot of maximum normal stress
The stress is highest at the root, where the handle meets the fillet and drive, and falls in a straight line to zero at the tip, as beam theory predicts.

![Normal stress (Z) contour plot](assets/images/normalstress.png)
*Figure 6: Normal stress (Z) contour, 82.0 ksi peak at the fillet and drive junction.*

#### 5. FEM resuls compared with the hand calculation

| Quantity | Hand calculation | FEM |
|--- |---:|---:|
| Load-point deflection | 1.064 in | 1.097 in (X direction) |
| Max normal stress (anywhere) | 58.8 ksi | 82.0 ksi (compression -82.0 ksi) |

The deflection agrees within 3% and exceeds the 1 in requirement. The FEM peak stress is 40% above the beam value because of the stress concentration at the fillet and drive junction. Along the handle, away from the root, the FEM follows the beam-theory stress line: along a path on the top face from the drive to the tip, the FEM starts at 42.3 ksi and ends near zero, against a hand value of 42.6 ksi at the start and 0 at the tip.

![Directional deformation (X)](assets/images/nymdef.png)
*Figure 7: X deformation, 1.097 in vs 1.064 in by hand.*

Against the safety factors, using the FEM peak stress: yield 218 / 82.0 = 2.66 (needs 2), crack growth 1.54 (needs 2) and fatigue 1.22 (needs 1.5). Because the peak is a local concentration, the nominal stress is what the hand calculation uses; a larger fillet radius at the drive base is the first change I would make to lower the peak.

### Material Selection and Rationale

I chose 4340 low-alloy steel, oil quenched and tempered at 205 C, because it is the only candidate that allowed a strong, thin handle to pass all three strength limits and still deflect 1 in.
#### Method
The handle is a cantilever, so deflection is delta = 2 sigma L^2 / (3 E h) for a rectangular section of depth h. For a fixed length and depth, the deflection target forces the working stress to be at least sigma = 3 E h delta / (2 L^2). The stress a material can carry is the smallest of three limits (SF = 2 on yield, SF = 2 on crack growth from a = 0.04 in, SF = 1.5 on fatigue at 1e5 cycles, R = -1):
-yield: sigma_y / 2
-crack growth: K_IC / (2 x 1.12 x sqrt(pi x 0.04))
-fatigue: S_f(1e5) / 1.5

So the material index is allowable stress divided by modulus, sigma_allow / E. The larger it is, the more a handle of a given length and depth can bend before it reaches any limit. The moduli differ by a factor of about 3 (30 Msi for steel, 16.5 Msi for Ti-6Al-4V, 10.4 Msi for 7075), which is why the allowable stress has to be compared along with the stiffness.

![Material comparison table](assets/images/material_table.png)
*Figure 8: Four candidate materials on the same bar, Only 4340 (205 C temper) meets the deflection and all three safety-factor requirements.*

M42 is the stiffest-looking choice, but its low fracture toughness cuts the crack-limited allowable stress to 18.9 ksi, so the handle cannot be made thin enough to bend 1 in. 4340 at the 205 C temper has about three times that allowable stress at the same modulus and costs far less per pound. Titanium and aluminum have the strength to bend enough, but the small drive square then becomes the weak part, and their cost per bar is 4 to 15 times higher.

The 205 C temper keeps yield at 218 ksi with K_IC in the 40 to 60 ksi sqrt(in) range. A 315 C temper lowers the yield and, by Granta's estimate, the toughness, so I did not use it. The annealed and normalized conditions of 4340 have much lower yield strength than the quenched and tempered one, so they would need a deeper or thicker handle. 

Property Choices I made
-E = 30.3 Msi, middle of the Granta range of 29.7 to 30.9.
-sigma_y = 218 ksi, the low end of Granta's 218 to 268 range, so the design is conservative.
-K_IC = 50.05 ksi sqrt(in), the middle of the Granta range of 40 to 60.1. At the low end of 40 the crack safety factor would fall to 1.71, which would not meet the 2 requirement, so this choice matters. Reporting the range openly is more honest than quoting only the best value.
-S_f(1e5) = 100 ksi, my estimate from the fatigue band at 1e5 cycles, not a tabulated value.

![My design hand calc](assets/images/3270_torquewrench_handcalc-21.jpg)
*Figure 9: Hand calculation of the final design.*

### Weight,cost ,recyclability,machinability,corrosion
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
Environmental: the whole life cycle, not just the Granta recyclability rating. Heat treating, plating and machining 4340 use energy, and the plating and coating chemicals add waste. A longer-lived tool is greener than a cheaper one that is replaced, so fatigue life beyond 1e5 cycles would matter.
Economic: raw material is under a dollar, so machining time, heat treatment, finishing, inspection and calibration would set the real price. A thin bar this long needs straightening and a controlled heat treat to avoid warping, and every wrench would need to be calibrated and tested. The volume produced would decide whether to use machining, forging or stamping.
Safety: the wrench is meant to be loaded to 600 in-lbf, so the failure mode matters. A brittle fracture of a 218 ksi part could throw a fragment or drop the user's hand into the work. I would want to confirm that overload yields visibly before it breaks, add an overload margin on top of the 2.0 factor on yield, and add a sleeve or stop to protect against over-torquing. A tool that indicates the load also has to be accurate: a wrong reading is itself a hazard.
Aesthetic and ergonomic: the 0.125 in thickness is a thin edge to hold, so the handle would need a grip with a comfortable cross-section and a visible, easy-to-read scale. The fillet and surface finish would also affect appearance and feel. These would add material and weight beyond the structural minimum.

#### 2. What additional information, knowledge or skills would you need to design, cost and manufacture this?
Materials and design: actual test data for the heat-treated 4340 (the K_IC range of 40 to 60 ksi sqrt(in) is wide, and at its low end the crack safety factor drops to 1.71), real fatigue data at R = -1 for notched parts, and stress concentration factors for the drive fillet, since the FEM peak was 82 ksi against a nominal 58.8 ksi. I would also need to design the drive-to-handle connection, the indicating mechanism and scale, the way the user reads the torque, and the effect of friction and off-axis loading on accuracy.
Analysis: a mesh refinement study (I used a single 0.05 in mesh on the whole model, and the fillet region would need local refinement to confirm the peak stress), a nonlinear large-deflection analysis, since a 1 in deflection on a 24 in beam starts to shorten the lever arm, and fatigue methods for notched parts.
Manufacturing and cost: heat treatment and quenching practice for long thin parts, grinding and finishing, plating and hydrogen-embrittlement baking, calibration procedures and standards for torque tools, quality control, and supplier quotes. A cost estimate beyond raw material needs process cost models and an idea of production volume.

#### 3. Beyond Google or AI, how would you acquire this knowledge, and where would you go for it?
People: the course instructors and TAs, a machinist or manufacturing engineer who makes and heat treats parts, and engineers at a torque-tool or metals company. Cornell Baja SAE members who have machined and heat treated steel parts are a practical source.
Primary references: Dowling's Mechanical Behavior of Materials for fatigue and fracture, Beer and Johnston for stress and deflection, Ashby for selection, the ASM Handbook for heat treatment and properties of 4340, Peterson's Stress Concentration Factors, Machinery's Handbook, and standards such as ASTM and ISO torque-tool standards and the E399 fracture toughness method.
Hands-on: testing real specimens (for example in the course lab), making and breaking a prototype, visiting a machine shop, and using Cornell library and Granta/CES databases for data. Prototyping would tell me more about my beam's actual deflection, the grip and the drive than any further calculation.

#### 4. Why is lifelong learning essential for an engineer, and how will you approach it?
Materials, software, standards and manufacturing methods keep changing, and every project brings problems the degree did not cover. This design alone used fracture mechanics, finite elements and materials data, and each of those tools has limits I only found by checking them: my first FEM run was seven times too stiff because the force had been applied to the wrong faces, which I only caught by comparing against the hand calculation. Engineers are held responsible for their calculations, so they have to keep their skills current and keep testing their own results.
My approach: keep checking computer results against simple hand models, work from primary sources and data instead of a single quoted number, learn from people with shop and industry experience, take on projects like Baja SAE where I have to build and test what I design, and keep taking courses and reading standards and journals as my field changes.
