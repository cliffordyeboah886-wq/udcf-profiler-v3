# UDCF Impact-Dynamics Profiler v3.5
**A Framework for Material Separation Energetics**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25172645.svg)](https://doi.org/10.5281/zenodo.25172645)

This repository contains the reference implementation of the Unified Dimensionless Cutting Framework (UDCF). By calculating the **Dimensionless Index ($$\eta$$)**, this tool predicts the success or failure of severance events across biological, fibrous, and metallic regimes. One evaluation of the UDCF takes 8.9 ns (latency) on a laptop-class processor.

## Mathematical Foundation
The profiler operates on the energetic principles of **UDCF INDEX**:

$$\eta = k_Y \left( \frac{mv^2}{2d\tau_{ult} A} \right)$$

Where:
- **$$k_Y$$**: Systemic Energy Recovery Factor
- **$$m$$**: Mass (kg)
- **$$v$$**: Velocity (m/s)
- **$$d$$**: Material Thickness (m)
- **$$\tau_{ult}$$**: Ultimate Shear Strength (Pa)
- **$$A$$**: Shear-Plane Cross-Section ($$L_e \times d$$) (m²)

## Key Features

*   **Research Parameters:** Allows for the precise configuration of kinetic energy inputs (Mass and Velocity) and material resistance variables (**Ultimate Shear Strength** and Thickness). This section enables researchers to define the **Systemic Energy Recovery Factor ($$k_Y$$)** to account for atmospheric or frictional losses.
*   **Tool Library and Edge Geometry:** A specialised database containing characteristic dimensions for various implements—from razor blades to industrial axes. It automates the calculation of the **Shear-Plane Cross-Section ($$A$$)** by applying the geometric relationship $$A = L_e \times d$$.
*   **SI Vector Analysis (Normalised Values):** Provides a real-time, transparent breakdown of all input variables converted into their base SI units. This ensures that the mathematical "Vector" of the impact is physically consistent before the Dimensionless Index is derived.
*   **Automatic SI Unit Conversion:** To ensure research-grade accuracy, the tool accepts common engineering units (e.g., $$\mu m$$, $$mm$$, $$MPa$$, $$km/h$$) and automatically **normalises** them to metres, kilograms, and pascals. This prevents dimensional errors in the energy calculation.
*   **Binary Predictive Threshold:** Provides an immediate visual and data-driven confirmation of structural severance results with high-speed (8.9 ns) latency.

## Author
**Clifford Yeboah**  
Independent Researcher, Ghana  
*Research focus: Mechanical Engineering & STEM Education Accessibility*
