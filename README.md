# UDCF Profiler v3.6.1

**A browser calculator for the separation index η of the Unified Dimensionless Cutting Framework (UDCF)**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25884173.svg)](https://doi.org/10.5281/zenodo.25884173)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--9001--2643-brightgreen)](https://orcid.org/0009-0000-9001-2643)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<!-- After publishing v3.6.1 on Zenodo, replace the DOI above with the new v3.6.1 DOI (or with the concept DOI, which always points to the latest version). -->

The UDCF Profiler is a single HTML file that calculates the separation index η, the normalised energy Π_E, the necessary speed v_nec and the critical speed v_crit for one impact event. It is the reference calculator for the manuscript *"Unified Dimensionless Cutting Framework: A Reduced-Order Energy Criterion for Dynamic Material Separation and Real-Time Control"* (under submission). It reproduces the values of Tables 1 to 3 of that manuscript.

## The model

$$\eta = k_Y \,\Pi_E, \qquad \Pi_E = \frac{E_{in}}{W_s} = \frac{m v^2}{2\,d\,\tau_{ult}\,A}, \qquad A = L_e \cdot d$$

| Symbol | Meaning | Unit |
|---|---|---|
| m | mass of the moving tool or system | kg |
| v | impact speed | m/s |
| d | material thickness or cutting depth | m |
| τ_ult | ultimate shear strength of the material | Pa |
| L_e | effective contact length (the part of the edge engaged with the material) | m |
| A | shear-plane cross-section, A = L_e · d | m² |
| k_Y | Systemic Energy Recovery Factor, at most 1 | – |
| W_s | separation work, W_s = τ_ult · L_e · d² | J |

The two derived speeds are:

- **Necessary speed**, v_nec = √(2 W_s / m). Below it Π_E < 1, and severance is impossible whatever the value of k_Y.
- **Critical speed**, v_crit = v_nec / √k_Y. It is the speed at which η = 1.

## What the tool shows

- η, Π_E, the kinetic energy E_in and the separation work W_s.
- v_nec and v_crit, in m/s or km/h.
- A graded status:
  - **Π_E < 1**: severance is impossible whatever k_Y.
  - **Sub-critical (η < 1)**.
  - **Super-critical, inside the 1.16 input-noise margin** (1 ≤ η < 1.16).
  - **Super-critical (η ≥ 1.16)**.
- A chart of the separation work against the effective energy k_Y · E_in, with the line η = 1.
- The SI values used in the calculation, so that unit conversions can be checked.
- Two short suggestions: the speed needed to reach η = 1, and the largest contact length for which η ≥ 1 at the present energy and thickness.
- A plain-text report that can be exported.

## Presets taken from the manuscript

| Preset | Content |
|---|---|
| Material | τ_ult and the chosen k_Y for dermis, polymer, oak, pine, mild steel (τ_ult = 300 MPa) and aluminium alloy (200 MPa) |
| Tool geometry (Table 1) | mass, d and L_e of the twelve tools |
| Measured IPCR scenarios (Table 2) | A1, A5, C2, B1, B4, A2, A3 (A5 at 3.43 m/s), with L_e = 20 mm |
| Literature-informed scenarios (Table 3) | nine illustrative scenarios, **not measured** |

Choosing a preset only fills the input fields. Any value can be edited afterwards. The tool opens on scenario A2 (η = 1.16).

## How to read the result

- **η ≥ 1 is necessary, not sufficient, for severance.**
- **k_Y is bracketed, not calibrated.** For dermis the measured bracket is 0.0653 ≤ k_Y < 0.340. For polymer, oak and pine only upper bounds exist. The values for mild steel (0.700) and aluminium alloy (0.650) are assumed from the literature. Agreement between η ≥ 1 and the outcomes of Tables 2 and 3 is a consistency check, not a validation.
- **The 1.16 margin covers input noise only.** It comes from a Monte Carlo propagation of the input uncertainties (Table 5 and Fig. 4 of the manuscript), with k_Y and τ_ult taken as exact. It does not include material variability or model error.
- **The edge radius is not d.** Edge radii (for example 0.1 to 250 μm) are not the material thickness d of the model. Version 3.5 mixed them up; version 3.6 does not use them.

## Running the tool

1. Download `UDCF_PROFILER_v3.6.1.html` and open it in a current web browser. No installation is needed.
2. An internet connection is needed the first time, because the page loads Tailwind CSS 3.4.16, Chart.js 4.4.7, Lucide 0.469.0 and the Inter and JetBrains Mono fonts from public content-delivery networks. The versions are pinned, so the behaviour of the archived file does not change. The calculation itself runs locally in the browser, and no data are sent anywhere.

## Checking the tool

Version 3.6 was tested in a simulated browser against the workbook of the manuscript. All seven measured scenarios (Table 2) and all nine literature-informed scenarios (Table 3) reproduce the tabulated η to four decimal places, and the twelve tool areas of Table 1 reproduce A = L_e · d.

## Computational cost

The arithmetic of one evaluation was timed in a separate C++ benchmark (Supplementary Information, Section S1): latency 8.9 ns (dependent chain) and throughput 1.7 ns (independent calls) on an Intel Core i7-5500U laptop processor. That measurement concerns the arithmetic only. It was not made in this browser tool, nor on embedded hardware.

## Changes from v3.6

- Labels that contain symbols are no longer upper-cased: the status badge now reads "Super-critical (η ≥ 1.16)" (version 3.6 showed "H"), and the labels for m, v, d, kY and the units (kg, m/s, m) keep their case.
- The chart title no longer shows stray gaps around kY·Ein.
- The chart point is now drawn in the right place when the page first opens (version 3.6 drew it at the origin until an input was changed).

## Changes from v3.5

- The default values are now those of scenario A2 of the manuscript. Version 3.5 opened with k_Y = 0.95 and an area unrelated to the thickness (η = 2375).
- The k_Y presets (0.95, 1.00, 0.92, 0.88) are replaced by material presets with the k_Y values and brackets of the manuscript.
- The area is calculated as A = L_e · d from the two inputs. It can no longer be set independently.
- The Tool Library holds the geometries of Table 1 (mass, d, L_e), not edge radii. A rounding error that changed d after the area calculation is removed.
- The status is graded and no longer reads "Separation Achieved". The necessary speed v_nec and Π_E are added.
- The Greek letters in the labels are no longer upper-cased (η had appeared as "H").
- The report uses the name Systemic Energy Recovery Factor, and the library versions are pinned.

## Related software

- UDCF Instrumented Pendulum Cutting Rig (IPCR) Digital Twin: https://doi.org/10.5281/zenodo.24947743
- UDCF Digital Twin v4.1 PRO: https://doi.org/10.5281/zenodo.24885545

## Citation

Please cite the software record on Zenodo (see the DOI badge) and, once published, the manuscript. A `CITATION.cff` file is included.

## Licence

MIT Licence for the code.

## Author

Clifford Yeboah, The Yeboah Institute, Mampong-Akuapem, Eastern Region, Ghana. ORCID: 0009-0000-9001-2643.
