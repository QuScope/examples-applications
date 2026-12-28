# v0.2: examples for QuScope 0.2

| notebook | topic | needs |
|---|---|---|
| `01_getting_started` | backends, materials, amplitude encoding | 0.2.0 |
| `02_quantum_ctem_advanced` | graphene CTEM one circuit stage at a time: encoding, 2D QFT, phase grating, lens | 0.2.0 |
| `03_material_workflows` | MoS2 and graphene workflows | 0.2.1 |
| `06_quantum_ctf_envelope` | contrast transfer function with damping envelopes, 80 to 300 kV | 0.2.0 |
| `07_si3n4_quantum_multislice` | Si3N4 quantum multislice against a NumPy multislice (14 qubits, 10 to 30 minutes); optional IBM section, off by default | 0.2.1 |
| `10_quantum_ctem` | MoS2 monolayer in one slice, and a four-layer stack with multislice | 0.2.0 |
| `12_stem_ctf_vs_abtem` | STEM transfer function and the quantum-circuit probe vs abTEM | 0.2.1 |
| `13_srtio3_stem_imaging` | SrTiO3 [001]: HAADF, ADF, BF, ABF and iDPC vs abTEM | 0.2.1 with the STEM fixes of [PR #28](https://github.com/QuScope/QuScope/pull/28) |

The numbers have gaps because they follow the QuScope docs. The same examples for the current release are in [`../v0.4`](../v0.4), notebooks 02 to 09.

## Install

Python >= 3.11. QuScope 0.2.1 was never published on PyPI, so install the commit that has the STEM fixes. It covers every notebook in this folder. Install [Git LFS](https://git-lfs.com) first: the table of atomic potentials is stored with it, and without it `KirklandPotential` fails with a `JSONDecodeError`.

```bash
pip install "quscope @ git+https://github.com/QuScope/QuScope.git@6d07e1d" abtem matplotlib jupyter
```

Do not install from the main branch without a commit: that gives the current release, which no longer has `quscope.ctem.KirklandPotential` (used by 02, 07 and 10). `pip install quscope==0.2.0` lacks the 0.2.1 fixes. 01, 02, 06 and 10 run on it without errors. 03 does not: its workflows return no classical comparison there. 07, 12 and 13 were tested on 0.2.1 only.

## Known limits of QuScope 0.2

* **CTEM contrast is inverted relative to abTEM** (02, 03, 07, 10). The CTEM lens circuit applies exp(+iχ), while the propagator and the STEM probe use the exp(-iχ) convention. This is also true of 0.3.0 and 0.4.0. The quantum-classical checks do not show it, because the classical twin has the same sign. [`../v0.3/03_thermal_ctem`](../v0.3) shows the comparison and the workaround: pass `defocus` and `cs` with the opposite sign. The STEM notebooks are not affected.
* **Atomic potentials are too large.** They are 1.2 to 1.9 times abTEM's Kirkland potentials. QuScope 0.3.0 takes them from abTEM instead ([PR #32](https://github.com/QuScope/QuScope/pull/32)), so 02, 03, 07 and 10 give different numbers in v0.4. Notebook 13 uses abTEM potentials and is not affected.

## Corrections, December 2026

* 02: the Fourier transform of an image now uses one QFT per axis. It was a single 1D QFT over all six qubits.
* 06: the summary prints the computed resolutions, which the old hard-coded list contradicted. The envelope formulas in the text match the code.
* 07: the propagation distance is the spacing of the atomic planes (it was four times too long for the slices used), and the transfer-function plot has the missing λ² in its Cs term.
* 10: the MoS2 structure is correct, with three S2 columns 1.82 A from each Mo column. The old one had Mo-S distances of 0.92 A.
* 13: atomic planes sit in the middle of slices instead of on their boundaries. The old column intensities (Ti+O at 12.9 times the mean in HAADF) are close to what abTEM gives with a whole unit cell in one slice; with one plane per slice it gives 6.5.

## Notes

* Notebooks save their figures into the working directory. The copies in `figures/` are reference outputs.
* 13 simulates 1024 probe positions, which takes a few minutes. Set `SCAN = 16` for a quick run.
