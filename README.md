# Module 2 — Conduit Bending

Syllabus for Module 2 of the electrical program. This module covers how raceways are cut, threaded, bent, and filled: rigid conduit threading, bending with hand, Chicago-style, and electric benders, the trigonometry behind every bend, and the NEC calculations for conduit fill and box fill.

> **Code reference:** Calculations in this module follow the **NEC (NFPA 70), 2023 edition**. Check with your instructor if your jurisdiction has adopted a different edition.

---

## Module Objectives

When you finish this module you will be able to:

1. Cut, ream, and thread rigid metal conduit (RMC) and IMC to NEC and manufacturer standards.
2. Lay out and bend stub-ups, back-to-backs, offsets, and saddles with a hand bender.
3. Set up and operate Chicago-style (mechanical) and electric/hydraulic benders for larger conduit.
4. Use sine, cosine, and tangent to work out offset multipliers, shrink, and travel distances.
5. Size a conduit for conductors with different insulation types using NEC Chapter 9.
6. Calculate box fill and pick a box that meets NEC 314.16.

---

## Unit 1 — Rigid Conduit: Cutting, Reaming & Threading

- Types of conduit: RMC, IMC, EMT, PVC, and where each is allowed (Articles 342, 344, 358, 352)
- Cutting: roll cutters versus band saws; keeping the cut square
- **Reaming** so no rough edges damage the conductors (344.28)
- **Threading with a tap and die**
  - NPT threads: ¾ in. taper per foot
  - Hand ratchet threaders, die heads, and power threading machines (pony and tripod/stand setups)
  - Cutting oil, chip clearance, and checking thread length and engagement
  - Running threads not permitted at couplings (344.42(B))
- Couplings, connectors, bushings, and locknuts
- Safety: rotating equipment, oil handling, and burr injuries

**Lab:** Cut, ream, and thread ½ in. and ¾ in. RMC; make up a coupling and get it checked.

---

## Unit 2 — Hand Benders

- Parts of a hand bender: hook, arrow, star/center mark, teardrop/rim notch, degree marks
- **Take-up (deduct)** for common EMT sizes (½ in. = 5 in., ¾ in. = 6 in., 1 in. = 8 in.; always check the markings on your bender)
- Bends:
  - 90° stub-up
  - Back-to-back 90°
  - Offsets
  - 3-point saddle
  - 4-point saddle
  - Kicks
- **Gain** and measuring for back-to-back bends
- Bend limits: no more than **360° total between pull points** (358.26 / 344.26)
- Minimum bending radius (Chapter 9, Table 2)
- Fixing dog-legs and kinks

**Lab:** Bend a stub-up, an offset, and a 3-point saddle to within ±⅛ in.

---

## Unit 3 — Chicago Benders (Mechanical)

- Setting up a Chicago-style bender and choosing shoes for ½ in.–2 in. conduit
- One-shot shoes versus **segment bending**
- Segment bending layout: number of shots, degrees per shot, and spacing along the arc
- Making concentric bends on parallel runs
- Accounting for springback

**Lab:** Make a segmented 90° and a concentric pair on rigid conduit.

---

## Unit 4 — Electric & Hydraulic Benders

- Electric benders (EMT, IMC, and RMC up to 2 in.) and hydraulic benders (2½ in. and up)
- Shoe and follow-bar selection, and the degree indicator
- Using the bender's deduct and gain charts
- Large offsets, saddles, and kicks on larger conduit
- Safety: pinch points, lockout, and hydraulic pressure

**Lab:** Bend a 90° and an offset on 1¼ in. or larger conduit with an electric bender.

---

## Unit 5 — Trigonometry for Conduit Bending

Introduction to right-triangle trigonometry as it applies to bending.

- The right triangle on the job: **offset depth** (opposite side), **travel** (hypotenuse), **advance** (adjacent side)
- **Sine, Cosine, Tangent (SOH-CAH-TOA)**
  - `sin θ = opposite / hypotenuse`
  - `cos θ = adjacent / hypotenuse`
  - `tan θ = opposite / adjacent`
- **Offset multiplier** = 1 / sin θ (the cosecant): distance between bends = depth × multiplier
- **Advance** = travel × cos θ: how far the offset moves forward along the run
- **Shrink per inch** = tan(θ/2): how much the conduit shortens for each inch of offset
- Rolling offsets: finding the true offset with the Pythagorean theorem (a² + b² = c²)

### Offset Reference Table

| Angle | Multiplier (1/sin θ) | Shrink per inch of depth |
|------:|---------------------:|-------------------------:|
| 10°   | 5.76 (6.0 in the field) | 1/16 in. |
| 22.5° | 2.61 (2.6)              | 3/16 in. |
| 30°   | 2.00                    | 1/4 in.  |
| 45°   | 1.41 (1.4)              | 3/8 in.  |
| 60°   | 1.15 (1.2)              | 1/2 in.  |

**3-point saddle (45° center, 22½° sides):** multiplier 2.5, shrink 3/16 in. per inch of saddle height.

**Practice:** Work problems by hand and with a scientific calculator, then check your answers by bending the conduit.

---

## Unit 6 — Conduit Fill Calculations

- **NEC Chapter 9, Table 1** — percentage of cross-section allowed:
  - 1 conductor: **53%**
  - 2 conductors: **31%**
  - More than 2 conductors: **40%**
- **Table 4:** internal area of each conduit type and trade size
- **Table 5:** area of each insulated conductor by insulation type (THHN/THWN-2, XHHW-2, THW, RHW, TW, etc.)
- **Table 8:** bare and compact conductor dimensions
- **Annex C:** shortcut tables when all conductors are the same size and insulation
- **Mixed conductors:** add up each conductor's area from Table 5 and compare the total to the allowed area in Table 4
- Nipples 24 in. or shorter: **60%** fill allowed (Chapter 9, Note 4)
- Equipment grounding conductors count toward fill
- Jam ratio (cable jamming) with three conductors in a raceway

**Worked example:** Size EMT for 3 #8 THHN, 2 #10 XHHW, and 1 #10 bare copper EGC.

---

## Unit 7 — Box Fill Calculations

- **NEC 314.16** — box volume and conductor fill
- **Table 314.16(A):** volumes and maximum conductor counts for standard metal boxes
- **Table 314.16(B):** volume needed per conductor:

| Conductor size | Volume per conductor |
|---------------:|---------------------:|
| 18 AWG | 1.50 in³ |
| 16 AWG | 1.75 in³ |
| 14 AWG | 2.00 in³ |
| 12 AWG | 2.25 in³ |
| 10 AWG | 2.50 in³ |
| 8 AWG  | 3.00 in³ |
| 6 AWG  | 5.00 in³ |

- **How each item counts:**
  - Each conductor that enters and ends or splices in the box: 1
  - Conductor passing through without a splice: 1
  - Internal cable clamps (one or more): 1, based on the largest conductor
  - Support fittings (fixture studs, hickeys): 1 each, based on the largest conductor
  - Device yoke or strap: 2, based on the largest conductor connected to the device
  - Equipment grounding conductors (all together): 1, plus ¼ for each additional EGC beyond four
  - Pigtails and conductors that start and stay in the box: 0
- Adding volume with plaster rings, extension rings, and raised covers
- Pull and junction boxes for 4 AWG and larger (314.28): straight pulls 8×, angle and U pulls 6×

**Worked example:** Choose a box for a duplex receptacle with two 12/2 NM cables and internal clamps.

---

## Assessment

| Component | Weight |
|-----------|-------:|
| Bending labs (graded against tolerance) | 35% |
| Threading lab | 10% |
| Trig & calculation quizzes | 20% |
| Conduit fill & box fill problem sets | 15% |
| Module final (written + practical bend) | 20% |

---

## Required Tools & Materials

- Hand benders: ½ in. and ¾ in. EMT; ½ in. rigid
- Tape measure, torpedo level, marker / soapstone
- Scientific calculator with sin, cos, and tan
- NEC 2023 code book (tabbed)
- Safety glasses, gloves, and work boots

---

## Safety

Bending and threading equipment can pinch, crush, and cut. Before using any machine bender or power threader, get trained and signed off by your instructor. Wear eye protection at all times in the lab.
