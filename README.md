# Five Exact Laws Set Universal Limits on Steady Linear Kinetic Charge and Heat Flow in Crystals

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-26)  
**Permanent record:** https://mathpreprints.org/LBHGG.VXFHG  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25643874  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25643873

## Abstract

Charge and heat transport in crystals spans ballistic (Landauer–Sharvin–Casimir), hydrodynamic and superballistic (Gurzhi; Guo–Levitov–Falkovich), and diffusive (Ohm–Fourier–Peierls) regimes, yet no exact, collision-model-independent two-sided laws have governed the full crossover in finite two- and three-dimensional geometries or magnetic fields. Within the steady linearized Boltzmann–Peierls equation on arbitrary bounded Lipschitz domains with finite contacts, arbitrary partial-specularity walls (p(x) ∈ [0, 1], with reflection symmetry required only on p > 0 segments), time-reversal-symmetric electronic Fermi surfaces or multi-branch phonon dispersions, and general densely defined, time-reversal-commuting self-adjoint positive-semidefinite collision operators conserving particle number or energy (without relaxation-time approximations, spectral-gap/closed-range assumptions, or L∞ maximum principles), we prove five exact universal laws for every steady kinetic solution. First, a parity-decomposed Fenchel–Legendre variational principle yields complementary upper and lower bounds on two-terminal conductance G at zero magnetic field, attaining equality at the exact solution. Second, an unconditional magnetic Matthiessen–Sharvin–Fourier law proves R(Ω; B) ≥ (2 G_Sh(Γ_H))⁻¹ + (2 G_Sh(Γ_C))⁻¹ + R_Ohm/Fourier(Ω) for arbitrary bounded inhomogeneous fields B(x), establishing 2 G_Sh(Γ_H) as a universal Corbino conductance ceiling. Third, non-RTA Stokes–Brinkman–Navier and averaged-stress bounds prove clean isotropic superballistic thresholds (W / ℓ_2,eff > 16/π² in infinite-reservoir 2D slits; a / ℓ_2,eff > 9π/20 in infinite-reservoir 3D orifices), isotropic closed-form 2D slit and 3D Sampson orifice ceilings valid for every wall specularity p(x) ∈ [0, 1] via vanishing deviatoric Stokes stress on flat barriers, and a matching two-sided Knudsen logarithmic strip sandwich. Fourth, the framework yields exact D_6h / D_4h shear and rotational viscosities, Kato self-adjoint realization of gapless multi-branch three-phonon Peierls operators (under a.e.-finite weighted scattering rates), and two-mode tomographic strip bounds. Fifth, a nonlocal magnetic-field Cherkaiev–Gibiansky symmetrization proves finite-geometry Onsager–Casimir reciprocity G(B) = G(-B), two-sided viscous negative magnetoresistance bounds with magneto-Knudsen suppression in strips, and a viscosity-independent positive B² Corbino resistance floor. Direct kinetic simulations across 156 cases confirm every tested bound with zero violations, and we benchmark the laws against published experiments on graphene, PdCoO₂, graphite, and GaAs.

## Contents

- `paper/universal_kinetic_transport_laws.pdf`: the paper (v1, 28 pages).
- `paper/universal_kinetic_transport_laws.tex`: its LaTeX source.
- `paper/fig1_crossover_sandwich.pdf, paper/fig2_corbino_slits.pdf, paper/fig3_anisotropic_phonon.pdf, paper/fig4_magnetic_corbino.pdf`: the figures.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 01:02:23 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981625** (`2026-12-26 01:34:02 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
