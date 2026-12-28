# v0.4: examples for QuScope 0.4.0

QuScope 0.4.0 (December 2026) adds electron energy-loss spectroscopy (`quscope.eels`). Notebooks 01, 10 and 11 show it. Notebooks 02 to 09 are the imaging examples of [`../v0.2`](../v0.2), updated for this release.

| notebook | topic | written for QuScope |
|---|---|---|
| `01_momentum_resolved_eels` | loss map of a four-site Hubbard chain from local-kick circuits (8 qubits, 80 circuits, a few seconds on the Aer simulator), checked against exact diagonalization | 0.4.0 |
| `02_getting_started` | backends, materials, amplitude encoding | 0.4.0 |
| `03_quantum_ctem_advanced` | graphene CTEM one circuit stage at a time: encoding, 2D QFT, phase grating, lens | 0.4.0 |
| `04_material_workflows` | MoS2 and graphene workflows | 0.4.0 |
| `05_quantum_ctf_envelope` | contrast transfer function with damping envelopes, 80 to 300 kV | 0.4.0 |
| `06_quantum_ctem` | MoS2 monolayer in one slice, and a four-layer stack with multislice | 0.4.0 |
| `07_si3n4_quantum_multislice` | Si3N4 quantum multislice against a NumPy multislice (14 qubits, 10 to 30 minutes); optional IBM section, off by default | 0.4.0 |
| `08_stem_ctf_vs_abtem` | STEM transfer function and the quantum-circuit probe vs abTEM | 0.4.0 |
| `09_srtio3_stem_imaging` | SrTiO3 [001]: HAADF, ADF, BF, ABF and iDPC vs abTEM | 0.4.0 |
| `10_eels_spectrum_and_convergence` | one EELS spectrum with `EELS`, collection apertures from the same counts, and the error of the default settings against `substeps`, time step and shots; checked against exact diagonalization and the Lehmann sum | 0.4.0 |
| `11_eels_charge_and_spin` | charge and magnetization responses separating with U, against a closed form (two sites) and exact diagonalization (four sites); what the dimer starting state misses | 0.4.0 |

Notebook 01 compares the sampled map with three noiseless controls. Its circuits agree with a noiseless run of the same protocol to within 1.5 standard errors. The product formula changes the integrated loss by at most 3.4% of its peak value and the dimer-product preparation by at most 1.9%.

In 10 the default settings differ from the exact charge map by 17%, of which `substeps=2` removes the larger part of the product-formula error (12% left, mostly from the starting state). Shot noise is about eight times smaller than that systematic error. In 11 the two-site circuits follow the closed form to within 5% of the peak.

In 08 the circuit's probe matches abTEM's to about 4e-7 of its peak. In 09 the five STEM images correlate with abTEM at 0.997 (iDPC), 0.9998 (HAADF) and 1.0000 (ADF, BF, ABF). Notebooks 03, 04, 06 and 07 are checked against QuScope's own classical calculation only.

## Coming from v0.2

* `quscope.ctem.KirklandPotential` is gone. Use `quscope.ctem.AtomicPotential("kirkland")`, which takes abTEM's potentials. They are 1.2 to 1.9 times smaller than the old ones, so phases and contrast differ from the v0.2 notebooks.
* `pip install "quscope[viz]"` installs abTEM.

## Known issue: CTEM contrast

QuScope's CTEM lens circuit applies exp(+iχ), while its propagator and its STEM probe use the exp(-iχ) convention. The CTEM images in 03, 04, 06 and 07 therefore have inverted contrast relative to abTEM. The quantum-classical checks do not show it, because the classical twin has the same sign. [`../v0.3/03_thermal_ctem`](../v0.3) shows the comparison and the workaround: pass `defocus` and `cs` with the opposite sign. The STEM notebooks 08 and 09 are not affected.

## Install

Python >= 3.11.

```bash
pip install "quscope[viz]==0.4.0"
```

## Paper

The circuit framework that QuScope builds on is published in:

S. D. Lam and R. dos Reis, [*Quantum Algorithm Framework for Phase-Contrast Transmission Electron Microscopy Image Simulation*](https://doi.org/10.1103/q66t-dmrf), APS Open Science (2026), doi:10.1103/q66t-dmrf ([arXiv:2602.13438](https://arxiv.org/abs/2602.13438)).

It covers phase-contrast imaging. The EELS module in this folder is not described there.

## More EELS examples

The QuScope repository has scripts for the tools in `quscope.eels.experimental`, whose names and signatures may change between releases: `examples/eels_ladder.py`, `eels_ramsey.py`, `eels_scan_replay.py`, `eels_directional.py`, `eels_kagome.py` and `eels_hall_surface.py`. Its `docs/eels.md` describes each one.

## Notes

* Notebooks 01, 10 and 11 use only the stable `quscope.eels` interface and need no reference package.
* In 01 the response is relative: it has no Coulomb weighting, elastic background or detector calibration.
* In 01 the seed is fixed, but the sampled counts can still change with the Qiskit and Aer versions. The largest deviation from the noiseless run was 1.4 standard errors in one environment and 1.2 in another.
