# Heat Transfer: Complete Study Guide

**Course:** Heat Transfer (MEC3009), Haliç University, Mechanical Engineering (English)
**Professor:** Dr. Aydın Hacı Dönmez (he also teaches Fluid Mechanics)
**Textbook:** Çengel, *Heat and Mass Transfer*, Chapters 1–4
**Built from:** your 26 board photos on Google Drive (folder "heat teansfer"), the Heat Transfer Course Hub, the past midterms 2020–2025, and our tutoring sessions.

> **About the final:** everything here covers Chapters 1–4, which is what the midterms tested. If your final adds later chapters (for example convection correlations, radiation or heat exchangers), send me those slides or the final's topic list and I'll add them in the same style.

---

## How to use this guide

Work through it in this order:

1. **Part A: Theory answers.** Understand each one, then say it in your own words. Each is worth about 10 points.
2. **Part B: Formula sheet.** These must be memorised, but they are short.
3. **Part C: Derivations.** Understand the steps; don't memorise them word for word. The fin derivation alone is worth 20–30 points every year.
4. **Part D: Calculation questions.** Solved examples in the professor's style.
5. **Part E: Self-test.** Cover the answers and test yourself.

**The answer format the professor wants for every problem:**
Given → Find → Assumptions → Schematic (or resistance network) → Equations → Solution with units → Check → One-line discussion.

Every paper also says: *"You can make appropriate assumptions if any necessary data is missing."* So **always write your assumptions.**

---

## 1. What the exam looks like

### 1.1 Topic frequency (past midterms 2020–2025)

| Topic | Years it appeared | Points |
|---|---|---|
| Define heat and temperature | every year | 10 |
| Fin derivation (insulated tip, convective tip, or proper fin length) | every year | 20–30 |
| Heat generation: wall, wire or sphere, find T(x) or T(r) and the centre T | 2022, 2023, 2024, 2025 | 15–20 |
| Composite wall / resistance network (symbolic or with numbers) | 2020, 2022, 2025 | 20–25 |
| Lumped system: time to reach ½(Tᵢ − T∞), the dt energy balance, water vs air | 2020, 2023, 2024, 2025 | 10–15 |
| Insulated pipe loses more heat (critical radius) | 2023, 2025 | 10 |
| Advantage of nondimensionalisation | 2023, 2025 | 10 |
| Spacecraft: only radiation works in space | 2020, 2022 | 10 |
| Write and simplify the general equation + BCs (no solving) | 2020, 2024 | 10–20 |
| Blackbody; HT vs thermodynamics; water vs oil | once each | 10 |

**The wording repeats from year to year, so past questions are the best practice.**

### 1.2 The past midterms, question by question

**2020 (120 min)**
1. Define heat and temperature, give their physical meaning, relate them with laws, give an example. (10)
2. Spacecraft out of the atmosphere (T, T∞, A, ε, k, h): calculate conduction, convection and radiation and compare. (10)
3. Two identical bodies at the same T: one in a large water tank, one cooling in air by natural convection. Which suits lumped analysis better, and why? (10)
4. Write the most general conduction equation, simplify it (explain each dropped term), write the BCs and ICs, draw the schematic with coordinates. Do not solve.
   - (a) A W × H plate: three edges at T₁, T₂, T₃, the fourth insulated; steady, constant k. (10)
   - (b) A spherical tank (inner D₁, outer D₂) of liquid kept at T by heat generation at the centre; inner and outer surfaces at Tᵢ and T_d; unsteady; variable k. (10)
5. House wall, thickness L, height 3H: brick (0–H), a window of two glass layers with trapped air (H–2H), brick (2H–3H). Write the resistances, show where they go, give R_eq and Q̇. (20)
6. A square rod (side t, length L) dipped into a fluid at T > T∞; neglect the rod's resistance inside the liquid.
   - (a) Choose a differential element, write the energy balance, derive T(x), give the BCs, show the coordinates. (20)
   - (b) Compare the tip temperature with T∞ and explain when the other cases are possible. (10)

**2022 (100 min)**
1. Heat and temperature. (10)
2. Spacecraft heat loss, compare the modes. (10)
3. Resistance wire, r = 0.5 cm, k = 13.5 W/m·K, boiling water at 1 atm, surface 108 °C. Simplify the general equation, derive T(r), find the axis temperature, give reasons for every simplification.
4. Wall of height 3H: brick + coating, a window with two glass layers and rarefied air, brick + coating; coating thickness p on both sides. Draw the schematic, place the resistances, find the total heat loss. (25)
5. Fin with constant A, P, L, k: derive T(x) with an infinitesimal element; base T known; **convection at the tip**. Apply the BCs (do not solve). Discuss when the tip T is less than, equal to or higher than ambient. (30)

**2023 (105 min)**
1. Heat and temperature. (10)
2. What is a blackbody? Does one actually exist? (10)
3. A pipe was insulated but its heat loss increased. Can the measurements be right? (10)
4. Main advantage of nondimensionalisation in transient heat transfer. (10)
5. Time for a lumped system to reach ½(Tᵢ − T∞), as a function of b = hA_s/(ρVc_p). (10)
6. Long resistance wire (r₀, k, ė) boiling water, convection with h to T∞, steady: simplify the cylindrical equation with reasons, BCs, find T(r) and the centreline T. (20)
7. Fin with constant A, P, L, k: derive T(x) with an infinitesimal element; base T known; **insulated tip**. Solve it; give T(x) and the heat flow. (30)

**2024 (100 min)**
1. Heat and temperature. (10)
2. How does heat transfer differ from thermodynamics? (10)
3. Two identical hot bodies, one in water and one in oil, both liquids at rest. Compare the convection. (10)
4. The common BC for insulation and for thermal symmetry, with reasons. (10)
5. Radioactive sphere: r₀ = 0.04 m, ė = 4×10⁷ W/m³, surface 80 °C, k = 15 W/m·°C, steady 1-D. (a) DE and BCs, (b) T(r), (c) centre T. (15)
6. A body of any shape (m, V, A_s, ρ, c_p) at Tᵢ is put at t = 0 into a medium at T∞ with h. Derive the energy balance for the interval dt, assuming lumped. (15)
7. Proper fin length: compare a finite fin (insulated tip) with an infinite fin. Derive Q̇ for the insulated tip and get a relation for the right length, given Q̇_∞ = √(hpkA)·θ_b. (30)

**2025 (100 min)**
1. Heat and temperature. (10)
2. Insulated pipe with increased heat loss: can it be right? (10)
3. Advantage of nondimensionalisation in transient problems. (10)
4. Lumped system: time to reach ½(Tᵢ − T∞) as a function of b. (10)
5. Large plane wall with heat generation, **one side insulated, the other side convection**. Find T(x), steady 1-D. (20)
6. Brick and plaster wall with numbers (solved in Part D, problem D5). (20)
7. Proper fin length (same as 2024 Q7). (20)

### 1.3 The professor's habits (from your board photos)

| Habit | What he does on the board | What it means for you |
|---|---|---|
| Starts from an energy balance | Draws a slice (Δx or Δr), writes in − out + generated = stored, then lets Δx, Δt → 0 | Expect "derive … by selecting an infinitesimal element" |
| One unified equation | (1/rⁿ)·∂/∂r(rⁿ·k·∂T/∂r) + ė = ρc·∂T/∂t, with n = 0, 1, 2 | Memorise this one form instead of three |
| Simplifies by circling terms | Circles ė and writes "no heat gen", circles ∂T/∂t and writes "steady", then crosses them out | Always say **which** term you drop and **why** |
| Electrical analogy | V ↔ T, I ↔ Q̇, R_el ↔ R_th; draws a circuit for every wall | Draw the resistance network first in every Ch 3 problem |
| Radiation as a resistance | Factorises T_s⁴ − T∞⁴ to get h_rad | Know where h_rad comes from |
| "Why" questions | Contact resistance: compares slopes dT/dx in two layers to compare k₁ and k₂ | Expect short explain-why questions |
| Graphs | k(T) with k_avg as the area under the curve; Q̇ vs r with a peak at r_cr | Be ready to sketch and explain a graph |
| Fin notation | Writes **m** (the slides write a), m² = hp/(kA_c), θ = T − T∞, θ = N₁·cosh mx + N₂·sinh mx | Learn the sinh/cosh route |
| Asks T at a point | After a profile, asks T at x = 0, x = L, the centre or a given x | Always finish by plugging in the point |

### 1.4 Map of your board photos (Drive → "heat teansfer")

| Topic | Photos |
|---|---|
| General conduction equation (cartesian, cylinder, sphere) and its derivation | IMG_8224–8229 |
| Boundary conditions + worked example T(x) = −7.5x + 20 | IMG_8230 |
| Insulated boundary; variable k, k_avg, k = k₀(1 + βT) | IMG_8231–8233 |
| Plane wall, thermal resistance, convection and radiation resistance | IMG_8352–8355 |
| Thermal contact resistance | IMG_8356 |
| Resistance networks (series and parallel) | IMG_8357 |
| Cylinders and spheres, multilayer | IMG_8358, 8360–8362 |
| Critical radius of insulation | IMG_8364 |
| Fins: derivation, general solution, convective tip | IMG_8365, 8369–8374 |

The zip " heat zip.zip" (96 MB) in the same folder was too large for me to open. Unzip it and upload the files to Drive if you want them included.

---

# PART A: Theory answers

Each answer has: the idea in baby steps, then a **model exam answer** you can write.

## A1. Heat vs temperature (every year, 10 pts)

**Temperature**
- Molecules are always moving. Temperature measures **the average kinetic energy of the molecules**: how fast, on average, they move.
- Temperature is a **property** (the body *has* a temperature) and a **scalar**.
- Units: °C or K. Measured with a thermometer.

**Heat**
- Heat is **energy that crosses a boundary because of a temperature difference**.
- It is **energy in transit**. A body does not "contain" heat; it contains **internal energy**.
- Heat is **not a property** (it depends on the process, a path function).
- Units: J for an amount of heat Q; W for a rate Q̇.

**How the laws link them**

| Law | What it says |
|---|---|
| Zeroth law | Equal temperatures mean thermal equilibrium, so no heat flows |
| Second law | Heat flows by itself only from high T to low T |
| First law (energy) | Q = m·c·ΔT: adding heat changes temperature |
| Rate laws | Fourier, Newton and Stefan–Boltzmann all have a temperature difference driving the heat |

**Example:** tea at 80 °C in a room at 20 °C. The tea's temperature (80 °C) is a property. Heat flows from the tea to the air because 80 > 20 (second law). It stops when the tea reaches 20 °C (zeroth law: equilibrium).

> **Model answer:** *Temperature is a property that measures the average kinetic energy of a body's molecules. Heat is energy in transit across a boundary due to a temperature difference; it is not a property, so a body contains internal energy, not heat. By the zeroth law, bodies at equal temperature are in equilibrium and exchange no heat; by the second law, heat flows from high to low temperature; Q = mcΔT links the heat added to the temperature change. Example: a cup of tea at 80 °C loses heat to a 20 °C room until both are at 20 °C.*

**Your marks in our session:** 15/20. Remember "**across the boundary**" and "**zeroth law = equilibrium**".

## A2. Heat transfer vs thermodynamics (2024, 10 pts)

- Thermodynamics answers **how much** heat is needed between two equilibrium states. It says nothing about time.
  - Example: heating 1 kg of water from 20 °C to 80 °C needs Q = 1 × 4180 × 60 ≈ 251 kJ.
- Heat transfer answers **how fast**: the **rate** Q̇ (W), the **time**, and the **temperature distribution** T(x).
  - Example: with a 2 kW kettle, t ≈ 251,000 J ÷ 2000 W ≈ 2 minutes.

| | Thermodynamics | Heat transfer |
|---|---|---|
| Question | How much? | How fast? |
| Quantity | Q (J) | Q̇ (W) |
| Time | not involved | central |
| State | equilibrium | non-equilibrium (needs a ΔT) |
| Laws | 1st and 2nd laws | 1st and 2nd laws + rate laws |

> **Model answer:** *Thermodynamics deals with the amount of heat transfer as a system goes from one equilibrium state to another. Heat transfer deals with the rate of heat transfer and the temperature distribution in non-equilibrium systems, so it also tells us how long a process takes. Heat transfer uses the laws of thermodynamics plus rate laws (Fourier, Newton, Stefan–Boltzmann).*

**Your marks:** 19/20.

## A3. The three modes and the spacecraft (2020, 2022, 10 pts)

**Conduction (touching)**
- Energy passes from more energetic particles to neighbouring less energetic ones by direct interaction. Nothing flows.
- Solids: lattice vibrations and free electrons (why metals conduct well). Liquids and gases: molecular collisions.
- **Fourier's law: Q̇ = −k·A·(dT/dx)**, k in W/m·K. The minus sign: heat flows toward lower T.

**Convection (touching + flowing)**
- Energy transfer between a solid surface and a moving fluid next to it: conduction combined with fluid motion.
- Forced (fan, pump) or natural (buoyancy: hot fluid is lighter and rises).
- **Newton's law of cooling: Q̇ = h·A_s·(T_s − T∞)**, h in W/m²·K.

**Radiation (glowing)**
- Energy emitted as electromagnetic waves (photons), from changes in the electron configurations of atoms.
- Needs **no medium**, travels at the speed of light, works in a vacuum.
- **Stefan–Boltzmann: Q̇ = ε·σ·A_s·(T_s⁴ − T_surr⁴)**, σ = 5.67 × 10⁻⁸ W/m²·K⁴, 0 ≤ ε ≤ 1. **T must be in kelvin.**

**Spacecraft, step by step**
1. Space is a vacuum: there are no molecules around the spacecraft.
2. Conduction needs particles in contact → Q̇_cond = 0.
3. Convection needs a moving fluid → Q̇_conv = 0.
4. Radiation needs no medium → Q̇_rad = ε·σ·A·(T⁴ − T∞⁴), the only heat loss.
5. Comparison: Q̇_rad > Q̇_cond = Q̇_conv = 0. The values of k and h given in the question don't matter, because there is no medium for them to act through.

> **Model answer:** *In space there is no medium, so conduction and convection are both zero, whatever k and h are. The spacecraft loses heat only by radiation, Q̇ = εσA(T⁴ − T∞⁴), because radiation travels as electromagnetic waves and needs no medium.*

## A4. Blackbody (2023, 10 pts)

- A blackbody is an **idealised surface** that:
  1. **absorbs all** radiation falling on it, at every wavelength and from every direction (α = 1), and
  2. **emits the maximum possible** radiation at its temperature (ε = 1), equally in all directions (a diffuse emitter).
- Blackbody emission: Q̇ = σ·A_s·T_s⁴. A real surface emits less: Q̇ = ε·σ·A_s·T_s⁴.
- **Does one exist?** No, not perfectly. It is an ideal used as a reference. Close approximations: a small hole in a large closed cavity (radiation entering is trapped), lampblack paint (ε ≈ 0.97), and the Sun, which is treated as a blackbody at about 5800 K.

> **Model answer:** *A blackbody is an ideal surface that absorbs all incident radiation regardless of wavelength and direction, and emits the maximum radiation possible at a given temperature, E_b = σT⁴, so ε = α = 1. No real surface is a perfect blackbody; it is a reference for real surfaces, whose emission is εσT⁴ with ε < 1. A small opening in a large cavity behaves almost like one.*

## A5. Water vs oil convection (2024, 10 pts)

Two identical hot bodies, one in still water and one in still oil (natural convection).

| Property (about 20–25 °C, Çengel tables) | Water | Engine oil |
|---|---|---|
| k (W/m·K) | ≈ 0.607 | ≈ 0.145 |
| c_p (J/kg·K) | ≈ 4180 | ≈ 1880 |
| Viscosity | low | very high |

- Water conducts heat about 4 times better (higher k).
- Water's low viscosity lets it move freely when heated, so natural-convection currents are stronger and the slow layer next to the surface is thinner.
- So **h in water is higher**, and the body in **water cools faster**.

> **Model answer:** *Both bodies lose heat by natural convection. Water has a higher thermal conductivity and a much lower viscosity than oil, so buoyancy-driven motion is stronger and the thermal boundary layer is thinner. The convection coefficient h is therefore higher in water, and the body in water loses heat faster: Q̇ = hA(T_s − T∞) is larger.*

## A6. Insulation and symmetry boundary condition (2024, 10 pts)

- **The common BC is:** ∂T/∂x = 0 at that surface (zero slope).
- **Insulated surface:** no heat crosses it, so q̇ = −k·(∂T/∂x) = 0, which means ∂T/∂x = 0.
- **Thermal symmetry:** at the centreline of a symmetric body with symmetric conditions, the temperature profile is a mirror image on each side. Its maximum (or minimum) is at the centre, so the slope there is zero. No heat crosses the centreline either.
- So an insulated surface behaves like a symmetry plane: you can solve half of a symmetric problem by putting an "insulated" BC at the middle.

> **Model answer:** *Both are written as ∂T/∂x = 0 at the surface. For insulation, no heat crosses the surface, so −k ∂T/∂x = 0. For thermal symmetry, the temperature distribution is symmetric about the centreline, so it has a maximum or minimum there and its slope is zero. That is why a symmetry plane can be treated as an insulated surface.*

## A7. Insulated pipe loses more heat: critical radius (2023, 2025, 10 pts)

- Insulation does two opposite things:
  1. It adds **conduction resistance**, ln(r₂/r₁)/(2πkL), which **reduces** heat loss.
  2. It increases the **outer surface area**, so the convection resistance 1/(h·2πr₂L) gets **smaller**, which **increases** heat loss.
- For a small pipe, effect 2 wins at first. Heat loss **rises** as insulation is added, until the outer radius reaches the **critical radius**, then falls.
- **r_cr = k/h for a cylinder; r_cr = 2k/h for a sphere** (k = insulation's conductivity, h = outside convection coefficient).
- Graph: Q̇ against outer radius r₂ rises to a peak at r_cr, then falls.
- So yes, the measurement can be right: if the pipe's radius is smaller than r_cr, adding thin insulation increases heat loss. This is why thin plastic insulation actually **helps cool** electric wires.

> **Model answer:** *Yes. Insulation adds conduction resistance but also increases the outer surface area, which lowers the convection resistance. When the outer radius is below the critical radius, r_cr = k/h (cylinder), the second effect dominates and the heat loss increases with insulation, reaching a maximum at r_cr. The pipe loses more heat until the insulation's outer radius exceeds r_cr.*

## A8. Lumped system: when can you use it? (2020, 10 pts)

- Lumped analysis assumes the body's temperature is **the same everywhere inside** and changes only with time: T = T(t).
- It is valid when the **Biot number Bi = h·L_c/k ≤ 0.1**, where L_c = V/A_s (characteristic length, must come out in metres).
- Bi compares **resistance to conduction inside** the body with **resistance to convection outside**. Small Bi means heat moves easily inside, so the inside stays uniform.
- **Water vs air question:** h is much larger in water than in air (natural convection). Larger h → larger Bi. So the body cooling in **air** has the smaller Bi and is **better suited to lumped analysis**.

> **Model answer:** *Lumped analysis is valid when Bi = hL_c/k ≤ 0.1, so the internal temperature stays nearly uniform. Natural convection in air gives a much smaller h than water, so the Biot number is smaller in air. The body cooling in air is therefore better suited to lumped system analysis.*

**Asked before: "Is lumped analysis applicable? Explain."** Compute L_c = V/A_s, compute Bi, compare with 0.1, conclude.

## A9. Advantage of nondimensionalisation (2023, 2025, 10 pts)

- In a transient problem, T depends on many variables: x, t, L, k, α, h, Tᵢ and T∞.
- Nondimensionalising groups them into a few dimensionless numbers:
  - θ = (T − T∞)/(Tᵢ − T∞), X = x/L
  - **Biot number Bi = hL/k**
  - **Fourier number τ = αt/L²** (dimensionless time)
- Then θ = f(X, Bi, τ): only **3** variables instead of 8.
- **The advantage:** one solution, chart or table works for **every size, material and temperature**. That is how the transient charts (Heisler charts) and one-term solutions are made.

> **Model answer:** *Nondimensionalisation combines the many physical variables of a transient problem into a few dimensionless groups (θ, X, Bi and τ = αt/L²). This reduces the number of independent parameters from about eight to three, so a single solution or chart covers all geometries of the same shape, all materials and all temperatures.*

## A10. Thermal contact resistance (board photo IMG_8356)

- **Ideal contact:** two layers touch perfectly, so there is no temperature jump at the interface.
- **Real contact:** surfaces are rough, so they touch only at peaks, with air gaps in between. This adds a resistance, and the temperature **drops suddenly (ΔT) at the interface**.
- R_c = ΔT_interface / Q̇. It is reduced by pressing harder, smoother surfaces, or thermal grease.
- **"Compare k₁ and k₂ from the slopes, why?"** Q̇ = −kA·(dT/dx) is the **same** in both layers (steady, in series). So **the layer with the steeper slope has the smaller k**.

## A11. Variable thermal conductivity (board photos IMG_8232–8233)

- k usually changes with temperature. A linear model: **k(T) = k₀·(1 + β·T)**, where β is the temperature coefficient of thermal conductivity.
- Use the average value: **k_avg = [∫ from T₁ to T₂ of k(T) dT] / (T₂ − T₁)**, which is the area under the k(T) curve divided by the temperature range.
- For the linear model: k_avg = k₀·[1 + β·(T₁ + T₂)/2], so you just use k at the average temperature.

---

# PART B: Formula sheet (memorise)

## B1. Rate laws

| Mode | Formula | Units |
|---|---|---|
| Conduction | Q̇ = −k·A·(dT/dx) | k: W/m·K |
| Convection | Q̇ = h·A_s·(T_s − T∞) | h: W/m²·K |
| Radiation | Q̇ = ε·σ·A_s·(T_s⁴ − T_surr⁴) | σ = 5.67 × 10⁻⁸ W/m²·K⁴, T in K |
| Thermal diffusivity | α = k/(ρ·c_p) | m²/s |

## B2. The general conduction equation

**Professor's unified form (1-D):**
(1/rⁿ)·∂/∂r(rⁿ·k·∂T/∂r) + ė = ρ·c·(∂T/∂t), with **n = 0 plane wall (r → x), n = 1 cylinder, n = 2 sphere**.

**With constant k:** (1/rⁿ)·∂/∂r(rⁿ·∂T/∂r) + ė/k = (1/α)·(∂T/∂t)

**Most general 3-D forms** (for "write the most general equation" questions):
- Cartesian: ∂/∂x(k·∂T/∂x) + ∂/∂y(k·∂T/∂y) + ∂/∂z(k·∂T/∂z) + ė = ρc·(∂T/∂t)
- Cylindrical: (1/r)·∂/∂r(k·r·∂T/∂r) + (1/r²)·∂/∂φ(k·∂T/∂φ) + ∂/∂z(k·∂T/∂z) + ė = ρc·(∂T/∂t)
- Spherical: (1/r²)·∂/∂r(k·r²·∂T/∂r) + [1/(r²sin²θ)]·∂/∂φ(k·∂T/∂φ) + [1/(r²sinθ)]·∂/∂θ(k·sinθ·∂T/∂θ) + ė = ρc·(∂T/∂t)

**Special cases (constant k, 1-D wall):**

| Case | Equation |
|---|---|
| Steady, no generation | d²T/dx² = 0 → T = C₁x + C₂ (a straight line) |
| Steady, with generation | d²T/dx² + ė/k = 0 |
| Transient, no generation | ∂²T/∂x² = (1/α)·(∂T/∂t) |

## B3. Boundary conditions

| BC | How to write it |
|---|---|
| Specified temperature | T(0) = T₁ |
| Specified heat flux | −k·(dT/dx) at x=0 = q̇₀ |
| Insulated / symmetry | dT/dx = 0 at that surface |
| Convection | −k·(dT/dx) at x=L = h·[T(L) − T∞] |
| Radiation | −k·(dT/dx) at x=L = ε·σ·[T(L)⁴ − T_surr⁴] |
| Interface (two layers) | T_A = T_B and k_A·(dT_A/dx) = k_B·(dT_B/dx) at the interface |

A 2nd-order equation in x needs **two** BCs. A transient problem also needs **one initial condition**, T(x, 0).

## B4. Thermal resistances

| Resistance | Formula |
|---|---|
| Plane wall | R = L/(k·A) |
| Convection | R = 1/(h·A) |
| Radiation | R = 1/(h_rad·A), with **h_rad = ε·σ·(T_s + T∞)·(T_s² + T∞²)** (from factorising T_s⁴ − T∞⁴) |
| Cylindrical shell | R = ln(r₂/r₁)/(2π·k·L) |
| Spherical shell | R = (r₂ − r₁)/(4π·k·r₁·r₂) |
| Contact | R_c = ΔT_interface/Q̇ |

- Heat flow: **Q̇ = ΔT/R_total** (like I = V/R).
- Series: R_total = R₁ + R₂ + …
- Parallel: 1/R_eq = 1/R₁ + 1/R₂ + …
- Temperature at a point: T₂ = T₁ − Q̇·R₁ (drop across each resistance = Q̇ × R).
- Convection and radiation from the same surface act **in parallel**.
- For a cylinder or sphere, use the **inner area** for the inside convection and the **outer area** for the outside.

## B5. Critical radius
- Cylinder: **r_cr = k/h**. Sphere: **r_cr = 2k/h**.

## B6. Heat generation (steady, constant k)

| Shape | T(r) − T_s | Centre: T₀ − T_s | Surface: T_s − T∞ |
|---|---|---|---|
| Plane wall (half-thickness L, both sides convection) | ė·(L² − x²)/(**2**k) | ė·L²/(**2**k) | ė·L/h |
| Cylinder (wire) | ė·(r₀² − r²)/(**4**k) | ė·r₀²/(**4**k) | ė·r₀/(**2**h) |
| Sphere | ė·(r₀² − r²)/(**6**k) | ė·r₀²/(**6**k) | ė·r₀/(**3**h) |

**Hook: 2, 4, 6 for the centre; 1, 2, 3 for the surface.**
Surface temperature comes from an energy balance: all heat generated leaves by convection, ė·V = h·A_s·(T_s − T∞).

## B7. Fins
θ = T − T∞, θ_b = T_b − T∞, **m² = h·p/(k·A_c)** (p = perimeter, A_c = cross-section area), **M = √(h·p·k·A_c)·θ_b**

| Tip condition | Temperature θ(x)/θ_b | Heat flow Q̇ |
|---|---|---|
| Infinitely long fin | e^(−mx) | M |
| Insulated (adiabatic) tip | cosh m(L − x) / cosh mL | M·tanh mL |
| Convective tip | [cosh m(L−x) + (h/mk)·sinh m(L−x)] / [cosh mL + (h/mk)·sinh mL] | M·[sinh mL + (h/mk)·cosh mL] / [cosh mL + (h/mk)·sinh mL] |
| Convective tip, shortcut | use the insulated-tip formula with **L_c = L + A_c/p** | M·tanh(m·L_c) |

- **Proper fin length:** Q̇_finite/Q̇_∞ = tanh mL. tanh mL = 0.99 at **mL ≈ 2.65**, so a fin longer than L ≈ 2.65/m behaves like an infinite fin, and extra length is wasted.
- Fin efficiency: η = Q̇_fin / Q̇_fin,max, where Q̇_fin,max = h·A_fin·θ_b (whole fin at T_b). Long fin: η ≈ 1/(mL).
- Fin effectiveness: ε_fin = Q̇_fin / (h·A_b·θ_b), heat with the fin ÷ heat from the same base without it. A fin is worth using only if ε_fin is well above 1 (usually ≥ 2).

**sinh and cosh reminder:**
- sinh u = (eᵘ − e⁻ᵘ)/2, cosh u = (eᵘ + e⁻ᵘ)/2, tanh u = sinh u/cosh u
- sinh 0 = 0, cosh 0 = 1
- d/du (sinh u) = cosh u; d/du (cosh u) = sinh u (no minus sign, unlike sin/cos)
- As u → ∞, tanh u → 1

## B8. Lumped systems
- Valid if **Bi = h·L_c/k ≤ 0.1**, L_c = V/A_s
- **(T − T∞)/(Tᵢ − T∞) = e^(−b·t)**, with **b = h·A_s/(ρ·V·c_p)** (units 1/s)
- **Time to reach half the initial difference: t = ln 2 / b ≈ 0.693/b**
- Total heat transferred up to time t: Q = m·c_p·(Tᵢ − T(t))
- Characteristic lengths: plane wall of thickness 2L → L; long cylinder → r₀/2; sphere → r₀/3

## B9. Nondimensional numbers
- Biot number Bi = hL/k (internal conduction resistance ÷ external convection resistance)
- Fourier number τ = αt/L² (dimensionless time)

---

# PART C: Derivations (understand the steps)

## C1. The general conduction equation from a small element (IMG_8224–8229)

**Step 1. Draw a thin slice** of thickness Δr (or Δx), area A, with heat Q̇_r entering on the left and Q̇_(r+Δr) leaving on the right.

**Step 2. Write the energy balance on the slice:**
(heat in) − (heat out) + (heat generated) = (rate of change of stored energy)
Q̇_r − Q̇_(r+Δr) + ė·A·Δr = ρ·c·A·Δr·(T_(t+Δt) − T_t)/Δt

**Step 3. Divide everything by A·Δr:**
−(1/A)·(Q̇_(r+Δr) − Q̇_r)/Δr + ė = ρ·c·(T_(t+Δt) − T_t)/Δt

**Step 4. Let Δr → 0 and Δt → 0.** The fractions become derivatives:
−(1/A)·(∂Q̇/∂r) + ė = ρ·c·(∂T/∂t)

**Step 5. Put in Fourier's law, Q̇ = −k·A·(∂T/∂r):**
(1/A)·∂/∂r(k·A·∂T/∂r) + ė = ρ·c·(∂T/∂t)

**Step 6. Put in the area for each shape:** A = constant (wall), A = 2πrL (cylinder), A = 4πr² (sphere). This gives the unified form:
(1/rⁿ)·∂/∂r(rⁿ·k·∂T/∂r) + ė = ρ·c·(∂T/∂t), n = 0, 1, 2

**How to simplify in the exam (circle and cross out, with a reason each):**
- "steady" → ∂T/∂t = 0
- "no heat generation" → ė = 0
- "1-D" → T depends on one coordinate only
- "constant k" → k comes out of the derivative

**Worked example from the board (IMG_8230):** steady wall, no generation, constant k, T(0) = 20 °C, T(2 m) = 5 °C.
d²T/dx² = 0 → T = C₁x + C₂. T(0) = 20 → C₂ = 20. T(2) = 5 → 2C₁ + 20 = 5 → C₁ = −7.5. **T(x) = −7.5x + 20.**

**2020 Q4(a) style (2-D plate, do not solve):**
- Steady, no generation, constant k: ∂²T/∂x² + ∂²T/∂y² = 0
- BCs: T(0, y) = T₁, T(W, y) = T₂, T(x, 0) = T₃, and the insulated edge ∂T/∂y = 0 at y = H. (Draw the plate with x and y axes and label which edge is which.)

**2020 Q4(b) style (spherical tank wall, do not solve):**
- In the tank wall (D₁/2 < r < D₂/2): no generation in the wall (it is at the centre), unsteady, variable k:
  (1/r²)·∂/∂r(k(T)·r²·∂T/∂r) = ρ·c·(∂T/∂t)
- BCs: T(r₁, t) = Tᵢ, T(r₂, t) = T_d. IC: T(r, 0) = T₀ (the starting temperature).

## C2. Heat generation in a sphere (2024 Q5 type)

**Step 1. Simplify** (n = 2): steady (∂T/∂t = 0), 1-D (T = T(r)), constant k:
(1/r²)·d/dr(r²·dT/dr) + ė/k = 0

**Step 2. Multiply by r² and integrate once:**
d/dr(r²·dT/dr) = −ė·r²/k → r²·dT/dr = −ė·r³/(3k) + C₁ → dT/dr = −ė·r/(3k) + C₁/r²

**Step 3. BC 1, symmetry at the centre:** dT/dr = 0 at r = 0. The term C₁/r² would be infinite at r = 0 unless **C₁ = 0**.

**Step 4. Integrate again:** T(r) = −ė·r²/(6k) + C₂

**Step 5. BC 2 at the surface:** T(r₀) = T_s → C₂ = T_s + ė·r₀²/(6k)

**Result: T(r) = T_s + ė·(r₀² − r²)/(6k)**, and the centre: **T₀ = T_s + ė·r₀²/(6k)**

## C3. Heat generation in a wire (cylinder, 2022 and 2023)

- Simplify (n = 1): (1/r)·d/dr(r·dT/dr) + ė/k = 0
- Integrate once: r·dT/dr = −ė·r²/(2k) + C₁ → dT/dr = −ė·r/(2k) + C₁/r
- Symmetry at r = 0 → **C₁ = 0**
- Integrate again: T(r) = −ė·r²/(4k) + C₂
- **If T_s is given:** T(r₀) = T_s → **T(r) = T_s + ė·(r₀² − r²)/(4k)**
- **If h and T∞ are given (convection BC):** −k·dT/dr at r₀ = h·(T(r₀) − T∞) → T_s = T∞ + ė·r₀/(2h), so **T(r) = T∞ + ė·r₀/(2h) + ė·(r₀² − r²)/(4k)**
- Centreline: T₀ = T_s + ė·r₀²/(4k)

## C4. Plane wall with generation: one side insulated, the other convection (2025 Q5)

- Simplify: steady, 1-D, constant k → d²T/dx² + ė/k = 0
- Integrate twice: T(x) = −ė·x²/(2k) + C₁x + C₂
- **BC 1, insulated at x = 0:** dT/dx(0) = 0 → **C₁ = 0**
- **BC 2, convection at x = L:** −k·dT/dx at L = h·(T(L) − T∞)
  - Left side: −k·(−ė·L/k) = ė·L
  - Right side: h·(−ė·L²/(2k) + C₂ − T∞)
  - Solve: C₂ = T∞ + ė·L/h + ė·L²/(2k)
- **Result: T(x) = T∞ + ė·L/h + ė·(L² − x²)/(2k)**
- Maximum at the insulated face: T(0) = T∞ + ė·L/h + ė·L²/(2k). Surface: T(L) = T∞ + ė·L/h.
- He said he may then ask T at x = 0, x = L or any given x.

## C5. Conduction through a cylinder and a sphere (IMG_8358, 8360)

**Cylinder:** the area A = 2πrL changes with r, so you can't just use L/kA.
- Q̇ = −k·(2πrL)·(dT/dr), and Q̇ is constant (steady).
- Separate variables: Q̇·(dr/r) = −2π·k·L·dT
- Integrate from r₁ to r₂ and T₁ to T₂: Q̇·ln(r₂/r₁) = 2π·k·L·(T₁ − T₂)
- **Q̇ = (T₁ − T₂)/[ln(r₂/r₁)/(2πkL)]**, so R_cyl = ln(r₂/r₁)/(2πkL)

**Sphere:** A = 4πr².
- Q̇·(dr/r²) = −4π·k·dT
- Integrate: Q̇·(1/r₁ − 1/r₂) = 4π·k·(T₁ − T₂)
- **R_sph = (r₂ − r₁)/(4π·k·r₁·r₂)**

## C6. Critical radius of insulation (IMG_8364)

- Insulated pipe (outer radius r₂, insulation conductivity k, outside h):
  Q̇ = (T₁ − T∞) / [ln(r₂/r₁)/(2πkL) + 1/(h·2πr₂L)]
- Q̇ is a maximum when the denominator is a minimum. Set d/dr₂ of the denominator to zero:
  1/(2πkL·r₂) − 1/(2πhL·r₂²) = 0
- Solve: **r_cr = k/h**. (For a sphere the same steps give r_cr = 2k/h.)
- Sketch Q̇ vs r₂: rises from r₁, peaks at r_cr, then falls.

## C7. The fin equation (every year, 20–30 pts; IMG_8365, 8369–8373)

**Assumptions:** steady, 1-D along the fin (x), constant k, constant cross-section A_c and perimeter p, constant h, no generation, no radiation.

**Step 1. Draw a slice dx** of the fin. Heat enters by conduction at x, leaves by conduction at x + dx, and leaves from the side surface (area p·dx) by convection.

**Step 2. Energy balance (steady: in = out):**
Q̇_cond,x = Q̇_cond,x+dx + Q̇_conv
Q̇_cond,x − Q̇_cond,x+dx = h·(p·dx)·(T − T∞)

**Step 3. Write the difference as a derivative:** Q̇_cond,x+dx − Q̇_cond,x = (dQ̇_cond/dx)·dx, so
−(dQ̇_cond/dx)·dx = h·p·dx·(T − T∞)

**Step 4. Put in Fourier's law, Q̇_cond = −k·A_c·(dT/dx):**
d/dx(k·A_c·dT/dx) = h·p·(T − T∞)
With constant k and A_c: d²T/dx² − [h·p/(k·A_c)]·(T − T∞) = 0

**Step 5. Substitute θ = T − T∞ and m² = hp/(kA_c).** Because T∞ is constant, dθ/dx = dT/dx and d²θ/dx² = d²T/dx². So:
**d²θ/dx² − m²·θ = 0**

**Step 6. Solve it (baby steps for the ODE):**
- Guess θ = e^(αx). Then θ'' = α²·e^(αx).
- Put it in: α²·e^(αx) − m²·e^(αx) = 0 → α² = m² → **α = +m or α = −m**.
- General solution: θ(x) = C₁·e^(mx) + C₂·e^(−mx)
- The professor's form (the same thing rewritten with sinh and cosh): **θ(x) = N₁·cosh mx + N₂·sinh mx**

**Step 7. BC 1 at the base, x = 0:** θ(0) = θ_b.
θ(0) = N₁·cosh 0 + N₂·sinh 0 = N₁·1 + N₂·0 → **N₁ = θ_b**

**Step 8. BC 2 at the tip, x = L: depends on the tip.** The three cases follow.

### C7a. Infinitely long fin
- As x → ∞, the fin reaches the fluid temperature: θ → 0.
- Use the exponential form: e^(mx) blows up, so C₁ = 0. With θ(0) = θ_b, C₂ = θ_b.
- **θ(x) = θ_b·e^(−mx)**
- Heat flow (all heat enters at the base): Q̇ = −k·A_c·(dθ/dx) at x=0 = k·A_c·m·θ_b = **√(hpkA_c)·θ_b**

### C7b. Insulated (adiabatic) tip (2023 Q7)
- BC 2: no heat leaves the tip → dθ/dx = 0 at x = L.
- θ = θ_b·cosh mx + N₂·sinh mx → dθ/dx = θ_b·m·sinh mx + N₂·m·cosh mx
- At x = L: θ_b·m·sinh mL + N₂·m·cosh mL = 0 → **N₂ = −θ_b·tanh mL**
- θ(x) = θ_b·(cosh mx − tanh mL·sinh mx). Using the identity cosh(a − b) = cosh a·cosh b − sinh a·sinh b, this becomes:
- **θ(x)/θ_b = cosh m(L − x) / cosh mL**
- Heat flow: Q̇ = −k·A_c·(dθ/dx) at x=0 = −k·A_c·m·N₂ = **√(hpkA_c)·θ_b·tanh mL**

### C7c. Convective tip (2022 Q5, derived on the board, IMG_8374)
- BC 2: heat conducted to the tip leaves by convection: **−k·(dθ/dx) at x=L = h·θ(L)**
- Left side: −k·(θ_b·m·sinh mL + N₂·m·cosh mL)
- Right side: h·(θ_b·cosh mL + N₂·sinh mL)
- Collect the N₂ terms and solve:
  **N₂ = −θ_b·(h·cosh mL + k·m·sinh mL)/(h·sinh mL + k·m·cosh mL)**
- **θ(x) = θ_b·cosh mx + N₂·sinh mx**
- Heat flow: Q̇ = √(hpkA_c)·θ_b·[sinh mL + (h/mk)·cosh mL]/[cosh mL + (h/mk)·sinh mL]
- Shortcut: use the insulated-tip result with a corrected length L_c = L + A_c/p.

### C7d. Tip temperature vs T∞ (2020 Q6b, 2022 Q5)
- If the base is hotter than the fluid (θ_b > 0), heat flows outward along the fin and θ falls with x but **stays positive**: **T_tip > T∞**.
- **T_tip = T∞** only in the limit of an infinitely long fin (θ → 0 as x → ∞), or when mL is very large.
- **T_tip < T∞** is impossible when T_b > T∞: the fin's only heat sink is the fluid at T∞, and by the second law heat cannot make the fin colder than the fluid. It happens only if the base is colder than the fluid (T_b < T∞), so heat flows from the fluid into the fin.

### C7e. Proper fin length (2024 Q7, 2025 Q7)
- Insulated tip: Q̇_fin = √(hpkA_c)·θ_b·tanh mL. Infinite fin: Q̇_∞ = √(hpkA_c)·θ_b.
- Ratio: **Q̇_fin / Q̇_∞ = tanh mL**
- tanh mL rises quickly and then flattens toward 1. At mL = 2.65, tanh mL = 0.99: the fin already transfers 99% of what an infinitely long fin would.
- **So the proper length is about L ≈ 2.65/m** (some books use mL ≈ 5 for 99.99%). A longer fin costs more material and weight for almost no extra heat transfer.

## C8. Lumped system energy balance and time to half (2023 Q5, 2024 Q6, 2025 Q4)

**Step 1. Energy balance for a short time dt:** heat gained by convection = increase in stored energy
h·A_s·(T∞ − T)·dt = m·c_p·dT = ρ·V·c_p·dT

**Step 2. Substitute θ = T − T∞** (so dθ = dT) and separate the variables:
dθ/θ = −[h·A_s/(ρ·V·c_p)]·dt = −b·dt

**Step 3. Integrate from t = 0 (θ = θᵢ = Tᵢ − T∞) to time t:**
ln(θ/θᵢ) = −b·t → **(T − T∞)/(Tᵢ − T∞) = e^(−b·t)**

**Step 4. Time to reach half the initial difference:** set (T − T∞)/(Tᵢ − T∞) = ½
e^(−b·t) = ½ → −b·t = ln(½) = −ln 2 → **t = ln 2 / b ≈ 0.693/b**

Meaning of the ratio: (T − T∞)/(Tᵢ − T∞) is the temperature drop still to come divided by the maximum possible drop. In a lumped system T depends on time only, and t comes out in seconds.

---

# PART D: Calculation questions (solved, professor's style)

## D1. Radioactive sphere (2024 Q5, 15 pts)

**Given:** r₀ = 0.04 m, ė = 4 × 10⁷ W/m³, T_s = 80 °C, k = 15 W/m·°C
**Find:** (a) DE and BCs, (b) T(r), (c) centre T
**Assumptions:** steady, 1-D radial, constant k, uniform ė

**(a)** (1/r²)·d/dr(r²·dT/dr) + ė/k = 0. BC 1: dT/dr = 0 at r = 0 (thermal symmetry). BC 2: T(r₀) = 80 °C (specified surface temperature).
**(b)** From C2: T(r) = 80 + (4 × 10⁷)(0.04² − r²)/(6 × 15) = **80 + 4.44 × 10⁵·(0.0016 − r²) °C**
**(c)** T₀ = 80 + (4 × 10⁷)(0.0016)/90 = 80 + 711 = **≈ 791 °C**
**Discussion:** the centre is much hotter than the surface because all heat made inside must conduct outward through a material with moderate k.

## D2. Resistance wire (class problem)

**Given:** Ė = 2 kW, r₀ = 1 mm, L = 6 m, k = 15.1 W/m·K, h = 175 W/m²·K, T∞ = 20 °C
**Assumptions:** steady, 1-D radial, constant k, uniform generation

- Heat generation per volume: ė = Ė/(π·r₀²·L) = 2000/(π × 0.001² × 6) = **1.06 × 10⁸ W/m³**
- Surface: T_s = T∞ + ė·r₀/(2h) = 20 + (1.06 × 10⁸)(0.001)/(2 × 175) = **≈ 323 °C**
- Centre: T₀ = T_s + ė·r₀²/(4k) = 323 + (1.06 × 10⁸)(10⁻⁶)/(4 × 15.1) = **≈ 325 °C**
- Discussion: the wire is thin, so the drop inside it (≈ 2 °C) is tiny compared with the drop to the air (≈ 303 °C).

## D3. Wall with flux and temperature both at x = 0 (class problem)

**Given:** q̇₀ = 700 W/m² entering at x = 0, T(0) = 80 °C, k = 2.5 W/m·K, L = 0.3 m. Steady, no generation.
- d²T/dx² = 0 → T = C₁x + C₂
- Flux BC: −k·C₁ = 700 → C₁ = −280 °C/m. Temperature BC: C₂ = 80.
- **T(x) = 80 − 280x**
- He asked: T(0.15) = 80 − 42 = **38 °C**; T(L) = 80 − 84 = **−4 °C**

## D4. Composite wall A–F (Çengel 3-57, class problem)

**Given:** k_A = k_F = 2, k_B = 8, k_C = 20, k_D = 15, k_E = 35 W/m·K. Thicknesses L_A = 0.01 m, B and C 0.05 m, D and E 0.1 m, L_F = 0.06 m. Section 12 cm high × 1 m deep: B 4 cm, C 4 cm (two layers, one each side of B: C–B–C), D 6 cm, E 6 cm. T₁ = 300 °C, T₂ = 100 °C.

**Network:** R_A in series with (R_C ∥ R_B ∥ R_C) in series with (R_D ∥ R_E) in series with R_F.

| Resistance | Value (K/W) |
|---|---|
| R_A | 0.0417 |
| C ∥ B ∥ C | 0.0260 |
| D ∥ E | 0.0333 |
| R_F | 0.25 |
| **Total** | **0.351** |

- **Q̇ = 200/0.351 ≈ 570 W** per 0.12 m × 1 m section (book: 572 W). For the whole 5 m × 8 m wall: ≈ 191 kW.
- Temperature at the B–D–E junction: T = 300 − Q̇·(R_A + R_BC) ≈ **261–263 °C**
- Temperature drop across F: Q̇·R_F ≈ **142–143 °C**

## D5. Brick and plaster wall (2025 Q6, 20 pts)

**Given:** wall 4 m × 6 m; bricks 18 cm thick (heat-flow direction) × 30 cm high, k_brick = 0.72; 3-cm plaster between bricks, k_plaster = 0.22; 2-cm plaster on both faces; 2-cm rigid foam (k = 0.026) on the inside; T_in = 22 °C, T_out = −4 °C; h₁ = 10, h₂ = 20 W/m²·°C.
**Assumptions:** steady, 1-D, constant k, radiation neglected.

**Repeating section:** a 30-cm brick with a 1.5-cm plaster half-layer above and below, so 0.33 m high × 1 m deep: **A = 0.33 m²**.

**Network:** R_i → R_foam → R_plaster,1 → [R_plaster,top ∥ R_brick ∥ R_plaster,bottom] → R_plaster,2 → R_o

| Resistance | Calculation | Value (°C/W) |
|---|---|---|
| R_i | 1/(10 × 0.33) | 0.303 |
| R_foam | 0.02/(0.026 × 0.33) | 2.331 |
| R_plaster,1 | 0.02/(0.22 × 0.33) | 0.275 |
| R_plaster,top = R_plaster,bottom | 0.18/(0.22 × 0.015) | 54.55 each |
| R_brick | 0.18/(0.72 × 0.30) | 0.833 |
| Parallel middle | 1/(1/54.55 + 1/0.833 + 1/54.55) | 0.809 |
| R_plaster,2 | 0.02/(0.22 × 0.33) | 0.275 |
| R_o | 1/(20 × 0.33) | 0.152 |
| **R_total** | | **4.145** |

- Per section: **Q̇ = (22 − (−4))/4.145 ≈ 6.27 W**
- Whole wall: area 24 m² ÷ 0.33 m² per section → **Q̇ ≈ 6.27 × 24/0.33 ≈ 456 W**
- Discussion: the 2-cm foam alone gives more than half the total resistance (2.33 of 4.15).

## D6. Spherical iced-water tank (class problem)

**Given:** inner diameter 5 m, 1.5 cm steel (k = 15 W/m·K), h_in = 80, h_out = 10 W/m²·K, ε = 1, room 30 °C, ice water 0 °C.
**Network:** R_conv,in → R_cond,sphere → [R_conv,out ∥ R_rad]

- r_in = 2.5 m, r_out = 2.515 m. A_in = 4π(2.5)² = 78.54 m²; A_out = 4π(2.515)² = 79.49 m². (He stressed using **separate** inner and outer areas.)
- R_conv,in = 1/(80 × 78.54) = 1.59 × 10⁻⁴ K/W
- R_cond = (2.515 − 2.5)/(4π × 15 × 2.5 × 2.515) = 1.27 × 10⁻⁵ K/W
- R_conv,out = 1/(10 × 79.49) = 1.26 × 10⁻³ K/W
- Radiation: assume T_s ≈ 5 °C (278 K). h_rad = σ(278 + 303)(278² + 303²) = 5.58 W/m²·K → R_rad = 1/(5.58 × 79.49) = 2.26 × 10⁻³ K/W
- Outer parallel pair: 1/(1/1.26e-3 + 1/2.26e-3) = 8.08 × 10⁻⁴ K/W
- R_total = 9.79 × 10⁻⁴ K/W
- **Q̇ = 30/(9.79 × 10⁻⁴) ≈ 30.6 kW**
- Check the assumed T_s: about 5.3 °C, close to the 5 °C assumed. ✓
- Ice melted per day = Q̇ × 86,400 s ÷ 333.7 kJ/kg ≈ **7930 kg**

## D7. Time of death (lumped, class problem)

**Given:** body modelled as a cylinder D = 0.3 m, L = 1.7 m; T∞ = 20 °C; h = 8 W/m²·K; found at 25 °C; Tᵢ = 36.5 °C; water properties ρ = 996, c_p = 4178, k = 0.617.
- V = π(0.15)²(1.7) = 0.120 m³; A_s = π(0.3)(1.7) + 2π(0.15)² = 1.744 m²
- L_c = V/A_s ≈ 0.069 m
- **Bi = 8 × 0.069/0.617 ≈ 0.89 > 0.1, so lumped analysis is NOT strictly applicable.** He solves it anyway; say the answer is approximate.
- b = h·A_s/(ρ·c_p·V) = 8 × 1.744/(996 × 4178 × 0.120) = 2.79 × 10⁻⁵ s⁻¹
- (25 − 20)/(36.5 − 20) = e^(−bt) → t = −ln(0.303)/b ≈ **42,800 s ≈ 11.9 h**
- His two "errors to mention": water properties used for a human body, and lumped analysis despite Bi > 0.1.

## D8. A symbolic network question (2020 Q5 / 2022 Q4 style, "do not solve")

House wall, height 3H, thickness L, depth into the page w: brick (0–H), window (H–2H) of glass (t) + air gap + glass (t), brick (2H–3H).

1. **Inside and outside convection** act on the whole wall: R_i = 1/(h_in·3H·w), R_o = 1/(h_out·3H·w).
2. **The three strips are in parallel:**
   - Brick strip (each): R_brick = L/(k_brick·H·w)
   - Window strip, layers in series: R_window = t/(k_glass·H·w) + L_air/(k_air·H·w) + t/(k_glass·H·w)
3. **R_eq of the middle:** 1/R_mid = 1/R_brick + 1/R_window + 1/R_brick
4. **R_total = R_i + R_mid + R_o**, and **Q̇ = (T_in − T_out)/R_total**
5. For the 2022 version, add coating resistances p/(k_coat·H·w) on both sides of each brick strip.

Draw the circuit: R_i, then the three parallel branches, then R_o.

---

# PART E: Self-test

Cover Parts A–D and answer from memory. Marks are what the professor usually gives.

1. Define heat and temperature and relate them with two laws. (10)
2. A student says "this block contains 500 J of heat". What is wrong? (5)
3. Two bodies at 50 °C touch. Does heat flow? Which law? (5)
4. How does heat transfer differ from thermodynamics? (10)
5. Why do k and h not matter for a spacecraft in space? (10)
6. What is a blackbody? Does one exist? (10)
7. Why does a body cool faster in still water than in still oil? (10)
8. Write the BC for an insulated surface and explain why it is the same as for symmetry. (10)
9. A pipe was insulated and its heat loss rose. Explain, with the formula for r_cr. (10)
10. Water tank or air: which suits lumped analysis better? Why? (10)
11. What is the main advantage of nondimensionalisation? Name the two key numbers. (10)
12. Write the unified conduction equation and say what n is for a pipe wall. (5)
13. Steady wall, no generation, constant k: what is the equation, and what shape is T(x)? (5)
14. Derive T(r) for a sphere with uniform generation and surface temperature T_s. (15)
15. Derive the fin equation from a dx element and solve it for an insulated tip, including Q̇. (30)
16. Derive the time for a lumped body to reach ½(Tᵢ − T∞). (10)
17. Explain the proper fin length using tanh mL. (10)
18. Write h_rad and explain where it comes from. (5)
19. The derivative of cosh u is? Which constant vanishes for an infinitely long fin? (5)

**Answers to the quick ones:** 2: heat is energy in transit across a boundary, not a property; the block contains internal energy. 3: no, zeroth law (thermal equilibrium). 12: n = 1. 13: d²T/dx² = 0, a straight line. 18: h_rad = εσ(T_s + T∞)(T_s² + T∞²), from factorising T_s⁴ − T∞⁴. 19: sinh u; C₁ (the e^(mx) term).

---

## Progress so far (as of our last session)

| Item | Status |
|---|---|
| A1 Heat vs temperature | Done, 15/20 |
| A2 HT vs thermodynamics | Done, 19/20 |
| A3 Three modes and spacecraft | Taught; check questions not answered yet |
| A4–A11 | In this guide, not yet quizzed |
| Formulas (Part B) | In this guide, not yet quizzed |
| Derivations (Part C) | Fin equation and general solution taught on 21 Oct; tip cases in this guide |
| Calculations (Part D) | D2, D3, D4, D6, D7 solved in class; D1, D5, D8 solved in this guide |
| Weak points | 2nd-order ODEs; sinh/cosh/tanh |

**Next step:** answer the A3 check questions, then continue with A4 (blackbody), and we keep going through the guide in order.
