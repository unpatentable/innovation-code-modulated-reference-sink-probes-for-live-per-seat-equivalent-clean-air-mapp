# Code-Modulated Reference Sink Probes for Live Per-Seat Equivalent Clean Air Mapping

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Pandemic Response Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=pandemic-response-technologies)

---

### Why We Invented This Technology
Root constraint: people in a shared room cannot tell how much infectious air is actually being removed or inactivated while they are in it. CO2 monitors, the best tool most people can get, track ventilation but miss filtration and germicidal UV. Tracer-particle decay tests, such as the field method in [ASHRAE Standard 241](https://www.scribd.com/document/731396763/ASHRAE-Standard-241-2023-Control-of-Infectious-Aerosols), cover ventilation and filtration but probably miss UV inactivation, because inert particles cannot be killed. A [DNA-tagged aerosol study](https://uvsolutionsmag.com/articles/2025/investigation-of-a-dna-tagged-aerosol-tracer-method-for-evaluation-of-in-situ-germicidal-uv-air-cleaner-effectiveness-part-2/) found that UV performance in one real conference room ranged from about 10 to 192 CFM depending on where it was sampled, so a product label cannot tell a teacher or nurse whether their own seat is protected. Those who suffer most are patients and health workers in crowded clinics, care-home residents, pupils, prisoners and shelter residents. TB alone makes over 10 million people ill and kills more than 1 million each year. Only part of that harm comes from shared indoor rooms, and measurement helps only when someone acts on it, so the avoidable share is uncertain but plausibly large. If nothing changes, dead fans, clogged filters and aged UV lamps will go unnoticed, scarce money will go to devices that do not work, and the next airborne pandemic will again bring blanket closures. It remains unsolved because device makers gain little from exposing poor performance in real rooms, building owners fear liability, and the problem falls between ventilation engineering, microbiology and public health. One brief search found no low-cost occupied-room test covering all three methods, which is not proof that none exists.

### The Innovation
## Abstract
Rooms protected by filters and germicidal UV have no way to prove, while occupied, how much infectious air is actually being removed or inactivated at each seat. This concept inverts tracer practice: instead of injecting a tracer into the air, it modulates the *sinks*. A small, lab-rated HEPA fan ("reference sink probe") mounted inside the UV-irradiated upper zone is duty-cycled by a maximum-length binary code. Cheap seat-level particle counters recover its per-seat removal signature by matched-filter demodulation against occupant-generated aerosol noise, yielding a measured zone-to-seat coupling coefficient. That coefficient converts a photodiode irradiance reading into per-seat germicidal equivalent air changes — the first continuous, occupied-room, per-seat measurement spanning ventilation, filtration and UV together.

## Background & Prior Work
Equivalent clean airflow (ECA) under ASHRAE 241 is today a *design* number: UV and air-cleaner contributions come from chamber ratings (ASHRAE 185.1, AHAM AC-1) and modelled fluence fields, then are assumed present in the room. Full-scale validation uses aerosolized surrogates such as *Bacillus subtilis* in unoccupied rooms ([Building Engineering, 2026](https://www.sciencedirect.com/science/article/abs/pii/S2352710226000549)); field "verification" reduces to irradiance mapping and lamp-status telemetry ([UV Solutions, 2026](https://uvsolutionsmag.com/articles/2026/light-progress-completes-study-of-ashrae-241-compliant-germicidal-uv-technologies-in-a-senior-living-facility/)). Classical tracer methods modulate an injected *source* (decay, step-up, Okuyama's varied-emission identification; PRBS excitation appears in building thermal identification, not sink modulation) ([tracer-gas review](https://edoc.rki.de/bitstream/handle/176904/973/27OA2TGPWvv0.pdf)). On/off purifier differencing exists in field trials ([medRxiv, 2021](https://www.medrxiv.org/content/10.1101/2021.04.26.21256152.full.pdf)) but as a two-state unoccupied comparison, not a coded, occupancy-immune estimator, and never as a *calibration probe for UV*.

**Incumbent and margin.** The best thing people actually use is a one-off commissioning decay test (unoccupied, by a lab) plus a CO₂ monitor. *Basis:* a commissioning bioaerosol/tracer decay test costs roughly $2,000–$10,000 per room, one time (recalled); an Aranet4 CO₂ monitor is ~$250 and is blind to filtration and UV (recalled). This system's bill of materials is ~$800 per room: six seat nodes at ~$95, one reference sink probe at ~$130, four UVC photodiodes at ~$25. $3,000 ÷ $800 ≈ **3.8× cheaper than a single commissioning test**, while producing continuous per-seat readings in an occupied room — a capability no available option provides at any price.

## Competitive Landscape & Strategic Edge
Incumbents split into three non-overlapping camps: CO₂/IAQ telemetry (Aranet, Airthings, Awair, Kaiterra) that cannot see filters or UV; UV vendors (Lumalier, Light Progress, Atlantic UV, UV Angel) that sell modelled dose and lamp-hour alarms; and tracer-service providers (SafeTraces veriDART DNA-tagged aerosol) selling episodic, release-based audits. Each camp's blind spot is identical: all treat the *air cleaner* as the thing to be characterised, in a chamber, once. Nobody treats the *room's transport to a seat* as the unknown and uses a cheap, already-certified cleaner as the known reference against which to solve for it. That inversion collapses a consulting service into a $800 permanent fixture and makes UV auditable from first principles.

## Core Concept

**Principle.** Per-seat clean-air delivery is a transport problem, not a device problem. Filtration removes particles (visible to an optical counter) while germicidal UV inactivates without removing (invisible). But both act as *volumetric sinks in the same upper zone*, so both are delivered to a given seat through the same air-parcel coupling. If that coupling is measured with a sink whose strength is already certified, the same coupling converts an irradiance reading into seat-level equivalent clean air. The reference sink is a physical ancilla of known action, in the borrowed language of quantum process tomography.

**Signal model.** For seat node *i*, in the 0.3–0.5 µm optical channel (negligible gravitational deposition, lifetime dominated by air exchange and filtration):

  dC_i/dt = s_i(t) − λ_i(t)·C_i(t),  λ_i(t) = λ_i,0 + Σ_a u_a(t)·δλ_{i,a}

where s_i(t) is the unknown, non-stationary occupant and infiltration source, u_a(t) ∈ {0,1} is actuator *a*'s coded state, and δλ_{i,a} is the marginal per-seat removal rate contributed by actuator *a* (h⁻¹). The estimator forms the instantaneous loss rate y_i(t) = −d(ln C_i)/dt over each chip, then regresses y_i on the mean-removed codes ũ_a = u_a − ½:

  δλ̂_{i,a} = (4/L)·Σ_{n=1..L} ũ_a[n]·ȳ_i[n]

Because the codes are deterministic maximum-length sequences chosen *a priori* and the occupancy process is statistically independent of them, E[s_i·ũ_a] → 0; the source term appears only as variance, falling as 1/√L. This is the inversion that makes occupied-room measurement possible: it does not require knowing, estimating, or stabilising the aerosol source at all.

**Codes and actuators.** Use an m-sequence of length L = 63 or 127 with chip duration T_c = 2–5 min. T_c must exceed the room mixing time (τ_mix ≈ 1–3 min for a mechanically ventilated 50–200 m³ room; verify by step response at commissioning) so each chip reaches quasi-steady removal, and the full period L·T_c (2–10 h) must be short relative to seasonal drift. Up to seven actuators are separated by cyclic shifts of one m-sequence (shift-and-add property gives off-peak cross-correlation of −1/L): the reference sink probe, the room's own portable HEPA units, the UV fixture's internal fan, and a variable exhaust damper. Estimates are refreshed every chip with exponential forgetting (time constant 3–5 code periods). Design rule for resolution, from the Cramér–Rao bound on the regression: L_min = (σ_y / (SNR_target·δλ_min))², where σ_y is measured chip-to-chip loss-rate scatter; for σ_y ≈ 0.5 h⁻¹, δλ_min = 0.5 h⁻¹ and SNR_target = 3, L_min ≈ 9, so L = 63 provides ~2.6× margin (estimate).

**Reference sink probe (the novel element).** A ~0.1 m³ enclosure containing a true-HEPA cartridge and a brushless fan whose clean air delivery rate Q_ref is certified by AHAM AC-1 (nominal 80–150 m³/h, ±10%), with a differential-pressure or hot-wire flow sensor for in-service drift correction. It is mounted *inside the irradiated upper zone* (typically 2.1–2.4 m above floor), with intake and discharge both inside that zone, discharge directed to avoid short-circuiting its own intake (≥0.5 m separation, opposing vectors). Its code-recovered signature yields the dimensionless **zone-to-seat coupling coefficient**:

  β_i = δλ̂_{i,ref} · V / Q_ref

β_i = 1 denotes perfect mixing between upper zone and seat *i*; β_i < 0.5 flags a stagnant or stratified seat; β_i > 1 indicates strong coupling. β_i is exactly the quantity that UV design models assume and never measure.

**Composing the UV term.** Four to eight cosine- or diffuser-corrected SiC/AlGaN UVC photodiodes with 254 nm interference filters (responsivity ~0.1 A/W; transimpedance front end; NIST-traceable spot calibration) are fixed at the irradiated-zone boundary and spatially averaged to Ē_z (W/m²), with the zone volume V_z taken from the fixture's rated beam geometry. Then:

  eACH_UV,i = β_i · Z · Ē_z · V_z / V  [h⁻¹]

with Z the tabulated susceptibility (m²/J) of a declared reference pathogen — reported explicitly, e.g. Z = 0.6 m²/J, so the output is auditable rather than pathogen-ambiguous. Dimensional check: (m²/J)(W/m²)(m³)/(m³) = s⁻¹. ✓

**Total per-seat readout.**

  eACH_total,i = λ_i,0 + Σ_a δλ̂_{i,a} + eACH_UV,i

displayed as a per-seat value and converted to ECA (L/s/person) for ASHRAE 241 reporting. λ_i,0 (background ventilation) comes from the same node's CO₂ channel during unoccupied or decaying periods, cross-checked against the code-recovered damper term.

**Crucially, the UV lamp itself is never modulated.** Low-pressure amalgam lamps suffer warm-up lag and cathode wear under cycling, and duty-cycling germicidal protection in an occupied clinic is unacceptable. The reference sink probe is the modulated surrogate; the lamp runs continuously. This is what makes the scheme deployable inside existing regulatory practice.

**Node hardware.** Per seat: laser optical particle counter with number-concentration output (Sensirion SPS30 class), NDIR CO₂, temperature/RH, a low-cost UVC photodiode for occupant-zone safety surveillance (alarm above 0.2 µW/cm², matching the 254 nm 8-hour exposure limit), MCU, and BLE/Wi-Fi. Estimated BOM ~$95. The display is a three-colour per-seat map plus a plain "your seat is receiving N air changes per hour" readout, so an occupant, a nurse or a parent can read it without training.

**Fault detection falls out free.** A clogged filter, a stalled fan, a failed ballast or a depreciated lamp changes δλ̂ or Ē_z within one code period and raises a specific alarm naming the actuator — because each actuator has its own code, faults are attributed, not merely detected.

## Physics & Logical Feasibility
Every element is standard. The single-zone loss-rate balance with a coded time-varying sink is a linear system identification problem with proven estimator statistics; m-sequence cross-correlation is the same matched-filter multiplexing used in radar, CDMA and Hadamard spectroscopy, and its variance reduction scales as 1/√L. The equivalence of a volumetric inactivation sink (Z·Ē·V_z) and a volumetric removal sink (Q_ref) is the definitional basis of equivalent clean airflow itself, so the substitution is exact in the well-mixed-zone limit and the β_i correction is precisely the first-order relaxation of that limit. Key prerequisites: τ_mix < T_c; particle concentration above the counter's noise floor (occupied rooms satisfy this); β_i stable over a code period, which requires the HVAC not be in wild transient — detectable and flaggable from the residual.

## Implementation Readiness & Key Constraints
All components are commercially available; no new materials or devices are required. Roadmap: (1) bench validation of the coded estimator in a test chamber against conventional tracer decay, 6–9 months; (2) side-by-side comparison of β-predicted UV eACH against aerosolized *B. subtilis* decay in an unoccupied mock ward, 9–18 months; (3) occupied-room field trials in clinic waiting rooms and classrooms, 18–30 months; (4) published open reference design, firmware and calibration protocol. Principal constraints: low-cost particle counters need in-field number-concentration calibration; UVC photodiodes drift and must be re-zeroed against a traceable reference annually; strong stratification or ceiling fans can make β_i time-varying; and Z remains a declared assumption, not a measurement. Total programme cost is well under $20M — far below the $500M ceiling.

## Utility & Purpose
Clinics, care homes, classrooms and shelters currently spend public money on air cleaners and UV fixtures with no way to confirm delivery where people actually sit. This gives them a live, per-seat number covering ventilation, filtration and UV together, while the room is in use. Beneficiaries: TB clinics in high-burden settings that depend on upper-room UV; care homes facing respiratory outbreaks; schools deciding whether to close; procurement officers comparing devices; and community makers of low-cost box-fan filters, who can finally show a measured per-seat eACH in a real room rather than a chamber rating.

## Potential Applications & Impact
Beyond infection control, coded sink modulation gives building science a general in-situ method for measuring zone-to-seat transport without releasing anything — useful for laboratory containment verification, operating-theatre commissioning, welding-fume and wildfire-smoke control, and cleanroom qualification. The deeper ripple is regulatory: ASHRAE 241-style standards could shift from lab-rated, assumed ECA to measured, continuously verified ECA, and from room-average to worst-seat compliance. That changes what governments can demand of UV and filtration vendors, and makes "safe room" claims falsifiable. Published openly, the reference design becomes an enabling instrument layer that any air-cleaning innovation — including unpatented, locally made ones — can be evaluated against.

## Market/Adoption Feasibility
At ~$800 per room in parts and no consumables, payback against a single avoided commissioning test is immediate. Enabling factors already in place: sub-$30 laser particle counters, sub-$30 UVC photodiodes, AHAM-certified portable HEPA units, and ASHRAE 241's existing ECA vocabulary to report into. Barriers: facilities staff must permit a coded actuator schedule (mitigated because modulation affects only a small auxiliary fan, not primary HVAC or the lamp); and procurement cultures that trust certificates over measurements. Adoption path runs through public-health agencies and TB programmes, where the current absence of any in-room verification is most acutely felt.

## Risk & Counterarguments
The main technical risk is that β_i measured with a 100 m³/h sink does not extrapolate to a much larger UV-equivalent sink if the sink's own jet alters room mixing; mitigation is to size Q_ref within 0.5–2× the expected UV equivalent flow and to verify linearity using two probe speeds. Second, strongly non-mixed rooms may yield unstable β_i — the system must report wide confidence intervals rather than false precision. Third, Z is pathogen-dependent, so the output is a declared-reference figure and must be labelled as such to avoid over-claiming safety. Ethical risk: per-seat "safety scores" could be misread as individual guarantees or used to justify reopening unsafe spaces.

## Open Questions & Future Research Directions
How far does β_i generalise across sink magnitude, position and buoyancy regime? Can a second, seat-level reference probe resolve a two-zone transport matrix and so bound stratification error? Can the same coded demodulation extract deposition and resuspension terms as separate channels? Can far-UVC 222 nm fixtures, with their shallower penetration and ozone chemistry, be handled by adding a spatially resolved fluence profile rather than a single Ē_z? And can consumer CO₂ monitors be firmware-upgraded into code-aware nodes, broadening reach at near-zero marginal cost?

## Novelty Threshold Justification
**High novelty.** Closest prior art: ASHRAE 241/185.1 chamber-rated ECA and modelled fluence fields; unoccupied bioaerosol validation of UR-UVGI eACH ([ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S2352710226000549)); fluence-field-to-ECA modelling in occupied senior living ([UV Solutions](https://uvsolutionsmag.com/articles/2026/light-progress-completes-study-of-ashrae-241-compliant-germicidal-uv-technologies-in-a-senior-living-facility/)); tracer-source modulation and decay methods ([tracer-gas review](https://edoc.rki.de/bitstream/handle/176904/973/27OA2TGPWvv0.pdf)); and binary purifier on/off differencing ([medRxiv](https://www.medrxiv.org/content/10.1101/2021.04.26.21256152.full.pdf)). None modulates a *certified sink* with an orthogonal code, none derives an occupancy-immune per-seat removal estimate from occupant-generated aerosol, and none uses a co-located reference sink as the physical calibrator that converts an irradiance reading into per-seat germicidal equivalent air changes. That composition is the inventive step.

## References & Prior Art Checks
ASHRAE Standard 241-2023 (equivalent clean airflow); ASHRAE 185.1 and AHAM AC-1 (chamber ratings); ACGIH 254 nm exposure limit (~6 mJ/cm²/8 h); SafeTraces veriDART DNA-tagged aerosol service (recalled); Blatchley/Bohrerova dyed-microsphere Lagrangian actinometry for water UV reactors (recalled); m-sequence/Hadamard multiplexing theory (recalled).

**Prior art searched:**
1. "modulating air cleaner on/off duty cycle to measure equivalent air changes per hour in occupied room sensor" → [AHAM Verifide white paper](https://ahamverifide.org/wp-content/uploads/2021/11/White-Paper-Portable-Air-Cleaners-and-AIr-Changes-per-Hour-FINAL-00106301.pdf), [medRxiv portable filtration trial](https://www.medrxiv.org/content/10.1101/2021.04.26.21256152.full.pdf)
2. "pseudo-random binary sequence tracer gas air change rate estimation ventilation" → [RKI tracer-gas chapter](https://edoc.rki.de/bitstream/handle/176904/973/27OA2TGPWvv0.pdf), [Fraunhofer IBP Twin Houses](https://www.ibp.fraunhofer.de/en/projects-references/bes_model_validation_validation_datasets_from_the_fraunhofer_ibp_twin_houses.html)
3. "real-time verification upper-room UVGI equivalent clean airflow ASHRAE 241 sensor per-seat" → [ScienceDirect multi-bed UR-UVGI study](https://www.sciencedirect.com/science/article/abs/pii/S2352710226000549), [UV Solutions senior-living study](https://uvsolutionsmag.com/articles/2026/light-progress-completes-study-of-ashrae-241-compliant-germicidal-uv-technologies-in-a-senior-living-facility/)

Sources:
- https://ahamverifide.org/wp-content/uploads/2021/11/White-Paper-Portable-Air-Cleaners-and-AIr-Changes-per-Hour-FINAL-00106301.pdf
- https://www.medrxiv.org/content/10.1101/2021.04.26.21256152.full.pdf
- https://edoc.rki.de/bitstream/handle/176904/973/27OA2TGPWvv0.pdf
- https://www.ibp.fraunhofer.de/en/projects-references/bes_model_validation_validation_datasets_from_the_fraunhofer_ibp_twin_houses.html
- https://www.sciencedirect.com/science/article/abs/pii/S2352710226000549
- https://uvsolutionsmag.com/articles/2026/light-progress-completes-study-of-ashrae-241-compliant-germicidal-uv-technologies-in-a-senior-living-facility/

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/code-modulated-reference-sink-probes-for-live-per-seat-equivalent-clean-air-mapping)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-code-modulated-reference-sink-probes-for-live-per-seat-equivalent-clean-air-mapping)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-code-modulated-reference-sink-probes-for-live-per-seat-equivalent-clean-air-mapping)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Code-Modulated-Reference-Sink-Probes-for-Live-Per-Seat-Equivalent-Clean-Air-Mapping.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Code-Modulated-Reference-Sink-Probes-for-Live-Per-Seat-Equivalent-Clea.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Code-Modulated-Reference-Sink-Probes-for-Live-Per-Seat-Equivalent-Cl.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/bngi14aV7DeUwIRsZMSze7wmAJZ6la-CKGYQkAKISb4)
- [View Implementation Guide on Arweave](https://arweave.net/JOhA5iUSaMDvQI7Z2rsN6m4fpqxzVCYy0WLAjPOGCUA)

**Suggested Citation:**
> Unpatentable.org (2026). *Code-Modulated Reference Sink Probes for Live Per-Seat Equivalent Clean Air Mapping.* Defensive Publication Series.
> https://unpatentable.org/innovation/code-modulated-reference-sink-probes-for-live-per-seat-equivalent-clean-air-mapping

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Pandemic Response Technologies",
  "published": "2026-12-29",
  "arweave_main_tx": "bngi14aV7DeUwIRsZMSze7wmAJZ6la-CKGYQkAKISb4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "JOhA5iUSaMDvQI7Z2rsN6m4fpqxzVCYy0WLAjPOGCUA",
  "value_unlocked": "$2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
