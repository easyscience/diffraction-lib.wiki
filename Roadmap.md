User interface components:

- LIB – Python library API
- APP – Graphical application
- CLI – Command-line interface

Implementation status:

- :white_check_mark: Done
- :ballot_box_with_check: Partially done
- :construction: Work in progress
- :date: Planned
  - :date:`highest` Urgent. Needs attention ASAP
  - :date:`high` Should be prioritized soon
  - :date:`medium` Normal/default priority
  - :date:`low` Low importance
  - :date:`lowest` Very low urgency
- — Not applicable / not implemented

---

# 1. Structure Model

## 1.1 Crystal Structure

### Space Group

| Feature<img width=500/>            | LIB<img width=40/> | LIB<img width=40/> | LIB<img width=40/> |
| ---------------------------------- | ------------------ | ------------------ | ------------------ |
| Hermann-Mauguin space-group symbol | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Space group IT number              | :date: 5/5         | :date:             | :date:             |
| IT coordinate system code          | :white_check_mark: | :white_check_mark: | :white_check_mark: |

| Feature<img width=500/>            | CLI<img width=40/> | CLI<img width=40/> | CLI<img width=40/> |
| ---------------------------------- | ------------------ | ------------------ | ------------------ |
| Hermann-Mauguin space-group symbol | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Space group IT number              | :date: 5/5         | :date:             | :date:             |
| IT coordinate system code          | :white_check_mark: | :white_check_mark: | :white_check_mark: |

| Feature<img width=500/>            | APP<img width=33/> | APP<img width=33/> | APP<img width=33/> |
| ---------------------------------- | ------------------ | ------------------ | ------------------ |
| Hermann-Mauguin space-group symbol | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Space group IT number              | :date: 5/5         | :date:             | :date: 4/5         |
| IT coordinate system code          | :white_check_mark: | :white_check_mark: | :white_check_mark: |

| Feature<img width=500/>            | APP<img width=33/> | APP<img width=33/> |
| ---------------------------------- | ------------------ | ------------------ |
| Hermann-Mauguin space-group symbol | :white_check_mark: | :white_check_mark: |
| Space group IT number              | :date: 5/5         | :date:             |
| IT coordinate system code          | :white_check_mark: | :white_check_mark: |


| Feature<img width=400/>            | CLI<img width=40/> | APP<img width=32/> |
| ---------------------------------- | ------------------ | ------------------ |
| Hermann-Mauguin space-group symbol | :white_check_mark: | :white_check_mark: |
| Space group IT number              | :date:             | :date: 4/5         |
| IT coordinate system code          | :white_check_mark: | :white_check_mark: |



| Feature<img width=400/>            | LIB<img width=70/> | LIB<img width=70/> | APP<img width=70/> |
| ---------------------------------- | ------------------ | ------------------ | ------------------ |
| Hermann-Mauguin space-group symbol | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Space group IT number              | :date: `highest`   | :date:             | :date: ◉◉◉◉◉       |
| IT coordinate system code          | :white_check_mark: | :white_check_mark: | :white_check_mark: |


| Feature<img width=400/>            | LIB<img width=70/> | APP<img width=70/> |
| ---------------------------------- | ------------------ | ------------------ |
| Hermann-Mauguin space-group symbol | :white_check_mark: | :white_check_mark: |
| Space group IT number              | :date:             | :date: ★★★★☆       |
| IT coordinate system code          | :white_check_mark: | :white_check_mark: |

### Cell

| Feature<img width=430/> | LIB<img width=70/> | APP<img width=70/> |
| ----------------------- | ------------------ | ------------------ |
| Lengths _a, b, c_       | :white_check_mark: | :white_check_mark: |
| Angles _α, β, γ_        | :white_check_mark: | :white_check_mark: |

### Atom Sites

| Feature<img width=430/>                        | LIB<img width=70/> | APP<img width=70/> |
| ---------------------------------------------- | ------------------ | ------------------ |
| Neutron scattering lengths (tabulated, CrysPy) | :white_check_mark: | :white_check_mark: |
| X-ray scattering factors (tabulated, CrysPy)   | :white_check_mark: | :white_check_mark: |
| Custom neutron scattering length               | :date:             | :date:             |
| Fractional coordinates _x, y, z_               | :white_check_mark: | :white_check_mark: |
| Occupancy                                      | :white_check_mark: | :white_check_mark: |
| Symmetry _wyckoff_letter_                      | :white_check_mark: | :white_check_mark: |

### Atomic Displacement (ADP)

| Feature<img width=430/>                             | LIB<img width=70/> | APP<img width=70/> |
| --------------------------------------------------- | ------------------ | ------------------ |
| Isotropic _Biso_                                    | :white_check_mark: | :date:             |
| Isotropic _Uiso_                                    | :construction:     | :white_check_mark: |
| Anisotropic _Bani_ (_B11, B22, B33, B12, B13, B23_) | :construction:     | :date:             |
| Anisotropic _Uani_ (_U11, U22, U33, U12, U13, U23_) | :construction:     | :date:             |

---

## 1.2 Magnetic Structure - EPIC

| Feature<img width=430/>                               | LIB<img width=70/> | APP<img width=70/> |
| ----------------------------------------------------- | ------------------ | ------------------ |
| Irreducible representations                           | :date:             | :date:             |
| Magnetic Space Groups                                 | :date:             | :date:             |
| Symmetry-adapted modes                                | :date:             | :date:             |
| Magnetic propagation vector (_kx, ky, kz_)            | :date:             | :date:             |
| Magnetic moments (_mx, my, mz_)                       | :date:             | :date:             |
| Local Susceptibility (_𝜒11, 𝜒22, 𝜒33, 𝜒12, 𝜒13, 𝜒23_) | :date:             | :date:             |

---

# 2. Experiment Model

| Feature<img width=430/>                              | LIB<img width=70/>      | APP<img width=70/>      |
| ---------------------------------------------------- | ----------------------- | ----------------------- |
| 2.1. Powder Diffraction                              | :ballot_box_with_check: | :ballot_box_with_check: |
| 2.1.1. Common features                               | :ballot_box_with_check: | :ballot_box_with_check: |
| 2.1.2. Standard Bragg diffraction (CWL)              | :ballot_box_with_check: | :ballot_box_with_check: |
| 2.1.2. Standard Bragg diffraction (TOF)              | :ballot_box_with_check: | :ballot_box_with_check: |
| 2.1.3. Total Scattering (Pair Distribution Function) | :ballot_box_with_check: | :date:                  |
| 2.2. Single-Crystal Diffraction (CWL)                | :ballot_box_with_check: | :ballot_box_with_check: |
| 2.2. Single-Crystal Diffraction (TOF)                | :ballot_box_with_check: | :ballot_box_with_check: |
| 2.3. Polarized Powder Diffraction                    | :date:                  | :date:                  |
| 2.3.1. Flipping-ratio method (TOF)                   | :date:                  | :date:                  |
| 2.3.2. Flipping-ratio method (CWL)                   | :date:                  | :date:                  |
| 2.4. Polarized Single-Crystal Diffraction            | :date:                  | :date:                  |
| 2.4.1. Flipping-ratio method (CWL)                   | :date:                  | :date:                  |
| 2.4.2. Flipping-ratio method (TOF)                   | :date:                  | :date:                  |
| 2.4.3. Spherical neutron polarimetry                 | :date:                  | :date:                  |

---

## 2.1. Powder Diffraction

## 2.1.1. Common features

### Linked Phases

| Feature<img width=430/> | LIB<img width=70/> | APP<img width=70/> |
| ----------------------- | ------------------ | ------------------ |
| Scale factor            | :white_check_mark: | :white_check_mark: |

### Excluded Regions

| Feature<img width=430/>                    | LIB<img width=70/> | APP<img width=70/> |
| ------------------------------------------ | ------------------ | ------------------ |
| Multiple regions<br/>_start/end positions_ | :white_check_mark: | :date:             |

## 2.1.2. Standard Bragg diffraction

### Fitting Methods

| Feature<img width=430/>               | LIB<img width=70/> | APP<img width=70/> |
| ------------------------------------- | ------------------ | ------------------ |
| Rietveld refinement (full pattern)    | :white_check_mark: | :white_check_mark: |
| Le Bail refinement (profile matching) | :date:             | :date:             |

### Background

| Feature<img width=430/>                        | LIB<img width=70/> | APP<img width=70/> |
| ---------------------------------------------- | ------------------ | ------------------ |
| Chebyshev polynomial type _order, coefficient_ | :white_check_mark: | :date:             |
| Line segments type _x, y_                      | :white_check_mark: | :white_check_mark: |
| Line segments type _x, y_ (auto-detection)     | :date:             | :date:             |

### Preferred Orientation

| Feature<img width=430/>                    | LIB<img width=70/> | APP<img width=70/> |
| ------------------------------------------ | ------------------ | ------------------ |
| Basic preferred orientation model (CrysPy) | :date:`high`       | :date:             |

### Instrument — Constant Wavelength

| Feature<img width=430/>                                  | LIB<img width=70/> | APP<img width=70/> |
| -------------------------------------------------------- | ------------------ | ------------------ |
| Wavelength                                               | :white_check_mark: | :white_check_mark: |
| Second wavelength                                        | :date:             | :date:             |
| 2θ offset                                                | :white_check_mark: | :white_check_mark: |
| Sample displacement correction (FullProf _SyCos, SySin_) | :date:             | :date:             |

### Instrument — Time-of-Flight

| Feature<img width=430/>                                        | LIB<img width=70/> | APP<img width=70/> |
| -------------------------------------------------------------- | ------------------ | ------------------ |
| 2θ bank                                                        | :white_check_mark: | :white_check_mark: |
| d → TOF conversion<br/>_reciprocal, offset, linear, quadratic_ | :white_check_mark: | :white_check_mark: |

### Peak Profile — Constant Wavelength

| Feature<img width=430/>                                                                                                                                                                   | LIB<img width=70/>      | APP<img width=70/> |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ------------------ |
| Pseudo-Voigt + Empirical asymmetry<br/>_Gaussian broadening U, V, W. Lorentzian broadening X, Y<br/>Empirical asymmetry p1, p2, p3, p4_<br/>(CrysPy)                                      | :white_check_mark:      | :white_check_mark: |
| Thompson-Cox-Hastings Pseudo-Voigt +<br/>Finger-Cox-Jephcoat asymmetry<br/>_Gaussian broadening U, V, W. Lorentzian broadening X, Y<br/>Finger-Cox-Jephcoat asymmetry 1, 2_<br/>(CrysFML) | :ballot_box_with_check: | :date:             |

### Peak Profile — Time-of-Flight

| Feature<img width=430/>                                                                                                                                                                                                                         | LIB<img width=70/> | APP<img width=70/> |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------ |
| Jorgensen (back-to-back exponentials ⊗ Gaussian)<br/>_Gaussian broadening σ₀, σ₁, σ₂<br/>Back-to-back exponential rise α₀, α₁ and decay β₀, β₁_<br/>(CrysPy "Gauss")                                                                            | :white_check_mark: | :white_check_mark: |
| Jorgensen-Von Dreele (back-to-back exponentials ⊗ pseudo-Voigt)<br/>_Gaussian broadening σ₀, σ₁, σ₂. Lorentzian broadening γ₀, γ₁, γ₂<br/>Back-to-back exponential rise α₀, α₁ and decay β₀, β₁_<br/>(CrysPy "pseudo-Voigt")                    | :white_check_mark: | :white_check_mark: |
| Double back-to-back exponentials ⊗ pseudo-Voigt<br/>_Gaussian broadening σ₀, σ₁, σ₂. Lorentzian broadening γ₀, γ₁, γ₂<br/>Rise α₁, α₂. Fast decay β₀₀, β₀₁. Slow decay β₁₀. Switching r₀₁, r₀₂, r₀₃_<br/>(CrysPy "type0m", Z-Rietveld "type0m") | :white_check_mark: | :date:             |
| Ikeda-Carpenter ⊗ pseudo-Voigt<br/>_Moderator pulse α₀, α₁, β₀, κ<br/>Gaussian broadening σ². Lorentzian broadening γ_<br/>(CrysFML)                                                                                                            | :date:             | :date:             |

## 2.1.3. Total Scattering (Pair Distribution Function)

### Peak Profile

| Feature<img width=430/>                                                                                                              | LIB<img width=70/> | APP<img width=70/> |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------ | ------------------ |
| Gaussian-damped sinc termination function<br/>_cutoff q. broadening q. sharpening δ₁, δ₂<br/>damping q, particle diameter_ (Pdffit2) | :white_check_mark: | :date:             |

---

## 2.2. Single Crystal Diffraction

### Extinction

CrysPy's extinction is an analytical Becker-Coppens spherical model with
Gaussian or Lorentzian mosaicity distributions.

| Feature<img width=430/>                                        | LIB<img width=70/> | APP<img width=70/> |
| -------------------------------------------------------------- | ------------------ | ------------------ |
| Becker-Coppens, Gaussian model: _radius, mosaicity_ (CrysPy)   | :white_check_mark: | :white_check_mark: |
| Becker-Coppens, Lorentzian model: _radius, mosaicity_ (CrysPy) | :white_check_mark: | :white_check_mark: |
| Anisotropic extinction correction                              | :date:             | :date:             |

### Domains / Twinning

| Feature<img width=430/>                           | LIB<img width=70/> | APP<img width=70/> |
| ------------------------------------------------- | ------------------ | ------------------ |
| Twinning / domains for single-crystal diffraction | :date:             | :date:             |

### Instrument — Constant Wavelength

| Feature<img width=430/> | LIB<img width=70/> | APP<img width=70/> |
| ----------------------- | ------------------ | ------------------ |
| Wavelength              | :white_check_mark: | :white_check_mark: |
| Half wavelength (λ/2)   | :date:             | :date:             |

### Instrument — Time-of-Flight

| Feature<img width=430/>              | LIB<img width=70/> | APP<img width=70/> |
| ------------------------------------ | ------------------ | ------------------ |
| Individual wavelength per reflection | :white_check_mark: | :date:             |

---

## 2.3. Polarized Neutron Diffraction - EPIC

## 2.3.1. Polarized Neutron Powder Diffraction

| Feature<img width=430/>     | LIB<img width=70/> | APP<img width=70/> |
| --------------------------- | ------------------ | ------------------ |
| Flipping-ratio method (TOF) | :date:             | :date:             |
| Flipping-ratio method (CWL) | :date:             | :date:             |

## 2.3.2. Polarized Neutron Single Crystal Diffraction

| Feature<img width=430/>       | LIB<img width=70/> | APP<img width=70/> |
| ----------------------------- | ------------------ | ------------------ |
| Flipping-ratio method (TOF)   | :date:             | :date:             |
| Flipping-ratio method (CWL)   | :date:             | :date:             |
| Spherical neutron polarimetry | :date:             | :date:             |

---

# 3. Multi-Dataset Support

| Feature<img width=430/>           | LIB<img width=70/> | APP<img width=70/> |
| --------------------------------- | ------------------ | ------------------ |
| Multiple structural data blocks   | :white_check_mark: | :white_check_mark: |
| Multiple experimental data blocks | :white_check_mark: | :date:             |

---

# 4. Analysis (Fitting)

### Refinement Algorithms (numerical derivatives)

| Feature<img width=430/>                               | LIB<img width=70/> | APP<img width=70/> |
| ----------------------------------------------------- | ------------------ | ------------------ |
| Levenberg–Marquardt<br/>LMFIT minimizer               | :white_check_mark: | :white_check_mark: |
| Levenberg–Marquardt<br/>LMFIT minimizer (scipy-based) | :white_check_mark: | :white_check_mark: |
| Levenberg–Marquardt<br/>BUMPS minimizer               | :construction:     | :date:             |
| Derivative-free minimization<br/>DFO-LS minimizer     | :white_check_mark: | :white_check_mark: |
| Bayesian analysis<br/>BUMPS minimizer                 | :date:             | :date:             |

### Fit Strategies

| Feature<img width=430/>                                                                               | LIB<img width=70/> | APP<img width=70/> |
| ----------------------------------------------------------------------------------------------------- | ------------------ | ------------------ |
| Single fit of one experimental data block to one or more structural<br/>data blocks                   | :white_check_mark: | :white_check_mark: |
| Sequential fit of experimental data blocks                                                            | :white_check_mark: | :date:             |
| Joint fit of experimental data blocks within the same calculation<br/>engine                          | :white_check_mark: | :date:             |
| Joint fit of experimental data blocks using different calculation<br/>engines (e.g. CrysPy + Pdffit2) | :white_check_mark: | :date:             |
| Custom weighting for joint fit: _weight per dataset_                                                  | :white_check_mark: | :date:             |

### Live Fitting

| Feature<img width=430/>                        | LIB<img width=70/> | APP<img width=70/> |
| ---------------------------------------------- | ------------------ | ------------------ |
| Live fitting during real-time data acquisition | :date:             | :date:             |

---

# 5. Refinement Execution

| Feature<img width=430/>                       | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| --------------------------------------------- | ------------------ | ------------------ | ------------------ |
| Scripted refinement workflow                  | :white_check_mark: | —                  | —                  |
| GUI-driven refinement workflow                | —                  | :white_check_mark: | —                  |
| Command-line refinement execution             | —                  | —                  | :white_check_mark: |
| Parameter modification                        | :white_check_mark: | :white_check_mark: | —                  |
| Load individual structure or experiment files | :white_check_mark: | :white_check_mark: | —                  |
| Project-based refinement                      | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Save refinement results to project            | :white_check_mark: | :white_check_mark: | :white_check_mark: |

---

# 6. Constraints

| Feature<img width=430/>        | LIB<img width=70/> | APP<img width=70/>      |
| ------------------------------ | ------------------ | ----------------------- |
| Automatic symmetry constraints | :white_check_mark: | :ballot_box_with_check: |
| User-defined constraints       | :white_check_mark: | :date:                  |

---

# 7. Data Management

### Data Loading

| Feature<img width=430/>         | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| ------------------------------- | ------------------ | ------------------ | ------------------ |
| Load structure from CIF         | :white_check_mark: | :white_check_mark: | —                  |
| Load experiment data from ASCII | :white_check_mark: | :white_check_mark: | —                  |
| Load experiment data from CIF   | :white_check_mark: | :white_check_mark: | —                  |

### Project Files

| Feature<img width=430/> | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| ----------------------- | ------------------ | ------------------ | ------------------ |
| Load project from disk  | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Save project to disk    | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### SciCat Integration

| Feature<img width=430/>  | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| ------------------------ | ------------------ | ------------------ | ------------------ |
| Load project from SciCat | :date:             | :date:             | —                  |
| Save project to SciCat   | :date:             | :date:             | —                  |

### External Resources

| Feature<img width=430/>           | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| --------------------------------- | ------------------ | ------------------ | ------------------ |
| List available tutorial notebooks | :white_check_mark: | —                  | :white_check_mark: |
| Download tutorial notebooks       | :white_check_mark: | —                  | :white_check_mark: |

---

# 8. Visualization

## 8.1. Structure

### Crystal Structure

| Feature<img width=430/>                   | LIB<img width=70/> | APP<img width=70/> |
| ----------------------------------------- | ------------------ | ------------------ |
| Visualize unit cell                       | :date:             | :white_check_mark: |
| Visualize multiple unit cells             | :date:             | :date:             |
| Visualize atom sites as spheres           | :date:             | :white_check_mark: |
| Visualize atoms occupied same position    | :date:             | :date:             |
| Visualize bonds                           | :date:             | :date:             |
| Visualize polyhedra                       | :date:             | :date:             |
| Interactive mode<br/>3D rotation, zooming | :date:             | :white_check_mark: |
| Orthogonal unit cell                      | :date:             | :white_check_mark: |
| Non-orthogonal unit cell                  | :date:             | :date:             |

### Magnetic Structure

| Feature<img width=430/>              | LIB<img width=70/> | APP<img width=70/> |
| ------------------------------------ | ------------------ | ------------------ |
| Visualize magnetic moments as arrows | :date:             | :date:             |

---

## 8.2. Experiment

### Powder Diffraction

| Feature<img width=430/>               | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| ------------------------------------- | ------------------ | ------------------ | ------------------ |
| Plot experimental curve               | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Plot calculated curve                 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Plot residual curve                   | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Plot Bragg peaks                      | :date:`highest`    | :white_check_mark: | —                  |
| Interactive mode<br/>zooming, panning | :white_check_mark: | :white_check_mark: | —                  |

### Single Crystal Diffraction

| Feature<img width=430/>               | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| ------------------------------------- | ------------------ | ------------------ | ------------------ |
| Plot obs vs calc for reflections      | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Interactive mode<br/>zooming, panning | :white_check_mark: | :white_check_mark: | —                  |

---

## 8.3. Analysis

| Feature<img width=430/>                              | LIB<img width=70/>      | APP<img width=70/> | CLI<img width=70/> |
| ---------------------------------------------------- | ----------------------- | ------------------ | ------------------ |
| Live update of plots on parameter change with slider | —                       | :white_check_mark: | —                  |
| Live update of plots during refinement               | —                       | :white_check_mark: | —                  |
| Parameter evolution (sequential refinement)          | :ballot_box_with_check: | :date:             | —                  |

### Fitting

| Feature<img width=430/>                   | LIB<img width=70/> | APP<img width=70/> | CLI<img width=70/> |
| ----------------------------------------- | ------------------ | ------------------ | ------------------ |
| Live update of plots                      | —                  | :white_check_mark: | —                  |
| Live update of fit quality (change in χ²) | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Plot correlation between parameters       | :white_check_mark: | :date:             | :white_check_mark: |

---

# 9. User documentation

| Feature<img width=430/>             | LIB<img width=70/> | APP<img width=70/>      |
| ----------------------------------- | ------------------ | ----------------------- |
| New unified documentation structure | :white_check_mark: | :date:                  |
| Introduction                        | :white_check_mark: | :ballot_box_with_check: |
| Installation and setup guide        | :white_check_mark: | :ballot_box_with_check: |
| User guide                          | :white_check_mark: | :ballot_box_with_check: |
| Tutorials                           | :white_check_mark: | :date:                  |
| API reference                       | :white_check_mark: | —                       |

---

# 10. Unsorted features

- Restraints (soft constraints, e.g. bond lengths, angles)
- Refinement using analytical derivatives
- Global optimization algorithms (e.g. simulated annealing)
- Incommensurate structures
- 2D Rietveld refinement
