# MIT OpenCourseWare study guide for marine engineering students

Licence: CC BY-NC-SA 4.0. Based on MIT OpenCourseWare materials, see NOTICE.md in this folder. Each section credits the original course and links to it. Formulas are standard engineering relationships; explanations are written for this skill.

How the coach uses this guide: match the student's topic to a section, teach with the key ideas and formulas below (diagram first, then interactive visual), and send the student to the linked MIT section when they want to go deeper.

---

## 1. Thermodynamics and engine cycles
**Source:** 16.050 Thermal Energy, Fall 2002. Instructor: Prof. Zoltan Spakovszky. MIT OpenCourseWare, https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/ (CC BY-NC-SA).
**Supports:** Introduction to Thermodynamics (year 1), marine diesel engines and steam plant (later years).

| Part | Topic | Link |
|---|---|---|
| 0 | Review of basic thermodynamics | https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/resources/02_part0/ |
| 1a, 1b | The second law of thermodynamics | https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/resources/04_part1b/ |
| 1c | Applications of the second law | https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/resources/05_part1c/ |
| 2a | Gas power and propulsion cycles | https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/resources/07_part2a/ |
| 2b | Vapour power cycles (steam) | https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/resources/08_part2b/ |
| 3 | Fundamentals of heat transfer, heat exchangers | https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/resources/10_part3/ |

**Key ideas and formulas**
- First law, closed system: Q − W = ΔU (heat in minus work out equals change in internal energy).
- First law, steady flow (pumps, turbines, heat exchangers): Q − W = ṁ (Δh + Δv²/2 + gΔz).
- Sensible heat: Q = m c ΔT. Rate form: Q̇ = ṁ c ΔT.
- Ideal gas: pV = mRT.
- Second law: no engine turns all heat into work. Carnot limit: η_max = 1 − T_cold / T_hot (temperatures in kelvin).
- Otto cycle efficiency: η = 1 − 1 / r^(γ−1), with r the compression ratio. Diesel cycles also gain efficiency from high compression, which is why marine diesels run high compression ratios.
- Marine anchor: the jacket cooling water, exhaust gas boiler and turbocharger are all about where the heat goes.

---

## 2. Heat transfer
**Source:** 2.051 Introduction to Heat Transfer, Fall 2015. MIT OpenCourseWare, https://ocw.mit.edu/courses/mechanical-engineering/2-051-introduction-to-heat-transfer-fall-2015/syllabus (CC BY-NC-SA). Also part 3 of 16.050 above.
**Supports:** Thermodynamics and physics (year 1), heat exchangers and auxiliary machinery (year 2).

**Key ideas and formulas**
- Conduction (Fourier): Q̇ = k A ΔT / L. Thicker or less conductive walls pass less heat.
- Convection (Newton's law of cooling): Q̇ = h A ΔT.
- Heat exchanger: Q̇ = U A ΔT_lm, with log mean temperature difference ΔT_lm = (ΔT₁ − ΔT₂) / ln(ΔT₁ / ΔT₂).
- Counterflow exchangers move more heat for the same size than parallel flow.
- Marine anchor: the central cooler (seawater cooling fresh water), lube oil cooler, charge air cooler.

---

## 3. Naval architecture: stability and hydrostatics
**Source:** 2.700 Principles of Naval Architecture, Fall 2014. Instructors: Prof. Joel Harbour and Prof. Themistoklis Sapsis. MIT OpenCourseWare, https://ocw.mit.edu/courses/2-700-principles-of-naval-architecture-fall-2014 (CC BY-NC-SA). Calendar: https://ocw.mit.edu/courses/2-700-principles-of-naval-architecture-fall-2014/pages/calendar/ · Readings: https://ocw.mit.edu/courses/2-700-principles-of-naval-architecture-fall-2014/pages/readings/
**Covers:** ship geometry, hydrostatics, curves of form, intact and damage stability, hull strength, ship resistance.
**Supports:** Physics (hydrostatics, year 1), ship construction and stability (later years).

**Key ideas and formulas**
- Archimedes: a floating ship displaces its own weight of water. Displacement Δ = ρ g ∇ (∇ = underwater volume).
- Hydrostatic pressure: p = ρ g h.
- Key points: K (keel), B (centre of buoyancy), G (centre of gravity), M (metacentre).
- Metacentric radius: BM = I / ∇ (I = second moment of the waterplane area).
- Initial stability: GM = KB + BM − KG. Positive GM means the ship rights itself.
- Righting lever at small angles: GZ ≈ GM sin θ.
- Free surface effect: slack tanks raise the effective G and reduce GM.
- Marine anchor: ballast and fuel transfers change KG, which is why the engineer and the deck officer coordinate tank moves.

---

## 4. Marine power and propulsion
**Source:** 2.611 Marine Power and Propulsion, Fall 2006 (graduate). Instructors: Prof. David Burke and Prof. Michael Triantafyllou. MIT OpenCourseWare, https://ocw.mit.edu/courses/2-611-marine-power-and-propulsion-fall-2006/resources/ (CC BY-NC-SA).
**Lecture topics:** ship resistance and propulsion, actuator disk theory, propeller testing, propeller design (KT and KQ), cavitation, waterjets, first law and thermodynamics summary.
**Supports:** later-year propulsion modules. Use for stretch learning only in year 1.

**Key ideas and formulas**
- Effective power: P_E = R × V (resistance × ship speed).
- Advance ratio: J = V_A / (n D).
- Thrust coefficient: K_T = T / (ρ n² D⁴). Torque coefficient: K_Q = Q / (ρ n² D⁵).
- Open water efficiency: η₀ = (J / 2π) × (K_T / K_Q).
- Cavitation: if local pressure on the blade drops below the water's vapour pressure, bubbles form and collapse. That means noise, vibration and blade erosion.
- Marine anchor: shaft power from the main engine becomes thrust at the propeller, with losses at every step.

---

## 5. Design of ocean systems (stretch)
**Source:** 2.019 Design of Ocean Systems, Spring 2011. Instructors: Prof. Chryssostomos Chryssostomidis and Prof. Yuming Liu. MIT OpenCourseWare, https://ocw.mit.edu/courses/2-019-design-of-ocean-systems-spring-2011/ (CC BY-NC-SA).
**Covers:** design tools in naval architecture and marine engineering, design trade-offs, seakeeping.
**Supports:** final-year design projects. Stretch reading only.

---

## Free online course (not CC licensed, link only)
- MITx 2.005.1x Thermal-Fluids Engineering 1: thermodynamics and hydrostatics, free to audit: https://learn.mit.edu/courses/course-v1:MITxT+2.005.1x
